# KubeWatch 🚀

A production-style Kubernetes deployment pipeline for a containerized Node.js application, demonstrating core K8s concepts including auto-scaling, environment configuration, and automated CI/CD.

## 🏗️ Architecture
GitHub Repo
│
▼
GitHub Actions CI
│  (build & push Docker image)
▼
DockerHub Registry
│
▼
Kubernetes Cluster (Minikube)
├── Namespace: kubewatch
├── Deployment (Node.js app)
├── Service (NodePort)
├── Ingress (nginx)
├── ConfigMap (env config)
├── Secret (sensitive vars)
└── HPA (CPU-based autoscaling)

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| App | Node.js / Express |
| Containerization | Docker |
| Orchestration | Kubernetes (Minikube) |
| Package Manager | Helm |
| CI Pipeline | GitHub Actions |
| Registry | DockerHub |

## 📁 Project Structure
kubewatch/
├── app/
│   ├── index.js
│   ├── package.json
│   └── Dockerfile
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   └── hpa.yaml
├── .github/
│   └── workflows/
│       └── ci.yml
└── README.md

## ⚙️ Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/)

## 🚀 Local Setup

### 1. Start Minikube
```bash
minikube start
minikube addons enable ingress
```

### 2. Apply K8s Manifests
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

### 3. Verify Deployment
```bash
kubectl get all -n kubewatch
```

### 4. Access the App
```bash
minikube service kubewatch-service -n kubewatch
```

## 📈 Auto-Scaling (HPA)

HPA is configured to scale pods between **1 and 5 replicas** based on CPU utilization (threshold: 50%).

```bash
# Watch HPA in action
kubectl get hpa -n kubewatch --watch

# Simulate load
kubectl run -i --tty load-generator --image=busybox \
  -- /bin/sh -c "while true; do wget -q -O- http://kubewatch-service; done"
```

## 🔄 CI/CD Pipeline

On every push to `main`:
1. GitHub Actions builds the Docker image
2. Pushes to DockerHub with the `latest` tag
3. K8s Deployment pulls the updated image

## 🔐 Secrets & Config

Sensitive values (DB URLs, API keys) are managed via Kubernetes Secrets.
Non-sensitive config is stored in ConfigMaps.

```bash
# View configmap
kubectl describe configmap kubewatch-config -n kubewatch
```

## 📌 Key Concepts Demonstrated

- ✅ Kubernetes Deployments & ReplicaSets
- ✅ Services & Ingress routing
- ✅ ConfigMaps & Secrets
- ✅ Horizontal Pod Autoscaler (HPA)
- ✅ Namespaces for environment isolation
- ✅ GitHub Actions CI pipeline
- ✅ DockerHub image registry integration
