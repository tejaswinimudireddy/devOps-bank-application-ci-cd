# DevOps Bank Application – End-to-End CI/CD Pipeline

## Project Overview

This project demonstrates an end-to-end DevOps workflow for building and deploying a Bank Application using automation and containerization tools.

The project integrates Jenkins, Maven, Docker, Ansible, and Kubernetes to automate application building, image creation, and deployment.

## Technologies Used

- **Cloud Platform:** AWS EC2
- **CI/CD:** Jenkins
- **Build Tool:** Maven
- **Application Server:** Apache Tomcat
- **Containerization:** Docker
- **Configuration Management:** Ansible
- **Container Orchestration:** Kubernetes
- **Version Control:** Git and GitHub
- **Container Registry:** Docker Hub

## Project Workflow

1. Store application source code in GitHub.
2. Configure Jenkins to retrieve the source code.
3. Use Maven to build the application.
4. Deploy the application to Apache Tomcat.
5. Create Docker images for the application.
6. Use Ansible playbooks to automate Docker image creation and deployment.
7. Push Docker images to Docker Hub.
8. Integrate Jenkins with Ansible to automate deployment.
9. Deploy the containerized application to Kubernetes.

## Repository Structure

```text
devops-bank-application-ci-cd/
├── README.md
├── Jenkinsfile
├── Dockerfile
├── pom.xml
├── .gitignore
├── src/
├── ansible/
├── kubernetes/
├── aws/
└── screenshots/
```

## Key Features

- Automated application build using Jenkins and Maven.
- Continuous Integration and deployment workflow.
- Docker image creation and Docker Hub integration.
- Ansible-based configuration and deployment automation.
- Kubernetes-based container deployment.
- AWS EC2-based DevOps environment.

## Learning Outcomes

- Understanding CI/CD pipeline implementation.
- Integrating Jenkins with Maven and Ansible.
- Building and managing Docker images.
- Automating deployments using Ansible.
- Deploying containerized applications using Kubernetes.
- Working with AWS cloud infrastructure.

## Note

This repository documents the project configuration and deployment workflow. Update configuration files, application source code, and screenshots with your actual implementation details.
