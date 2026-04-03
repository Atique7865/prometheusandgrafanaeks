# Production-Grade Prometheus & Grafana on Amazon EKS

> **Stack:** `kube-prometheus-stack` (Helm) · EBS GP3 StorageClass · AWS Load Balancer Controller · Route 53 · AlertManager SMTP · Grafana Dashboards

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [EKS Cluster Preparation](#2-eks-cluster-preparation)
3. [Install AWS Load Balancer Controller](#3-install-aws-load-balancer-controller)
4. [Create GP3 StorageClass for Dynamic Provisioning](#4-create-gp3-storageclass-for-dynamic-provisioning)
5. [Add Helm Repositories](#5-add-helm-repositories)
6. [Create Monitoring Namespace & Secrets](#6-create-monitoring-namespace--secrets)
7. [Configure SMTP Credentials (AlertManager)](#7-configure-smtp-credentials-alertmanager)
8. [Full Helm values.yaml](#8-full-helm-valuesyaml)
9. [Deploy kube-prometheus-stack](#9-deploy-kube-prometheus-stack)
10. [Expose Grafana & Prometheus via AWS LoadBalancer](#10-expose-grafana--prometheus-via-aws-loadbalancer)
11. [Route 53 Domain Setup](#11-route-53-domain-setup)
12. [RBAC — Roles & ServiceAccounts](#12-rbac--roles--serviceaccounts)
13. [AlertManager — Notification Rules](#13-alertmanager--notification-rules)
14. [PromQL Queries & Grafana Dashboards](#14-promql-queries--grafana-dashboards)
15. [Verify the Full Stack](#15-verify-the-full-stack)
16. [Troubleshooting](#16-troubleshooting)

---

## 1. Prerequisites

| Tool | Minimum Version | Install |
|------|----------------|---------|
| AWS CLI | v2.x | `brew install awscli` |
| eksctl | v0.170+ | `brew install eksctl` |
| kubectl | v1.28+ | `brew install kubectl` |
| Helm | v3.13+ | `brew install helm` |
| jq | any | `brew install jq` |

```bash
# Verify all tools
aws --version
eksctl version
kubectl version --client
helm version
```

---

## 2. EKS Cluster Preparation

### 2a. Create EKS Cluster (skip if cluster already exists)

```bash
eksctl create cluster \
  --name prod-cluster \
  --region us-east-1 \
  --nodegroup-name prod-workers \
  --node-type m5.xlarge \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 6 \
  --managed \
  --with-oidc \
  --ssh-access \
  --ssh-public-key my-key-pair \
  --asg-access \
  --external-dns-access \
  --full-ecr-access \
  --appmesh-access \
  --alb-ingress-access
```

### 2b. Enable OIDC Provider (required for IAM Roles for Service Accounts)

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster prod-cluster \
  --region us-east-1 \
  --approve
```

### 2c. Verify nodes are Ready

```bash
kubectl get nodes -o wide
```

---

## 3. Install AWS Load Balancer Controller

### 3a. Create IAM Policy

```bash
curl -o iam_policy.json \
  https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.7.1/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

### 3b. Create IAM Service Account

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export CLUSTER_NAME=prod-cluster
export REGION=us-east-1

eksctl create iamserviceaccount \
  --cluster=${CLUSTER_NAME} \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::${AWS_ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve \
  --region ${REGION}
```

### 3c. Install via Helm

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=${CLUSTER_NAME} \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=${REGION} \
  --set vpcId=$(aws eks describe-cluster \
    --name ${CLUSTER_NAME} \
    --query "cluster.resourcesVpcConfig.vpcId" \
    --output text)
```

### 3d. Verify controller is running

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

---

## 4. Create GP3 StorageClass for Dynamic Provisioning

### 4a. Install EBS CSI Driver (required for GP3)

```bash
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster ${CLUSTER_NAME} \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve

eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster ${CLUSTER_NAME} \
  --service-account-role-arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/AmazonEKS_EBS_CSI_DriverRole \
  --force
```

### 4b. Create GP3 StorageClass

```yaml
# storageclass-gp3.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer   # Only provision when Pod is scheduled
reclaimPolicy: Retain                      # Retain data on PVC delete (production safety)
allowVolumeExpansion: true
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"                        # Encrypt EBS volumes at rest
```

```bash
kubectl apply -f storageclass-gp3.yaml

# Verify
kubectl get storageclass
```

---

## 5. Add Helm Repositories

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

---

## 6. Create Monitoring Namespace & Secrets

```bash
kubectl create namespace monitoring
```

### 6a. Grafana Admin Password Secret

```bash
kubectl create secret generic grafana-admin-secret \
  --from-literal=admin-user=admin \
  --from-literal=admin-password='YOUR_STRONG_PASSWORD_HERE' \
  -n monitoring
```

---

## 7. Configure SMTP Credentials (AlertManager)

> **No domain required.** This setup uses your personal Gmail (`hasanmdatique7865@gmail.com`) directly via Gmail SMTP.
> You can also verify this Gmail address in AWS SES (individual email verification — no domain needed) if you later want to route through SES.

### 7a. Generate a Gmail App Password

Gmail requires an **App Password** instead of your account password when 2-Step Verification is enabled:

1. Go to **Google Account → Security → 2-Step Verification** → enable it
2. Go to **Google Account → Security → App passwords**
3. Select app: **Mail** · Select device: **Other (custom name)** → type `AlertManager`
4. Click **Generate** — copy the 16-character password shown

### 7b. Create SMTP Secret

```bash
kubectl create secret generic alertmanager-smtp-secret \
  --from-literal=smtp_auth_password='xvqz kmpf bjrd thna' \
  -n monitoring
```

> Replace `xvqz kmpf bjrd thna` with the App Password generated in step 7a.

### 7c. (Optional) Verify Gmail Address in AWS SES

If you want to send via AWS SES using your Gmail as the verified sender identity (no domain required):

```bash
# Verify individual email address — no domain ownership needed
aws ses verify-email-identity \
  --email-address hasanmdatique7865@gmail.com \
  --region us-east-1

# AWS will send a verification link to hasanmdatique7865@gmail.com
# Click the link to complete verification

# Confirm verification status
aws ses get-identity-verification-attributes \
  --identities hasanmdatique7865@gmail.com \
  --region us-east-1
```

---

## 8. Full Helm values.yaml

Save this file as `prometheus-grafana-values.yaml`:

```yaml
# prometheus-grafana-values.yaml
# kube-prometheus-stack production configuration

## ─── Global ────────────────────────────────────────────────────────────────
nameOverride: ""
fullnameOverride: ""

## ─── Prometheus ─────────────────────────────────────────────────────────────
prometheus:
  enabled: true

  prometheusSpec:
    replicas: 2                          # HA: 2 Prometheus replicas
    retention: 30d
    retentionSize: "45GB"

    resources:
      requests:
        cpu: 500m
        memory: 2Gi
      limits:
        cpu: 2000m
        memory: 6Gi

    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3          # Uses our GP3 StorageClass
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 50Gi

    # Scrape all namespaces
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false

    # External URL for Prometheus (update after getting LB DNS)
    externalUrl: "http://prometheus.yourdomain.com"

    additionalScrapeConfigs: []

  service:
    type: ClusterIP    # Exposed via separate LoadBalancer service below

## ─── Alertmanager ────────────────────────────────────────────────────────────
alertmanager:
  enabled: true

  alertmanagerSpec:
    replicas: 2        # HA: 2 AlertManager replicas in cluster mode
    retention: 120h

    resources:
      requests:
        cpu: 100m
        memory: 256Mi
      limits:
        cpu: 500m
        memory: 512Mi

    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi

  config:
    global:
      resolve_timeout: 5m
      smtp_smarthost: 'smtp.gmail.com:587'             # Gmail SMTP
      smtp_from: 'hasanmdatique7865@gmail.com'
      smtp_auth_username: 'hasanmdatique7865@gmail.com'
      smtp_auth_password_file: /etc/alertmanager/smtp_password/smtp_auth_password
      smtp_require_tls: true

    # Silence/inhibit rules
    inhibit_rules:
      - source_matchers:
          - severity="critical"
        target_matchers:
          - severity="warning"
        equal: ["alertname", "namespace", "service"]

    route:
      group_by: ["namespace", "alertname", "severity"]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      receiver: "email-critical"

      routes:
        # Critical alerts → email + Slack
        - matchers:
            - severity="critical"
          receiver: "email-critical"
          continue: true

        # Warning alerts → Slack only
        - matchers:
            - severity="warning"
          receiver: "slack-warning"

        # Watchdog (always-firing heartbeat)
        - matchers:
            - alertname="Watchdog"
          receiver: "null"

    receivers:
      - name: "null"

      - name: "email-critical"
        email_configs:
          - to: "hasanmdatique7865@gmail.com"
            send_resolved: true
            headers:
              Subject: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }} - {{ .GroupLabels.namespace }}'
            html: |
              <h2>{{ .Status | toUpper }}: {{ .GroupLabels.alertname }}</h2>
              {{ range .Alerts }}
              <p><strong>Namespace:</strong> {{ .Labels.namespace }}<br>
              <strong>Pod:</strong> {{ .Labels.pod }}<br>
              <strong>Summary:</strong> {{ .Annotations.summary }}<br>
              <strong>Description:</strong> {{ .Annotations.description }}</p>
              <hr>
              {{ end }}

      - name: "slack-warning"
        slack_configs:
          - api_url: "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK"
            channel: "#alerts-warning"
            send_resolved: true
            title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
            text: |
              {{ range .Alerts }}
              *Namespace:* {{ .Labels.namespace }}
              *Pod:* {{ .Labels.pod }}
              *Summary:* {{ .Annotations.summary }}
              {{ end }}

    templates:
      - '/etc/alertmanager/config/*.tmpl'

  service:
    type: ClusterIP

## ─── Grafana ─────────────────────────────────────────────────────────────────
grafana:
  enabled: true
  replicas: 2

  admin:
    existingSecret: grafana-admin-secret
    userKey: admin-user
    passwordKey: admin-password

  resources:
    requests:
      cpu: 250m
      memory: 512Mi
    limits:
      cpu: 1000m
      memory: 1Gi

  persistence:
    enabled: true
    storageClassName: gp3
    accessModes: ["ReadWriteOnce"]
    size: 20Gi

  service:
    type: ClusterIP    # Exposed via separate LoadBalancer service below

  # Grafana.ini configuration
  grafana.ini:
    server:
      domain: grafana.yourdomain.com
      root_url: "https://grafana.yourdomain.com"
      serve_from_sub_path: false

    auth:
      disable_login_form: false

    auth.anonymous:
      enabled: false

    smtp:
      enabled: true
      host: "smtp.gmail.com:587"
      user: "hasanmdatique7865@gmail.com"
      password: "$__env{GF_SMTP_PASSWORD}"
      from_address: "hasanmdatique7865@gmail.com"
      from_name: "Grafana Alerts"
      skip_verify: false
      startTLS_policy: "MandatoryStartTLS"

    security:
      admin_user: admin
      cookie_secure: true
      cookie_samesite: lax
      strict_transport_security: true

    database:
      type: sqlite3    # For production at scale, use RDS PostgreSQL

    analytics:
      reporting_enabled: false
      check_for_updates: false

    log:
      mode: console
      level: info

  # Pre-install community dashboards
  dashboardProviders:
    dashboardproviders.yaml:
      apiVersion: 1
      providers:
        - name: default
          orgId: 1
          folder: "Kubernetes"
          type: file
          disableDeletion: false
          editable: true
          options:
            path: /var/lib/grafana/dashboards/default

  dashboards:
    default:
      kubernetes-cluster:
        gnetId: 7249       # Kubernetes Cluster Overview
        revision: 1
        datasource: Prometheus
      node-exporter:
        gnetId: 1860       # Node Exporter Full
        revision: 37
        datasource: Prometheus
      kubernetes-pods:
        gnetId: 6336       # Kubernetes Pods
        revision: 1
        datasource: Prometheus
      alertmanager:
        gnetId: 9578       # AlertManager dashboard
        revision: 4
        datasource: Prometheus

  # Environment variables for secrets
  envFromSecret: grafana-admin-secret

  extraEnvVars:
    - name: GF_SMTP_PASSWORD
      valueFrom:
        secretKeyRef:
          name: alertmanager-smtp-secret
          key: smtp_auth_password

  sidecar:
    dashboards:
      enabled: true
      searchNamespace: ALL
    datasources:
      enabled: true
      searchNamespace: ALL

## ─── Node Exporter ───────────────────────────────────────────────────────────
nodeExporter:
  enabled: true
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi

## ─── Kube State Metrics ──────────────────────────────────────────────────────
kubeStateMetrics:
  enabled: true

## ─── Default Alerting Rules ──────────────────────────────────────────────────
defaultRules:
  create: true
  rules:
    alertmanager: true
    etcd: true
    configReloaders: true
    general: true
    k8sContainerCpuUsageSecondsTotal: true
    k8sContainerMemoryCache: true
    k8sContainerMemoryRss: true
    k8sContainerMemorySwap: true
    k8sContainerResource: true
    k8sPodOwner: true
    kubeApiserverAvailability: true
    kubeApiserverBurnrate: true
    kubeApiserverHistogram: true
    kubeApiserverSlos: true
    kubeControllerManager: true
    kubelet: true
    kubeProxy: false    # Disable if using Fargate or custom CNI
    kubePrometheusGeneral: true
    kubePrometheusNodeRecording: true
    kubernetesApps: true
    kubernetesResources: true
    kubernetesStorage: true
    kubernetesSystem: true
    kubeSchedulerAlerting: true
    kubeSchedulerRecording: true
    kubeStateMetrics: true
    network: true
    node: true
    nodeExporterAlerting: true
    nodeExporterRecording: true
    prometheus: true
    prometheusOperator: true
    windows: false
```

---

## 9. Deploy kube-prometheus-stack

```bash
helm upgrade --install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values prometheus-grafana-values.yaml \
  --version 58.1.3 \
  --wait \
  --timeout 10m

# Verify all pods are Running
kubectl get pods -n monitoring
kubectl get pvc -n monitoring     # Check PVCs are Bound
kubectl get pv                    # Check GP3 PVs created
```

Expected output — all pods should be `Running`:

```
kube-prometheus-stack-grafana-xxx                   3/3     Running
kube-prometheus-stack-kube-state-metrics-xxx        1/1     Running
kube-prometheus-stack-operator-xxx                  1/1     Running
kube-prometheus-stack-prometheus-node-exporter-xxx  1/1     Running
alertmanager-kube-prometheus-stack-alertmanager-0   2/2     Running
prometheus-kube-prometheus-stack-prometheus-0       2/2     Running
```

---

## 10. Expose Grafana & Prometheus via AWS LoadBalancer

### 10a. Grafana LoadBalancer Service

```yaml
# grafana-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: grafana-loadbalancer
  namespace: monitoring
  annotations:
    # Use NLB (Network Load Balancer) for production — static IPs, TLS passthrough
    service.beta.kubernetes.io/aws-load-balancer-type: "external"
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-protocol: "HTTP"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-path: "/api/health"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-interval: "30"
    # Optional: restrict access to your office/VPN IP
    # service.beta.kubernetes.io/aws-load-balancer-ip-address-type: "ipv4"
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: grafana
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 3000
    - name: https
      protocol: TCP
      port: 443
      targetPort: 3000
```

```bash
kubectl apply -f grafana-loadbalancer.yaml

# Get the LoadBalancer DNS name (wait ~2 minutes for provisioning)
kubectl get svc grafana-loadbalancer -n monitoring -w
```

### 10b. Prometheus LoadBalancer Service

```yaml
# prometheus-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: prometheus-loadbalancer
  namespace: monitoring
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "external"
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    # Restrict Prometheus to internal only (security best practice)
    # service.beta.kubernetes.io/aws-load-balancer-scheme: "internal"
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: prometheus
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 9090
```

```bash
kubectl apply -f prometheus-loadbalancer.yaml

# Get DNS names
export GRAFANA_LB=$(kubectl get svc grafana-loadbalancer -n monitoring \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

export PROMETHEUS_LB=$(kubectl get svc prometheus-loadbalancer -n monitoring \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

echo "Grafana LB:    $GRAFANA_LB"
echo "Prometheus LB: $PROMETHEUS_LB"
```

---

## 11. Route 53 Domain Setup

### 11a. Create Hosted Zone (if not already existing)

```bash
aws route53 create-hosted-zone \
  --name yourdomain.com \
  --caller-reference "$(date +%s)"
```

### 11b. Create CNAME Records pointing to NLB

```bash
# Get Hosted Zone ID
export HOSTED_ZONE_ID=$(aws route53 list-hosted-zones-by-name \
  --dns-name yourdomain.com \
  --query "HostedZones[0].Id" \
  --output text | cut -d'/' -f3)

echo "Hosted Zone ID: $HOSTED_ZONE_ID"
```

Create the record set file:

```json
// route53-records.json
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "grafana.yourdomain.com",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "YOUR_GRAFANA_NLB_DNS_HERE"
          }
        ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "prometheus.yourdomain.com",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "YOUR_PROMETHEUS_NLB_DNS_HERE"
          }
        ]
      }
    }
  ]
}
```

```bash
# Apply Route 53 changes
aws route53 change-resource-record-sets \
  --hosted-zone-id ${HOSTED_ZONE_ID} \
  --change-batch file://route53-records.json

# Wait for propagation
aws route53 wait resource-record-sets-changed \
  --id $(aws route53 change-resource-record-sets \
    --hosted-zone-id ${HOSTED_ZONE_ID} \
    --change-batch file://route53-records.json \
    --query "ChangeInfo.Id" --output text)

# Verify DNS resolution
nslookup grafana.yourdomain.com
nslookup prometheus.yourdomain.com
```

### 11c. (Optional) Add TLS with ACM Certificate

```bash
# Request certificate
aws acm request-certificate \
  --domain-name "*.yourdomain.com" \
  --validation-method DNS \
  --region us-east-1

# Note the CertificateArn, then add this annotation to LoadBalancer services:
# service.beta.kubernetes.io/aws-load-balancer-ssl-cert: "arn:aws:acm:us-east-1:ACCOUNT:certificate/CERT-ID"
# service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "443"
```

---

## 12. RBAC — Roles & ServiceAccounts

### 12a. Read-Only Role for Grafana Team

```yaml
# grafana-readonly-role.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
---
# ClusterRole: read-only access to monitoring resources
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: monitoring-readonly
rules:
  - apiGroups: [""]
    resources:
      - pods
      - services
      - endpoints
      - nodes
      - namespaces
      - persistentvolumes
      - persistentvolumeclaims
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["monitoring.coreos.com"]
    resources:
      - prometheuses
      - alertmanagers
      - servicemonitors
      - podmonitors
      - prometheusrules
    verbs: ["get", "list", "watch"]
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: grafana-readonly-sa
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: grafana-readonly-binding
subjects:
  - kind: ServiceAccount
    name: grafana-readonly-sa
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: monitoring-readonly
  apiGroup: rbac.authorization.k8s.io
```

### 12b. Admin Role for Prometheus Operator

```yaml
# prometheus-admin-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus-admin
rules:
  - apiGroups: [""]
    resources: ["*"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["extensions", "networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/metrics", "/metrics/cadvisor"]
    verbs: ["get"]
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus-admin-sa
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus-admin-binding
subjects:
  - kind: ServiceAccount
    name: prometheus-admin-sa
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: prometheus-admin
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f grafana-readonly-role.yaml
kubectl apply -f prometheus-admin-role.yaml
```

---

## 13. AlertManager — Notification Rules

### 13a. Custom PrometheusRule (Alert Definitions)

```yaml
# custom-alerting-rules.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: production-alerts
  namespace: monitoring
  labels:
    app: kube-prometheus-stack
    release: kube-prometheus-stack
spec:
  groups:
    ## ── Node Alerts ─────────────────────────────────────────────────────────
    - name: node.rules
      rules:
        - alert: NodeCPUHighUsage
          expr: |
            100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage on {{ $labels.instance }}"
            description: "CPU usage is {{ $value | printf \"%.2f\" }}% on {{ $labels.instance }}"

        - alert: NodeMemoryHighUsage
          expr: |
            (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High memory usage on {{ $labels.instance }}"
            description: "Memory usage is {{ $value | printf \"%.2f\" }}% on {{ $labels.instance }}"

        - alert: NodeDiskSpaceLow
          expr: |
            (node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} /
             node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100 < 15
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Low disk space on {{ $labels.instance }}"
            description: "Only {{ $value | printf \"%.2f\" }}% disk space remaining on {{ $labels.mountpoint }}"

        - alert: NodeDown
          expr: up{job="node-exporter"} == 0
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "Node {{ $labels.instance }} is down"
            description: "Node exporter is unreachable on {{ $labels.instance }}"

    ## ── Pod / Container Alerts ───────────────────────────────────────────────
    - name: kubernetes.apps
      rules:
        - alert: PodCrashLooping
          expr: |
            rate(kube_pod_container_status_restarts_total[15m]) > 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} is crash-looping"
            description: "Container {{ $labels.container }} restarts: {{ $value | printf \"%.2f\" }}/min"

        - alert: PodNotReady
          expr: |
            kube_pod_status_ready{condition="true"} == 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} not ready"
            description: "Pod has been not ready for more than 5 minutes"

        - alert: DeploymentReplicasMismatch
          expr: |
            kube_deployment_spec_replicas != kube_deployment_status_available_replicas
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Deployment {{ $labels.namespace }}/{{ $labels.deployment }} replicas mismatch"
            description: "Expected {{ $labels.spec_replicas }} replicas, got {{ $labels.available_replicas }}"

        - alert: ContainerOOMKilled
          expr: |
            kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1
          for: 0m
          labels:
            severity: critical
          annotations:
            summary: "Container OOMKilled in {{ $labels.namespace }}/{{ $labels.pod }}"
            description: "Container {{ $labels.container }} was OOMKilled. Increase memory limits."

        - alert: ContainerHighCPU
          expr: |
            (sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod, namespace, container)
            / sum(kube_pod_container_resource_limits{resource="cpu"}) by (pod, namespace, container)) * 100 > 80
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage in container {{ $labels.container }}"
            description: "Container {{ $labels.container }} using {{ $value | printf \"%.2f\" }}% of CPU limit"

    ## ── PVC Alerts ──────────────────────────────────────────────────────────
    - name: kubernetes.storage
      rules:
        - alert: PVCDiskUsageHigh
          expr: |
            kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes * 100 > 80
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "PVC disk usage high in {{ $labels.namespace }}"
            description: "PVC {{ $labels.persistentvolumeclaim }} is {{ $value | printf \"%.2f\" }}% full"

    ## ── Prometheus Self-Monitoring ───────────────────────────────────────────
    - name: prometheus.self
      rules:
        - alert: PrometheusTargetMissing
          expr: up == 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Prometheus target missing: {{ $labels.job }}"
            description: "Scrape target {{ $labels.instance }} is down"
```

```bash
kubectl apply -f custom-alerting-rules.yaml

# Verify rules loaded
kubectl get prometheusrules -n monitoring
```

---

## 14. PromQL Queries & Grafana Dashboards

### 14a. Dashboard JSON — Import via Grafana UI

Go to: **Grafana → Dashboards → New → Import → Upload JSON**

Use Dashboard IDs directly in Grafana (already configured in values.yaml), or use the queries below to build custom panels.

---

### 14b. Key PromQL Queries

#### 🖥️ Node / Infrastructure

```promql
# CPU Usage per Node (%)
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory Usage per Node (%)
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk I/O Read Rate (bytes/sec)
rate(node_disk_read_bytes_total[5m])

# Disk I/O Write Rate (bytes/sec)
rate(node_disk_written_bytes_total[5m])

# Network Receive Rate per Interface
rate(node_network_receive_bytes_total{device!~"lo|docker.*"}[5m])

# Network Transmit Rate per Interface
rate(node_network_transmit_bytes_total{device!~"lo|docker.*"}[5m])

# Disk Space Remaining (%)
(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} /
 node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100

# Node Load Average (1m, 5m, 15m)
node_load1
node_load5
node_load15
```

#### 🐳 Kubernetes Pods & Containers

```promql
# Pod CPU Usage (cores)
sum(rate(container_cpu_usage_seconds_total{container!="", container!="POD"}[5m]))
  by (pod, namespace)

# Pod Memory Usage (bytes → Mi)
sum(container_memory_working_set_bytes{container!="", container!="POD"})
  by (pod, namespace) / 1024 / 1024

# Pod Restart Count
sum(kube_pod_container_status_restarts_total) by (pod, namespace)

# Container CPU Throttling (%)
sum(rate(container_cpu_throttled_seconds_total[5m])) by (pod, namespace, container) /
sum(rate(container_cpu_usage_seconds_total[5m])) by (pod, namespace, container) * 100

# Number of Running Pods per Namespace
count(kube_pod_status_phase{phase="Running"}) by (namespace)

# Pod CPU Request vs Actual Usage (efficiency)
sum(kube_pod_container_resource_requests{resource="cpu"}) by (namespace) -
sum(rate(container_cpu_usage_seconds_total[5m])) by (namespace)

# Pods NOT in Running state
count(kube_pod_status_phase{phase!="Running", phase!="Succeeded"}) by (namespace, phase)
```

#### 🌐 HTTP / API Metrics (Requires instrumented apps)

```promql
# HTTP Request Rate (req/sec)
sum(rate(http_requests_total[5m])) by (service, method, status)

# HTTP Error Rate (%)
sum(rate(http_requests_total{status=~"5.."}[5m])) /
sum(rate(http_requests_total[5m])) * 100

# P50 / P95 / P99 Latency
histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))
```

#### 💾 Persistent Volume Claims

```promql
# PVC Usage (%)
kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes * 100

# PVC Available (GB)
kubelet_volume_stats_available_bytes / 1024 / 1024 / 1024
```

#### ☸️ Kubernetes Cluster Overview

```promql
# Total cluster CPU capacity
sum(kube_node_status_capacity{resource="cpu"})

# Total cluster Memory capacity (GB)
sum(kube_node_status_capacity{resource="memory"}) / 1024 / 1024 / 1024

# Cluster CPU usage %
sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) /
sum(kube_node_status_capacity{resource="cpu"}) * 100

# Cluster Memory usage %
sum(container_memory_working_set_bytes{container!=""}) /
sum(kube_node_status_capacity{resource="memory"}) * 100

# Total deployments
count(kube_deployment_info)

# Total namespaces
count(kube_namespace_labels)

# Deployment availability ratio
kube_deployment_status_replicas_available /
kube_deployment_spec_replicas
```

### 14c. Create Grafana Dashboard via API

```bash
export GRAFANA_URL="http://grafana.yourdomain.com"
export GRAFANA_USER="admin"
export GRAFANA_PASS="YOUR_STRONG_PASSWORD_HERE"

# Import a dashboard by Grafana.com ID (e.g., Node Exporter Full = 1860)
curl -s -X POST "${GRAFANA_URL}/api/dashboards/import" \
  -H "Content-Type: application/json" \
  -u "${GRAFANA_USER}:${GRAFANA_PASS}" \
  -d '{
    "dashboard": {"id": null},
    "inputs": [{"name": "DS_PROMETHEUS", "type": "datasource", "pluginId": "prometheus", "value": "Prometheus"}],
    "folderId": 0,
    "overwrite": true,
    "path": "1860"
  }'
```

### 14d. Configure Grafana Email Alerts on Dashboards

1. In Grafana UI: **Alerting → Alert rules → New alert rule**
2. Set your PromQL query (e.g., `up == 0`)
3. Configure thresholds
4. Set **Contact point** → Add contact point → Email
5. Enter `oncall-team@yourdomain.com`
6. Set **Notification policy** to route to your contact point

---

## 15. Verify the Full Stack

```bash
# 1. Check all monitoring pods
kubectl get pods -n monitoring

# 2. Check PVCs are Bound (GP3 dynamic provisioning working)
kubectl get pvc -n monitoring

# 3. Check PVs created
kubectl get pv

# 4. Check LoadBalancer services have external IPs/hostnames
kubectl get svc -n monitoring

# 5. Test Grafana health
curl -s "http://${GRAFANA_LB}/api/health" | jq .

# 6. Test Prometheus targets
curl -s "http://${PROMETHEUS_LB}/api/v1/targets" | jq '.data.activeTargets | length'

# 7. Check AlertManager status
kubectl exec -n monitoring \
  $(kubectl get pod -n monitoring -l app.kubernetes.io/name=alertmanager -o jsonpath='{.items[0].metadata.name}') \
  -- amtool check-config /etc/alertmanager/config/alertmanager.yaml

# 8. Verify SMTP by sending a test alert
kubectl exec -n monitoring \
  $(kubectl get pod -n monitoring -l app.kubernetes.io/name=alertmanager -o jsonpath='{.items[0].metadata.name}') \
  -- amtool alert add alertname="TestAlert" severity="warning" \
     --annotation=summary="Test email from AlertManager"

# 9. Check Prometheus targets are all UP
curl "http://${PROMETHEUS_LB}/api/v1/query?query=up" | jq '.data.result[] | select(.value[1] == "0")'
# Empty output = all targets UP ✅

# 10. Test DNS resolution
nslookup grafana.yourdomain.com
curl -L "http://grafana.yourdomain.com/api/health"
```

---

## 16. Troubleshooting

| Symptom | Command | Fix |
|---------|---------|-----|
| PVC stuck in Pending | `kubectl describe pvc -n monitoring` | Check EBS CSI driver pods in kube-system |
| LoadBalancer pending | `kubectl describe svc grafana-loadbalancer -n monitoring` | Check AWS LB Controller logs |
| Grafana 502 Bad Gateway | `kubectl logs -n monitoring -l app.kubernetes.io/name=grafana` | Check Grafana pod health |
| No alerts sent | `kubectl logs -n monitoring -l app.kubernetes.io/name=alertmanager` | Check Gmail App Password, ensure Less Secure App access or App Password is set |
| Prometheus targets missing | `kubectl get servicemonitors -n monitoring` | Check label selectors match |
| DNS not resolving | `dig grafana.yourdomain.com` | Wait for DNS TTL, check Route53 CNAME |
| OOMKilled Prometheus | `kubectl describe pod prometheus-xxx -n monitoring` | Increase memory limits in values.yaml |

```bash
# Get all events in monitoring namespace (sorted by time)
kubectl get events -n monitoring --sort-by='.lastTimestamp'

# Watch AlertManager logs in real time
kubectl logs -n monitoring -l app.kubernetes.io/name=alertmanager -f

# Check Prometheus operator logs
kubectl logs -n monitoring -l app.kubernetes.io/name=prometheus-operator -f

# Exec into Prometheus pod to debug
kubectl exec -it -n monitoring \
  $(kubectl get pod -n monitoring -l app.kubernetes.io/name=prometheus -o jsonpath='{.items[0].metadata.name}') \
  -- sh
```

---

## Architecture Summary

```
Internet
    │
    ▼
Route 53 (grafana.yourdomain.com / prometheus.yourdomain.com)
    │
    ▼
AWS Network Load Balancer (NLB)
    │
    ▼
Kubernetes Services (grafana-loadbalancer / prometheus-loadbalancer)
    │
    ├──▶ Grafana Pods (×2) ──────────────▶ GP3 EBS PVC (20Gi)
    │         │
    │         └──▶ Prometheus DataSource ──▶ Prometheus Pods (×2)
    │                                              │
    │                                              └──▶ GP3 EBS PVC (50Gi)
    │
    └──▶ AlertManager Pods (×2) ──────────▶ SMTP (Gmail)
              │                                    │
              └──────────────────────────────▶ Slack Webhook
```

> **Access Grafana:** `http://grafana.yourdomain.com` → Login: `admin` / your configured password
> **Access Prometheus:** `http://prometheus.yourdomain.com`
> **AlertManager UI:** Port-forward: `kubectl port-forward svc/kube-prometheus-stack-alertmanager 9093 -n monitoring`
