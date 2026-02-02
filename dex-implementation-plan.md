# Dex Implementation Plan

## Overview

Dex is a federated OpenID Connect (OIDC) provider that acts as a portal to other identity providers. It provides a single OIDC endpoint that Kubernetes clusters trust, while authenticating users against upstream providers like Ping Identity.

This is useful when you need claim transformation, multiple upstream providers, or a self-hosted identity layer.

---

## Architecture

```
┌─────────────────┐     ┌─────────────────┐
│  Ping Identity  │     │  Other IdPs     │
│  (OIDC/SAML)    │     │  (LDAP, GitHub) │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     │
                     ▼
           ┌─────────────────┐
           │       Dex       │
           │  (OIDC Provider)│◄──── Single trust point
           │                 │
           └────────┬────────┘
                    │
                    │ OIDC Token
                    │
    ┌───────────────┼───────────────┐
    ▼               ▼               ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│API Server│  │API Server│  │API Server│
│Cluster A │  │Cluster B │  │Cluster C │
│          │  │          │  │          │
│trusts Dex│  │trusts Dex│  │trusts Dex│
└──────────┘  └──────────┘  └──────────┘
```

---

## When to Choose Dex

| Scenario | Dex? |
|----------|------|
| Need to aggregate multiple IdPs | Yes |
| Need custom claim transformation | Yes |
| Want self-hosted identity layer | Yes |
| Using SAML-only IdP with Kubernetes | Yes |
| Simple single IdP setup | Maybe not (use direct OIDC) |
| Need managed solution | No (consider Pinniped) |

---

## Prerequisites

- [ ] Kubernetes cluster to host Dex
- [ ] Ping Identity OIDC or SAML application configured
- [ ] DNS name for Dex (e.g., `dex.yourdomain.com`)
- [ ] TLS certificate (or cert-manager)
- [ ] Persistent storage for Dex (if not using static clients)
- [ ] Helm 3.x installed

---

## Phase 1: Ping Identity Configuration

### Step 1.1: Create OIDC Application for Dex

1. Log into Ping Identity Admin Console
2. Create OIDC application:

| Setting | Value |
|---------|-------|
| Application Name | `Dex Identity Broker` |
| Application Type | `Web Application` |
| Redirect URI | `https://dex.yourdomain.com/callback` |
| Grant Types | `Authorization Code` |
| Token Endpoint Auth | `client_secret_post` |

3. Enable scopes:
   - `openid`
   - `profile`
   - `email`
   - `groups` (custom)

4. Note credentials:
   - **Client ID**
   - **Client Secret**
   - **Issuer URL**

### Step 1.2: Alternative - SAML Configuration

If using SAML with Ping Identity:

1. Create SAML application in Ping
2. Configure Dex as Service Provider:
   - **ACS URL:** `https://dex.yourdomain.com/callback`
   - **Entity ID:** `https://dex.yourdomain.com`
3. Download SAML metadata or note:
   - **SSO URL**
   - **Certificate**

---

## Phase 2: Deploy Dex

### Step 2.1: Create Namespace

```bash
kubectl create namespace dex
```

### Step 2.2: Create Dex Configuration

```yaml
# dex-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dex-config
  namespace: dex
data:
  config.yaml: |
    # Dex server configuration
    issuer: https://dex.yourdomain.com

    # Storage backend
    storage:
      type: kubernetes
      config:
        inCluster: true

    # Web server configuration
    web:
      http: 0.0.0.0:5556
      # TLS handled by ingress

    # Token expiration
    expiry:
      signingKeys: "6h"
      idTokens: "1h"
      refreshTokens:
        validIfNotUsedFor: "168h"  # 7 days
        absoluteLifetime: "720h"   # 30 days

    # Logging
    logger:
      level: "info"
      format: "json"

    # OAuth2 settings
    oauth2:
      skipApprovalScreen: true
      alwaysShowLoginScreen: false

    # Upstream identity providers
    connectors:
      # Ping Identity via OIDC
      - type: oidc
        id: ping-identity
        name: Ping Identity
        config:
          issuer: https://auth.pingone.com/<environment-id>/as
          clientID: $PING_CLIENT_ID
          clientSecret: $PING_CLIENT_SECRET
          redirectURI: https://dex.yourdomain.com/callback
          scopes:
            - openid
            - profile
            - email
            - groups
          # Claim mapping
          userIDKey: sub
          userNameKey: email
          # Groups claim
          insecureEnableGroups: true
          claimMapping:
            groups: groups

    # Static clients (Kubernetes clusters)
    staticClients:
      # All clusters can use the same client, or define separate ones
      - id: kubernetes
        name: Kubernetes Clusters
        secret: <generate-strong-secret>
        redirectURIs:
          - http://localhost:8000
          - http://localhost:18000

      # Or per-cluster clients for isolation
      - id: kubernetes-production
        name: Production Cluster
        secret: <generate-strong-secret>
        redirectURIs:
          - http://localhost:8000

      - id: kubernetes-staging
        name: Staging Cluster
        secret: <generate-strong-secret>
        redirectURIs:
          - http://localhost:8000
```

