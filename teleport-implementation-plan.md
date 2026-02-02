# Teleport Implementation Plan

## Overview

Teleport is a unified access plane that provides secure access to infrastructure including Kubernetes clusters, SSH servers, databases, and web applications. It acts as an identity-aware access proxy with built-in audit logging, session recording, and certificate-based authentication.

For your use case, Teleport provides:
- Single Sign-On via Ping Identity (SAML/OIDC)
- Short-lived certificates instead of static credentials
- Complete audit trail of all kubectl commands
- Role-based access control across all clusters
- Optional session recording for compliance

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
                    │    Teleport     │
                    │   Auth Server   │◄──── Certificate Authority
                    │   + Proxy       │      Session Recording
                    │                 │      Audit Logging
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
   ┌───────────┐       ┌───────────┐       ┌───────────┐
   │ Teleport  │       │ Teleport  │       │ Teleport  │
   │ Kube Agent│       │ Kube Agent│       │ Kube Agent│
   │           │       │           │       │           │
   │ Cluster A │       │ Cluster B │       │ Cluster C │
   └───────────┘       └───────────┘       └───────────┘

User Flow:
┌──────┐    tsh login     ┌──────────┐    Certificate    ┌─────────┐
│ User │ ───────────────▶ │ Teleport │ ────────────────▶ │ kubectl │
└──────┘   (via Ping)     └──────────┘   (short-lived)   └─────────┘
```

---

## When to Choose Teleport

| Scenario | Teleport? |
|----------|-----------|
| Need complete audit trail of commands | Yes |
| Compliance requirements (SOC2, HIPAA, PCI) | Yes |
| Want session recording | Yes |
| Need unified access to SSH + K8s + DBs | Yes |
| Zero-trust security model | Yes |
| Simple auth federation only | Maybe overkill |
| Limited budget | Consider OSS version |

---

## Prerequisites

- [ ] Teleport license (Enterprise) or use OSS version
- [ ] Kubernetes cluster for Teleport deployment
- [ ] DNS names for Teleport (`teleport.yourdomain.com`)
- [ ] TLS certificates (or Let's Encrypt)
- [ ] Ping Identity SAML or OIDC application
- [ ] Network connectivity: clusters → Teleport proxy (outbound 443)
- [ ] Storage for audit logs (S3, GCS, or local)
- [ ] Helm 3.x installed

---

## Phase 1: Deploy Teleport Cluster

### Step 1.1: Choose Deployment Model

| Model | Description | Best For |
|-------|-------------|----------|
| Self-Hosted | Full control, your infrastructure | Enterprise, air-gapped |
| Teleport Cloud | Managed by Teleport | Quick start, less ops |
| Hybrid | Cloud auth + self-hosted agents | Mixed environments |

This guide covers self-hosted deployment.

### Step 1.2: Create Namespace and Prerequisites

```bash
# Create namespace
kubectl create namespace teleport

# Add Teleport Helm repo
helm repo add teleport https://charts.releases.teleport.dev
helm repo update
```

### Step 1.3: Create Teleport Configuration

```yaml
# teleport-values.yaml
clusterName: teleport.yourdomain.com
publicAddr:
  - teleport.yourdomain.com:443

# Authentication configuration (will add SAML later)
authentication:
  type: local
  localAuth: true
  secondFactor: "optional"
  webauthn:
    rp_id: teleport.yourdomain.com

# Proxy configuration
proxy:
  publicAddr:
    - teleport.yourdomain.com:443

# High availability
highAvailability:
  replicaCount: 2
  certManager:
    enabled: true
    issuerName: letsencrypt-prod
    issuerKind: ClusterIssuer

# Storage backend
persistence:
  enabled: true
  storageClassName: standard
  volumeSize: 10Gi

# Audit log storage (S3 recommended for production)
storage:
  # Using Kubernetes secrets for state (small deployments)
  # For production, use:
  # type: dynamodb  # or firestore, postgres
  type: kubernetes

# Session recording
sessionRecording: node-sync  # or 'off', 'node', 'proxy'

# Pod resources
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 2
    memory: 2Gi
```

### Step 1.4: Install Teleport

```bash
# Install Teleport cluster
helm install teleport-cluster teleport/teleport-cluster \
  --namespace teleport \
  --values teleport-values.yaml \
  --version 15.0.0  # Use latest stable version

