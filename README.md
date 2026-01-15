# Terraform AWS Infrastructure

This repository contains Terraform configurations to deploy a scalable web application infrastructure on AWS with an Application Load Balancer (ALB) and Auto Scaling Group (ASG).

## Architecture Diagram

![Architecture Diagram](architecture_diagram.png)

## Prerequisites

- AWS CLI installed and configured
- Terraform installed (version >= 0.12)
- AWS Account with appropriate permissions

## Setup Steps

### 1. Configure AWS CLI

Ensure your AWS CLI is configured with valid credentials:

```bash
aws configure
```

Provide your AWS Access Key ID, Secret Access Key, default region, and output format.

### 2. Create EC2 Key Pair

Create a key pair for SSH access to EC2 instances:

```bash
aws ec2 create-key-pair \
  --key-name intent-keypair \
  --region ap-south-1 \
  --query 'KeyMaterial' \
  --output text > intent-keypair.pem
```

Set proper permissions for the key file:

```bash
chmod 400 intent-keypair.pem
```

Verify the key pair was created:

```bash
aws ec2 describe-key-pairs \
  --region ap-south-1 \
  --query 'KeyPairs[].KeyName'
```

### 3. Prepare User Data Script

Make the userdata script executable:

```bash
chmod 777 userdata.sh
```

### 4. Deploy Infrastructure with Terraform

Initialize Terraform:

```bash
terraform init
```

Review the execution plan:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Type `yes` when prompted to confirm the deployment.

### 5. Verify Deployment

After successful deployment, Terraform will output the Load Balancer DNS name. Use it to test your application:

```bash
curl -X POST \
  http://xxxx.elb.amazonaws.com \
  -H "Content-Type: application/json" \
  -d '{"text":"I want to cancel my subscription"}'
```

Replace `xxxx.elb.amazonaws.com` with your actual ALB DNS name from Terraform outputs.

## Infrastructure Components

- **VPC**: Virtual Private Cloud with public subnets
- **Security Groups**: Network access control rules
- **Application Load Balancer**: Distributes traffic across instances
- **Auto Scaling Group**: Automatically manages EC2 instance scaling
- **EC2 Instances**: Application servers configured via userdata script

## Terraform Files

- `provider.tf`: AWS provider configuration
- `vpc.tf`: VPC and networking resources
- `security.tf`: Security group definitions
- `alb.tf`: Application Load Balancer configuration
- `asg.tf`: Auto Scaling Group configuration
- `outputs.tf`: Output values (e.g., ALB DNS name)
- `userdata.sh`: EC2 instance initialization script

## Cleanup

To destroy all resources created by Terraform:

```bash
terraform destroy
```

Type `yes` when prompted to confirm the destruction.

## Notes

- The infrastructure is deployed in the `ap-south-1` (Mumbai) region
- Ensure you review security group rules before deploying to production
- Monitor AWS costs associated with running resources
- Consider using Terraform workspaces for managing multiple environments

## Security Considerations

- Keep your AWS credentials secure
- Never commit `intent-keypair.pem` to version control
- Review and restrict security group rules as per your requirements
- Use least privilege IAM policies
- Regularly update and patch EC2 instances

## Troubleshooting

- **Terraform init fails**: Check your internet connection and AWS credentials
- **Apply fails**: Review error messages and ensure you have necessary AWS permissions
- **Can't connect to instances**: Verify security group rules and key pair configuration
- **ALB health checks failing**: Check userdata script execution and application logs