### Step 2.3: Create Secrets

```bash
# Create secret for Ping Identity credentials
kubectl create secret generic dex-ping-credentials \
  --namespace dex \
  --from-literal=client-id=<ping-client-id> \
  --from-literal=client-secret=<ping-client-secret>
```

### Step 2.4: Deploy Dex with Helm

```bash
# Add Dex Helm repository
helm repo add dex https://charts.dexidp.io
helm repo update

# Install Dex
helm install dex dex/dex \
  --namespace dex \
  --set image.tag=v2.38.0 \
  --set-file config=dex-config.yaml \
  --set envFrom[0].secretRef.name=dex-ping-credentials \
  --set replicaCount=2
```

### Step 2.5: Alternative - Manual Deployment

```yaml
# dex-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dex
  namespace: dex
spec:
  replicas: 2
  selector:
    matchLabels:
      app: dex
  template:
    metadata:
      labels:
        app: dex
    spec:
      serviceAccountName: dex
      containers:
        - name: dex
          image: ghcr.io/dexidp/dex:v2.38.0
          command:
            - /usr/local/bin/dex
            - serve
            - /etc/dex/config.yaml
          ports:
            - name: http
              containerPort: 5556
            - name: metrics
              containerPort: 5558
          env:
            - name: PING_CLIENT_ID
              valueFrom:
                secretKeyRef:
                  name: dex-ping-credentials
                  key: client-id
            - name: PING_CLIENT_SECRET
              valueFrom:
                secretKeyRef:
                  name: dex-ping-credentials
                  key: client-secret
          volumeMounts:
            - name: config
              mountPath: /etc/dex
              readOnly: true
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
          livenessProbe:
            httpGet:
              path: /healthz/live
              port: http
          readinessProbe:
            httpGet:
              path: /healthz/ready
              port: http
      volumes:
        - name: config
          configMap:
            name: dex-config
---
apiVersion: v1
kind: Service
metadata:
  name: dex
  namespace: dex
spec:
  ports:
    - name: http
      port: 5556
      targetPort: http
    - name: metrics
      port: 5558
      targetPort: metrics
  selector:
    app: dex
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dex
  namespace: dex
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: dex
rules:
  - apiGroups: ["dex.coreos.com"]
    resources: ["*"]
    verbs: ["*"]
  - apiGroups: ["apiextensions.k8s.io"]
    resources: ["customresourcedefinitions"]
    verbs: ["create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: dex
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: dex
subjects:
  - kind: ServiceAccount
    name: dex
    namespace: dex
```

### Step 2.6: Configure Ingress

```yaml
# dex-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dex
  namespace: dex
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - dex.yourdomain.com
      secretName: dex-tls
  rules:
    - host: dex.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: dex
                port:
                  number: 5556
```

### Step 2.7: Verify Dex Deployment

```bash
# Check pods
kubectl get pods -n dex

# Check service
kubectl get svc -n dex

# Test OIDC discovery
curl https://dex.yourdomain.com/.well-known/openid-configuration

# Check logs
kubectl logs -n dex -l app=dex
```

---

## Phase 3: Configure Kubernetes Clusters

### Step 3.1: API Server Configuration

For each cluster, add OIDC flags pointing to Dex:

```yaml
# kube-apiserver flags
- --oidc-issuer-url=https://dex.yourdomain.com
- --oidc-client-id=kubernetes  # or per-cluster client ID
- --oidc-username-claim=email
- --oidc-groups-claim=groups
- --oidc-username-prefix=dex:
- --oidc-groups-prefix=dex:
```

### Step 3.2: Kubeadm Configuration

```bash
# On control plane nodes
sudo vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add to command section:

```yaml
- --oidc-issuer-url=https://dex.yourdomain.com
- --oidc-client-id=kubernetes
- --oidc-username-claim=email
- --oidc-groups-claim=groups
- --oidc-username-prefix=dex:
- --oidc-groups-prefix=dex:
```

### Step 3.3: RKE2/K3s Configuration

```yaml
# /etc/rancher/rke2/config.yaml or /etc/rancher/k3s/config.yaml
kube-apiserver-arg:
  - "oidc-issuer-url=https://dex.yourdomain.com"
  - "oidc-client-id=kubernetes"
  - "oidc-username-claim=email"
  - "oidc-groups-claim=groups"
  - "oidc-username-prefix=dex:"
  - "oidc-groups-prefix=dex:"
```

---

## Phase 4: Client Configuration

### Step 4.1: Install kubelogin

```bash
# macOS
brew install int128/kubelogin/kubelogin

