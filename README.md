# 🚀 Deploy a Basic AWS EC2 Instance Using Terraform (Local Machine + VS Code)

This repository contains Terraform files to deploy a basic Amazon EC2 instance using your local machine and VS Code.
The setup is simple and beginner-friendly for learning Infrastructure as Code (IaC).

📌 Project Overview

## This project uses Terraform to:

- Configure the AWS provider

- Launch a t2.micro EC2 instance

- Display the instance public IP

## 🛠️ Requirements

**Make sure you have installed:**

- Visual Studio Code

- Terraform

- AWS CLI

- AWS IAM User (Access Key + Secret Key)

## 📁 Project Structure
```
├── main.tf
└── README.md
```
 
## ⚙️ Steps to Deploy (VS Code Terminal)
**1️⃣ Clone the Repository**
```
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```
**2️⃣ Configure AWS Credentials**

Run the command in VS Code terminal:
```
aws configure
```

Provide:

- AWS Access Key ID: YOUR_ACCESS_KEY

- AWS Secret Access Key: YOUR_SECRET_KEY

- Default region: ap-south-1

- Output format: json

**3️⃣ Initialize Terraform**
```
terraform init
```

**4️⃣ View the Execution Plan**
```
terraform plan
```

**5️⃣ Deploy Resources**
```
terraform apply
```

- Type yes to confirm.

**6️⃣ Destroy Resources (If Needed)**
```
terraform destroy
```
- 🧩 Example main.tf
```
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "basic" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-EC2"
  }
}

output "public_ip" {
  value = aws_instance.basic.public_ip
}
```
**📤 Output**

Terraform will show:

EC2 Public IP

Instance ID

## 📌 Project Status
 Item      | Details                                      |
|-----------|----------------------------------------------|
| Status    | 🟢 Working                                   |
| Conclusion| Deploys a basic EC2 instance with Terraform  |
