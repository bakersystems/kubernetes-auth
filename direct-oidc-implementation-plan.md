# Direct OIDC Implementation Plan

## Overview

This approach configures each Kubernetes API server to directly authenticate users via Ping Identity's OIDC tokens. No additional middleware is required—Kubernetes natively validates tokens against your identity provider.

This is the most "pure" approach with the least moving parts, but requires API server configuration access.

---

## Architecture

```
┌─────────────────┐
│  Ping Identity  │
│  (OIDC Provider)│
└────────┬────────┘
         │
         │ OIDC Token (JWT)
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│                    User's Machine                        │
│  ┌─────────────┐    ┌─────────────────────────────────┐ │
│  │   kubectl   │───▶│  kubelogin (OIDC plugin)        │ │
│  └─────────────┘    └─────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
         │
         │ Bearer Token (JWT from Ping)
         ▼
┌────────┴────────┬─────────────────┬─────────────────┐
▼                 ▼                 ▼                 ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│API Server│  │API Server│  │API Server│  │API Server│
│Cluster A │  │Cluster B │  │Cluster C │  │Cluster N │
│          │  │          │  │          │  │          │
│--oidc-*  │  │--oidc-*  │  │--oidc-*  │  │--oidc-*  │
│flags set │  │flags set │  │flags set │  │flags set │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

---

## Prerequisites

- [ ] Admin access to modify kube-apiserver configuration
- [ ] Ping Identity OIDC application configured
- [ ] Network connectivity from API servers to Ping Identity's OIDC endpoints
- [ ] kubectl and kubelogin installed on user machines
- [ ] Understanding of your cluster provisioning method (kubeadm, Rancher, etc.)

### Important Considerations

| Cluster Type | Can Modify API Server? | Notes |
|--------------|------------------------|-------|
| kubeadm | Yes | Edit manifest directly |
| Rancher RKE/RKE2 | Yes | Via cluster configuration |
| EKS | Limited | Use EKS OIDC or Pinniped instead |
| GKE | Limited | Use GKE Identity or Pinniped instead |
| AKS | Limited | Use AKS AAD integration instead |
| OpenShift | Yes | Via API server config |

---

## Phase 1: Ping Identity OIDC Configuration

### Step 1.1: Create OIDC Application

1. Log into Ping Identity Admin Console
2. Create a new OIDC application:

| Setting | Value |
|---------|-------|
| Application Name | `Kubernetes Direct Auth` |
| Application Type | `Native` or `Single Page App` |
| Redirect URIs | `http://localhost:8000` (for kubelogin) |
|  | `http://localhost:18000` (fallback) |
| Grant Types | `Authorization Code with PKCE` |
| Token Endpoint Auth | `None` (public client for CLI) |

### Step 1.2: Configure Scopes and Claims

Ensure these scopes are available:
- `openid` (required)
- `profile`
- `email`
- `groups` (custom scope for group membership)

### Step 1.3: Configure Group Claim

In Ping Identity, configure the ID token to include groups:

1. Navigate to your application's token settings
2. Add a custom claim:
   - **Claim Name:** `groups`
   - **Value:** Expression that returns user's group memberships
   - **Include in:** ID Token and Access Token

### Step 1.4: Note Required Values

Document these for API server configuration:

```
Issuer URL:     https://auth.pingone.com/<environment-id>/as
Client ID:      <your-client-id>
Username Claim: email (or preferred_username, sub)
Groups Claim:   groups
```

---

## Phase 2: API Server Configuration

### Step 2.1: Understand the OIDC Flags

The Kubernetes API server accepts these OIDC-related flags:

| Flag | Required | Description |
|------|----------|-------------|
| `--oidc-issuer-url` | Yes | Ping Identity issuer URL |
| `--oidc-client-id` | Yes | OIDC client ID |
| `--oidc-username-claim` | Yes | Claim to use as username |
| `--oidc-groups-claim` | No | Claim containing group membership |
| `--oidc-username-prefix` | No | Prefix for usernames (avoid conflicts) |
| `--oidc-groups-prefix` | No | Prefix for groups |
| `--oidc-ca-file` | No | CA cert if using private issuer |
| `--oidc-required-claim` | No | Additional required claims |

### Step 2.2: Kubeadm Clusters

Edit the API server manifest on each control plane node:

```bash
# SSH to control plane node
sudo vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add to the `command` section:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
  - command:
    - kube-apiserver
    # ... existing flags ...

    # Add OIDC flags
    - --oidc-issuer-url=https://auth.pingone.com/<environment-id>/as
    - --oidc-client-id=<your-client-id>
    - --oidc-username-claim=email
    - --oidc-groups-claim=groups
    - --oidc-username-prefix=oidc:
    - --oidc-groups-prefix=oidc:
```

The API server will automatically restart when the manifest changes.

### Step 2.3: RKE2 Clusters

Edit the RKE2 server configuration:

```bash
# On RKE2 server nodes
sudo vim /etc/rancher/rke2/config.yaml
```

Add:

```yaml
kube-apiserver-arg:
  - "oidc-issuer-url=https://auth.pingone.com/<environment-id>/as"
  - "oidc-client-id=<your-client-id>"
  - "oidc-username-claim=email"
  - "oidc-groups-claim=groups"
  - "oidc-username-prefix=oidc:"
  - "oidc-groups-prefix=oidc:"
```

Restart RKE2:

```bash
sudo systemctl restart rke2-server
```

### Step 2.4: K3s Clusters

Edit the K3s server configuration:

```bash
# On K3s server
sudo vim /etc/rancher/k3s/config.yaml
```

Add:

```yaml
kube-apiserver-arg:
  - "oidc-issuer-url=https://auth.pingone.com/<environment-id>/as"
  - "oidc-client-id=<your-client-id>"
  - "oidc-username-claim=email"
  - "oidc-groups-claim=groups"
```

Restart K3s:

```bash
sudo systemctl restart k3s
```

### Step 2.5: Rancher-Managed Clusters

For clusters managed through Rancher UI:

1. Navigate to **Cluster Management** → **Your Cluster** → **Edit Config**
2. Under **Cluster Options** → **Advanced Options**
3. Add API Server extra args:

```yaml
kube-apiserver-arg:
  oidc-issuer-url: "https://auth.pingone.com/<environment-id>/as"
  oidc-client-id: "<your-client-id>"
  oidc-username-claim: "email"
  oidc-groups-claim: "groups"
```

4. Save and wait for cluster reconciliation

### Step 2.6: Verify API Server Configuration

```bash
# Check API server logs for OIDC initialization
kubectl logs -n kube-system kube-apiserver-<node-name> | grep -i oidc

# Or check the process arguments
ps aux | grep kube-apiserver | grep oidc
```

---

## Phase 3: Client Configuration (kubelogin)

### Step 3.1: Install kubelogin

kubelogin is a kubectl plugin that handles OIDC authentication flow.

```bash
# macOS
brew install int128/kubelogin/kubelogin

# Linux (download binary)
curl -LO https://github.com/int128/kubelogin/releases/latest/download/kubelogin_linux_amd64.zip
unzip kubelogin_linux_amd64.zip
sudo mv kubelogin /usr/local/bin/kubectl-oidc_login
chmod +x /usr/local/bin/kubectl-oidc_login

# Windows (using scoop)
scoop install kubelogin

# Verify installation
kubectl oidc-login --version
```

### Step 3.2: Create Kubeconfig with OIDC

Create a kubeconfig that uses OIDC authentication:

```yaml
# ~/.kube/ping-identity-config
apiVersion: v1
kind: Config
preferences: {}

clusters:
  - name: cluster-a
    cluster:
      server: https://cluster-a.example.com:6443
      certificate-authority-data: <base64-ca-cert>

  - name: cluster-b
    cluster:
      server: https://cluster-b.example.com:6443
      certificate-authority-data: <base64-ca-cert>

  - name: cluster-c
    cluster:
      server: https://cluster-c.example.com:6443
      certificate-authority-data: <base64-ca-cert>

users:
  - name: ping-identity-user
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: kubectl
        args:
          - oidc-login
          - get-token
          - --oidc-issuer-url=https://auth.pingone.com/<environment-id>/as
          - --oidc-client-id=<your-client-id>
          - --oidc-extra-scope=email
          - --oidc-extra-scope=profile
          - --oidc-extra-scope=groups

contexts:
  - name: cluster-a
    context:
      cluster: cluster-a
      user: ping-identity-user

  - name: cluster-b
    context:
      cluster: cluster-b
      user: ping-identity-user

  - name: cluster-c
    context:
      cluster: cluster-c
      user: ping-identity-user

current-context: cluster-a
```

### Step 3.3: Test Authentication

