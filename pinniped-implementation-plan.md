# Pinniped Implementation Plan

## Overview

Pinniped is a CNCF project that provides identity services for Kubernetes clusters. It consists of two main components:

- **Supervisor:** Central authentication service that connects to your identity provider (Ping Identity)
- **Concierge:** Installed in each cluster to validate credentials and create user sessions

This approach gives you a unified login experience across all clusters with automatic credential management.

---

## Architecture

```
┌─────────────────┐
│  Ping Identity  │
│  (OIDC Provider)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Pinniped     │
│   Supervisor    │◄──── Users authenticate here
│  (Cluster A)    │
└────────┬────────┘
         │ Federation Token
         ▼
┌────────┴────────┬─────────────────┬─────────────────┐
▼                 ▼                 ▼                 ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│Concierge │  │Concierge │  │Concierge │  │Concierge │
│Cluster A │  │Cluster B │  │Cluster C │  │Cluster N │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

---

## Prerequisites

- [ ] Kubernetes clusters running version 1.22+
- [ ] `kubectl` access to all clusters with admin privileges
- [ ] Ping Identity OIDC application configured (or ability to create one)
- [ ] DNS name for the Pinniped Supervisor (e.g., `pinniped.yourdomain.com`)
- [ ] TLS certificate for the Supervisor endpoint (or cert-manager installed)
- [ ] Helm 3.x installed locally

---

## Phase 1: Ping Identity OIDC Configuration

### Step 1.1: Create OIDC Application in Ping Identity

1. Log into Ping Identity Admin Console
2. Navigate to **Applications** → **Add Application**
3. Select **OIDC Web App**
4. Configure the following:

| Setting | Value |
|---------|-------|
| Application Name | `Kubernetes Pinniped` |
| Redirect URI | `https://pinniped.yourdomain.com/callback` |
| Grant Types | `Authorization Code` |
| Response Types | `code` |
| Token Endpoint Auth | `client_secret_basic` or `client_secret_post` |

5. Under **Scopes**, ensure these are enabled:
   - `openid`
   - `profile`
   - `email`
   - `groups` (if available, for RBAC mapping)

6. Save and note down:
   - **Client ID**
   - **Client Secret**
   - **Issuer URL** (e.g., `https://auth.pingone.com/<environment-id>/as`)

### Step 1.2: Configure Group Claims (Important for RBAC)

Ensure Ping Identity includes group membership in the ID token:

1. Navigate to the application's **Attribute Mappings**
2. Add a claim:
   - **Claim Name:** `groups`
   - **Attribute:** User's group memberships
3. This allows Kubernetes RBAC to use group-based permissions

---

## Phase 2: Deploy Pinniped Supervisor

The Supervisor handles the OIDC flow and issues credentials for all clusters.

### Step 2.1: Choose Supervisor Host Cluster

Select one cluster to host the Supervisor. Consider:
- High availability requirements
- Network accessibility from all other clusters
- Existing ingress infrastructure

### Step 2.2: Install Pinniped Supervisor

```bash
# Add the Pinniped Helm repository
helm repo add pinniped https://charts.pinniped.dev
helm repo update

# Create namespace
kubectl create namespace pinniped-supervisor

# Install Supervisor
helm install pinniped-supervisor pinniped/pinniped-supervisor \
  --namespace pinniped-supervisor \
  --set service.type=LoadBalancer \
  --set deployment.replicas=2
```

### Step 2.3: Configure Ingress/Service

Option A: Using a LoadBalancer (cloud environments):
```yaml
# The helm install above creates a LoadBalancer service
# Get the external IP:
kubectl get svc -n pinniped-supervisor
```

Option B: Using Ingress:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: pinniped-supervisor
  namespace: pinniped-supervisor
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - pinniped.yourdomain.com
      secretName: pinniped-supervisor-tls
  rules:
    - host: pinniped.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: pinniped-supervisor
                port:
                  number: 443
```

### Step 2.4: Create OIDC Identity Provider Configuration

```yaml
apiVersion: idp.supervisor.pinniped.dev/v1alpha1
kind: OIDCIdentityProvider
metadata:
  name: ping-identity
  namespace: pinniped-supervisor
spec:
  # Your Ping Identity issuer URL
  issuer: https://auth.pingone.com/<environment-id>/as

  # TLS configuration (usually not needed for public CAs)
  tls:
    certificateAuthorityData: ""  # Leave empty for public CAs

  # Authorization configuration
  authorizationConfig:
    additionalScopes:
      - email
      - profile
      - groups
    additionalAuthorizeParameters: []
    allowPasswordGrant: false

  # How to extract claims from the upstream provider
  claims:
    username: email  # or 'sub' for subject ID
    groups: groups

  # Client credentials (stored in a secret)
  client:
    secretName: ping-identity-client-credentials