# Linux
curl -LO https://github.com/int128/kubelogin/releases/latest/download/kubelogin_linux_amd64.zip
unzip kubelogin_linux_amd64.zip
sudo mv kubelogin /usr/local/bin/kubectl-oidc_login
chmod +x /usr/local/bin/kubectl-oidc_login
```

### Step 4.2: Create Kubeconfig

```yaml
# ~/.kube/dex-clusters
apiVersion: v1
kind: Config
preferences: {}

clusters:
  - name: production
    cluster:
      server: https://prod-k8s.example.com:6443
      certificate-authority-data: <base64-ca>

  - name: staging
    cluster:
      server: https://staging-k8s.example.com:6443
      certificate-authority-data: <base64-ca>

  - name: development
    cluster:
      server: https://dev-k8s.example.com:6443
      certificate-authority-data: <base64-ca>

users:
  - name: dex-user
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: kubectl
        args:
          - oidc-login
          - get-token
          - --oidc-issuer-url=https://dex.yourdomain.com
          - --oidc-client-id=kubernetes
          - --oidc-client-secret=<client-secret-from-dex-config>
          - --oidc-extra-scope=email
          - --oidc-extra-scope=groups
          - --oidc-extra-scope=offline_access

contexts:
  - name: production
    context:
      cluster: production
      user: dex-user

  - name: staging
    context:
      cluster: staging
      user: dex-user

  - name: development
    context:
      cluster: development
      user: dex-user

current-context: development
```

### Step 4.3: Test Authentication

```bash
export KUBECONFIG=~/.kube/dex-clusters

# First command opens browser for authentication
kubectl get nodes

# Verify identity
kubectl auth whoami
```

---

## Phase 5: RBAC Configuration

### Step 5.1: Create Role Bindings

```yaml
# rbac-dex.yaml
---
# Cluster admins (Ping Identity group)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: dex-cluster-admins
subjects:
  - kind: Group
    name: "dex:platform-admins"  # Group from Ping via Dex
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io

---
# Developers - view only
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: dex-developers-view
subjects:
  - kind: Group
    name: "dex:developers"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io

---
# DevOps - edit in specific namespaces
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dex-devops-edit
  namespace: applications
subjects:
  - kind: Group
    name: "dex:devops"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: edit
  apiGroup: rbac.authorization.k8s.io
```

Apply to all clusters:

```bash
for context in production staging development; do
  kubectl --context=$context apply -f rbac-dex.yaml
done
```

---

## Phase 6: Advanced Features

### Step 6.1: Claim Transformation

Dex can transform claims before issuing tokens. Configure in connectors:

```yaml
connectors:
  - type: oidc
    id: ping-identity
    name: Ping Identity
    config:
      issuer: https://auth.pingone.com/<env>/as
      clientID: $PING_CLIENT_ID
      clientSecret: $PING_CLIENT_SECRET
      redirectURI: https://dex.yourdomain.com/callback
      scopes:
        - openid
        - profile
        - email
        - groups
      claimMapping:
        # Map claims to different names
        preferred_username: name
        groups: groups
      # Filter groups (if needed)
      # groupsRegexp: "^k8s-.*"  # Only pass groups starting with k8s-
```

### Step 6.2: Multiple Connectors

Add additional identity providers:

```yaml
connectors:
  # Ping Identity
  - type: oidc
    id: ping-identity
    name: Corporate SSO
    config:
      issuer: https://auth.pingone.com/<env>/as
      clientID: $PING_CLIENT_ID
      clientSecret: $PING_CLIENT_SECRET
      redirectURI: https://dex.yourdomain.com/callback
      scopes:
        - openid
        - profile
        - email
        - groups

  # GitHub for contractors
  - type: github
    id: github
    name: GitHub
    config:
      clientID: $GITHUB_CLIENT_ID
      clientSecret: $GITHUB_CLIENT_SECRET
      redirectURI: https://dex.yourdomain.com/callback
      orgs:
        - name: your-org
          teams:
            - platform-team
            - developers

  # LDAP for legacy systems
  - type: ldap
    id: ldap
    name: Corporate LDAP
    config:
      host: ldap.example.com:636
      insecureNoSSL: false
      bindDN: cn=dex,ou=services,dc=example,dc=com
      bindPW: $LDAP_BIND_PASSWORD
      usernamePrompt: Corporate Username
      userSearch:
        baseDN: ou=users,dc=example,dc=com
        filter: "(objectClass=person)"
        username: uid
        idAttr: uid
        emailAttr: mail
        nameAttr: cn
      groupSearch:
        baseDN: ou=groups,dc=example,dc=com
        filter: "(objectClass=groupOfNames)"
        userAttr: DN
        groupAttr: member
        nameAttr: cn
