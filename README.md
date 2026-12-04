
# 🚀 Architecture GitOps End-to-End sur AWS EKS (Terraform, GitHub Actions & Argo CD)

Ce projet présente la mise en place complète d'une chaîne **CI/CD et GitOps** moderne déployant une application web conteneurisée en haute disponibilité sur un cluster Kubernetes managé (**AWS EKS**).

---

## 🏗️ Architecture du Projet

```text
[Développeur] ──(git push)──▶ [GitHub Repo]
                                   │
                                   ▼
                          [GitHub Actions (CI)]
                           ├── Build Image Docker
                           └── Push vers GHCR (ghcr.io)
                                   │
                                   ▼
                       [Argo CD sur AWS EKS (CD)]
                        ├── Détection des changements (k8s/)
                        ├── Synchronisation automatique (Self-Heal)
                        └── Déploiement sur Pods (Nginx) ──▶ [AWS Load Balancer]
```

### Stack Technique utilisée :
* **Infrastructure as Code (IaC) :** Terraform (Modules officiels AWS VPC & EKS)
* **Cloud Provider :** Amazon Web Services (AWS EKS, VPC, Subnets privés/publics, NAT Gateway, ELB/NLB)
* **Conteneurisation :** Docker (`nginx:alpine`) & GitHub Container Registry (`ghcr.io`)
* **Intégration Continue (CI) :** GitHub Actions
* **Déploiement Continu (CD / GitOps) :** Argo CD
* **Orchestration :** Kubernetes (`Deployment`, `Service`, Haute Disponibilité avec 2 répliques)

---

## 🛠️ Étapes de Réalisation

### 1. Provisionnement de l'Infrastructure Cloud avec Terraform
Déploiement d'une infrastructure réseau isolée et d'un cluster Kubernetes sur AWS (`ca-central-1` - Montréal) :
* Création d'un **VPC** avec sous-réseaux publics et privés sur deux zones de disponibilité (`ca-central-1a`, `ca-central-1b`) et une passerelle NAT.
* Déploiement d'un cluster **AWS EKS** (v1.33) avec groupes de nœuds managés (`t3.small`) et configuration des permissions IAM/RBAC (`enable_cluster_creator_admin_permissions`).

```bash
cd terraform/
terraform init
terraform apply -auto-approve
aws eks update-kubeconfig --region ca-central-1 --name maurel-eks-cluster
```

### 2. Conteneurisation & Pipeline CI avec GitHub Actions
* Création d'une image Docker légère basée sur `nginx:alpine`.
* Configuration d'un workflow automatisé (`.github/workflows/ci.yml`) déclenché à chaque `push` sur la branche `main` :
  * Authentification sécurisée via `GITHUB_TOKEN`.
  * Build et publication automatique de l'image sur **GitHub Container Registry** (`ghcr.io/rapcodeurs/maurel-gitops-app:latest`).

### 3. Déploiement Continu GitOps avec Argo CD
* Installation d'**Argo CD** dans un namespace dédié (`argocd`) sur le cluster AWS EKS.
* Configuration d'une application Argo CD pointant vers le dossier `k8s/` du dépôt GitHub avec politiques **Auto-Sync** et **Self-Heal** activées :
  * **Deployment :** Déploiement de 2 répliques de l'application pour assurer la haute disponibilité.
  * **Service (`LoadBalancer`) :** Exposition externe automatique de l'application via un Load Balancer AWS.

### 4. Gestion FinOps & Nettoyage
Destruction propre de l'ensemble des ressources cloud via Terraform après validation afin d'optimiser les coûts :
```bash
terraform destroy -auto-approve
```

---

## 📁 Structure du Dépôt

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml          # Pipeline CI GitHub Actions (Build & Push Docker)
├── k8s/
│   └── deployment.yaml     # Manifestes Kubernetes (Deployment + Service LoadBalancer)
├── Dockerfile              # Recette de construction de l'image Nginx
├── index.html              # Page web de l'application
└── README.md               # Documentation du projet
```

---

## 👨‍💻 Auteur
**Maurel** — Ingénieur DevOps / Intégrateur Infonuagique