# Wait for deployment
kubectl rollout status deployment/teleport-cluster -n teleport
```

### Step 1.5: Configure Ingress (if not using LoadBalancer)

```yaml
# teleport-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: teleport
  namespace: teleport
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/backend-protocol: HTTPS
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - teleport.yourdomain.com
      secretName: teleport-tls
  rules:
    - host: teleport.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: teleport-cluster
                port:
                  number: 443
```

### Step 1.6: Create Initial Admin User

```bash
# Get a shell in Teleport pod
kubectl exec -it -n teleport deployment/teleport-cluster -- /bin/bash

# Create admin user (inside pod)
tctl users add admin --roles=editor,access --logins=root

# This outputs a signup URL - use it to set password
```

### Step 1.7: Verify Installation

```bash
# Check Teleport status
kubectl exec -n teleport deployment/teleport-cluster -- tctl status

# Test web UI
# Navigate to https://teleport.yourdomain.com
```

---

## Phase 2: Configure Ping Identity SAML

### Step 2.1: Create SAML Application in Ping Identity

1. Log into Ping Identity Admin Console
2. Navigate to **Applications** → **Add Application** → **SAML Application**

3. Configure:

| Setting | Value |
|---------|-------|
| Application Name | `Teleport` |
| ACS URL | `https://teleport.yourdomain.com/v1/webapi/saml/acs` |
| Entity ID | `https://teleport.yourdomain.com/v1/webapi/saml/acs` |
| Name ID Format | `emailAddress` |
| Sign Assertion | Yes |

4. Configure Attribute Statements:

| SAML Attribute | Value |
|----------------|-------|
| `username` | Email or Username |
| `groups` | Group Membership |
| `firstName` | First Name |
| `lastName` | Last Name |

5. Download **IdP Metadata XML** or note:
   - **SSO URL**
   - **Entity ID**
   - **Certificate**

### Step 2.2: Create SAML Connector in Teleport

```yaml
# ping-saml-connector.yaml
kind: saml
version: v2
metadata:
  name: ping-identity
spec:
  display: "Ping Identity"

  # Ping Identity SSO URL
  sso: https://auth.pingone.com/<environment-id>/saml20/idp/sso

  # Entity ID (Ping Identity's entity ID)
  entity_descriptor_url: https://auth.pingone.com/<environment-id>/saml20/metadata

  # Or use inline entity descriptor
  # entity_descriptor: |
  #   <EntityDescriptor>...</EntityDescriptor>

  # Teleport's ACS URL (assertion consumer service)
  acs: https://teleport.yourdomain.com/v1/webapi/saml/acs

  # Attribute mapping
  attributes_to_roles:
    # Map Ping groups to Teleport roles
    - name: "groups"
      value: "platform-admins"
      roles:
        - admin
        - access
        - editor

    - name: "groups"
      value: "developers"
      roles:
        - developer
        - access

    - name: "groups"
      value: "viewers"
      roles:
        - readonly

  # Signing certificate from Ping Identity
  cert: |
    -----BEGIN CERTIFICATE-----
    <Ping Identity signing certificate>
    -----END CERTIFICATE-----

  # Optional: specify assertion consumer service binding
  # assertion_consumer_service_binding: urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST
```

### Step 2.3: Apply SAML Connector

```bash
# Apply the connector
kubectl exec -i -n teleport deployment/teleport-cluster -- \
  tctl create -f < ping-saml-connector.yaml

# Verify connector
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl get saml
```

### Step 2.4: Alternative - OIDC Configuration

```yaml
# ping-oidc-connector.yaml
kind: oidc
version: v3
metadata:
  name: ping-identity
spec:
  display: "Ping Identity"

  # Ping OIDC issuer
  issuer_url: https://auth.pingone.com/<environment-id>/as

  # Client credentials
  client_id: <your-client-id>
  client_secret: <your-client-secret>

  # Redirect URL
  redirect_url: https://teleport.yourdomain.com/v1/webapi/oidc/callback

  # Scopes
  scope:
    - openid
    - profile
    - email
    - groups

  # Claim mappings
  claims_to_roles:
    - claim: "groups"
      value: "platform-admins"
      roles:
        - admin
        - access
        - editor

    - claim: "groups"
      value: "developers"
      roles:
        - developer
        - access

    - claim: "groups"
      value: "viewers"
      roles:
        - readonly

  # Username claim
  username_claim: email
```

---

## Phase 3: Define Teleport Roles

### Step 3.1: Create Role Definitions

