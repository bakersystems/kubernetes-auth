# Rancher Implementation Plan

## Overview

Rancher is a complete container management platform that provides unified multi-cluster management, including authentication, authorization, and centralized access control. It acts as a management plane for all your Kubernetes clusters, providing a single UI and API endpoint.

For your use case, Rancher provides:
- Single authentication point via Ping Identity (SAML/OIDC)
- Centralized kubeconfig generation
- Unified RBAC management across clusters
- Web UI for cluster access

---

## Architecture

```
                    ┌─────────────────┐
                    │  Ping Identity  │
                    │  (SAML/OIDC)    │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │                 │
                    │     Rancher     │◄──── Users authenticate here
                    │   Management    │      (Web UI + API)
                    │     Server      │
                    │                 │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
   ┌───────────┐       ┌───────────┐       ┌───────────┐
   │  Cluster  │       │  Cluster  │       │  Cluster  │
   │  Agent    │       │  Agent    │       │  Agent    │
   │           │       │           │       │           │
   │ Cluster A │       │ Cluster B │       │ Cluster C │
   └───────────┘       └───────────┘       └───────────┘
```

---

## When to Choose Rancher

| Scenario | Rancher? |
|----------|----------|
| Need full multi-cluster management UI | Yes |
| Want centralized cluster provisioning | Yes |
| Need unified monitoring/logging | Yes |
| Have many clusters (10+) | Yes |
| Just need authentication federation | Maybe overkill |
| Already using Rancher | Definitely |
| Prefer minimal infrastructure | No |

---

## Prerequisites