```

### Step 2.5: Create Client Credentials Secret

```bash
kubectl create secret generic ping-identity-client-credentials \
  --namespace pinniped-supervisor \
  --from-literal=clientID=<your-ping-client-id> \
  --from-literal=clientSecret=<your-ping-client-secret>
```

### Step 2.6: Create Federation Domain

```yaml
apiVersion: config.supervisor.pinniped.dev/v1alpha1
kind: FederationDomain
metadata:
  name: kubernetes-federation
  namespace: pinniped-supervisor
spec:
  issuer: https://pinniped.yourdomain.com
  tls:
    secretName: pinniped-supervisor-tls  # Your TLS certificate
  identityProviders:
    - displayName: "Ping Identity"
      objectRef:
        apiGroup: idp.supervisor.pinniped.dev
        kind: OIDCIdentityProvider
        name: ping-identity
      transforms:
        # Optional: transform claims
        expressions:
          - type: username/v1
            expression: upstream.username
          - type: groups/v1
            expression: upstream.groups
```

### Step 2.7: Verify Supervisor Health

```bash
# Check pods are running
kubectl get pods -n pinniped-supervisor

# Check the federation domain status
kubectl get federationdomain -n pinniped-supervisor

# Test the discovery endpoint
curl https://pinniped.yourdomain.com/.well-known/openid-configuration
```

---

## Phase 3: Deploy Pinniped Concierge to Each Cluster

The Concierge authenticates users to the cluster using tokens from the Supervisor.

### Step 3.1: Install Concierge (Repeat for Each Cluster)

```bash
# Switch to target cluster context
kubectl config use-context <cluster-context>

# Create namespace
kubectl create namespace pinniped-concierge

# Install Concierge
helm install pinniped-concierge pinniped/pinniped-concierge \
  --namespace pinniped-concierge \
  --set deployment.replicas=2
```

### Step 3.2: Configure JWT Authenticator

Create this in each cluster, pointing to your Supervisor:

```yaml
apiVersion: authentication.concierge.pinniped.dev/v1alpha1
kind: JWTAuthenticator
metadata:
  name: pinniped-supervisor
  namespace: pinniped-concierge
spec:
  # The issuer must match your FederationDomain issuer
  issuer: https://pinniped.yourdomain.com

  # The audience should be unique per cluster for security
  audience: kubernetes-cluster-<cluster-name>

  # Claims mapping
  claims:
    username: username
    groups: groups

  # TLS for connecting to Supervisor
  tls:
    certificateAuthorityData: <base64-encoded-ca-cert>  # If using private CA
```

### Step 3.3: Create Cluster-Specific Audience in Supervisor

Update your FederationDomain to include allowed audiences:

```yaml
apiVersion: config.supervisor.pinniped.dev/v1alpha1
kind: FederationDomain
metadata:
  name: kubernetes-federation
  namespace: pinniped-supervisor
spec:
  issuer: https://pinniped.yourdomain.com
  tls:
    secretName: pinniped-supervisor-tls
  identityProviders:
    - displayName: "Ping Identity"
      objectRef:
        apiGroup: idp.supervisor.pinniped.dev
        kind: OIDCIdentityProvider
        name: ping-identity
```

---

## Phase 4: Generate Kubeconfig and Test

### Step 4.1: Install Pinniped CLI

```bash
# macOS
brew install vmware-tanzu/pinniped/pinniped-cli

# Linux
curl -L https://get.pinniped.dev/latest/pinniped-cli-linux-amd64 \
  -o pinniped && chmod +x pinniped && sudo mv pinniped /usr/local/bin/

# Verify installation
pinniped version
```

### Step 4.2: Generate Kubeconfig for a Cluster

```bash
# Generate kubeconfig for a specific cluster
pinniped get kubeconfig \
  --kubeconfig <path-to-admin-kubeconfig-for-cluster> \
  --pinniped-concierge-namespace pinniped-concierge \
  > ~/.kube/pinniped-cluster-a.yaml

# Or append to existing kubeconfig
pinniped get kubeconfig \
  --kubeconfig <path-to-admin-kubeconfig-for-cluster> \
  --pinniped-concierge-namespace pinniped-concierge \
  >> ~/.kube/config
```

### Step 4.3: Test Authentication

```bash
# Use the generated kubeconfig
export KUBECONFIG=~/.kube/pinniped-cluster-a.yaml

# This will open a browser for Ping Identity login
kubectl get pods