```yaml
# roles.yaml
---
# Admin role - full access to everything
kind: role
version: v7
metadata:
  name: admin
spec:
  allow:
    kubernetes_groups:
      - system:masters
    kubernetes_labels:
      '*': '*'
    kubernetes_resources:
      - kind: '*'
        namespace: '*'
        name: '*'
        verbs: ['*']
    rules:
      - resources: ['*']
        verbs: ['*']

---
# Developer role - access to non-prod clusters
kind: role
version: v7
metadata:
  name: developer
spec:
  allow:
    kubernetes_groups:
      - developers
    kubernetes_labels:
      env: ['dev', 'staging']
    kubernetes_resources:
      - kind: pod
        namespace: '*'
        name: '*'
        verbs: ['get', 'list', 'watch']
      - kind: pod/exec
        namespace: '*'
        name: '*'
        verbs: ['create']
      - kind: pod/log
        namespace: '*'
        name: '*'
        verbs: ['get']
      - kind: deployment
        namespace: '*'
        name: '*'
        verbs: ['get', 'list', 'watch', 'update']
      - kind: service
        namespace: '*'
        name: '*'
        verbs: ['get', 'list', 'watch']
  deny:
    kubernetes_labels:
      env: production

---
# Read-only role
kind: role
version: v7
metadata:
  name: readonly
spec:
  allow:
    kubernetes_groups:
      - view
    kubernetes_labels:
      '*': '*'
    kubernetes_resources:
      - kind: '*'
        namespace: '*'
        name: '*'
        verbs: ['get', 'list', 'watch']
  deny:
    kubernetes_resources:
      - kind: secret
        namespace: '*'
        name: '*'
        verbs: ['*']

---
# Production access role (separate approval flow)
kind: role
version: v7
metadata:
  name: production-access
spec:
  allow:
    kubernetes_groups:
      - production-operators
    kubernetes_labels:
      env: production
    kubernetes_resources:
      - kind: '*'
        namespace: '*'
        name: '*'
        verbs: ['*']
    # Require access request
    request:
      roles:
        - production-access
      thresholds:
        - approve: 1
          deny: 1
```

### Step 3.2: Apply Roles

```bash
kubectl exec -i -n teleport deployment/teleport-cluster -- \
  tctl create -f < roles.yaml
```

---

## Phase 4: Deploy Kubernetes Agents

Install a Teleport agent in each Kubernetes cluster you want to manage.

### Step 4.1: Generate Join Token

```bash
# Generate a join token for Kubernetes agents
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl tokens add --type=kube --ttl=1h

# Note the token output
```

### Step 4.2: Create Agent Values File

```yaml
# agent-values.yaml
roles: kube
authToken: <join-token-from-step-4.1>
proxyAddr: teleport.yourdomain.com:443

# Kubernetes cluster configuration
kubeClusterName: production-cluster  # Unique name for this cluster

# Labels for RBAC matching
labels:
  env: production
  region: us-west-2
  team: platform

# Resources
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

# High availability (optional)
highAvailability:
  replicaCount: 2
```

### Step 4.3: Install Agent in Target Cluster

```bash
# Switch to target cluster
kubectl config use-context <target-cluster>

# Create namespace
kubectl create namespace teleport

# Install agent
helm install teleport-kube-agent teleport/teleport-kube-agent \
  --namespace teleport \
  --values agent-values.yaml \
  --version 15.0.0
```

### Step 4.4: Verify Agent Registration

```bash
# On Teleport cluster
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl get kube_clusters

# Should show the registered cluster
```

### Step 4.5: Automate Agent Deployment

```bash
#!/bin/bash
# deploy-agent.sh

TELEPORT_PROXY="teleport.yourdomain.com:443"
CLUSTER_NAME="$1"
ENVIRONMENT="$2"

# Generate join token
TOKEN=$(kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl tokens add --type=kube --ttl=1h --format=text)

# Create values file
cat > /tmp/agent-values-${CLUSTER_NAME}.yaml <<EOF
roles: kube
authToken: ${TOKEN}
proxyAddr: ${TELEPORT_PROXY}
kubeClusterName: ${CLUSTER_NAME}
labels:
  env: ${ENVIRONMENT}
EOF

# Deploy agent (assumes kubectl context is already set)
helm install teleport-kube-agent teleport/teleport-kube-agent \
  --namespace teleport \
  --create-namespace \
  --values /tmp/agent-values-${CLUSTER_NAME}.yaml

echo "Agent deployed for ${CLUSTER_NAME}"
```

---

## Phase 5: Client Configuration

### Step 5.1: Install Teleport Client (tsh)