```bash
# Set the kubeconfig
export KUBECONFIG=~/.kube/ping-identity-config

# This will open a browser for authentication
kubectl get nodes

# Check your identity
kubectl auth whoami
```

### Step 3.4: Distribute Kubeconfig Template

Create a script for users to set up their kubeconfig:

```bash
#!/bin/bash
# setup-kubeconfig.sh

ISSUER_URL="https://auth.pingone.com/<environment-id>/as"
CLIENT_ID="<your-client-id>"
OUTPUT_FILE="${HOME}/.kube/company-clusters"

cat > "$OUTPUT_FILE" << EOF
apiVersion: v1
kind: Config
preferences: {}

clusters:
  - name: production
    cluster:
      server: https://prod-k8s.example.com:6443
      certificate-authority-data: $(cat /path/to/prod-ca.crt | base64 -w0)
  - name: staging
    cluster:
      server: https://staging-k8s.example.com:6443
      certificate-authority-data: $(cat /path/to/staging-ca.crt | base64 -w0)
  - name: development
    cluster:
      server: https://dev-k8s.example.com:6443
      certificate-authority-data: $(cat /path/to/dev-ca.crt | base64 -w0)

users:
  - name: oidc-user
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: kubectl
        args:
          - oidc-login
          - get-token
          - --oidc-issuer-url=${ISSUER_URL}
          - --oidc-client-id=${CLIENT_ID}
          - --oidc-extra-scope=email
          - --oidc-extra-scope=groups

contexts:
  - name: production
    context:
      cluster: production
      user: oidc-user
  - name: staging
    context:
      cluster: staging
      user: oidc-user
  - name: development
    context:
      cluster: development
      user: oidc-user

current-context: development
EOF

echo "Kubeconfig written to $OUTPUT_FILE"
echo "Run: export KUBECONFIG=$OUTPUT_FILE"
```

---

## Phase 4: Configure RBAC

### Step 4.1: Understanding Username/Group Format

With the prefixes configured (`oidc:`), users and groups appear as:
- Username: `oidc:user@example.com`
- Groups: `oidc:platform-admins`, `oidc:developers`

### Step 4.2: Create ClusterRoleBindings

Apply to each cluster:

```yaml
# rbac-oidc.yaml
---
# Cluster admins
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: oidc-cluster-admins
subjects:
  - kind: Group
    name: "oidc:platform-admins"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io

---
# Developers - view access
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: oidc-developers-view
subjects:
  - kind: Group
    name: "oidc:developers"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io

---
# Specific user access (if needed)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: oidc-specific-admin
subjects:
  - kind: User
    name: "oidc:admin@example.com"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

Apply to all clusters:

```bash
for ctx in cluster-a cluster-b cluster-c; do
  kubectl --context=$ctx apply -f rbac-oidc.yaml
done
```

### Step 4.3: Namespace-Scoped Permissions

```yaml
# Per-namespace access for dev team
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-team-edit
  namespace: application-dev
subjects:
  - kind: Group
    name: "oidc:dev-team"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: edit
  apiGroup: rbac.authorization.k8s.io
```

---

## Phase 5: Advanced Configuration

### Step 5.1: Token Caching

kubelogin caches tokens by default. Configure cache location:

```yaml
# In kubeconfig user section
user:
  exec:
    args:
      - oidc-login
      - get-token
      - --oidc-issuer-url=...
      - --oidc-client-id=...
      - --token-cache-dir=~/.kube/oidc-cache
```

### Step 5.2: Non-Interactive Authentication (CI/CD)

For service accounts and CI/CD, use refresh tokens or service account tokens instead:

```yaml
# For CI/CD - use Kubernetes service accounts, not OIDC
# OIDC is for human users

# Create a service account for CI/CD
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: ci-cd
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: ci-deployer
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: ci-cd
roleRef:
  kind: ClusterRole
  name: admin  # or custom role
  apiGroup: rbac.authorization.k8s.io
```

### Step 5.3: Required Claims Validation

Add extra security by requiring specific claims:

```bash
# API server flags
--oidc-required-claim=email_verified=true
--oidc-required-claim=aud=kubernetes
```

### Step 5.4: Multiple Identity Providers

Kubernetes only supports one OIDC provider per API server. For multiple providers, consider:
- Using Dex as a federation layer
- Using Pinniped (see Pinniped plan)
- Different clusters for different IdPs

---

## Phase 6: Automation Script

### Cluster Configuration Automation

```bash
#!/bin/bash
# configure-oidc.sh - Configure OIDC on kubeadm cluster

