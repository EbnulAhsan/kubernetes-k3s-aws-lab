# ☸️ Kubernetes Application Deployment & Management on AWS EC2

<div align="center">

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![K3s](https://img.shields.io/badge/K3s-FFC61E?style=for-the-badge&logo=k3s&logoColor=black)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

![Status](https://img.shields.io/badge/status-completed-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Made with](https://img.shields.io/badge/made%20with-%E2%9D%A4%EF%B8%8F%20%26%20kubectl-red?style=flat-square)

**A hands-on, end-to-end Kubernetes lab — from cluster bootstrap to rolling updates, rollback, and failure recovery.**

</div>

---

## 📖 Overview

This project is a complete, real-world simulation of managing a containerized application on **Kubernetes**, running on a **K3s** cluster hosted on **AWS EC2**. It walks through the full lifecycle of a production workload — deployment, configuration, scaling, updating, breaking, and fixing it again.

> 💡 **Why this project matters:** It's not just "kubectl apply and done." It intentionally covers configuration management, secret handling, scaling, rollout strategy, rollback, live troubleshooting, and namespace isolation — the exact muscle memory DevOps engineers use daily.

### ✅ What's covered

| Area | What was done |
|---|---|
| 🖥️ Cluster Setup | K3s installed on Ubuntu EC2, verified nodes & system pods |
| 🚀 Deployment | Nginx deployed with multiple replicas |
| 🌐 Service Exposure | NodePort service for external browser access |
| ⚙️ Configuration | ConfigMap + Secret injected as environment variables |
| 📈 Scaling | Manual scale-up from 2 → 4 replicas |
| 🔄 Rolling Update | Zero-downtime image version upgrade |
| ⏪ Rollback | Reverted a bad rollout to the last stable revision |
| 🧩 Troubleshooting | Simulated & resolved `ImagePullBackOff` |
| 🗂️ Namespace Isolation | Separate `dev-env` namespace with independent resources |

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[🌐 Browser] -->|HTTP Request : 30080| B[AWS EC2 Public IP]
    B --> C[Kubernetes NodePort Service]
    C --> D[Nginx Deployment]
    D --> E1[Nginx Pod 1]
    D --> E2[Nginx Pod 2]
    D --> E3[Nginx Pod 3]
    D --> E4[Nginx Pod 4]

    F[ConfigMap] -.env vars.-> D
    G[Secret] -.env vars.-> D

    style A fill:#61DAFB,color:#000
    style B fill:#FF9900,color:#000
    style C fill:#326CE5,color:#fff
    style D fill:#009639,color:#fff
    style F fill:#FFC61E,color:#000
    style G fill:#E74C3C,color:#fff
```

---

## 🛠️ Tech Stack

- **AWS EC2** — Ubuntu-based virtual machine hosting the cluster
- **K3s** — Lightweight, single-node Kubernetes distribution
- **Kubernetes / kubectl** — Container orchestration & CLI management
- **Nginx** — Containerized web application under test
- **Git & GitHub** — Version control and documentation

---

## 📂 Repository Structure

```text
kubernetes-k3s-aws-lab/
├── manifests/
│   ├── dev-namespace.yaml
│   ├── dev-nginx-deployment.yaml
│   ├── nginx-configmap.yaml
│   ├── nginx-deployment.yaml
│   ├── nginx-secret.yaml
│   └── nginx-service.yaml
├── screenshots/
│   └── screenshot-01.png ... screenshot-N.png
├── .gitignore
└── README.md
```

---

## ✅ Prerequisites

- [x] An AWS account with EC2 access
- [x] An Ubuntu-based EC2 instance
- [x] SSH access to the instance
- [x] K3s installed on the instance
- [x] TCP port **30080** open in the EC2 Security Group

---

## 🚦 Step-by-Step Walkthrough

### 1️⃣ Cluster Setup & Verification

K3s was installed on an Ubuntu EC2 instance to spin up a lightweight, single-node Kubernetes cluster.

```bash
sudo systemctl status k3s --no-pager      # Check K3s service status
sudo kubectl get nodes -o wide            # Verify node readiness
sudo kubectl cluster-info                 # Cluster info
sudo kubectl get pods -n kube-system -o wide  # System pods
```

**Result:** Control-plane node reached `Ready` state, with CoreDNS, Metrics Server, Traefik, ServiceLB, and Local Path Provisioner all running.

---

### 2️⃣ Nginx Deployment

```bash
sudo kubectl apply -f manifests/nginx-deployment.yaml
sudo kubectl get deployment
sudo kubectl get pods -o wide
```

**Result:** Two healthy Nginx pods running, matched via labels & selectors.

---

### 3️⃣ NodePort Service

```bash
sudo kubectl apply -f manifests/nginx-service.yaml
sudo kubectl get service nginx-service
sudo kubectl get endpoints nginx-service
```

| Port Type | Value |
|---|---|
| Service Port | `80` |
| Target Port | `80` |
| NodePort | `30080` |

📡 **Access it at:** `http://EC2-PUBLIC-IP:30080` *(ensure port 30080 is open in the Security Group)*

---

### 4️⃣ ConfigMap

```text
APP_MODE=dev
```

```bash
sudo kubectl apply -f manifests/nginx-configmap.yaml
sudo kubectl describe configmap nginx-config
```

---

### 5️⃣ Kubernetes Secret

```text
APP_USERNAME=admin
APP_PASSWORD=demo123
```

```bash
sudo kubectl apply -f manifests/nginx-secret.yaml
sudo kubectl get secret nginx-secret
sudo kubectl describe secret nginx-secret
```

> ⚠️ **Note:** These are dummy demonstration credentials only. No real credentials are stored in this repository.

---

### 6️⃣ Environment Variable Injection

```bash
sudo kubectl apply -f manifests/nginx-deployment.yaml
sudo kubectl rollout status deployment/nginx-deployment

POD_NAME=$(sudo kubectl get pods -l app=nginx -o jsonpath='{.items[0].metadata.name}')

sudo kubectl exec "$POD_NAME" -- sh -c \
  'echo "APP_MODE=$APP_MODE"; echo "APP_USERNAME=$APP_USERNAME"; echo "APP_PASSWORD=$APP_PASSWORD"'
```

**Expected output:**
```text
APP_MODE=dev
APP_USERNAME=admin
APP_PASSWORD=demo123
```

---

### 7️⃣ Application Scaling (2 → 4 replicas)

```bash
sudo kubectl scale deployment nginx-deployment --replicas=4
sudo kubectl get deployment nginx-deployment
sudo kubectl get pods -l app=nginx -o wide
```

**Result:** Deployment scaled cleanly to four healthy pods.

---

### 8️⃣ Rolling Update

Upgraded image from `nginx:1.27-alpine` → `nginx:1.28-alpine`:

```bash
sudo kubectl set image deployment/nginx-deployment nginx-container=nginx:1.28-alpine
sudo kubectl rollout status deployment/nginx-deployment
sudo kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

**Result:** Kubernetes replaced pods gradually with zero downtime.

---

### 9️⃣ Deployment Rollback

```bash
sudo kubectl rollout history deployment/nginx-deployment
sudo kubectl rollout undo deployment/nginx-deployment
sudo kubectl rollout status deployment/nginx-deployment
sudo kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

**Result:** Successfully reverted to the previous stable image revision.

---

### 🔟 Troubleshooting `ImagePullBackOff`

An invalid image tag was intentionally deployed to simulate a real failure:

```bash
sudo kubectl set image deployment/nginx-deployment nginx-container=nginx:wrong-version
```

**Observed pod states:**
```text
ErrImagePull
ImagePullBackOff
```

**Diagnosis:**
```bash
sudo kubectl describe pod <BROKEN-POD-NAME>
sudo kubectl logs <BROKEN-POD-NAME>
```

Pod events confirmed the image couldn't be pulled; no application logs existed since the container never started.

**Fix:**
```bash
sudo kubectl set image deployment/nginx-deployment nginx-container=nginx:1.27-alpine
sudo kubectl rollout status deployment/nginx-deployment
sudo kubectl get pods -l app=nginx -o wide
```

**Result:** ✅ All four pods returned to `Running` state.

---

### 1️⃣1️⃣ Namespace Isolation

```bash
sudo kubectl apply -f manifests/dev-namespace.yaml
sudo kubectl get namespace dev-env --show-labels
sudo kubectl apply -f manifests/dev-nginx-deployment.yaml

sudo kubectl get deployment,pods -n default
sudo kubectl get deployment,pods -n dev-env
sudo kubectl get deployment,pods -A
```

**Result:** The original 4-replica deployment stayed isolated in `default`, while a separate 2-replica deployment ran independently in `dev-env` — proving clean namespace-level resource isolation.

---

## 📸 Screenshots

All execution evidence is available in the [`./screenshots`](./screenshots) directory, covering:

- 🖥️ K3s installation & service status
- ☸️ Node & cluster verification
- 📦 System pods
- 🚀 Nginx deployment & running pods
- 🌐 NodePort service verification + browser access
- ⚙️ ConfigMap & Secret verification
- 🔐 Environment variable injection
- 📈 Scaling (2 → 4 replicas)
- 🔄 Rolling update & rollback
- ❌ `ErrImagePull` / `ImagePullBackOff`
- 🔍 Pod description & log troubleshooting
- ✅ Recovery with valid image
- 🗂️ Namespace isolation

> Screenshots preserved in execution order from the original assignment report.

---

## 🔒 Security Notes

- 🚫 No AWS access keys included
- 🚫 No SSH private keys included
- 🔑 Secret contains **dummy credentials only**
- 🛡️ Real credentials should never be committed to source control
- 📁 Private keys & env files excluded via `.gitignore`
- 🌐 NodePort access controlled via AWS Security Group inbound rules

---

## 🎓 Key Learnings

- ⚡ Running a lightweight Kubernetes cluster on AWS EC2 with K3s
- 📦 Managing Deployments, Pods, and Services
- 🌐 Exposing applications externally with NodePort
- ⚙️ Managing configuration via ConfigMaps
- 🔐 Injecting Secrets securely into containers
- 📈 Scaling workloads on demand
- 🔄 Performing zero-downtime rolling updates and safe rollbacks
- 🧩 Diagnosing and recovering from image pull failures
- 🗂️ Isolating resources through namespaces

---

## 👤 Author

**MD. EBNUL AHSAN**
🔗 [github.com/EbnulAhsan](https://github.com/EbnulAhsan)

*This repository documents a hands-on Kubernetes application deployment and management lab, built as part of ongoing DevOps portfolio work.*

---

<div align="center">


### 🚀 By  Md Ebnul Ahsan

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
