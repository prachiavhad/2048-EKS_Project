# 2048 Game Deployment using Docker & Kubernetes

A containerization and Kubernetes deployment project that demonstrates how to build a Docker image and deploy a web application on a local Kubernetes cluster using Minikube.

This project uses the classic 2048 game application to explore Docker, Kubernetes Deployments, Pods, Namespaces, and Services.

The application is containerized using Docker and deployed on Minikube with five replicas. A Kubernetes NodePort Service is used to expose the application and make it accessible through a web browser.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Application Screenshots](#application-screenshots)
- [Prerequisites](#prerequisites)
- [Deployment Steps](#deployment-steps)
- [Docker Configuration](#docker-configuration)
- [Kubernetes Configuration](#kubernetes-configuration)
- [Accessing the Application](#accessing-the-application)
- [Verification](#verification)
- [Useful Kubernetes Commands](#useful-kubernetes-commands)
- [Troubleshooting](#troubleshooting)
- [AWS EKS Reference Configuration](#aws-eks-reference-configuration)
- [Key Learnings](#key-learnings)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

---

## Project Overview

The objective of this project is to understand how a web application can be containerized and deployed using Kubernetes.

The 2048 game application is used as the sample application.

The deployment process includes:

1. Obtaining the 2048 application source code.
2. Building a Docker image using a Dockerfile.
3. Loading the Docker image into Minikube.
4. Creating a Kubernetes Namespace.
5. Deploying the application using a Kubernetes Deployment.
6. Running five replicas of the application.
7. Exposing the application using a NodePort Service.
8. Accessing the deployed application through a web browser.

The project demonstrates the basic workflow of deploying and managing containerized applications using Kubernetes.

## Project Objectives

- Understand Docker containerization.
- Build and manage Docker images.
- Understand Kubernetes architecture and resources.
- Create Kubernetes Namespaces.
- Deploy applications using Kubernetes Deployments.
- Manage multiple application replicas.
- Expose applications using NodePort Services.
- Deploy and test applications on a local Minikube cluster.
- Understand the architecture of deploying applications on AWS EKS.

---

## Architecture

### 1. Application Deployment Architecture

This diagram illustrates the overall deployment architecture, from the application source code to the running application inside the Kubernetes cluster.

![Application Deployment Architecture](<screenshots/Application Deployment Architecture.png>)

### 2. Docker Build and Kubernetes Deployment Workflow

This diagram explains the Docker image creation and Kubernetes deployment workflow.

It covers building the application image, loading it into Minikube, deploying Kubernetes resources, and exposing the application through a Service.

![Docker Build and Kubernetes Deployment Workflow](<screenshots/Docker Build & Kubernetes Deployment Workflow.png>)

### 3. AWS EKS Architecture Reference

This diagram illustrates the intended cloud deployment architecture using Amazon EKS, Kubernetes workloads, AWS Load Balancer Controller, and an Application Load Balancer.

This is an architectural reference. The deployment verified in this project is on local Minikube.

![AWS EKS Architecture](<screenshots/AWS EKS Architecture.png>)

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Docker | Containerizing the 2048 application |
| Kubernetes | Container orchestration |
| Minikube | Running a local Kubernetes cluster |
| kubectl | Managing Kubernetes resources |
| Node.js | Application build environment |
| Webpack | Building the frontend application |
| YAML | Defining Kubernetes resources |
| Git | Version control |
| GitHub | Hosting project source code |

---

## Project Structure

```text
2048-EKS_Project/
│
├── app/
│   ├── assets/
│   │   └── images/
│   ├── kustomize/
│   │   ├── resources/
│   │   │   ├── deployment.yaml
│   │   │   ├── namespace.yaml
│   │   │   └── service.yaml
│   │   └── kustomization.yaml
│   ├── src/
│   │   └── index.js
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   ├── webpack.config.js
│   ├── knative-service.yaml
│   └── README.md
│
├── k8s/
│   ├── 2048-local.yaml
│   └── 2048_full.yaml
│
├── screenshots/
│   ├── 01-2048-application.png
│   ├── 02-docker-image.png
│   ├── 03-kubernetes-pods.png
│   ├── 04-kubernetes-deployment.png
│   ├── 05-kubernetes-service.png
│   ├── Application Deployment Architecture.png
│   ├── Docker Build & Kubernetes Deployment Workflow.png
│   └── AWS EKS Architecture.png
│
└── README.md
```

### Important Files

- `app/Dockerfile` – Contains instructions for building the Docker image.
- `k8s/2048-local.yaml` – Kubernetes manifest used for the local Minikube deployment.
- `k8s/2048_full.yaml` – AWS EKS and ALB Ingress reference manifest.
- `screenshots/` – Contains deployment screenshots and architecture diagrams.

---

## Application Screenshots

### 1. 2048 Application Running

The application was successfully deployed on Minikube and accessed through the Kubernetes Service.

![2048 Application](screenshots/01-2048-application.png)

### 2. Docker Image

The Docker image was successfully built with the following configuration:

- Image Name: `2048-game`
- Tag: `v1`

![Docker Image](screenshots/02-docker-image.png)

### 3. Kubernetes Pods

Five application Pods were successfully created and reached the Running state.

All five Pods showed `1/1` containers ready with zero restarts in the captured output.

![Kubernetes Pods](screenshots/03-kubernetes-pods.png)

### 4. Kubernetes Deployment

The Deployment successfully maintained five application replicas.

- Desired Replicas: 5
- Ready Replicas: 5
- Available Replicas: 5

![Kubernetes Deployment](screenshots/04-kubernetes-deployment.png)

### 5. Kubernetes Service

The application was exposed using a NodePort Service.

| Configuration | Value |
|---|---|
| Service Name | service-2048 |
| Service Type | NodePort |
| Service Port | 80 |
| Target Port | 8080 |
| NodePort | 30535 |

![Kubernetes Service](screenshots/05-kubernetes-service.png)

---

## Prerequisites

Install the following tools before starting:

- Docker Desktop
- Minikube
- kubectl
- Git

Verify the installations:

```bash
docker --version
kubectl version --client
minikube version
git --version
```

---

## Deployment Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/prachiavhad/2048-EKS_Project.git
```

Navigate into the project:

```bash
cd 2048-EKS_Project
```

### Step 2: Start Minikube

Start the local Kubernetes cluster using Docker as the driver.

```bash
minikube start --driver=docker
```

Verify the cluster:

```bash
kubectl get nodes
```

The Minikube node should show `Ready`.

### Step 3: Build the Docker Image

Build the application image from the Dockerfile inside the `app` directory.

```bash
docker build -t 2048-game:v1 ./app
```

Verify the image:

```bash
docker images
```

### Step 4: Load the Docker Image into Minikube

Load the locally built image into Minikube.

```bash
minikube image load 2048-game:v1
```

Verify the image:

```bash
minikube image ls
```

### Step 5: Deploy the Kubernetes Resources

Apply the local Kubernetes manifest.

```bash
kubectl apply -f k8s/2048-local.yaml
```

This creates:

- Namespace: `game-2048`
- Deployment: `deployment-2048`
- Service: `service-2048`

Verify the resources:

```bash
kubectl get all -n game-2048
```

---

## Docker Configuration

The application is containerized using a multi-stage Dockerfile.

The Dockerfile uses:

- Node.js 16 Slim as the build environment.
- Webpack to generate the frontend build.
- A second Node.js 16 Slim image to serve the generated static files.
- `http-server` to serve the application on port 8080.

### Build the Docker Image

```bash
docker build -t 2048-game:v1 ./app
```

### Verify the Docker Image

```bash
docker images
```

The resulting image is named:

```text
2048-game:v1
```

---

## Kubernetes Configuration

The local deployment configuration is defined in:

`k8s/2048-local.yaml`

It contains three Kubernetes resources.

### 1. Namespace

The application runs inside a dedicated Namespace:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: game-2048
```

### 2. Deployment

The Deployment manages five replicas of the application.

```yaml
replicas: 5
```

Container configuration:

```yaml
containers:
  - name: app-2048
    image: 2048-game:v1
    imagePullPolicy: Never
    ports:
      - containerPort: 8080
```

The `Never` image pull policy is used because the image is already loaded into the local Minikube environment.

### 3. Service

The application is exposed through a NodePort Service.

```yaml
type: NodePort
```

Port configuration:

```yaml
ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

The Service receives traffic on port 80 and forwards it to the application container on port 8080.

---

## Accessing the Application

After deploying the Kubernetes resources, execute:

```bash
minikube service service-2048 -n game-2048
```

This command opens the application using the Minikube Service URL.

The 2048 game should now be accessible in your browser.

---

## Verification

Use these commands to verify the deployment.

### Check Kubernetes Nodes

```bash
kubectl get nodes
```

### Check Application Pods

```bash
kubectl get pods -n game-2048
```

### Check Deployment

```bash
kubectl get deployment -n game-2048
```

### Check Service

```bash
kubectl get svc -n game-2048
```

### Check All Resources

```bash
kubectl get all -n game-2048
```

### Inspect Deployment Details

```bash
kubectl describe deployment deployment-2048 -n game-2048
```

---

## Useful Kubernetes Commands

| Command | Description |
|---|---|
| `minikube status` | Check Minikube status |
| `minikube start` | Start Minikube |
| `minikube stop` | Stop Minikube |
| `kubectl get nodes` | List Kubernetes nodes |
| `kubectl get pods -n game-2048` | List application Pods |
| `kubectl get deployments -n game-2048` | List Deployments |
| `kubectl get svc -n game-2048` | List Services |
| `kubectl get all -n game-2048` | List all application resources |
| `kubectl logs <pod-name> -n game-2048` | View Pod logs |
| `kubectl describe pod <pod-name> -n game-2048` | Inspect Pod details |
| `kubectl delete -f k8s/2048-local.yaml` | Delete deployed resources |

---

## Troubleshooting

### ImagePullBackOff

If Kubernetes cannot find the application image, load it into Minikube again:

```bash
minikube image load 2048-game:v1
```

Verify that the image name in the manifest matches the loaded image.

### Pods Not Running

Check Pod status:

```bash
kubectl get pods -n game-2048
```

Inspect the Pod:

```bash
kubectl describe pod <pod-name> -n game-2048
```

View application logs:

```bash
kubectl logs <pod-name> -n game-2048
```

### Application Not Accessible

Verify the Service:

```bash
kubectl get svc -n game-2048
```

Access it again:

```bash
minikube service service-2048 -n game-2048
```

### Minikube Not Running

Check Minikube:

```bash
minikube status
```

Start it:

```bash
minikube start --driver=docker
```

---

## AWS EKS Reference Configuration

The repository also contains:

`k8s/2048_full.yaml`

This file provides a reference for deploying the application on Amazon EKS.

The reference configuration demonstrates:

- Amazon EKS.
- Kubernetes Deployment.
- Kubernetes Service.
- Kubernetes Ingress.
- AWS Load Balancer Controller.
- AWS Application Load Balancer.

**Note:** The AWS EKS configuration is included for architectural reference only. The successful deployment documented in this project was performed on local Minikube, not Amazon EKS.

Before using the EKS manifest, configure an accessible container image, correct application ports, EKS IAM permissions, OIDC integration, AWS Load Balancer Controller, and the required AWS networking resources.

---

## Key Learnings

Through this project, I gained practical experience in:

- Containerizing a web application using Docker.
- Building and managing Docker images.
- Understanding multi-stage Docker builds.
- Running a local Kubernetes cluster using Minikube.
- Creating Kubernetes Namespaces.
- Deploying applications using Kubernetes Deployments.
- Managing multiple replicas.
- Exposing applications using NodePort Services.
- Writing and applying Kubernetes YAML manifests.
- Verifying and troubleshooting Kubernetes resources.
- Understanding the architecture of Amazon EKS and AWS Load Balancer integration.

---

## Acknowledgements

The 2048 sample application source code is based on the DigitalOcean Kubernetes sample applications repository.

Source: https://github.com/digitalocean/kubernetes-sample-apps

The application source includes its original license. Refer to `app/LICENSE` for details.

---

## Author

**Prachi Avhad**

GitHub: https://github.com/prachiavhad

Project Repository: https://github.com/prachiavhad/2048-EKS_Project

---

**Project Status:** Successfully deployed and verified on a local Minikube Kubernetes cluster.
