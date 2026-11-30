# Two-Tier Flask Application Deployment Using Docker and Kubernetes

## Project Overview

This project demonstrates the deployment of a **Two-Tier Flask Application with MySQL** using Docker and Kubernetes. The application allows users to submit messages, which are stored in a MySQL database and displayed on the web interface.

The project covers containerization, multi-container application deployment, Kubernetes orchestration, and Amazon EKS deployment.

## Architecture Diagram

![Two-Tier Flask Application Architecture](two-tier-architecture.png)

## Technologies Used

- Cloud Platform: AWS
- Containerization: Docker, Docker Compose
- Container Orchestration: Kubernetes, Amazon EKS
- Application: Python, Flask
- Database: MySQL
- Package Management: Helm
- Version Control: Git, GitHub

## Project Structure

```text
two-tier-flask-app/
│
├── eks-manifests/       # Amazon EKS deployment manifests
├── k8s/                 # Kubernetes deployment manifests
├── examples/
│   └── helm/
│       └── node-app/    # Helm chart example
├── templates/           # Flask HTML templates
├── tests/               # Application tests
│
├── app.py               # Flask application
├── Dockerfile           # Docker build configuration
├── Dockerfile-multistage
├── docker-compose.yml   # Multi-container application setup
├── requirements.txt
└── README.md
```

## Implementation Workflow

1. **Application Development:** Developed a Flask application integrated with a MySQL database.
2. **Containerization:** Created Docker images for the Flask application and configured MySQL using Docker Compose.
3. **Local Deployment:** Deployed the application locally and verified database connectivity.
4. **Kubernetes Deployment:** Created Kubernetes manifests for application and database deployment.
5. **Amazon EKS Deployment:** Prepared Kubernetes manifests for deploying the application on Amazon EKS.
6. **Helm Examples:** Added a sample Helm chart to demonstrate Kubernetes application packaging and deployment.

## Key Features

- Two-tier architecture using Flask and MySQL.
- Docker-based application containerization.
- Multi-container deployment using Docker Compose.
- Kubernetes deployment manifests.
- Amazon EKS deployment configuration.
- Sample Helm chart for learning Helm-based deployments.

## Project Outcome

Successfully developed and containerized a two-tier Flask application with MySQL and prepared Kubernetes configurations for deployment on Amazon EKS. The repository also includes a Helm chart example to demonstrate Kubernetes package management.

