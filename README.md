# 🌐 AWS VPC with Public and Private Subnets

## 📌 Project Overview
This project demonstrates how to create a **Virtual Private Cloud (VPC)** in AWS with:

- One **Public Subnet** (with internet access)
- One **Private Subnet** (no direct internet access)
- Internet connectivity using an **Internet Gateway**
- Verification using an **EC2 instance**

---

## 🏗️ Architecture
- **VPC CIDR:** `10.0.0.0/16`
- **Public Subnet:** `10.0.1.0/24`
- **Private Subnet:** `10.0.2.0/24`
- Internet Gateway attached to VPC
- Route table configured for public subnet

---

## ⚙️ Steps Performed

### 🔹 1. Create VPC
- Created a VPC with CIDR block `10.0.0.0/16`
- Selected **VPC only** for manual configuration

---

### 🔹 2. Create Subnets
- **Public Subnet →** `10.0.1.0/24`
- **Private Subnet →** `10.0.2.0/24`

---

### 🔹 3. Create Internet Gateway
- Created Internet Gateway
- Attached it to the VPC

---

### 🔹 4. Configure Route Table
- Created a route table
- Added route: 0.0.0.0/0 → Internet Gateway

- Associated it with the **Public Subnet**

---

### 🔹 5. Enable Public IP
- Enabled **Auto-assign public IPv4** for public subnet

---

### 🔹 6. Launch EC2 Instance
- **Instance type:** `t3.micro`
- **AMI:** Amazon Linux
- **Subnet:** Public Subnet
- Enabled public IP

---

### 🔹 7. Verification
- Instance is in **Running state**
- Public IP assigned *(example: `3.x.x.x`)*
- Private IP assigned *(example: `10.0.1.x`)*

---

## ✅ Result
- Public subnet has internet access 🌍  
- Private subnet remains isolated 🔒  
- EC2 instance successfully received a **public IP**

---

## 🎯 Key Concepts

### 🔸 Public Subnet
- Connected to Internet Gateway  
- Has route to `0.0.0.0/0`  
- Instances receive public IP  

### 🔸 Private Subnet
- No route to Internet Gateway  
- No public IP  
- Used for secure resources  

---


## 🚀 Conclusion
This project demonstrates how to design a secure and scalable AWS network using VPC, subnets, and routing.

---

## 👨‍💻 Author
- JINKALA NARASIMHULU KAVYA SREE
- YOUTUBE LINK : https://youtu.be/V-UVh36COiE

