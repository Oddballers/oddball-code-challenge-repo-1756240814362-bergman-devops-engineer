# oddball-code-challenge-repo-1756240814362-bergman-devops-engineer

# Coding Challenge

## Problem Description
Hello Josh! As a DevOps Engineer, you will be tasked with implementing CI/CD practices for a fictional application that helps manage federal programs. Your mission is to create a simple CI/CD pipeline using GitHub Actions and Terraform to automate the deployment of a basic web application. This application will be containerized using Docker and deployed to an AWS ECS (Elastic Container Service) environment. 

You will work with provided starter code files that contain some intentional bugs. Your goal is to identify and fix these bugs while ensuring the CI/CD pipeline works correctly. 

## Requirements
- Create a GitHub Actions workflow that builds a Docker image, runs tests, and deploys the application to AWS ECS.
- Use Terraform to define the infrastructure for the application, including an ECS cluster, service, and task definition.
- Write an Ansible playbook to configure an instance for any necessary backend services.
- Document the CI/CD process and the infrastructure as code in the provided README file.

## Technical Specifications
1. **Starter Code Files**:
   - `Dockerfile`: A file used to build your application container.
   - `main.py`: A simple Flask application that serves a "Hello World" message.
   - `terraform/main.tf`: Terraform configuration for creating AWS resources.
   - `.github/workflows/deploy.yml`: GitHub Actions workflow file.
   - `ansible/playbook.yml`: Ansible playbook for configuring the application server.

2. **Environment**:
   - You will need access to an AWS account to deploy the application.
   - Ensure you have Docker installed for building images.
   - You should have Terraform and Ansible installed on your local machine.

## Evaluation Criteria
- **Correctness**: The CI/CD pipeline should work end-to-end without errors.
- **Code Quality**: The code should follow best practices for CI/CD, Terraform, Docker, and Ansible.
- **Documentation**: Clear and concise documentation in the README file covering the setup and usage.
- **Bug Identification**: Ability to locate and fix bugs in the provided starter files.

## Submission Instructions
1. Fork the provided repository to your GitHub account.
2. Complete the challenge by making the necessary changes and fixing the bugs in the starter files.
3. Push your changes to your forked repository.
4. Submit the link to your repository for review.

### Starter Code Files

**1. Dockerfile**
```dockerfile
# Use the official Python image from the Docker Hub
FROM python:3.8-slim

# Set the working directory
WORKDIR /app

# Copy the requirements file and install dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt

# Copy the application code
COPY main.py .

# Expose the application port
EXPOSE 5000

# Command to run the application
CMD ["python", "main.py"]
```

**2. main.py**
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello, World!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**3. terraform/main.tf**
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                = "my-task"
  requires_compatibilities = ["FARGATE"]
  network_mode         = "awsvpc"

  container_definitions = jsonencode([{
    name      = "my-container"
    image     = "my-image"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 5000
      hostPort      = 5000
      protocol      = "tcp"
    }]
  }])
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.arn
  desired_count   = 1
  launch_type     = "FARGATE"
}
```

**4. .github/workflows/deploy.yml**
```yaml
name: Deploy to AWS

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: |
          docker build -t my-image .

      - name: Run tests
        run: |
          # Add your test commands here
          echo "Running tests..."

      - name: Deploy to AWS
        run: |
          # Add your deployment commands here
          echo "Deploying to AWS..."
```

**5. ansible/playbook.yml**
```yaml
---
- name: Configure AWS instance
  hosts: all
  tasks:
    - name: Install dependencies
      apt:
        name: "{{ item }}"
        state: present
      with_items:
        - python3
        - python3-pip

    - name: Start the application
      command: python3 /app/main.py
```

Good luck, Josh! We look forward to seeing your implementation!