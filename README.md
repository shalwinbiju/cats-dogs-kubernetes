# Cats vs Dogs – Docker & Kubernetes

A simple interactive Cats vs Dogs voting web application deployed using Docker and Kubernetes to demonstrate container orchestration, scalability, resource management and rolling updates.

## Technologies Used

- HTML, CSS and JavaScript
- Nginx
- Docker
- Kubernetes
- Docker Desktop
- Git and GitHub

## Features

- Interactive Cats vs Dogs voting interface
- Kubernetes Deployment with two replicas
- NodePort Service for application accessibility
- CPU and memory requests and limits
- Horizontal scaling from two to four replicas
- Rolling updates from v1 to v2
- Deployment verification and rollback support

## Docker Image Build

```bash
docker build -t cats-dogs:v1 .
```

## Kubernetes Deployment

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## Access the Application

http://localhost:30085

## Scale the Application

```bash
kubectl scale deployment cats-dogs-deployment --replicas=4
```

## Rolling Update

After modifying the application:

```bash
docker build -t cats-dogs:v2 .
kubectl set image deployment/cats-dogs-deployment cats-dogs=cats-dogs:v2
kubectl rollout status deployment/cats-dogs-deployment
```

## Verify Deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

## Author

Shalwin Biju

MCA – CHRIST (Deemed to be University)