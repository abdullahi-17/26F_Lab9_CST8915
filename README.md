# CST8915 Lab 9 – CI/CD with GitHub Actions

**Student Name**: Abdullahi Omer
**Student ID**: 040943215
**Course**: CST8915 Full-stack Cloud-native Development
**Semester**: Fall 2026

---

## Overview

This lab focuses on automating the deployment of the Algonquin Pet Store application using GitHub Actions, Docker Hub, and Azure Kubernetes Service (AKS). The six microservices from Lab 8 are configured with individual CI/CD pipelines to automate the build, test, release, and deployment process.

## Microservice Repositories

| Microservice     | Repository                                                        | CI/CD Pipeline                                                         |
| ---------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Store Front      | [Repository](https://github.com/abdullahi-17/store-front-L8)      | [Actions](https://github.com/abdullahi-17/store-front-L8/actions)      |
| Store Admin      | [Repository](https://github.com/abdullahi-17/store-admin-L8)      | [Actions](https://github.com/abdullahi-17/store-admin-L8/actions)      |
| Order Service    | [Repository](https://github.com/abdullahi-17/order-service-L8)    | [Actions](https://github.com/abdullahi-17/order-service-L8/actions)    |
| Product Service  | [Repository](https://github.com/abdullahi-17/product-service-L8)  | [Actions](https://github.com/abdullahi-17/product-service-L8/actions)  |
| Makeline Service | [Repository](https://github.com/abdullahi-17/makeline-service-L8) | [Actions](https://github.com/abdullahi-17/makeline-service-L8/actions) |
| AI Service       | [Repository](https://github.com/abdullahi-17/ai-service-L8)       | [Actions](https://github.com/abdullahi-17/ai-service-L8/actions)       |

## Technologies Used

- Azure Kubernetes Service (AKS)
- GitHub Actions
- Docker and Docker Hub
- Kubernetes
- MongoDB
- RabbitMQ

## CI/CD Pipeline

Each microservice uses a workflow containing four stages:

1. **Build:** Builds the Docker image and pushes a temporary test image to Docker Hub.
2. **Test:** Simulates integration testing.
3. **Release:** Publishes the updated image using the Lab 8 tag.
4. **Deploy:** Updates the Kubernetes deployment and verifies the rollout.

## Security

Docker Hub credentials and Kubernetes configuration are stored using GitHub repository secrets. Sensitive configuration files are excluded from version control.