# After authentication, subsequent commands use cached credentials
kubectl get nodes
```

### Step 4.4: Generate Multi-Cluster Kubeconfig

Create a script to generate kubeconfigs for all clusters:

```bash
#!/bin/bash
# generate-all-kubeconfigs.sh

CLUSTERS=("cluster-a" "cluster-b" "cluster-c")
OUTPUT_FILE=~/.kube/federated-config

# Clear existing file
> $OUTPUT_FILE

for cluster in "${CLUSTERS[@]}"; do
  echo "Generating kubeconfig for $cluster..."
  pinniped get kubeconfig \
    --kubeconfig ~/.kube/admin-configs/${cluster}.yaml \
    --pinniped-concierge-namespace pinniped-concierge \
    >> $OUTPUT_FILE
done

echo "Done! Use: export KUBECONFIG=$OUTPUT_FILE"
```

---

## Phase 5: Configure RBAC

### Step 5.1: Create ClusterRoleBindings Based on Groups

Apply to each cluster:

```yaml
# cluster-admin access for platform team
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: ping-platform-admins
subjects:
  - kind: Group
    name: platform-admins  # Group name from Ping Identity
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
---
# View access for developers
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: ping-developers-view
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io
```

### Step 5.2: Namespace-Scoped Access

```yaml
# Developers get edit access in dev namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-edit
  namespace: development
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: edit
  apiGroup: rbac.authorization.k8s.io
```

---

## Phase 6: Production Hardening

### Step 6.1: High Availability

```yaml
# Supervisor deployment with HA
helm upgrade pinniped-supervisor pinniped/pinniped-supervisor \
  --namespace pinniped-supervisor \
  --set deployment.replicas=3 \
  --set podDisruptionBudget.minAvailable=2
```

### Step 6.2: Monitoring

```yaml
# ServiceMonitor for Prometheus
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: pinniped-supervisor
  namespace: pinniped-supervisor
spec:
  selector:
    matchLabels:
      app: pinniped-supervisor
  endpoints:
    - port: metrics
      interval: 30s
```

### Step 6.3: Backup Supervisor Secrets

```bash
# Backup signing keys and secrets
kubectl get secret -n pinniped-supervisor -o yaml > pinniped-secrets-backup.yaml

# Store securely (e.g., encrypted in vault)
```

---

## Troubleshooting

### Common Issues

**1. "certificate signed by unknown authority"**
```bash
# Ensure the CA certificate is correctly configured in JWTAuthenticator
kubectl get jwtauthenticator -n pinniped-concierge -o yaml
```

**2. "invalid audience"**
```bash
# Check that the audience in JWTAuthenticator matches what Supervisor issues
# Verify in Supervisor logs
kubectl logs -n pinniped-supervisor -l app=pinniped-supervisor
```

**3. "user not found" or RBAC issues**
```bash
# Check what identity is being used
kubectl auth whoami

# Verify group claims are coming through
kubectl get --raw /apis/identity.concierge.pinniped.dev/v1alpha1/whoami
```

### Debug Commands

```bash
# Supervisor logs
kubectl logs -n pinniped-supervisor -l app=pinniped-supervisor -f

# Concierge logs
kubectl logs -n pinniped-concierge -l app=pinniped-concierge -f

# Test OIDC discovery
curl -s https://pinniped.yourdomain.com/.well-known/openid-configuration | jq

# Force re-authentication
pinniped get kubeconfig --force
```

---

## Maintenance

### Regular Tasks

| Task | Frequency | Command/Action |
|------|-----------|----------------|
| Update Pinniped | Monthly | `helm upgrade pinniped-supervisor/concierge` |
| Rotate Supervisor signing keys | Annually | Automatic, but verify backup |
| Review RBAC bindings | Quarterly | Audit group memberships |
| Test failover | Quarterly | Kill supervisor pod, verify recovery |

### Upgrading Pinniped

```bash
# Update Helm repo
helm repo update pinniped

# Upgrade Supervisor
helm upgrade pinniped-supervisor pinniped/pinniped-supervisor \
  --namespace pinniped-supervisor \
  --reuse-values

# Upgrade Concierge (each cluster)
helm upgrade pinniped-concierge pinniped/pinniped-concierge \
  --namespace pinniped-concierge \
  --reuse-values
```

---

## Summary

After completing this implementation:

- Users authenticate once via Ping Identity
- Single kubeconfig works across all clusters
- Group-based RBAC provides consistent access control
- Credentials auto-refresh transparently
- Central audit point at Supervisor level

**Estimated effort:** 2-3 days for initial setup, plus 1-2 hours per additional cluster.
