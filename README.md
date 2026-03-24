# Day 12: Zero-Downtime Deployments with Terraform

Part of my 30 Day Terraform Challenge journey with AWS AI/ML UserGroup Kenya, Meru HashiCorp User Group, and EveOps.

## What This Does

This configuration deploys a highly available web server cluster on AWS with zero-downtime deployment capability using create_before_destroy lifecycle rules and a full blue/green deployment strategy at the load balancer level.

## How It Works

Default Terraform behaviour when updating resources that cannot be modified in place is destroy first then create. For an Auto Scaling Group this creates a downtime window while new instances spin up. This configuration solves that with two approaches:

create_before_destroy reverses the order. New resources are created and pass health checks before old ones are destroyed. Traffic stays live throughout the entire update.

Blue/green deployment maintains two complete target groups and shifts traffic between them atomically with a single variable change. No downtime window, no risk.

## Prerequisites

AWS CLI installed and configured:
```bash
aws configure
```

Terraform installed and verified:
```bash
terraform version
```

An existing S3 bucket and DynamoDB table for remote state. Update the bucket name in the backend block inside main.tf to match your own bucket name before running anything.

## Project Structure
```
day12-terraform/
└── main.tf
```

## How to Deploy

Clone this repository:
```bash
git clone https://github.com/Chenzie2/Day12-Terraform-Challenge.git
cd Day12-Terraform-Challenge
```

Initialize Terraform:
```bash
terraform init
```

Deploy version 1:
```bash
terraform apply
```

Confirm the cluster is live by opening the ALB DNS name from the output in your browser. Wait 2 minutes for instances to pass health checks.

## How to Test Zero-Downtime

Open a second terminal and start a traffic loop:
```bash
while true; do curl -s http://<your-alb-dns-name>; echo ""; sleep 2; done
```

While the loop is running, deploy version 2 in your first terminal:
```bash
terraform apply -var="app_version=v2"
```

Watch the second terminal. Responses should switch from v1 to v2 with zero errors or timeouts during the entire apply.

## How to Test Blue/Green Switching

Switch traffic to the green environment:
```bash
terraform apply -var="active_environment=green"
```

Switch back to blue:
```bash
terraform apply -var="active_environment=blue"
```

Each switch updates the ALB listener rule in a single API call. Traffic shifts atomically with no interruption.

## Input Variables

| Name | Description | Type | Default |
|------|-------------|------|---------|
| cluster_name | Name prefix for all resources | string | zero-downtime-demo |
| instance_type | EC2 instance type | string | t3.micro |
| min_size | Minimum ASG instances | number | 2 |
| max_size | Maximum ASG instances | number | 4 |
| server_port | HTTP port | number | 80 |
| app_version | Version string shown in the HTML response | string | v1 |
| active_environment | Which target group receives traffic: blue or green | string | blue |

## Outputs

| Name | Description |
|------|-------------|
| alb_dns_name | DNS name of the Application Load Balancer |
| active_environment | Currently active environment |
| app_version | Currently deployed app version |

## What Gets Created

Security group for EC2 instances, security group for the ALB, launch template with create_before_destroy lifecycle, Auto Scaling Group with name_prefix and create_before_destroy lifecycle, Application Load Balancer, blue target group, green target group, and HTTP listener with conditional blue/green routing. Total of 8 resources.

## Important Notes

Always run terraform destroy when done to avoid unnecessary charges. The ALB and running instances incur costs even on free tier accounts. Destroy immediately after testing.

The ASG uses name_prefix instead of name to avoid naming conflicts when create_before_destroy is active. Both old and new ASGs exist simultaneously during a deployment and AWS does not allow two ASGs with the same name.

## Author

Grace Zawadi — Software Engineer
[LinkedIn](https://www.linkedin.com/in/gracezawadi) | [Medium](https://medium.com/@gracezawadi24)

#30DayTerraformChallenge #AWSUserGroupKenya #EveOps