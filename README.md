# Application Repository

## 1. Overview

This repository contains the application source code and Docker configuration.

The application is containerized using Docker and deployed to Kubernetes through ArgoCD.

## 2. Technologies Used

- Docker
- Kubernetes
- GitHub Actions
- Docker Hub
- ArgoCD

## 3. Repository Structure

```text
application-repo/
├── src/
├── Dockerfile
├── .dockerignore
├── README.md
└── .github/
    └── workflows/
        └── build-push.yml
```

## 4. Docker Build

Build the Docker image:

```bash
docker build -t vignesh195/YOUR_IMAGE_NAME:latest .
```

## 5. Run Application Locally

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT YOUR_DOCKERHUB_USERNAME/YOUR_IMAGE_NAME:latest
```

Replace the ports with the application's actual ports.

## 6. CI/CD Workflow

GitHub Actions is used to automate the Docker image build and push process.

Workflow:

1. Developer pushes application code to GitHub.
2. GitHub Actions workflow gets triggered.
3. Docker image is built.
4. Image is pushed to Docker Hub.
5. The new image tag can be promoted through the GitOps repository.

## 7. Deployment

The Kubernetes deployment configuration is maintained separately in the GitOps repository.

**GitOps Repository:** https://github.com/vigneshravi2396/devops-task-gitops.git 
