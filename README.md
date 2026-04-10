# 🚀 AWS Multi-VPC Secure Architecture Project

## 📌 Overview
This project demonstrates a **production-level AWS architecture** using multiple VPCs, secure networking, and scalable infrastructure.

The system is designed with **4 VPCs**, ensuring **high security, scalability, and isolation**, similar to real-world enterprise environments.

---

## 🏗️ Architecture

User → ALB → EC2 (Private Subnet - ASG) → RDS  
                         ↓  
                    NAT Gateway  

---

## 🌐 VPC Design (4 VPCs)

### 🔹 VPC-1 (Web Layer)
- Contains **Application Load Balancer (ALB)**
- Contains **Bastion Host**
- Public-facing components

---

### 🔹 VPC-2 (Application Layer)
- Private EC2 instances
- Auto Scaling Group (ASG)
- Handles application logic

---

### 🔹 VPC-3 (Database Layer)
- Amazon RDS (MySQL)
- Deployed in private subnet
- No public access

---

### 🔹 VPC-4 (Extended Layer)
- Reserved for future use (microservices / analytics)
- Demonstrates scalable architecture design

---

## 🔗 Connectivity

- VPCs connected using **VPC Peering**
- Route tables configured for communication
- Security Groups restrict access between layers

---

## ⚙️ AWS Services Used

- Amazon VPC  
- VPC Peering  
- EC2  
- Bastion Host  
- NAT Gateway  
- Application Load Balancer (ALB)  
- Auto Scaling Group (ASG)  
- Amazon RDS (MySQL)  
- CloudWatch  

---

## 🔐 Key Features

### ✅ Secure Architecture
- Private EC2 instances (no public IP)
- Bastion host for secure SSH access

### ✅ High Availability
- ALB distributes traffic
- ASG automatically scales instances

### ✅ Database Layer
- RDS deployed in private subnet
- Access restricted to application layer only

### ✅ Internet Access
- NAT Gateway enables outbound internet for private instances

---

## 🔄 Traffic Flow

1. User sends request via browser  
2. ALB receives request  
3. ALB forwards to EC2 instances  
4. EC2 processes request  
5. EC2 communicates with RDS  
6. Response returned via ALB  

---

## 🧪 Challenges & Solutions

| Issue | Solution |
|------|--------|
| SSH not working | Configured Bastion + Security Groups |
| NAT not working | Attached Internet Gateway + updated routes |
| 504 Gateway Timeout | Fixed web server (Nginx) issue |
| Unhealthy targets | Corrected SG rules and port configuration |
| Port conflict | Resolved Nginx vs Apache issue |

---

## 🧠 Key Learnings

- Security Groups are critical for connectivity  
- Private architecture improves security  
- NAT Gateway enables controlled internet access  
- ALB + ASG ensures scalability and availability  
- Debugging AWS issues is essential for real-world projects  

---

## 🏆 Outcome

- Built a **real-world production architecture**
- Implemented **secure and scalable design**
- Gained **hands-on cloud & DevOps experience**

---

## 🚀 Future Improvements

- CI/CD pipeline integration  
- Infrastructure as Code (Terraform)  
- Kubernetes (EKS)  
- Advanced monitoring and logging  

---

## 👨‍💻 Author

**Akhilesh (Akhi)**  
Cloud & DevOps Enthusiast 🚀