set -e

ISSUER_URL="${1:?Usage: $0 <issuer-url> <client-id>}"
CLIENT_ID="${2:?Usage: $0 <issuer-url> <client-id>}"

APISERVER_MANIFEST="/etc/kubernetes/manifests/kube-apiserver.yaml"

# Backup
cp "$APISERVER_MANIFEST" "${APISERVER_MANIFEST}.bak.$(date +%s)"

# Check if OIDC is already configured
if grep -q "oidc-issuer-url" "$APISERVER_MANIFEST"; then
  echo "OIDC already configured. Please update manually."
  exit 1
fi

# Find the line number of the last argument
LAST_ARG_LINE=$(grep -n "^\s*-\s*--" "$APISERVER_MANIFEST" | tail -1 | cut -d: -f1)

# Insert OIDC arguments
sed -i "${LAST_ARG_LINE}a\\
    - --oidc-issuer-url=${ISSUER_URL}\\
    - --oidc-client-id=${CLIENT_ID}\\
    - --oidc-username-claim=email\\
    - --oidc-groups-claim=groups\\
    - --oidc-username-prefix=oidc:\\
    - --oidc-groups-prefix=oidc:" "$APISERVER_MANIFEST"

echo "OIDC configuration added. API server will restart automatically."
echo "Monitor with: kubectl get pods -n kube-system -w"
```

---

## Troubleshooting

### Common Issues

**1. "Unable to authenticate: oidc: issuer did not match"**
```bash
# Ensure the issuer URL matches exactly (including trailing slash behavior)
# Check: curl <issuer-url>/.well-known/openid-configuration
```

**2. "Token signature validation failed"**
```bash
# API server can't reach Ping Identity to fetch JWKS
# Check network/firewall from control plane to IdP
curl -I https://auth.pingone.com/<env>/as/.well-known/openid-configuration
```

**3. "No valid groups claim found"**
```bash
# Decode your token to check claims
kubectl oidc-login get-token \
  --oidc-issuer-url=... \
  --oidc-client-id=... | jq -R 'split(".") | .[1] | @base64d | fromjson'
```

**4. "User not authorized"**
```bash
# Check RBAC bindings
kubectl get clusterrolebindings -o wide | grep oidc

# Check user identity
kubectl auth whoami

# Test specific permission
kubectl auth can-i get pods --as=oidc:user@example.com
```

### Debug Commands

```bash
# View API server logs
kubectl logs -n kube-system kube-apiserver-<node> | grep -i oidc

# Test token manually
TOKEN=$(kubectl oidc-login get-token --oidc-issuer-url=... --oidc-client-id=...)
curl -k -H "Authorization: Bearer $TOKEN" https://<api-server>/api/v1/namespaces

# Decode and inspect token
echo $TOKEN | cut -d. -f2 | base64 -d | jq
```

---

## Security Considerations

### Token Lifetime

Configure appropriate token lifetimes in Ping Identity:
- **Access Token:** 1 hour (recommended)
- **Refresh Token:** 8-24 hours (if using)

### Network Security

```bash
# API server should be able to reach Ping Identity
# Ensure firewall allows outbound HTTPS to:
# - auth.pingone.com (or your Ping domain)
# - Port 443
```

### Audit Logging

Enable API server audit logging to track OIDC authentications:

```yaml
# audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    users: ["system:anonymous"]
  - level: RequestResponse
    userGroups: ["oidc:*"]
    resources:
      - group: ""
        resources: ["*"]
```

---

## Maintenance

### Certificate Rotation

If Ping Identity rotates signing keys, Kubernetes fetches JWKS automatically (cached for ~24h). No action needed.

### Adding New Clusters

For each new cluster:
1. Configure API server with OIDC flags
2. Apply standard RBAC bindings
3. Add cluster to kubeconfig template

### Removing User Access

1. Remove user from groups in Ping Identity
2. Existing tokens remain valid until expiry
3. For immediate revocation, remove RBAC bindings

---

## Summary

After completing this implementation:

- Users authenticate directly with Ping Identity
- Same OIDC token works across all clusters
- No additional infrastructure required
- Native Kubernetes OIDC support
- kubectl + kubelogin handles token refresh

**Advantages:**
- Simplest architecture
- No additional components to maintain
- Native Kubernetes feature

**Limitations:**
- Requires API server configuration access
- Single IdP per cluster
- Token refresh requires kubelogin plugin
