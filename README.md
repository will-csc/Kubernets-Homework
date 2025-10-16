# Kubernetes Deployment Project – Web Solutions

## Overview
This project demonstrates the deployment of a simple web infrastructure using **Kubernetes**. The goal is to simulate a real-world scenario for **Web Solutions**, highlighting how container orchestration can solve deployment and scalability problems.

## Project Working:
![WhatsApp Image 2025-10-16 at 10 01 09_1a2b80c2](https://github.com/user-attachments/assets/76552db1-08cb-4b55-9ce3-a0c32273f98e)

## Project Requirements:
![WhatsApp Image 2025-10-16 at 10 06 20_b4d89dd3](https://github.com/user-attachments/assets/aee2a4a0-9da5-40df-9398-4985a7928af7)

The project features:
- **Nginx** running on port `8080`
- **Apache HTTP Server** running on port `8081`
- Persistent storage configuration using **PersistentVolume (PV)** and **PersistentVolumeClaim (PVC)**

## Problem Statement
Web Solutions faced challenges with managing multiple web servers, scaling applications, and handling persistent storage. Using Kubernetes, we can automate deployment, ensure high availability, and simplify scaling.

## Solution
The solution consists of:
1. Deploying Nginx and Apache as separate **Pods**.
2. Exposing them via **Services** on different ports.
3. Creating a **PersistentVolume** and **PersistentVolumeClaim** to manage storage for Apache.
4. Using **Deployments** to manage container replicas and maintain availability.

## Getting Started

### Prerequisites
- Kubernetes cluster (minikube, kind, or any cloud provider)
- kubectl installed
- Docker (if building images locally)

### Deployment Steps
1. Apply the PersistentVolume YAML:
   ```bash
   kubectl apply -f httpd-pvc.yaml
   ```
2. Apply the PersistentVolumeClaim YAML:
   ```bash
   kubectl apply -f httpd-pv.yaml
   ```
3. Deploy the Nginx and Apache Deployments:
   ```bash
   kubectl apply -f nginx-deployment.yaml
   kubectl apply -f apache-deployment.yaml
   ```
4. Expose the services:
   ```bash
   kubectl apply -f nginx-service.yaml
   kubectl apply -f apache-service.yaml
   ```
5. Verify the pods are running:
   ```bash
   kubectl get pods
   ```
6. Access the applications in your browser:
- Nginx: http://127.0.0.1:8080
- Apache: http://127.0.0.1:8081
