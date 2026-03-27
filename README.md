# Cloud-Native DevOps Platform on AWS

A production-grade cloud-native DevOps project built using AWS, Kubernetes (EKS), Terraform, Docker, GitHub Actions, Prometheus, and Grafana.

This project demonstrates how to build, deploy, automate, and monitor a scalable application using modern DevOps practices in the AWS cloud.

---

## Project Overview

This project was designed to simulate a real-world cloud and DevOps workflow. It covers:

- Infrastructure provisioning using Terraform
- Application containerization using Docker
- Kubernetes deployment on AWS EKS
- CI/CD automation using GitHub Actions
- Monitoring and observability using Prometheus and Grafana

The goal of this project is to demonstrate practical experience in building production-style cloud systems that are scalable, automated, secure, and observable.

---

## Architecture

```text
GitHub
   │
   ├── GitHub Actions (CI/CD Pipeline)
   │
   ├── Docker Build
   │
   ├── Push Image to Amazon ECR
   │
   └── Deploy to AWS EKS
            │
            ├── Kubernetes Deployment & Service
            ├── Monitoring with Prometheus
            └── Dashboards with Grafana
