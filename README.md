# AWS ECS Python Flask App

This project is a lightweight, containerized Python web application built using the Flask framework. It is specifically designed and structured to be deployed on Amazon Web Services (AWS) Elastic Container Service (ECS).

## 🚀 Purpose

The primary purpose of this repository is to provide a ready-to-deploy, Dockerized application tailored for AWS ECS. It includes standard features expected in containerized deployments, such as a dedicated health check endpoint used by AWS load balancers to monitor container health and status.

## 🛠️ How It Works

The application is built with Python 3.11 and Flask. It exposes a web server on port `5000` with the following endpoints:

- `GET /` : The root endpoint that returns a simple greeting message: `Hello from ECS 🚀`.
- `GET /health` : A health check endpoint that returns `App is healthy`. This is critical for AWS Application Load Balancers (ALB) or ECS health checks to determine if the running task is stable and ready to receive traffic.

The included `Dockerfile` packages the application into a minimal Python environment, installs the required dependencies from `requirements.txt`, and configures the container to execute the app.

## 💻 Setup Instructions

You can run this application locally either directly via Python or by using Docker.

### Prerequisites

- [Python 3.11+](https://www.python.org/downloads/) (for local execution)
- [Docker](https://www.docker.com/get-started) (for container execution)

### Option 1: Running Locally (Python)

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <repository-url>
   cd AWS-ecs-python-app
   ```

2. **Install dependencies**:
   It is recommended to use a virtual environment.
   ```bash
   pip install -r requirements.txt
   ```

3. **Start the application**:
   ```bash
   python app.py
   ```

4. **Test the endpoints**:
   - Home: [http://localhost:5000/](http://localhost:5000/)
   - Health check: [http://localhost:5000/health](http://localhost:5000/health)

### Option 2: Running with Docker

1. **Build the Docker image**:
   ```bash
   docker build -t aws-ecs-python-app .
   ```

2. **Run the Docker container**:
   ```bash
   docker run -p 5000:5000 aws-ecs-python-app
   ```

3. **Test the application**:
   Open your browser and navigate to `http://localhost:5000/` or `http://localhost:5000/health`.

## ☁️ AWS ECS Deployment

When deploying to AWS ECS:
1. Push the built Docker image to Amazon Elastic Container Registry (ECR).
2. Create an ECS Task Definition referencing the ECR image URL. Ensure you map port `5000`.
3. Create an ECS Service using the Task Definition.
4. (Optional) Configure an Application Load Balancer to route traffic to the ECS service and point the health checks to the `/health` endpoint.