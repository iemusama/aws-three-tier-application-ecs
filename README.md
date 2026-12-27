# Three-Tier App on AWS ECS

A Terraform project for a simple three-tier app on AWS. The frontend
and backend run as containers and the database is RDS.

## What is inside

- `app/frontend/` - static page served by Nginx
- `app/backend/` - small Node.js backend
- `modules/` - Terraform modules for VPC, ALB, ECS, ECR, RDS, IAM,
  security groups, autoscaling, alarms and service discovery
- `main.tf` - connects the modules together

## How to run

Copy the example variables file and set your own values first:

```bash
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan
terraform apply
```

This creates real AWS resources and can cost money. Run
`terraform destroy` when you are done testing.

## What I practiced

Splitting Terraform into modules, running containers on ECS, putting a
load balancer in front of a service, and keeping database settings in
AWS Secrets Manager instead of plain files.
