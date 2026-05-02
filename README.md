# cloud-infrastructure-projects
# 🚀 Production-Ready AWS Infrastructure using Terraform (Multi-AZ VPC)

## 📌 Problem
Manual cloud infrastructure setup is time-consuming, inconsistent, and prone to configuration errors — especially in multi-AZ production environments.

## ⚙️ Solution
Built a scalable and reusable Infrastructure as Code (IaC) setup using Terraform to provision a **multi-AZ AWS architecture** with modular design.

## 🏗️ Architecture
- Custom VPC across multiple Availability Zones
- Public & Private Subnets
- EC2 instances for compute
- RDS for database layer
- IAM roles for secure access
- Security Groups for controlled network traffic

## 🛠️ Tech Stack
- Terraform
- AWS (VPC, EC2, IAM, RDS)
- Linux

## 🔧 What I Implemented
- Modular Terraform structure (`modules/` for VPC, EC2, IAM)
- Separate environments (`dev` and `prod`)
- Parameterized configurations using variables
- Output values for resource tracking
- Secure networking with private subnets and access control

## 📂 Project Structure
├── dev/
├── prod/
├── modules/
│ ├── vpc/
│ ├── ec2/
│ └── iam/
├── variables.tf
├── outputs.tf



---

# 🚀 2. DOCKER PROJECT README  
*(two-tier-flask-sql-app)*


# 🚀 Two-Tier Flask Application with Docker (App + Database)

## 📌 Problem
Applications often fail across environments due to dependency issues and inconsistent setups between development and production.

## ⚙️ Solution
Containerized a two-tier application (Flask + MySQL) using Docker to ensure consistent and reliable deployment.

## 🏗️ Architecture
- Flask Web Application (Backend)
- MySQL Database
- Docker containers for each service
- Docker Compose for orchestration

## 🛠️ Tech Stack
- Docker
- Docker Compose
- Python (Flask)
- MySQL
- Linux

## 🔧 What I Implemented
- Created Dockerfile for Flask application
- Configured multi-container setup using Docker Compose
- Connected application container with database container
- Used environment variables for configuration
- Implemented multi-stage Docker build (optimized image size)

## 📂 Project Structure
├── app.py
├── Dockerfile
├── Dockerfile-multistage
├── docker-compose.yml
├── requirements.txt
├── Jenkinsfile

http://localhost:5000
