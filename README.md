# AWS-ecs-python-app

## 📌 Project Overview
This project demonstrates the end-to-end workflow of containerizing a Python web application and deploying it to Amazon Elastic Container Service (AWS ECS). The goal is to illustrate how a modern microservice architecture can be hosted securely and scalably on AWS cloud infrastructure using a lightweight Flask application packaged as a standardized unit of software.

## 🏗️ Architecture Design
The architecture involves taking a Python application and bundling it alongside its runtime environment into a single Docker container image. Once built, the container image is pushed to a secure container registry (e.g., Amazon ECR). An ECS task definition acts as a blueprint, allocating CPU, memory, and ports. The application is deployed as an ECS Service, ensuring instances remain highly available with continuous health monitoring. In a production scenario, an Application Load Balancer (ALB) routes traffic across healthy container instances.

## 🧰 AWS Services Utilized
- **Amazon Elastic Container Service (ECS):** To orchestrate and manage containerized tasks and services.
- **Amazon Elastic Container Registry (ECR):** To act as a centralized repository for securely storing the Docker image.
- **Application Load Balancer (ALB):** To distribute incoming web traffic evenly across healthy ECS tasks.

## 🔐 Security Best Practices Implemented
- Containerization ensures consistent security controls from local environments to production.
- Use of non-root slim Python images (`python:3.11-slim`) for a reduced vulnerability surface.
- Dependencies are securely managed via `requirements.txt`.
- Application runs in an isolated container environment.

## 📂 Repository Contents
- `app.py`: A lightweight Python Flask web application that serves a simple UI and a health check endpoint.
- `Dockerfile`: A set of instructions for packaging the application and its dependencies into a container image.
- `requirements.txt`: Python package dependencies (Flask).

## 🚀 Verification & Testing
The application features a `/health` endpoint configured specifically to monitor task health within ECS. It ensures that traffic is only routed to healthy container instances and allows ECS to automatically replace instances that fail checks. When successfully deployed and accessed on port 5000, it returns a "Hello from ECS 🚀" message.