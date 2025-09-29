# 🚀 Terraform AWS RHEL + Nginx Website

This project uses **Terraform** to deploy a complete web infrastructure on **AWS**.  
It provisions a **custom VPC**, launches **RHEL 9 EC2 instances**, installs **Nginx**, and automatically pulls a website from my GitHub repo, fronted by an **Application Load Balancer (ALB)**.

## 🛠️ Features
- Infrastructure as Code with Terraform.
- Custom VPC with 2 public subnets (multi-AZ).
- Security Groups for EC2 and ALB.
- 2 RHEL 9 EC2 instances (`t3.small`).
- Nginx installed and configured via `user_data`.
- GitHub repo auto-cloned into `/usr/share/nginx/html`.
- Application Load Balancer distributing traffic between instances.
- Outputs the ALB DNS name for easy access.

## 📂 Project Structure
