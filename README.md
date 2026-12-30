# Terraform AWS Infrastructure: VPC and EC2

Terraform code that provisions a small AWS setup of the type I worked on during
my DevOps internship at Hisan Labs, Pune: a VPC with public and private
subnets, an internet gateway, route table, security group, and an Ubuntu EC2
instance running Nginx. Terraform state is stored remotely in S3 with DynamoDB
state locking.

![Architecture](docs/screenshots/architecture.png)

## What gets created

- VPC 10.0.0.0/16 with DNS hostnames enabled
- Public subnet (10.0.1.0/24) and private subnet (10.0.2.0/24)
- Internet gateway and public route table
- Security group: SSH only from your IP, HTTP open to everyone
- EC2 t3.micro Ubuntu 22.04 instance with Nginx installed through user data

## Remote state setup (one time)

Create the state bucket and lock table once, then uncomment the backend block
in main.tf:

```bash
aws s3api create-bucket --bucket aniruddha-terraform-state --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-bucket-versioning --bucket aniruddha-terraform-state \
  --versioning-configuration Status=Enabled
aws dynamodb create-table --table-name terraform-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST --region ap-south-1
```

S3 keeps the state file safe and versioned. DynamoDB locking stops two people
from running terraform apply at the same time and corrupting the state.

## Usage

```bash
cp terraform.tfvars.example terraform.tfvars   # fill key pair name and your IP
terraform init
terraform plan
terraform apply
terraform output website_url
terraform destroy   # when done, to avoid charges
```

## Honest note

The Terraform files were formatted and checked for valid syntax locally.
This exact code was not applied to a real AWS account from this repository,
so no live infrastructure was created by it. During my internship I provisioned
EC2, VPC and security groups with Terraform and used S3 with DynamoDB locking
for remote state. Always run terraform destroy after practice to avoid charges.
