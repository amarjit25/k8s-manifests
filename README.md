# k8s-manifests ☸️

> **Production-ready Kubernetes manifests** for deploying and managing cloud-native applications. Built from real-world OpenShift/Kubernetes experience, covering core workload patterns through to advanced operational configurations.

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat&logo=yaml&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift_Compatible-EE0000?style=flat&logo=redhatopenshift&logoColor=white)

---

## 📁 Repository Structure

```
k8s-manifests/
├── workloads/
│   ├── deployment.yaml          # Standard Deployment with liveness/readiness probes
│   ├── statefulset.yaml         # StatefulSet for stateful workloads (e.g. databases)
│   └── daemonset.yaml           # DaemonSet for node-level agents
├── networking/
│   ├── service-clusterip.yaml   # Internal ClusterIP service
│   ├── service-nodeport.yaml    # NodePort service for external access
│   ├── ingress-nginx.yaml       # Ingress with TLS termination (nginx)
│   └── network-policy.yaml      # NetworkPolicy for pod-level traffic control
├── scaling/
│   ├── hpa.yaml                 # HorizontalPodAutoscaler (CPU/memory based)
│   └── pdb.yaml                 # PodDisruptionBudget for HA maintenance
├── config/
│   ├── configmap.yaml           # Application config via ConfigMap
│   └── secret.yaml              # Opaque Secrets (base64 encoded)
├── storage/
│   ├── pvc.yaml                 # PersistentVolumeClaim
│   └── storageclass.yaml        # Custom StorageClass definition
├── rbac/
│   ├── serviceaccount.yaml      # ServiceAccount for pod identity
│   ├── role.yaml                # Namespace-scoped Role
│   ├── clusterrole.yaml         # Cluster-scoped ClusterRole
│   └── rolebinding.yaml         # Bind Role to ServiceAccount
├── jobs/
│   ├── job.yaml                 # One-time batch Job
│   └── cronjob.yaml             # Scheduled CronJob
└── helm/
    └── sample-app/              # Sample Helm chart with values.yaml
```

---

## 🚀 What's Covered

### ✅ Core Workloads
- **Deployment** — with resource limits, liveness/readiness probes, rolling update strategy
- **StatefulSet** — for databases and stateful apps with persistent volume claim templates
- **DaemonSet** — for log collectors and monitoring agents on every node
- **Job / CronJob** — for batch processing and scheduled tasks

### ✅ Networking
- **Services** — ClusterIP, NodePort patterns with selector-based routing
- **Ingress** — NGINX Ingress with TLS, host-based routing, path rewrites
- **NetworkPolicy** — ingress/egress rules for zero-trust pod networking

### ✅ Auto Scaling & Availability
- **HorizontalPodAutoscaler (HPA)** — CPU and memory based auto-scaling
- **PodDisruptionBudget (PDB)** — guarantee minimum availability during node maintenance

### ✅ Configuration Management
- **ConfigMap** — externalise application config from container images
- **Secrets** — manage sensitive data with base64 encoding

### ✅ Persistent Storage
- **PersistentVolumeClaim** — dynamic volume provisioning
- **StorageClass** — define storage tiers (SSD, standard, etc.)

### ✅ RBAC & Security
- **ServiceAccount** — dedicated identity per workload
- **Role / ClusterRole** — least-privilege access control
- **RoleBinding / ClusterRoleBinding** — bind roles to accounts

---

## 📝 Sample: Deployment with HPA

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sample-app
  template:
    metadata:
      labels:
        app: sample-app
    spec:
      containers:
      - name: sample-app
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 15
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: sample-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: sample-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## 🛠️ Prerequisites

- Kubernetes **1.25+** or OpenShift **4.10+**
- `kubectl` CLI configured and connected to a cluster
- Helm 3.x (for the Helm chart examples)
- NGINX Ingress Controller installed (for Ingress examples)

---

## ▶️ How to Use

```bash
# Clone the repository
git clone https://github.com/amarjit25/k8s-manifests.git
cd k8s-manifests

# Apply a specific manifest
kubectl apply -f workloads/deployment.yaml

# Apply all manifests in a directory
kubectl apply -f networking/

# Apply with a specific namespace
kubectl apply -f workloads/deployment.yaml -n my-namespace

# Dry-run before applying
kubectl apply -f workloads/deployment.yaml --dry-run=client

# Install via Helm
helm install sample-app ./helm/sample-app -f helm/sample-app/values.yaml
```

---

## 📚 CKAD Exam Reference

This repository is also useful as a **CKAD (Certified Kubernetes Application Developer)** practice reference. Key areas covered:

| CKAD Domain | Manifests in this repo |
|---|---|
| Application Design & Build | `deployment.yaml`, `statefulset.yaml`, `job.yaml`, `cronjob.yaml` |
| Application Deployment | `deployment.yaml`, `hpa.yaml`, Helm chart |
| Application Observability | Probes in `deployment.yaml` |
| Application Environment & Config | `configmap.yaml`, `secret.yaml` |
| Services & Networking | `service-*.yaml`, `ingress-nginx.yaml`, `network-policy.yaml` |

---

## 🔒 Security Best Practices Applied

- All workloads use **non-root** security contexts where applicable
- **Resource requests and limits** set on all containers
- **NetworkPolicy** enforces least-privilege pod communication
- **RBAC** follows principle of least privilege
- Secrets managed separately from application config
- **Readiness/liveness probes** on all Deployments

---

## 🤝 Contributing

Feel free to open issues or PRs for:
- New manifest patterns
- Bug fixes or improvements
- OpenShift-specific adaptations

---

## 👤 Author

**Amarjit Singh** — Senior DevOps / Cloud Infrastructure Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amarjit25)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/amarjit25)
[![CKAD](https://img.shields.io/badge/CKAD-Certified-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://www.credly.com)