```bash
# macOS
brew install teleport

# Linux (Debian/Ubuntu)
curl -O https://cdn.teleport.dev/teleport_15.0.0_amd64.deb
sudo dpkg -i teleport_15.0.0_amd64.deb

# Linux (RHEL/CentOS)
curl -O https://cdn.teleport.dev/teleport-15.0.0-1.x86_64.rpm
sudo rpm -i teleport-15.0.0-1.x86_64.rpm

# Verify installation
tsh version
```

### Step 5.2: Login and Access Clusters

```bash
# Login via Ping Identity (opens browser)
tsh login --proxy=teleport.yourdomain.com

# List available Kubernetes clusters
tsh kube ls

# Login to a specific cluster
tsh kube login production-cluster

# Now kubectl works with Teleport credentials
kubectl get nodes

# Switch between clusters
tsh kube login staging-cluster
kubectl get pods
```

### Step 5.3: Understanding the Kubeconfig

After `tsh kube login`, your kubeconfig is automatically configured:

```yaml
# ~/.kube/config (managed by tsh)
apiVersion: v1
kind: Config
clusters:
  - name: teleport.yourdomain.com-production-cluster
    cluster:
      server: https://teleport.yourdomain.com:443
      certificate-authority-data: <teleport-ca>
      tls-server-name: kube-teleport-proxy-alpn.teleport.yourdomain.com
users:
  - name: teleport.yourdomain.com-production-cluster
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: tsh
        args:
          - kube
          - credentials
          - --kube-cluster=production-cluster
contexts:
  - name: teleport.yourdomain.com-production-cluster
    context:
      cluster: teleport.yourdomain.com-production-cluster
      user: teleport.yourdomain.com-production-cluster
```

### Step 5.4: Multi-Cluster Access

```bash
# Login to Teleport once
tsh login --proxy=teleport.yourdomain.com

# Access any cluster without re-authenticating
tsh kube login production-cluster
kubectl get pods -n app

tsh kube login staging-cluster
kubectl get pods -n app

# Or use kubectl directly with context
kubectl --context=teleport.yourdomain.com-production-cluster get pods
kubectl --context=teleport.yourdomain.com-staging-cluster get pods
```

---

## Phase 6: Advanced Features

### Step 6.1: Access Requests (Just-in-Time Access)

Define a role that requires approval:

```yaml
# production-jit-access.yaml
kind: role
version: v7
metadata:
  name: production-jit
spec:
  allow:
    request:
      roles:
        - production-access
      # Require approval
      thresholds:
        - approve: 1
          deny: 1
      # Auto-expire after 4 hours
      max_duration: 4h
    # Can request from these roles
    logins:
      - '{{internal.logins}}'
```

User workflow:

```bash
# Request access to production
tsh request create --roles=production-access --reason="Deploy hotfix JIRA-123"

# Wait for approval (or use Slack/PagerDuty integration)

# Once approved, credentials are available
tsh kube login production-cluster
kubectl apply -f hotfix.yaml
```

### Step 6.2: Session Recording

Teleport automatically records all kubectl sessions. Configure storage:

```yaml
# Update Teleport values
storage:
  # AWS S3
  audit_sessions_uri: s3://teleport-audit-logs/sessions?region=us-west-2

  # Or GCS
  # audit_sessions_uri: gs://teleport-audit-logs/sessions

  # Or Azure Blob
  # audit_sessions_uri: azblob://container/sessions
```

View recordings:

```bash
# List sessions
tsh recordings ls

# Play back a session
tsh play <session-id>
```

### Step 6.3: Slack Integration for Approvals

```yaml
# slack-plugin.yaml
kind: plugin_data
version: v1
metadata:
  name: slack
spec:
  settings:
    token: xoxb-<slack-bot-token>
    channel: teleport-access-requests
    notify_on_request: true
    notify_on_review: true
```

### Step 6.4: Database Access (Bonus)

Teleport can also provide SSO for databases:

```yaml
# database-service.yaml
kind: db
version: v3
metadata:
  name: production-postgres
  labels:
    env: production
spec:
  protocol: postgres
  uri: production-db.example.com:5432
  static_labels:
    env: production
```

---

## Phase 7: Production Hardening

### Step 7.1: High Availability

```yaml
# teleport-ha-values.yaml
highAvailability:
  replicaCount: 3
  certManager:
    enabled: true
    issuerName: letsencrypt-prod

# Use external backend
storage:
  # DynamoDB for state
  type: dynamodb
  region: us-west-2
  table_name: teleport-state
  audit_table_name: teleport-audit
  audit_sessions_uri: s3://teleport-sessions/

# Or PostgreSQL
# type: postgres
# conn_string: postgres://user:pass@host:5432/teleport?sslmode=require
```

