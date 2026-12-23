# CloudOps AutoDeploy

An end-to-end Cloud & DevOps project that automates the build, testing, containerization, and deployment of a Python Flask application to AWS EC2 using Jenkins, Docker, and Terraform.

## Project Overview

CloudOps AutoDeploy demonstrates how to build and deploy a web application using a CI/CD pipeline.

Whenever the pipeline runs, Jenkins retrieves the source code from GitHub, installs Python dependencies, executes automated tests, builds a Docker image, and deploys the application to an AWS EC2 Ubuntu server.

## Architecture

GitHub → Jenkins CI/CD → Automated Testing → Docker Build → AWS EC2 → Flask Application

Terraform is used to provision and manage the AWS infrastructure.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud server hosting the application |
| Terraform | Infrastructure as Code |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Python | Application development |
| Flask | Web framework |
| Pytest | Automated testing |
| Git & GitHub | Version control and source code management |
| Linux / Ubuntu | Server operating system |

## Project Structure

```text
cloudops-autodeploy/
│
├── application/
│   ├── app.py
│   └── requirements.txt
│
├── docker/
│   └── Dockerfile
│
├── jenkins/
│   └── Jenkinsfile
│
├── terraform/
│   ├── main.tf
│   ├── provider.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
│
├── tests/
│   └── test_app.py
│
└── README.md
```

## Application Features

- Flask web application.
- Root endpoint (`/`) returns application information.
- Health endpoint (`/health`) checks application status.
- Automated testing using Pytest.
- Docker-based application deployment.

## CI/CD Pipeline

The Jenkins pipeline contains five stages:

1. **Build:** Starts the application build process.
2. **Install Dependencies:** Creates a Python virtual environment and installs required packages.
3. **Test:** Runs automated tests using Pytest.
4. **Docker Build:** Builds the Docker image.
5. **Deploy to AWS EC2:** Connects to the EC2 server, pulls the latest GitHub changes, builds the Docker image, and runs the updated application container.

## Project Screenshots

### Jenkins CI/CD Pipeline

The screenshot below shows the Jenkins pipeline execution and its stages.

![Jenkins Pipeline Success](Screenshots/jenkins-pipeline-success.png)

### Docker Container Running on AWS EC2

The screenshot below shows the CloudOps AutoDeploy application running inside a Docker container on an AWS EC2 instance.

![Docker Container on EC2](Screenshots/ec2-docker-container.png)

### Application Health Check

The screenshot below confirms that the deployed Flask application is responding successfully through its health endpoint.

![Application Health Check](Screenshots/application-health-check.png)

## AWS Infrastructure

Terraform provisions the following infrastructure:

- AWS EC2 Ubuntu instance.
- Security group with restricted SSH access.
- Application access through port 5001.
- Docker installation through EC2 user data.
- AWS resources in the Mumbai region (`ap-south-1`).

## Docker Deployment

Build the Docker image:

```bash
docker build -t cloudops-autodeploy:v1 -f docker/Dockerfile .
```

Run the container:

```bash
docker run -d --name cloudops-app -p 5001:5001 cloudops-autodeploy:v1
```

Check running containers:

```bash
docker ps
```

## Application Health Check

Test the health endpoint locally or on the EC2 server:

```bash
curl http://localhost:5001/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

## Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review infrastructure changes:

```bash
terraform plan
```

Provision infrastructure:

```bash
terraform apply
```

Clean up Terraform-managed resources when the deployment is no longer required:

```bash
terraform destroy
```

## Project Results

- Successfully created a Flask application.
- Built and tested a Docker image.
- Configured a Jenkins CI/CD pipeline.
- Provisioned AWS infrastructure using Terraform.
- Successfully deployed the application to AWS EC2.
- Verified the running Docker container.
- Confirmed successful internal and external application health checks.

## Learning Outcomes

Through this project, I gained practical experience with:

- CI/CD pipeline implementation.
- Docker image and container management.
- AWS EC2 deployment.
- Infrastructure as Code using Terraform.
- Linux server administration.
- Automated application testing.
- GitHub integration with Jenkins.

## Author

**Kavita Thapa**

GitHub: https://github.com/KavitaThapa

Project Repository: https://github.com/KavitaThapa/cloudops-autodeploy
