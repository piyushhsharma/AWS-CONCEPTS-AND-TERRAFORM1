Terraform & Manual AWS EC2 Provisioning
📌 Task Synopsis

The goal of this task is to get hands-on experience with AWS fundamentals and Infrastructure as Code (IaC) using Terraform.
As part of this exercise, an EC2 instance was launched manually using the AWS Console, and another EC2 instance was provisioned using Terraform. The complete process is documented below.

🧠 AWS Fundamentals

AWS (Amazon Web Services): A cloud platform that provides scalable and on-demand computing services.

EC2 (Elastic Compute Cloud): Virtual servers used to run applications in the cloud.

AMI (Amazon Machine Image): A preconfigured template used to launch EC2 instances.

Instance Type: Determines the CPU, memory, and networking capacity of an EC2 instance.

Key Pair: Used for secure SSH access to the EC2 instance.

Security Group: Acts as a virtual firewall controlling inbound and outbound traffic.

IAM (Identity and Access Management): Manages users and permissions securely in AWS.

🚀 Part 1: Launching an EC2 Instance Manually (AWS Console)
Steps Followed:

Logged into the AWS Management Console

Navigated to the EC2 Dashboard

Clicked on Launch Instance

Selected Amazon Linux 2 AMI

Chose the instance type t2.micro

Created or selected an existing Key Pair

Configured the Security Group to allow SSH access (port 22)

Launched the EC2 instance

Result:

The EC2 instance was successfully launched

Instance status and public IP address were verified

⚙️ Part 2: Provisioning an EC2 Instance Using Terraform
Tools Used:

Terraform

AWS CLI

IAM User with programmatic access

Terraform Configuration Files:
provider.tf
provider "aws" {
  region = "us-east-1"
}

main.tf
resource "aws_instance" "example" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-EC2"
  }
}

Steps Followed:

Installed Terraform on the system

Configured AWS credentials using:

aws configure


Initialized Terraform:

terraform init


Validated the configuration:

terraform validate


Reviewed the execution plan:

terraform plan


Applied the configuration to create resources:

terraform apply

Result:

EC2 instance was successfully created using Terraform

Instance creation was verified from the AWS Console

📂 Project Structure
.
├── provider.tf
├── main.tf
├── README.md

✅ Conclusion

This task provided practical exposure to:

Working with AWS EC2

Manually provisioning cloud resources

Using Terraform for Infrastructure as Code

Understanding real-world DevOps workflows

Both EC2 instances—manual and Terraform-based—were successfully created and verified.

🔗 Submission

GitHub Repository Link:
https://github.com/piyushhsharma/AWS-CONCEPTS-AND-TERRAFORM1
