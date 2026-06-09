# Project 1: Public Web Server Access Control

## 🎯 Objective
- Launch EC2 in Public Subnet
- Install Apache Web Server
- Allow HTTP (80) for public access
- Allow SSH (22) for instance access from local machine using putty or terminal by using public key

---

## 🔹 Architecture
Internet
   ↓
Internet Gateway (IGW)
   ↓
Public Route Table
   ↓
Public Subnet
   ↓
Network ACL (NACL)
   ↓
Security Group (SG)
   ↓
EC2 Instance (Apache Web Server)

![01-architecture-diagram](images/Project1-architectue.png)

---
## ✅Prequisites
- AWS Account
- VPC + Subnets
- EC2 Instance
- Security Group
- Route Table
- Internet Gateway
- Key Pair

## 📌 Implementation
- Created a custom VPC.
- Created public and private subnets.
- Attached an Internet Gateway to the VPC.
- Configured a public route table and associated it with the public subnet.
- Launched an Amazon Linux 2 EC2 instance with a public IP.
- Configured Security Group and Network ACL rules.
- Connected to the EC2 instance using PuTTY/SSH.
- Updated the instance packages.
- Installed Apache HTTP Server.
- Started and enabled the Apache service.
- Verified web server accessibility through a browser and curl commands.

## Step 1: VPC + EC2 Setup
- Create VPC with public + private subnets
- Attach Internet Gateway
- Configure public route table → IGW
- Launch EC2 instance in public subnet with public IP
- Attach key pair for SSH login

output:
![01-vpc-resource-map.png](images/00-vpc-resource-map.png)
![0.1-ec2-launch.png](images/0.1-ec2-creation.png)

---

## Step 2: Security Group (SG) Rules

### Inbound
- Allow HTTP (80) for public access
- Allow SSH (22) from anywhere (0.0.0.0/0)

![01-sg-inbound-rules.png](images/01-sg-inbound-rules.png)

### Outbound
- Allow all outbound traffic

![02-sg-outbound-rules.png](images/02-sg-outbound-rules.png)

---

## Step 3: Network ACL (NACL) Rules

### Inbound
- Allow HTTP (80) from anywhere
- Allow SSH (22) from your anywhere
- customize rule allow 1024-65535 from anywhere
- Deny all other inbound traffic

![03-nacl-inbound-rules.png](images/03-pub-nacl-inbound-rules.png)

### Outbound
- Allow all outbound traffic
![04-nacl-outbound-rules.png](images/04-pub-nacl-outbound-rules.png)

---

## Step 4: Login into EC2 using PUTTY
- using public IP

![05-putty-ssh.png](images/05-ssh-login.png)

---

## Step 5: Update amazon Linux
- update the package list
- Command: sudo yum update -y

![06-instance-update.png](images/06-update-instance.png)

---

## Step 6: Install Apache
- Install Apache: sudo yum install httpd -y
- Start Apache: sudo systemctl start httpd
- Enable Apache: sudo systemctl enable httpd

![07-install-apache.png](images/07-apache-install.png)

---

## Step 7: Apache status
- Check Apache status: sudo systemctl status httpd

![08-apache-status.png](images/08-apache-status.png)

---

## Step 8: Check Apache is running using browser (https://<public-ip>)
- https://18.236.231.227

![09-apache-browser.png](images/09-apache-test-page.png)

---

## Step 9: Check curl response in terminal
- curl  http://<public-ip>

![10-curl-response.png](images/10-curl-output.png)

---
## Result
Successfully deployed an Apache Web Server on an EC2 instance hosted in a public subnet and made it accessible from the internet while enforcing security controls through Security Groups and Network ACLs.