### Step 7.2: Backup Strategy

```bash
# Export all resources
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl get all > teleport-backup.yaml

# Backup certificate authorities
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl auth export > teleport-ca-backup.yaml
```

### Step 7.3: Network Security

```yaml
# Allow only necessary traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: teleport-cluster
  namespace: teleport
spec:
  podSelector:
    matchLabels:
      app: teleport-cluster
  policyTypes:
    - Ingress
    - Egress
  ingress:
    # Allow from ingress controller
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - port: 443
    # Allow from agents
    - from:
        - namespaceSelector:
            matchLabels:
              teleport-agent: "true"
      ports:
        - port: 443
        - port: 3025
  egress:
    # Allow to Ping Identity
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - port: 443
```

---

## Phase 8: Monitoring

### Step 8.1: Prometheus Metrics

```yaml
# Enable metrics
teleport:
  config:
    teleport:
      metrics_service:
        enabled: true
        listen_addr: 0.0.0.0:3000
```

```yaml
# ServiceMonitor
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: teleport
  namespace: teleport
spec:
  selector:
    matchLabels:
      app: teleport-cluster
  endpoints:
    - port: metrics
      interval: 30s
```

### Step 8.2: Key Metrics

| Metric | Description |
|--------|-------------|
| `teleport_connected_resources` | Number of registered clusters/nodes |
| `teleport_active_sessions` | Current active sessions |
| `teleport_auth_attempts_total` | Authentication attempts |
| `teleport_audit_events_total` | Audit events generated |

### Step 8.3: Audit Log Analysis

```bash
# Search audit logs
tsh --proxy=teleport.yourdomain.com \
  events ls --since=24h --types=kube.request

# Export to SIEM
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl events export --format=json > events.json
```

---

## Troubleshooting

### Common Issues

**1. "Agent not connecting"**
```bash
# Check agent logs
kubectl logs -n teleport -l app=teleport-kube-agent

# Verify network connectivity
kubectl exec -n teleport -l app=teleport-kube-agent -- \
  curl -k https://teleport.yourdomain.com/webapi/ping

# Check join token validity
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl tokens ls
```

**2. "SAML authentication fails"**
```bash
# Check Teleport auth logs
kubectl logs -n teleport deployment/teleport-cluster | grep -i saml

# Verify connector
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl get saml --format=yaml

# Test SAML metadata URL
curl <ping-metadata-url>
```

**3. "Access denied to cluster"**
```bash
# Check user roles
tsh status

# Check what clusters user can access
tsh kube ls

# Verify role configuration
kubectl exec -n teleport deployment/teleport-cluster -- \
  tctl get roles
```

**4. "Certificate expired"**
```bash
# Re-login to get fresh certificate
tsh logout
tsh login --proxy=teleport.yourdomain.com

# Check certificate validity
tsh status
```

### Debug Commands

```bash
# Teleport cluster status
kubectl exec -n teleport deployment/teleport-cluster -- tctl status

# List all resources
kubectl exec -n teleport deployment/teleport-cluster -- tctl get all

# Debug mode login
tsh login --proxy=teleport.yourdomain.com --debug

# Agent debug logs
kubectl logs -n teleport -l app=teleport-kube-agent --tail=200
```

---

## Comparison: Teleport OSS vs Enterprise

| Feature | OSS | Enterprise |
|---------|-----|------------|
| Kubernetes access | ✅ | ✅ |
| SAML/OIDC SSO | ✅ | ✅ |
| Session recording | ✅ | ✅ |
| Access requests | ❌ | ✅ |
| Hardware key support | ❌ | ✅ |
| FedRAMP compliance | ❌ | ✅ |
| Device trust | ❌ | ✅ |
| Support | Community | 24/7 SLA |

---

## Summary

After completing this implementation:

- Single `tsh login` provides access to all clusters
- Short-lived certificates (no static credentials)
- Complete audit trail of all kubectl commands
- Optional session recording for compliance
- Fine-grained RBAC with label-based access
- Access requests for privileged environments

**Advantages:**
- Zero-trust security model
- Comprehensive audit logging
- Certificate-based authentication
- Session recording for compliance
- Unified access for K8s + SSH + DBs
- No static credentials to manage

**Considerations:**
- Additional infrastructure complexity
- Client tool (tsh) required
- Enterprise license for advanced features
- Learning curve for operators
