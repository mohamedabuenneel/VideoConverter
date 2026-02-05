# DevOps Project: Video Converter Microservices
Converting MP4 videos to MP3 in a microservices architecture with production-ready deployment.

## Architecture

<p align="center">
  <img src="./Project documentation/ProjectArchitecture.png" width="600" title="Architecture" alt="Architecture">
</p>

## Deploying the Application on AWS EKS

### Introduction

This project demonstrates the deployment of a Python-based **microservices application** on AWS Elastic Kubernetes Service (EKS). The system consists of four main microservices: `auth-server`, `converter-module`, `database-server` (PostgreSQL and MongoDB), and `notification-server`.

### Prerequisites

Ensure the following are installed and configured:

1. AWS Account  
2. Helm (Kubernetes package manager)  
3. Python >= 3.10  
4. AWS CLI  
5. kubectl  
6. PostgreSQL and MongoDB

### High-Level Deployment Steps

1. **Database Setup:** Create PostgreSQL and MongoDB databases.  
2. **Message Queue:** Deploy RabbitMQ for asynchronous communication between services.  
3. **Create Queues:** RabbitMQ queues `mp3` and `video` must be created before running the converter module.  
4. **Deploy Microservices:**
   - `auth-server`  
   - `gateway-server`  
   - `converter-module`  
   - `notification-server`  
5. **Verify Deployment:** Run `kubectl get all` to confirm all services are running.  
6. **Destroy Infrastructure:** Delete node groups and EKS cluster when finished.

### Low-Level Deployment Steps

#### Cluster Creation

1. Log in to AWS Console and create IAM roles (`eksCluster` and `AmazonEKSNodeRole`).  
2. Create an EKS cluster and configure networking and node groups.  
3. Enable necessary add-ons (e.g., EBS CSI) for persistent storage.  

#### Deploying the Microservices

1. Clone this repository locally.  
2. Set your EKS cluster context:

