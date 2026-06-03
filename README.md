# SecuPi SMC Deployment & Troubleshooting Guide (AKS / Azure)

> **Version:** 8.0.0.30  
> **Platform:** Azure Kubernetes Service (AKS)  
> **Last Updated:** June 2026

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Helm Installation](#helm-installation)
4. [SSL / TLS Configuration](#ssl--tls-configuration)
5. [Post-Installation: First Login](#post-installation-first-login)
6. [Troubleshooting](#troubleshooting)
   - [Pod CrashLoopBackOff — Keystore Password Null](#pod-crashloopbackoff--keystore-password-null)
   - [SSL INI Not Mounted](#ssl-ini-not-mounted)
   - [Unauthorized Login — User Not Found](#unauthorized-login--user-not-found)
   - [Mongock Migration Failures](#mongock-migration-failures)
   - [Full Reset / Fresh Reinstall](#full-reset--fresh-reinstall)
7. [Let's Encrypt with cert-manager](#lets-encrypt-with-cert-manager)
8. [Admin Credential Management](#admin-credential-management)
9. [Reference: Secret Structure](#reference-secret-structure)

---

## Prerequisites

- Azure CLI installed and authenticated (`az login`)
- AKS cluster provisioned
- `kubectl` configured to target the AKS cluster
- `helm` installed
- DNS record pointing your FQDN to the NGINX Ingress external IP

---

## Initial Setup

### 1. Create Namespace

```bash
kubectl create namespace secupi
```

### 2. Create Docker Registry Secret

```bash
kubectl create secret docker-registry secupi-registry \
  --docker-email=sclient@secupi.com \
  --docker-username=gitlab \
  --docker-password=<GITLAB_TOKEN> \
  --docker-server=registry.gitlab.com \
  -n secupi
```

### 3. Create Vault Password Secret

```bash
kubectl create secret generic secupi-vault-password \
  --from-literal=keystore.password='1q2w#E$R' \
  -n secupi
```

### 4. Install NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.1/deploy/static/provider/cloud/deploy.yaml
```

Check external IP:

```bash
kubectl get svc -n ingress-nginx
```

Point your DNS FQDN to this external IP in Azure DNS Zones.

---

## Helm Installation

### Pull the Chart

```bash
helm repo add --username support --password <HELM_TOKEN> secupi \
  https://gitlab.com/api/v4/projects/2051899/packages/helm/stable

helm pull secupi/secupi-distribution --version 8.0.0-30 --untar
```

### Sample `values-azure-sandbox.yaml`

```yaml
checkSecret: "false"
bucketName: null
default:
  imagePullSecrets:
    - name: secupi-registry
  repository: registry.gitlab.com/secupi/secupi-distribution
webapps:
  replicaCount: 1
  secupiFQDN: aks-centus-smc-bda.azure.secupi.com
  secupiSslCertAlias: jetty
  ingress:
    enabled: true
    ingressClassName: nginx
    path: /
    pathType: Prefix
    annotations:
      nginx.ingress.kubernetes.io/backend-protocol: HTTPS
      cert-manager.io/cluster-issuer: letsencrypt-prod
    hosts:
      - aks-centus-smc-bda.azure.secupi.com
    tls:
      - hosts:
          - aks-centus-smc-bda.azure.secupi.com
        secretName: aks-centus-smc-bda.azure.secupi.com-tls
flink:
  requireBucket: false
  multiNode: true
  dataVolume:
    createPVC:
      storageClassName: azurefile
      size: 3Gi
  elogsVolume:
    createPVC:
      storageClassName: azurefile
      size: 1Gi
  reportsVolume:
    createPVC:
      storageClassName: azurefile
      size: 1Gi
  taskManagersReplicas: 9
kafka:
  replicaCount: 1
  logsVolume:
    createPVC:
      storageClassName: null
      size: 25Gi
zookeeper:
  replicaCount: 1
  dataVolume:
    createPVC:
      storageClassName: null
      size: 3Gi
mongodb:
  persistentVolume:
    enabled: true
    storageClass: null
    accessModes:
      - ReadWriteOnce
    size: 30Gi
  replicaCount: 1
vault:
  replicaCount: 1
session_monitoring:
  enabled: true
  replicaCount: 1
```

### Install

```bash
cd secupi-distribution

helm upgrade --install secupi \
  -f ./values-azure.yaml \
  -f ./values-azure-sandbox.yaml \
  -n secupi \
  . --debug \
  --timeout 15m0s
```

---

## SSL / TLS Configuration

### Option A: Let's Encrypt with cert-manager (Recommended)

See [Let's Encrypt with cert-manager](#lets-encrypt-with-cert-manager) section below.

### Option B: Self-Signed Certificate (Dev/Testing only)

```bash
openssl genrsa -out ca-key.pem 4096
openssl req -new -x509 -sha256 -days 365 -key ca-key.pem -out ca.pem \
  -subj "/CN=your-fqdn.azure.secupi.com"
openssl genrsa -out cert-key.pem 4096
openssl req -new -sha256 \
  -subj "/CN=your-fqdn.azure.secupi.com" \
  -key cert-key.pem -out cert.csr
echo "subjectAltName=DNS:your-fqdn.azure.secupi.com" > extfile.cnf
openssl x509 -req -sha256 -days 365 \
  -in cert.csr -CA ca.pem -CAkey ca-key.pem \
  -out cert_mc.pem -extfile extfile.cnf -CAcreateserial

kubectl create secret tls your-fqdn.azure.secupi.com-tls \
  --key cert-key.pem --cert cert_mc.pem -n secupi
```

---

## Post-Installation: First Login

Once all pods are running:

```bash
kubectl get pods -n secupi
```

Navigate to the initialization URL:

```
https://<FQDN>/ui/#!/init/system
```

Create the **Break Glass User** (IAM Manager / admin account) here.  
This only works **once** — before the system is initialized.

> ⚠️ **Important:** The `setup.properties` admin credentials (`secupi.admin.username` / `secupi.admin.password.md5`) are used by Mongock migrations at first boot to seed the admin user. They are **not** used for runtime authentication. The init URL is the correct way to create the first user.

---

## Troubleshooting

### Pod CrashLoopBackOff — Keystore Password Null

**Error:**
```
java.security.UnrecoverableKeyException: Password must not be null
```

**Root Cause:**  
The `secupi-webapps-config` secret is mounted at `/var/lib/jetty/etc/` **without subPath**, replacing the entire directory including `ssl.ini` which contains the Jetty keystore passwords.

**Fix:**  
The secret must include all files that belong in `/var/lib/jetty/etc/`:
- `setup.properties`
- `keystore` (binary, base64 encoded)
- `tweak-ssl.xml`
- `pubcert.txt`
- `secupi.pfx`

Additionally, `ssl.ini` lives in `/var/lib/jetty/start.d/` and must be mounted separately via a ConfigMap:

```bash
# Extract ssl.ini from running pod
kubectl exec -n secupi <webapps-pod> -- cat /var/lib/jetty/start.d/ssl.ini | \
  kubectl create configmap secupi-webapps-ssl -n secupi --from-file=ssl.ini=/dev/stdin

# Patch deployment to mount ssl.ini
kubectl patch deployment secupi-webapps -n secupi --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/volumes/-",
    "value": {
      "name": "secupi-webapps-ssl",
      "configMap": {"name": "secupi-webapps-ssl"}
    }
  },
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/volumeMounts/-",
    "value": {
      "name": "secupi-webapps-ssl",
      "mountPath": "/var/lib/jetty/start.d/ssl.ini",
      "subPath": "ssl.ini"
    }
  }
]'
```

---

### SSL INI Not Mounted

The Jetty SSL passwords are stored in `/var/lib/jetty/start.d/ssl.ini` as OBF-encoded values:

```ini
jetty.sslContext.keyStorePath=etc/keystore
jetty.sslContext.trustStorePath=etc/keystore
jetty.sslContext.keyStorePassword=OBF:1vny1zlo1x8e1vnw1vn61x8g1zlu1vn4
jetty.sslContext.keyManagerPassword=OBF:1u2u1wml1z7s1z7a1wnl1u2g
jetty.sslContext.trustStorePassword=OBF:1vny1zlo1x8e1vnw1vn61x8g1zlu1vn4
```

Default keystore alias: `jetty`  
Default keystore password: `storepwd`  
Default key password: `storepwd`

---

### Unauthorized Login — User Not Found

**Error in logs:**
```
DatastoreRealm - Rejecting null user
SystemAuditEvent - login failed
```

**Root Cause:**  
The `User` collection in MongoDB is empty. The Mongock migration `setup_properties_migration` that seeds the admin user was either skipped (`PASSED OVER`) or already marked `EXECUTED` from a previous run, and Mongock never re-runs executed migrations.

**Fix Option 1 — Force migration re-run:**

```bash
# Scale down
kubectl scale deployment secupi-webapps -n secupi --replicas=0

# Delete specific changelog entries to force re-run
kubectl exec -n secupi secupi-mongo-0 -- mongosh --quiet --eval "
db.getSiblingDB('secupi').mongockChangeLog.deleteMany({
  changeId: { \$in: ['setup_properties_migration', 'user-update', 'roles-update', 'group-update', 'group-update_before'] }
})
"

# Scale back up
kubectl scale deployment secupi-webapps -n secupi --replicas=1
```

**Fix Option 2 — Use the init URL:**  
Navigate to `https://<FQDN>/ui/#!/init/system` before the system is initialized.

> ⚠️ If the system is already initialized, the init URL returns `System already initialized`. See [Full Reset](#full-reset--fresh-reinstall).

---

### Mongock Migration Failures

#### `Missing Keystore Password`

The `KeystoreServiceChangeLog` migration reads `secupi.ssl.keystore.password` from `setup.properties`.

Ensure `setup.properties` contains:

```properties
secupi.admin.username=<admin-email>
secupi.admin.password.md5=<md5-of-password>
secupi.ssl.keystore.password=storepwd
secupi.ssl.key.password=storepwd
secupi.ssl.cert.alias=jetty
```

Patch the secret:

```bash
kubectl create secret generic secupi-webapps-config -n secupi \
  --from-literal=setup.properties="$(cat <<EOF
secupi.admin.username=admin@example.com
secupi.admin.password.md5=$(echo -n 'YourPassword' | md5sum | awk '{print $1}')
secupi.ssl.keystore.password=storepwd
secupi.ssl.key.password=storepwd
secupi.ssl.cert.alias=jetty
EOF
)" \
  --dry-run=client -o yaml | kubectl apply -f -
```

#### `Cannot invoke KeyStoreConfiguration.getForVaultRequest() because config is null`

The `JWTSecretsAndZipCertificateChangeLog` migration depends on a valid `KeyStoreConfiguration` document in `KmsKeystore` collection — created by `keystore-service` migration. If you wiped the DB partially, this dependency is broken.

**Fix:** Full reinstall (see below).

---

### Full Reset / Fresh Reinstall

Use this when the MongoDB state is corrupted or partially wiped:

```bash
# Uninstall Helm release
helm uninstall secupi -n secupi

# Delete all PVCs
kubectl delete pvc --all -n secupi

# Delete namespace
kubectl delete namespace secupi

# Wait for namespace to be gone
kubectl get namespace secupi

# Recreate namespace
kubectl create namespace secupi

# Recreate secrets
kubectl create secret docker-registry secupi-registry \
  --docker-email=sclient@secupi.com \
  --docker-username=gitlab \
  --docker-password=<GITLAB_TOKEN> \
  --docker-server=registry.gitlab.com \
  -n secupi

kubectl create secret generic secupi-vault-password \
  --from-literal=keystore.password='1q2w#E$R' \
  -n secupi

# Reinstall
helm upgrade --install secupi \
  -f ./values-azure.yaml \
  -f ./values-azure-sandbox.yaml \
  -n secupi \
  . --debug \
  --timeout 15m0s
```

---

## Let's Encrypt with cert-manager

### Install cert-manager

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.0/cert-manager.yaml

# Wait for pods
kubectl get pods -n cert-manager
```

### Create ClusterIssuer

```bash
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
    - http01:
        ingress:
          ingressClassName: nginx
EOF
```

Verify registration:

```bash
kubectl describe clusterissuer letsencrypt-prod | grep -A3 "Conditions"
```

Expected: `The ACME account was registered with the ACME server`

### Create Certificate

```bash
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: <FQDN>-tls
  namespace: secupi
spec:
  secretName: <FQDN>-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - <FQDN>
EOF
```

Watch status:

```bash
kubectl get certificate -n secupi -w
```

### Troubleshooting cert-manager

| Error | Fix |
|-------|-----|
| `ErrRegisterACMEAccount` / `no registrations with public key` | Delete the account key secret and recreate the ClusterIssuer |
| `No Key ID in JWS header` | Stale account key — delete secret `letsencrypt-prod-account-key` in `cert-manager` namespace and recreate ClusterIssuer |
| `No resources found` for challenges | Check ingress annotation `cert-manager.io/cluster-issuer: letsencrypt-prod` is set |

**Reset cert-manager account:**

```bash
kubectl delete clusterissuer letsencrypt-prod
kubectl delete secret letsencrypt-prod-account-key -n cert-manager
kubectl delete certificate <FQDN>-tls -n secupi
kubectl delete certificaterequest --all -n secupi
# Then recreate ClusterIssuer and Certificate
```

---

## Admin Credential Management

### Generate MD5 Password Hash

```bash
echo -n "YourPassword" | md5sum | awk '{print $1}'
```

### Update Admin Credentials in Secret

```bash
PASS_MD5=$(echo -n "YourPassword" | md5sum | awk '{print $1}')

kubectl get secret secupi-webapps-config -n secupi \
  -o jsonpath='{.data.setup\.properties}' | base64 -d > /tmp/setup.properties

sed -i "s/secupi.admin.username=.*/secupi.admin.username=admin@example.com/" /tmp/setup.properties
sed -i "s/secupi.admin.password.md5=.*/secupi.admin.password.md5=$PASS_MD5/" /tmp/setup.properties

kubectl patch secret secupi-webapps-config -n secupi \
  --type='json' \
  -p="[{\"op\":\"replace\",\"path\":\"/data/setup.properties\",\"value\":\"$(cat /tmp/setup.properties | base64 | tr -d '\n')\"}]"
```

> ⚠️ Patching `setup.properties` only affects Mongock migrations on next startup. It does **not** update an existing user in MongoDB.

---

## Reference: Secret Structure

### `secupi-webapps-config` Secret Keys

| Key | Description |
|-----|-------------|
| `setup.properties` | Admin credentials + SSL config used by Mongock migrations |
| `keystore` | Java keystore (JKS format, binary) |
| `tweak-ssl.xml` | Jetty SSL cipher suite configuration |
| `pubcert.txt` | Public certificate (PEM format) |
| `secupi.pfx` | PKCS12 certificate bundle |

### `setup.properties` Required Properties

```properties
secupi.admin.username=admin@example.com
secupi.admin.password.md5=<md5-hash>
secupi.ssl.keystore.password=storepwd
secupi.ssl.key.password=storepwd
secupi.ssl.cert.alias=jetty
```

### Default SSL Passwords

| Item | Value |
|------|-------|
| Keystore password | `storepwd` |
| Key password | `storepwd` |
| Cert alias | `jetty` |

### `secupi-vault-password` Secret

```bash
kubectl create secret generic secupi-vault-password \
  --from-literal=keystore.password='1q2w#E$R' \
  -n secupi
```

---

## Key Architecture Notes

1. **Secret mount issue:** `secupi-webapps-config` is mounted at `/var/lib/jetty/etc/` without `subPath`, meaning it **replaces the entire directory**. All files that belong there must be in the secret.

2. **`ssl.ini` location:** Jetty SSL passwords live in `/var/lib/jetty/start.d/ssl.ini` — a **different directory** from the secret mount. This must be mounted separately via a ConfigMap with `subPath`.

3. **Mongock migrations:** All DB initialization is done via Mongock changelog. Migrations are idempotent and never re-run once marked `EXECUTED`. To force a re-run, delete the entry from `mongockChangeLog` collection.

4. **Init URL:** `https://<FQDN>/ui/#!/init/system` only works **before** `GeneralSystemSettings` exists in MongoDB. After initialization, it returns `System already initialized`.

5. **User storage:** Users are stored in the `User` collection in MongoDB. The `DatastoreRealm` Shiro authenticator queries this collection at login time.
