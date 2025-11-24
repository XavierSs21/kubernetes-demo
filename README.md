# Kubernetes Demo API

A simple Node.js Express API demonstrating containerization with Docker and orchestration with Kubernetes.

## Overview

This project showcases a basic REST API deployed using Docker containers and managed with Kubernetes. It includes health check endpoints and demonstrates pod management with multiple replicas.

## Features

- Express.js REST API
- Docker containerization
- Kubernetes deployment with 2 replicas
- Health check and readiness probes
- NodePort service for external access

## Prerequisites

- Node.js 18 or higher
- Docker
- kubectl
- Minikube (for local deployment)

## Local Development

Install dependencies:
```bash
npm install
```

Run the application:
```bash
npm start
```

The API will be available at http://localhost:3000

## Docker

Build and run with Docker Compose:
```bash
docker-compose up --build
```

Build and push to Docker Hub:
```bash
docker build -t javiboss/kubernetes-demo-api:latest .
docker push javiboss/kubernetes-demo-api:latest
```

## Kubernetes Deployment

Start Minikube:
```bash
minikube start
```

Deploy to Kubernetes:
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Or use the deployment script:
```bash
chmod +x deploy.sh
./deploy.sh
```

Check deployment status:
```bash
kubectl get pods
kubectl get services
```

Access the service:
```bash
minikube service kubernetes-demo-api-service
```

## API Endpoints

- `GET /` - Returns service information including pod name and timestamp
- `GET /healthz` - Liveness probe endpoint
- `GET /readyz` - Readiness probe endpoint

## Project Structure
```
.
├── index.js                    # Express application
├── package.json                # Node.js dependencies
├── Dockerfile                  # Docker image configuration
├── docker-compose.yaml         # Docker Compose setup
├── deploy.sh                   # Deployment automation script
└── k8s/
    ├── deployment.yaml         # Kubernetes Deployment manifest
    └── service.yaml            # Kubernetes Service manifest
```
