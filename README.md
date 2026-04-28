
# inet4031-testlab13
=======
# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

This application is a simple ticket dashboard system that allows users to view and manage support tickets stored in a database. In Lab 12, it ran using Docker Compose with three containers (Apache, Flask, and MariaDB). In this lab, the application was migrated into a Kubernetes (k3s) cluster where each component runs as a Deployment and is managed automatically using Kubernetes’ desired-state model. Users interact with the web dashboard through a browser, which communicates with the Flask API and MariaDB backend.

# Prerequisites

Before running this application, the following must be installed and configured on the VM:
- Docker Engine
- Docker Compose (for Lab 12 reference)
- Kubernetes (k3s installed via Lab 13 script)
- kubectl configured with cluster access
- Docker Hub account for pushing images
- Ubuntu VM with at least 3–4GB free disk space

# Getting Started

To deploy the application from a fresh clone, run:

git clone https://github.com/Programming-Mellow/inet4031-testlab13.git
cd inet4031-testlab13

Stop any running containers:
docker compose down

Clean up Docker resources:
docker system prune -f
docker image prune -a -f

Install k3s:
curl -sfL https://get.k3s.io | sh -

Configure kubectl:
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc

Create namespace and secrets:
kubectl create namespace ticket-app
bash create-secret.sh

Build and push images:
docker build -t YOUR_USERNAME/flask-app:latest ./app
docker build -t YOUR_USERNAME/apache-web:latest ./apache
docker login
docker push YOUR_USERNAME/flask-app:latest
docker push YOUR_USERNAME/apache-web:latest

Deploy application:
kubectl apply -f k8s/

Verify deployment:
kubectl get pods -n ticket-app
kubectl get services -n ticket-app

# Configuration

This project uses environment variables from Lab 12 to configure the database connection. These include DB_ROOT_PASSWORD, DB_PASSWORD, DB_USER, DB_NAME, and DB_HOST. In Kubernetes, these values are stored in a Secret named db-credentials instead of a .env file. The Secret is injected into both the Flask and MariaDB pods as environment variables to maintain secure configuration and compatibility between Docker Compose and Kubernetes.

# Verification

To verify the system is working correctly, run:

chmod +x check-lab13.sh
./check-lab13.sh

A successful run confirms:
- k3s is installed and node is Ready
- Namespace ticket-app exists
- Secrets are created correctly
- All Deployments and Pods are running
- PVC is Bound
- Flask health endpoint is working on port 30080

# Feedback (Optional)

This lab was a helpful introduction to Kubernetes and how it differs from Docker Compose. The most useful part was seeing Kubernetes automatically recover failed pods without manual intervention, which demonstrated the concept of desired state clearly. The transition was challenging at first due to YAML configuration and debugging issues like image pulling and storage, but it improved understanding of production-style container orchestration systems.