- [ ] Dedicated Kubernetes cluster for Rancher (or single node for small deployments)
- [ ] DNS name for Rancher (e.g., `rancher.yourdomain.com`)
- [ ] TLS certificate (or cert-manager/Let's Encrypt)
- [ ] Ping Identity admin access (SAML or OIDC application)
- [ ] Network connectivity between Rancher and all managed clusters
- [ ] Helm 3.x installed
- [ ] Minimum resources: 4 CPU, 8GB RAM for Rancher server

---

## Phase 1: Deploy Rancher

### Step 1.1: Prepare the Management Cluster

Option A: Dedicated RKE2 cluster (recommended for production):

```bash
# On first node
curl -sfL https://get.rke2.io | sh -
systemctl enable rke2-server.service
systemctl start rke2-server.service

# Get kubeconfig
mkdir -p ~/.kube
cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
chmod 600 ~/.kube/config
```

Option B: Use existing cluster (ensure sufficient resources)

### Step 1.2: Install cert-manager

```bash
# Add Jetstack Helm repo
helm repo add jetstack https://charts.jetstack.io
helm repo update

# Install cert-manager
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true \
  --version v1.14.0

# Verify installation
kubectl get pods -n cert-manager
```

### Step 1.3: Install Rancher

```bash
# Add Rancher Helm repo
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

# Create namespace
kubectl create namespace cattle-system

# Install Rancher
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.yourdomain.com \
  --set bootstrapPassword=<initial-admin-password> \
  --set ingress.tls.source=letsEncrypt \
  --set letsEncrypt.email=admin@yourdomain.com \
  --set letsEncrypt.ingress.class=nginx \
  --set replicas=3
```

### Step 1.4: Alternative - Using Your Own Certificates

```bash
# Create TLS secret
kubectl create secret tls tls-rancher-ingress \
  --namespace cattle-system \
  --cert=tls.crt \
  --key=tls.key

# Install with your certificate
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.yourdomain.com \
  --set bootstrapPassword=<initial-admin-password> \
  --set ingress.tls.source=secret \
  --set privateCA=true \
  --set replicas=3
```

### Step 1.5: Verify Rancher Deployment

```bash
# Check deployment status
kubectl -n cattle-system rollout status deploy/rancher

# Check pods
kubectl get pods -n cattle-system

# Get the bootstrap password (if you didn't set one)
kubectl get secret --namespace cattle-system bootstrap-secret \
  -o go-template='{{.data.bootstrapPassword|base64decode}}{{"\n"}}'
```

### Step 1.6: Initial Rancher Setup

1. Navigate to `https://rancher.yourdomain.com`
2. Enter the bootstrap password
3. Set a new admin password
4. Configure the Rancher Server URL (verify it's correct)

---

## Phase 2: Configure Ping Identity Authentication

Rancher supports both SAML and OIDC. Choose based on your Ping Identity setup.

### Option A: SAML Configuration (Recommended for Ping)

#### Step 2.1: Create SAML Application in Ping Identity

1. Log into Ping Identity Admin Console
2. Navigate to **Applications** → **Add Application** → **SAML Application**

3. Configure Service Provider settings:

| Setting | Value |
|---------|-------|
| Application Name | `Rancher` |
| ACS URL | `https://rancher.yourdomain.com/v1-saml/ping/saml/acs` |
| Entity ID | `https://rancher.yourdomain.com/v1-saml/ping/saml/metadata` |
| SLO Endpoint | `https://rancher.yourdomain.com/v1-saml/ping/saml/slo` |
| Sign Assertion | Yes |
| Sign Response | Yes |

4. Configure Attribute Mappings:

| SAML Attribute | Ping Attribute |
|----------------|----------------|
| `uid` | User ID (sub or employee ID) |
| `displayName` | Display Name |
| `userName` | Username or Email |
| `mail` | Email |
| `groups` | Group Membership |

5. Download or note:
   - **Metadata URL** or **Metadata XML**
   - **IdP Entity ID**
   - **SSO URL**
   - **Certificate**

#### Step 2.2: Configure SAML in Rancher

1. In Rancher UI, go to **☰** → **Users & Authentication** → **Auth Provider**
2. Select **Ping Identity**
3. Enter the following:

| Field | Value |
|-------|-------|
| Display Name Field | `displayName` |
| User Name Field | `userName` |
| UID Field | `uid` |
| Groups Field | `groups` |
| Entity ID Field | Leave default or set custom |
| Rancher API Host | `https://rancher.yourdomain.com` |
| Private Key / Certificate | Generate or upload |
| IDP-Metadata | Paste Ping metadata XML or URL |

4. Click **Enable**
5. Test by logging out and logging back in via Ping Identity

### Option B: OIDC Configuration

#### Step 2.3: Create OIDC Application in Ping Identity

1. Log into Ping Identity Admin Console
2. Create OIDC Web Application:

| Setting | Value |
|---------|-------|
| Application Name | `Rancher OIDC` |
| Redirect URI | `https://rancher.yourdomain.com/verify-auth` |
| Grant Types | `Authorization Code` |
| Response Types | `code` |
| Token Endpoint Auth | `client_secret_post` |

3. Enable scopes:
   - `openid`
   - `profile`
   - `email`
   - `groups`

4. Note:
   - **Client ID**
   - **Client Secret**
   - **Issuer URL**

#### Step 2.4: Configure OIDC in Rancher

1. In Rancher UI, go to **☰** → **Users & Authentication** → **Auth Provider**
2. Select **OpenID Connect**
3. Enter:

| Field | Value |
|-------|-------|
| Client ID | Your Ping Client ID |
| Client Secret | Your Ping Client Secret |
| Issuer | `https://auth.pingone.com/<env-id>/as` |
| Auth Endpoint | Auto-discovered from issuer |
| Token Endpoint | Auto-discovered from issuer |
| User Info Endpoint | Auto-discovered from issuer |
| Scopes | `openid profile email groups` |

4. Configure claim mappings:
   - **Username Claim:** `email` or `preferred_username`
   - **Groups Claim:** `groups`

5. Click **Enable**

---

## Phase 3: Import Existing Clusters

### Step 3.1: Import Cluster via UI

1. In Rancher, go to **☰** → **Cluster Management**
2. Click **Import Existing**
3. Select **Generic**
4. Enter cluster name and description
5. Click **Create**
6. Copy the provided kubectl command

### Step 3.2: Run Import Command on Target Cluster

```bash
# Switch to target cluster context
kubectl config use-context <target-cluster>

# Run the import command (provided by Rancher)
kubectl apply -f https://rancher.yourdomain.com/v3/import/<cluster-token>.yaml

# For insecure Rancher installations (not recommended)
curl --insecure -sfL https://rancher.yourdomain.com/v3/import/<cluster-token>.yaml | kubectl apply -f -
```

### Step 3.3: Verify Import

```bash
# Check Rancher agent pods
kubectl get pods -n cattle-system

# In Rancher UI, cluster should show as "Active"
```

### Step 3.4: Automate Cluster Import

```bash
#!/bin/bash
# import-cluster.sh

RANCHER_URL="https://rancher.yourdomain.com"
RANCHER_TOKEN="token-xxxxx:yyyyyyyyyyyyyyy"  # API token
CLUSTER_NAME="$1"

# Create cluster in Rancher
CLUSTER_ID=$(curl -s -X POST \
  -H "Authorization: Bearer $RANCHER_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"type\":\"cluster\",\"name\":\"$CLUSTER_NAME\"}" \
  "$RANCHER_URL/v3/clusters" | jq -r '.id')

# Get registration command
REGISTRATION_URL=$(curl -s \
  -H "Authorization: Bearer $RANCHER_TOKEN" \
  "$RANCHER_URL/v3/clusters/$CLUSTER_ID/clusterregistrationtokens" | \
  jq -r '.data[0].manifestUrl')

echo "Run this on the target cluster:"
echo "kubectl apply -f $REGISTRATION_URL"
```

---

## Phase 4: Configure RBAC and Permissions

### Step 4.1: Understand Rancher RBAC Model

Rancher has a layered permission model:

```
Global Permissions (Rancher-wide)
    │
    ├── Cluster Permissions (per cluster)
    │       │
    │       └── Project/Namespace Permissions
    │
    └── Global Roles
            │
            └── Cluster Roles / Project Roles
```

### Step 4.2: Map Ping Identity Groups to Rancher Roles

1. Go to **☰** → **Users & Authentication** → **Groups**
2. Click **Assign Global Role** for a Ping group
3. Map groups:

| Ping Group | Rancher Global Role |
|------------|---------------------|
| `platform-admins` | Administrator |
| `cluster-admins` | Restricted Administrator |
| `developers` | Standard User |
| `viewers` | User-Base |

### Step 4.3: Configure Cluster-Level Permissions

1. Go to **☰** → **Cluster Management** → Select cluster
2. Click **Cluster Members**
3. Add Ping groups with appropriate roles:

| Ping Group | Cluster Role |
|------------|--------------|
| `platform-admins` | Cluster Owner |
| `prod-team` | Cluster Member |
| `developers` | Read-Only |

### Step 4.4: Configure Project-Level Permissions

1. Within a cluster, go to **Projects/Namespaces**
2. Create or select a Project
3. Click **Edit Config** → **Members**
4. Add groups:

| Ping Group | Project Role |
|------------|--------------|
| `app-team-a` | Project Owner |
| `developers` | Project Member |

### Step 4.5: Create Custom Roles (if needed)

```yaml
# custom-role.yaml
apiVersion: management.cattle.io/v3
kind: GlobalRole
metadata:
  name: cluster-provisioner
displayName: Cluster Provisioner
description: Can create and manage clusters but not users
rules:
  - apiGroups: ["management.cattle.io"]
    resources: ["clusters"]
    verbs: ["create", "delete", "get", "list", "update", "watch"]
  - apiGroups: ["management.cattle.io"]
    resources: ["clustertemplates", "clustertemplatereversions"]
    verbs: ["get", "list", "watch"]
```

---

## Phase 5: Generate and Distribute Kubeconfig

### Step 5.1: User Self-Service Kubeconfig Download

Users can download kubeconfig from Rancher UI:

1. Click user avatar → **Account & API Keys**
2. Click **Kubeconfig File**
3. Select clusters to include
4. Download the kubeconfig

### Step 5.2: Kubeconfig Structure

Rancher-generated kubeconfig uses Rancher as a proxy:

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: production
    cluster:
      server: https://rancher.yourdomain.com/k8s/clusters/c-xxxxx
      certificate-authority-data: <rancher-ca>
  - name: staging
    cluster:
      server: https://rancher.yourdomain.com/k8s/clusters/c-yyyyy
      certificate-authority-data: <rancher-ca>
users:
  - name: rancher-user
    user:
      token: kubeconfig-user-xxxxx:yyyyyyyyyyyy
contexts:
  - name: production
    context:
      cluster: production
      user: rancher-user
  - name: staging
    context:
      cluster: staging
      user: rancher-user
```

### Step 5.3: API Token-Based Access

For programmatic access, create API tokens:

1. **Account & API Keys** → **Create API Key**
2. Set scope (all clusters or specific)
3. Set expiration
4. Use the token in kubeconfig

### Step 5.4: Direct Cluster Access (Authorized Cluster Endpoint)

For direct access bypassing Rancher:

1. Go to cluster → **Cluster Management**
2. Enable **Authorized Cluster Endpoint**
3. Download kubeconfig with direct endpoint

This provides:
- Faster access (no Rancher proxy)
- Continues working if Rancher is down
- Uses Rancher-managed certificates

---

## Phase 6: Production Hardening

### Step 6.1: High Availability Setup

```bash
# Install Rancher with HA
helm upgrade rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.yourdomain.com \
  --set replicas=3 \
  --set antiAffinity=required \
  --set ingress.tls.source=secret
```

### Step 6.2: External Database (Recommended for HA)

```bash
# Use external PostgreSQL or MySQL
helm upgrade rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.yourdomain.com \
  --set replicas=3 \
  --set auditLog.level=1 \
  --set 'extraEnv[0].name=CATTLE_DB_CATTLE_MYSQL_HOST' \
  --set 'extraEnv[0].value=mysql.example.com' \
  --set 'extraEnv[1].name=CATTLE_DB_CATTLE_MYSQL_PORT' \
  --set 'extraEnv[1].value=3306' \
  --set 'extraEnv[2].name=CATTLE_DB_CATTLE_MYSQL_NAME' \
  --set 'extraEnv[2].value=rancher' \
  --set 'extraEnv[3].name=CATTLE_DB_CATTLE_MYSQL_USER' \
  --set 'extraEnv[3].value=rancher' \
  --set 'extraEnv[4].name=CATTLE_DB_CATTLE_MYSQL_PASSWORD' \
  --set 'extraEnv[4].value=<password>'
```

### Step 6.3: Audit Logging

```bash
# Enable audit logging
helm upgrade rancher rancher-stable/rancher \
  --namespace cattle-system \
  --reuse-values \
  --set auditLog.level=2 \
  --set auditLog.destination=sidecar
```

### Step 6.4: Network Policies

```yaml
# Restrict Rancher server network access
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: rancher-server
  namespace: cattle-system
spec:
  podSelector:
    matchLabels:
      app: rancher
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - protocol: TCP
          port: 443
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - protocol: TCP
          port: 443
        - protocol: TCP
          port: 6443
```

---

## Phase 7: Monitoring and Operations

### Step 7.1: Enable Rancher Monitoring

1. Go to **☰** → **Cluster Management** → Select local cluster
2. Click **Apps** → **Charts**
3. Install **Monitoring** from Rancher charts
4. Configure Prometheus/Grafana settings

### Step 7.2: Key Metrics

| Metric | Description |
|--------|-------------|
| `rancher_cluster_status` | Health of managed clusters |
| `rancher_api_requests_total` | API request volume |
| `rancher_user_sessions` | Active user sessions |
| `rancher_agent_connections` | Connected cluster agents |

### Step 7.3: Backup Rancher

```bash
# Install Rancher Backup operator
helm repo add rancher-charts https://charts.rancher.io
helm install rancher-backup-crd rancher-charts/rancher-backup-crd \
  --namespace cattle-resources-system \
  --create-namespace

helm install rancher-backup rancher-charts/rancher-backup \
  --namespace cattle-resources-system

# Create backup schedule
kubectl apply -f - <<EOF
apiVersion: resources.cattle.io/v1
kind: Backup
metadata:
  name: rancher-daily-backup
spec:
  storageLocation:
    s3:
      bucketName: rancher-backups
      folder: daily
      region: us-west-2
      credentialSecretName: s3-creds
      credentialSecretNamespace: cattle-resources-system
  schedule: "0 2 * * *"
  retentionCount: 7
EOF
```

---

## Troubleshooting

### Common Issues

**1. "Agent not connecting"**
```bash
# Check agent pods on downstream cluster
kubectl get pods -n cattle-system

# Check agent logs
kubectl logs -n cattle-system -l app=cattle-cluster-agent

# Verify network connectivity to Rancher
curl -k https://rancher.yourdomain.com/healthz
```

**2. "SAML authentication fails"**
```bash
# Check Rancher logs
kubectl logs -n cattle-system -l app=rancher | grep -i saml

# Verify metadata URL is accessible
curl <ping-metadata-url>

# Check clock sync (SAML is time-sensitive)
date
```

**3. "User has no permissions after login"**
```bash
# Check user mapping in Rancher
# Users & Authentication → Users → Find user → Check principalIds

# Verify group claims are coming through
# Check SAML response in browser dev tools
```

**4. "Cluster import stuck in Pending"**
```bash
# Check if cattle-cluster-agent can reach Rancher
kubectl exec -n cattle-system -it \
  $(kubectl get pods -n cattle-system -l app=cattle-cluster-agent -o name | head -1) \
  -- curl -k https://rancher.yourdomain.com/healthz

# Check for firewall rules blocking outbound 443
```

### Debug Commands

```bash
# Rancher server logs
kubectl logs -n cattle-system -l app=rancher --tail=100 -f

# Cluster agent logs (on downstream cluster)
kubectl logs -n cattle-system -l app=cattle-cluster-agent -f

# Check Rancher API health
curl -k https://rancher.yourdomain.com/healthz

# List all clusters via API
curl -k -H "Authorization: Bearer $TOKEN" \
  https://rancher.yourdomain.com/v3/clusters
```

---

## Migration Considerations

### Migrating from Direct kubectl Access

1. Users continue using existing kubeconfig initially
2. Import clusters into Rancher
3. Gradually transition users to Rancher-generated kubeconfig
4. Keep direct access as backup (Authorized Cluster Endpoint)

### Coexistence with Other Auth

- Rancher doesn't replace cluster-level auth
- You can use both Rancher proxy and direct OIDC access
- Service accounts continue working normally

---

## Summary

After completing this implementation:

- Single Rancher UI for all cluster management
- Users authenticate via Ping Identity (SAML/OIDC)
- Centralized RBAC management
- Self-service kubeconfig generation
- Web UI access to all clusters
- Centralized monitoring and logging option

**Advantages:**
- Full multi-cluster management platform
- Rich UI for cluster operations
- Built-in monitoring, logging, alerting
- Application catalog and deployment
- Cluster provisioning capabilities

**Considerations:**
- More infrastructure to maintain
- Learning curve for the platform
- May be overkill if only need auth federation
- Rancher becomes critical dependency