```

### Step 6.3: SAML Connector for Ping

If using SAML instead of OIDC:

```yaml
connectors:
  - type: saml
    id: ping-saml
    name: Ping Identity SAML
    config:
      ssoURL: https://auth.pingone.com/<env>/saml20/idp/sso
      ca: /etc/dex/saml/ping-ca.crt
      redirectURI: https://dex.yourdomain.com/callback
      entityIssuer: https://dex.yourdomain.com
      usernameAttr: email
      emailAttr: email
      groupsAttr: groups
      # Or use inline certificate
      # caData: <base64-encoded-cert>
```

### Step 6.4: High Availability

```yaml
# HA configuration
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dex
  namespace: dex
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: dex
                topologyKey: kubernetes.io/hostname
      # ... rest of spec
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: dex
  namespace: dex
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: dex
```

---

## Phase 7: Monitoring and Operations

### Step 7.1: Prometheus Metrics

```yaml
# ServiceMonitor for Prometheus
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dex
  namespace: dex
spec:
  selector:
    matchLabels:
      app: dex
  endpoints:
    - port: metrics
      interval: 30s
      path: /metrics
```

### Step 7.2: Key Metrics to Monitor

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `dex_http_requests_total` | Total HTTP requests | Monitor error rate |
| `dex_http_request_duration_seconds` | Request latency | p99 > 2s |
| `dex_grpc_connections` | Active gRPC connections | Sudden drops |
| `process_resident_memory_bytes` | Memory usage | > 256Mi |

### Step 7.3: Alerting Rules

```yaml
# prometheus-rules.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: dex-alerts
  namespace: dex
spec:
  groups:
    - name: dex
      rules:
        - alert: DexHighErrorRate
          expr: |
            sum(rate(dex_http_requests_total{code=~"5.."}[5m]))
            / sum(rate(dex_http_requests_total[5m])) > 0.05
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Dex error rate is high"

        - alert: DexDown
          expr: up{job="dex"} == 0
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "Dex is down"
```

---

## Troubleshooting

### Common Issues

**1. "Invalid redirect URI"**
```bash
# Check static client configuration in Dex
# Ensure redirect URI matches exactly what kubelogin uses
kubectl get configmap dex-config -n dex -o yaml
```

**2. "Connector not found"**
```bash
# Check connector configuration
kubectl logs -n dex -l app=dex | grep -i connector

# Verify Ping Identity credentials
kubectl get secret dex-ping-credentials -n dex -o yaml
```

**3. "Token validation failed" on API server**
```bash
# Check API server can reach Dex
curl -k https://dex.yourdomain.com/.well-known/openid-configuration

# Verify issuer URL matches exactly
kubectl get pods -n kube-system kube-apiserver-* -o yaml | grep oidc
```

**4. "Groups claim empty"**
```bash
# Decode token to inspect claims
TOKEN=$(kubectl oidc-login get-token ...)
echo $TOKEN | cut -d. -f2 | base64 -d | jq

# Check Dex connector configuration for group mapping
```

### Debug Commands

```bash
# Dex logs
kubectl logs -n dex -l app=dex -f

# Test Dex health
curl https://dex.yourdomain.com/healthz/live
curl https://dex.yourdomain.com/healthz/ready

# List configured connectors
curl https://dex.yourdomain.com/.well-known/openid-configuration | jq

# Force token refresh
rm -rf ~/.kube/cache/oidc-login/
kubectl get nodes  # Will prompt for re-authentication
```

---

## Backup and Recovery

### Backup Dex Data

```bash
# If using Kubernetes storage, backup CRDs
kubectl get authcodes,authrequests,connectors,devicerequests,devicetokens,offlinesessions,passwords,refreshtokens,signingkeysv1 \
  -n dex -o yaml > dex-backup.yaml

# Backup configuration
kubectl get configmap dex-config -n dex -o yaml > dex-config-backup.yaml
kubectl get secret dex-ping-credentials -n dex -o yaml > dex-secrets-backup.yaml
```

### Restore

```bash
# Restore secrets first
kubectl apply -f dex-secrets-backup.yaml

# Restore configuration
kubectl apply -f dex-config-backup.yaml

# Restart Dex
kubectl rollout restart deployment/dex -n dex

# Restore CRDs if needed
kubectl apply -f dex-backup.yaml
```

---

## Summary

After completing this implementation:

- Dex provides a single OIDC endpoint for all clusters
- Users authenticate via Ping Identity through Dex
- Group claims flow through to Kubernetes RBAC
- Extensible to multiple identity providers
- Self-hosted, full control over identity layer

**Advantages:**
- Federation of multiple IdPs
- SAML to OIDC translation
- Custom claim transformation
- Self-hosted, no external dependencies

**Considerations:**
- Additional component to maintain
- Requires HA setup for production
- Single point of failure if not properly deployed
