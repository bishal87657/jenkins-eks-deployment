 🚀 Jenkins CI/CD Pipeline for Flask Application Deployment on Amazon EKS

## 📌 Project Overview

This project demonstrates an end-to-end CI/CD pipeline for deploying a Python Flask application on Amazon Elastic Kubernetes Service (EKS) using Jenkins, Docker, Amazon Elastic Container Registry (ECR), and Kubernetes.

The pipeline automates the entire deployment process by building a Docker image, pushing it to Amazon ECR, and deploying the latest version of the application to an Amazon EKS cluster.

---

## 🏗️ Architecture

```
GitHub
   │
   ▼
Jenkins Pipeline
   │
   ▼
Build Docker Image
   │
   ▼
Push Image to Amazon ECR
   │
   ▼
Deploy to Amazon EKS
   │
   ▼
Kubernetes Deployment
   │
   ▼
LoadBalancer Service
   │
   ▼
Flask Web Application
```

---

## 🛠️ Technologies Used

- Amazon EC2
- Jenkins
- Docker
- Amazon Elastic Container Registry (ECR)
- Amazon Elastic Kubernetes Service (EKS)
- Kubernetes
- Python
- Flask
- Git & GitHub
- AWS CLI
- kubectl

---

## 📂 Project Structure

```
jenkins-eks-deployment/
│── app.py
│── requirements.txt
│── Dockerfile
│── Jenkinsfile
│── deployment.yaml
│── service.yaml
└── README.md
```

---

## ⚙️ Prerequisites

Before running this project, ensure you have:

- AWS Account
- IAM User with ECR and EKS permissions
- Amazon EC2 Instance
- Jenkins Installed
- Docker Installed
- AWS CLI Configured
- kubectl Installed
- Amazon EKS Cluster
- Amazon ECR Repository

---

## 🚀 CI/CD Workflow

1. Developer pushes code to GitHub.
2. Jenkins pulls the latest source code.
3. Docker builds the application image.
4. Jenkins pushes the image to Amazon ECR.
5. Jenkins deploys the latest image to Amazon EKS.
6. Kubernetes updates the running pods.
7. The application becomes available through an AWS LoadBalancer.

---

## 🐳 Build Docker Image

```bash
docker build -t hello-app .
```

---

## 📤 Push Docker Image to Amazon ECR

```bash
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-2.amazonaws.com

docker tag hello-app:latest <ACCOUNT_ID>.dkr.ecr.us-east-2.amazonaws.com/hello-app:latest

docker push <ACCOUNT_ID>.dkr.ecr.us-east-2.amazonaws.com/hello-app:latest
```

---

## ☸️ Deploy Application to Amazon EKS

```bash
kubectl apply -f deployment.yaml

kubectl apply -f service.yaml
```

---

## 🔍 Verify Deployment

```bash
kubectl get deployments

kubectl get pods

kubectl get svc
```

Expected Output

```
Deployment: Available

Pods:
1/1 Running

Service:
LoadBalancer
```

---

## 📊 Project Features

- Automated CI/CD Pipeline
- Docker Containerization
- Amazon ECR Integration
- Amazon EKS Deployment
- Kubernetes Orchestration
- Jenkins Automation
- High Availability with Replica Pods
- LoadBalancer Service for External Access

## 📚 Learning Outcomes

Through this project, I learned how to:

- Configure Jenkins for CI/CD automation.
- Build Docker images for Python applications.
- Push Docker images to Amazon ECR.
- Deploy applications on Amazon EKS.
- Manage Kubernetes Deployments and Services.
- Automate deployments using Jenkins Pipelines.
- Troubleshoot Docker and Kubernetes deployment issues.


👨‍💻 Author

**Bishal Behera**

B.Tech – Computer Science & Engineering

Silicon University

GitHub: https://github.com/bishal876
