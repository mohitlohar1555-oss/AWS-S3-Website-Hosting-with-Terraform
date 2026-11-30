
# ☁️ AWS S3 Static Website Hosting with Terraform

## 🚀 Project Overview

This project demonstrates how to deploy a live static weather forecasting website on **Amazon S3 using Terraform (Infrastructure as Code)**.

The infrastructure is provisioned using Terraform from an Amazon EC2 Linux server. AWS CLI is used for authentication, and GitHub is used for project version control.

The deployed website, named **Skycast**, provides current weather information and a 5-day weather forecast.

---

## 🎯 Project Objectives

- Launch and connect to an Amazon EC2 instance.
- Create and manage project files using Git and GitHub.
- Install Terraform and AWS CLI v2.
- Configure AWS IAM credentials.
- Provision an S3 bucket using Terraform.
- Enable S3 static website hosting.
- Deploy and verify the live weather website.
- Understand the Infrastructure as Code workflow.

---

## 🏗️ AWS Architecture

```text
       GitHub Repository
              |
              | git clone
              v
       Amazon EC2 Linux
              |
              v
       Terraform + AWS CLI
              |
              | AWS API
              v
          Amazon S3
              |
              v
      Static Website Hosting
              |
              v
       Weather Forecast
          Website
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Linux control server |
| Amazon S3 | Static website hosting |
| AWS IAM | Access management |
| AWS CLI v2 | AWS command-line access |
| Terraform | Infrastructure as Code |
| Git | Version control |
| GitHub | Source code management |
| Linux | Server environment |
| HTML/CSS/JavaScript | Website frontend |

---

## 📋 Prerequisites

Before starting, make sure you have:

- AWS Account
- GitHub Account
- Amazon EC2 Linux Instance
- IAM User with required permissions
- Terraform installed
- AWS CLI v2 installed
- Basic Linux knowledge

---

## ⚙️ Installation and Configuration

### Step 1: Connect to EC2

Connect to your Amazon Linux EC2 instance.

Update packages:

```bash
sudo su
yum update -y
yum install git -y
```

### Step 2: Clone Repository

```bash
git clone https://github.com/mohitlohar1555-oss/AWS-S3-Website-Hosting-with-Terraform.git

cd AWS-S3-Website-Hosting-with-Terraform
```

### Step 3: Install Terraform

```bash
yum install -y yum-utils

yum-config-manager --add-repo \
https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo

yum -y install terraform

terraform -version
```

### Step 4: Install AWS CLI v2

```bash
yum remove awscli -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
-o "awscliv2.zip"

unzip awscliv2.zip

./aws/install

aws --version
```

### Step 5: Configure AWS CLI

```bash
aws configure
```

Enter your AWS credentials and region.

Example region:

```text
ap-south-1
```

Verify authentication:

```bash
aws sts get-caller-identity
```

---

## 🚀 Terraform Deployment Workflow

Run these commands inside your Terraform project directory.

### 1. Initialize Terraform

```bash
terraform init
```

Downloads the required Terraform providers and initializes the working directory.

### 2. Validate Configuration

```bash
terraform validate
```

Checks Terraform configuration files for errors.

### 3. Generate Execution Plan

```bash
terraform plan
```

Previews the infrastructure changes before deployment.

### 4. Apply Configuration

```bash
terraform apply
```

Creates the AWS infrastructure defined in Terraform configuration files.

Type `yes` when prompted.

---

## 🌐 Live Website

**Project Name:** Skycast – Weather Forecast Website

**AWS Region:** Mumbai (ap-south-1)

**Hosting Service:** Amazon S3 Static Website Hosting

**Live Website:**

http://weather-forecast-site-1e042f85.s3-website.ap-south-1.amazonaws.com

### Website Features

- Search weather by city.
- Display current weather conditions.
- Show temperature and weather information.
- Display humidity and wind speed.
- Show atmospheric pressure and UV index.
- Display a 5-day weather forecast.

**Weather Data Provider:** Open-Meteo

---

## 📸 Project Screenshots

Add your project screenshots inside a `screenshots/` directory.

Example:

```text
screenshots/
├── ec2-instance.png
├── terraform-init.png
├── terraform-plan.png
├── terraform-apply.png
├── s3-bucket.png
└── live-website.png
```

You can display screenshots in this section:

```markdown
![Live Website](screenshots/live-website.png)
```

---

## 🧹 Cleanup AWS Resources

To avoid unnecessary AWS charges, destroy the infrastructure when you finish testing.

```bash
terraform destroy
```

Type `yes` when prompted.

Also stop or terminate the EC2 instance when it is no longer required.

---

## 🔐 Security Best Practices

- Never upload AWS access keys or secret keys to GitHub.
- Never commit `.pem` or `.ppk` files.
- Never upload `terraform.tfstate` files.
- Use IAM roles wherever possible.
- Follow the principle of least privilege.
- Protect Terraform state files.
- Review S3 public access settings carefully.

---

## 📚 Key Learnings

Through this project, I learned:

- Infrastructure as Code using Terraform.
- AWS EC2 and S3 configuration.
- IAM permissions and AWS authentication.
- Terraform initialization, validation, planning and deployment.
- Static website hosting on Amazon S3.
- Git and GitHub project management.
- Cloud infrastructure deployment and cleanup.

---

## 👨‍💻 Author

**Mohit Gadilohar**

Cloud Engineer | DevOps Enthusiast | AWS Learner

🎓 B.Sc. Computer Science Graduate (2026)

- GitHub: https://github.com/mohitlohar1555-oss
- LinkedIn: https://www.linkedin.com/in/mohit-gadilohar-devops

---

⭐ If you find this project helpful, consider giving this repository a star!

#AWS #AmazonS3 #Terraform #InfrastructureAsCode #DevOps #CloudComputing #EC2 #GitHub
