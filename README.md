# Terraform AWS Infrastructure

Modular Terraform infrastructure for AWS covering VPC, EKS, RDS, ElastiCache, and S3 with remote state management and policy-as-code.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AWS Cloud                                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                     VPC                              │   │
│  │  ┌──────────────┐     ┌──────────────┐              │   │
│  │  │  Public Subnet│    │ Private Subnet│              │   │
│  │  │  - Bastion   │    │  - EKS Nodes  │              │   │
│  │  │  - NAT GW    │    │  - RDS        │              │   │
│  │  │  - ALB       │    │  - ElastiCache│              │   │
│  │  └──────────────┘     └──────────────┘              │   │
│  │                                                      │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │              EKS Cluster                      │   │   │
│  │  │  ┌────────┐ ┌────────┐ ┌────────────────┐   │   │   │
│  │  │  │ Node   │ │ Node   │ │  Managed       │   │   │   │
│  │  │  │ Group 1│ │ Group N│ │  Node Group    │   │   │   │
│  │  │  └────────┘ └────────┘ └────────────────┘   │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  │                                                      │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐   │   │
│  │  │    RDS     │  │ElastiCache │  │    S3      │   │   │
│  │  │ PostgreSQL │  │   Redis    │  │  Buckets   │   │   │
│  │  │ Multi-AZ   │  │  Cluster   │  │  + Policies│   │   │
│  │  └────────────┘  └────────────┘  └────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Terraform State (S3 + DynamoDB)            │   │
│  │  ┌──────────┐  ┌──────────┐                         │   │
│  │  │ S3 Bucket│  │DynamoDB  │                         │   │
│  │  │ State    │  │ Locking  │                         │   │
│  │  │ Encrypt  │  │ Table    │                         │   │
│  │  └──────────┘  └──────────┘                         │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Features

- **Modular Architecture**: Reusable Terraform modules for each component
- **Remote State**: S3 backend with DynamoDB locking
- **Multi-Environment**: Dev, Staging, Production with workspaces
- **Security Scanning**: Checkov and tfsec integration
- **IAM Least Privilege**: Granular IAM roles and policies
- **Encryption**: KMS encryption for all data at rest

## Project Structure

```
terraform-aws-infrastructure/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── eks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── rds/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── s3/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   ├── main.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       ├── backend.tf
│       └── terraform.tfvars
└── global/
    └── iam/
        ├── main.tf
        └── policies/
```

## Usage

### 1. Backend Setup

```bash
# Create S3 bucket and DynamoDB table for state
cd global/s3-backend
terraform init
terraform apply
```

### 2. Deploy VPC

```bash
cd environments/dev
terraform init -backend-config=backend.tfvars
terraform workspace new dev || terraform workspace select dev
terraform plan -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars
```

### 3. Deploy EKS Cluster

```bash
cd environments/dev
terraform apply -target=module.eks -var-file=terraform.tfvars
```

## VPC Module

```hcl
module "vpc" {
  source = "../../modules/vpc"

  environment = var.environment
  region      = var.region

  vpc_cidr = "10.0.0.0/16"
  
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.10.0/24", "10.0.20.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = false
  
  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

## EKS Module

```hcl
module "eks" {
  source = "../../modules/eks"

  cluster_name    = "production-eks"
  cluster_version = "1.28"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnet_ids

  node_groups = {
    main = {
      desired_capacity = 3
      max_capacity     = 10
      min_capacity     = 2

      instance_types = ["t3.medium", "t3.large"]
      disk_size      = 50
    }
  }

  enable_cluster_autoscaler = true
}
```

## RDS Module

```hcl
module "rds" {
  source = "../../modules/rds"

  identifier = "production-db"

  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.medium"

  allocated_storage     = 100
  max_allocated_storage = 500

  db_name  = "appdb"
  username = "app_user"
  password = random_password.db_password.result

  multi_az               = true
  backup_retention_period = 30

  vpc_id              = module.vpc.vpc_id
  subnet_ids          = module.vpc.private_subnet_ids
  allowed_security_group_ids = [module.eks.cluster_security_group_id]
}
```

## Commands

| Command | Description |
|---------|-------------|
| `terraform init` | Initialize Terraform working directory |
| `terraform validate` | Validate configuration files |
| `terraform plan` | Create execution plan |
| `terraform apply` | Apply infrastructure changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform workspace list` | List workspaces |
| `terraform state list` | List managed resources |
| `terraform output` | Show output values |

## Best Practices

- Use remote state with locking for team collaboration
- Implement module versioning with Git tags
- Use workspaces for environment isolation
- Tag all resources with consistent tags
- Regular `terraform plan` in CI/CD pipelines
- Use pre-commit hooks for terraform fmt
- Implement policy-as-code with Sentinel

## Security Considerations

- Never hardcode secrets — use Vault or AWS Secrets Manager
- Enable S3 bucket versioning for state files
- Encrypt state files with KMS
- Use IAM roles with least privilege
- Scan configurations with Checkov and tfsec
- Enable S3 bucket replication for DR
- Use VPC endpoints for AWS services
