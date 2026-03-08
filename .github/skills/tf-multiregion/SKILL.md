---
name: tf-multiregion
description: Use this skill when generating Terraform for multi-region AWS deployments. Ensures consistency, modularity, and best practices across all infrastructure-as-code.
category: infrastructure
version: 1.0.0
---

# Terraform Multi-Region Architecture Standards

This skill defines the standards and patterns for generating Terraform configurations that deploy infrastructure across multiple AWS regions with consistency, scalability, and maintainability.

## Core Principles

1. **Modularity**: Each component (VPC, RDS, networking) is a reusable module
2. **Multi-Region Pattern**: Use providers.tf to define region-specific configurations
3. **State Management**: Remote state with locking and teams support
4. **Consistency**: All resources follow naming conventions and tagging standards
5. **Documentation**: Every module and resource includes clear comments

## Mandatory Standards

### 1. Project Structure

```
terraform/
├── main.tf                    # Root module orchestration
├── providers.tf               # Provider and backend configuration
├── variables.tf               # Input variables
├── outputs.tf                 # Output values
├── terraform.tfvars          # Variable values (non-sensitive)
├── terraform.tfvars.example  # Template for variables
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── database/
│   ├── networking/
│   ├── compute/
│   └── monitoring/
├── locals/
│   ├── common.tf              # Shared locals
│   └── region-specific.tf     # Region-specific locals
├── .gitignore
└── README.md
```

### 2. Naming Convention

**Resource naming format**: `{project}-{environment}-{resource_type}-{region}`

Examples:
```hcl
# Good
"api-prod-vpc-eu-west-1"
"api-prod-rds-main-eu-west-1"
"api-prod-alb-eu-west-1"

# Bad
"vpc123"
"my_database"
"prod-network"  # Missing project identifier
```

### 3. Mandatory Tagging

Every resource MUST include these tags:
```hcl
tags = {
  Project     = var.project_name
  Environment = var.environment
  Region      = var.target_region
  CostCenter  = var.cost_center
  ManagedBy   = "Terraform"
  CreatedDate = formatdate("YYYY-MM-DD", timestamp())
  Compliance  = var.compliance_requirement  # e.g., "GDPR", "HIPAA"
}
```

### 4. Required Configuration Files

#### providers.tf
```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" {
    bucket         = "{project}-terraform-state"
    key            = "{environment}/terraform.tfstate"
    region         = "us-east-1"  # State in primary region
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

provider "aws" {
  for_each = toset(var.target_regions)
  alias    = each.value
  region   = each.value
  
  default_tags {
    tags = local.common_tags
  }
}

locals {
  common_tags = {
    Project     = var.project_name
    ManagedBy   = "Terraform"
    Environment = var.environment
  }
}
```

#### variables.tf - Required Variables
```hcl
variable "project_name" {
  type        = string
  description = "Project identifier (e.g., 'api', 'data-platform')"
  validation {
    condition     = can(regex("^[a-z0-9-]+$", var.project_name))
    error_message = "Project name must be lowercase alphanumeric with hyphens."
  }
}

variable "environment" {
  type        = string
  description = "Environment (dev, staging, prod)"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "target_regions" {
  type        = list(string)
  description = "List of AWS regions for deployment (e.g., ['eu-west-1', 'us-east-1'])"
  
  validation {
    condition     = length(var.target_regions) > 0
    error_message = "At least one region must be specified."
  }
}

variable "cost_center" {
  type        = string
  description = "Cost center for billing and cost allocation"
}

variable "compliance_requirement" {
  type        = string
  description = "Compliance requirement (GDPR, HIPAA, SOC2, None)"
  default     = "None"
}
```

### 5. Module Pattern - app-standard-v3

All modules follow this structure:

#### Module: vpc
```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-vpc-${var.region}"
    }
  )
}

resource "aws_subnet" "private" {
  for_each = var.private_subnets

  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az

  tags = merge(
    var.tags,
    {
      Name = "${var.project_name}-private-subnet-${each.key}"
      Type = "Private"
    }
  )
}

# Proper outputs
output "vpc_id" {
  value       = aws_vpc.main.id
  description = "VPC ID for cross-stack references"
}
```

#### Module: variables.tf
```hcl
variable "project_name" {
  type        = string
  description = "Project identifier"
}

variable "region" {
  type        = string
  description = "AWS region"
}

variable "tags" {
  type        = map(string)
  description = "Tags to apply to all resources"
  default     = {}
}

variable "cidr_block" {
  type        = string
  description = "CIDR block for VPC"
  validation {
    condition     = can(cidrhost(var.cidr_block, 0))
    error_message = "Must be a valid CIDR block."
  }
}
```

### 6. Multi-Region Instantiation

**Root main.tf - Proper Multi-Region Pattern**:
```hcl
module "vpc" {
  for_each = toset(var.target_regions)

  source = "./modules/vpc"
  
  project_name = var.project_name
  region       = each.value
  cidr_block   = var.vpc_cidrs[each.value]
  
  providers = {
    aws = aws.${each.value}  # Region-specific provider
  }
  
  tags = {
    Region = each.value
  }
}

module "rds" {
  for_each = toset(var.target_regions)

  source = "./modules/database"
  
  project_name = var.project_name
  region       = each.value
  vpc_id       = module.vpc[each.value].vpc_id
  db_name      = var.database_name
  
  providers = {
    aws = aws.${each.value}
  }
}
```

### 7. Variables Configuration File

**terraform.tfvars**:
```hcl
project_name           = "api"
environment            = "prod"
cost_center            = "eng-platform"
compliance_requirement = "GDPR"

target_regions = ["eu-west-1", "us-east-1"]

vpc_cidrs = {
  "eu-west-1" = "10.0.0.0/16"
  "us-east-1" = "10.1.0.0/16"
}

database_name = "apidb"
```

## Mandatory Patterns

### 1. State Management
- Always use S3 backend with encryption
- Enable state locking with DynamoDB
- Enable versioning on state bucket
- Restrict IAM access to state

### 2. Remote State References
```hcl
# Good: Use outputs for cross-stack references
output "vpc_id" {
  value = aws_vpc.main.id
}

# Bad: Hard-code resource IDs
vpc_id = "vpc-12345678"
```

### 3. Conditional Deployment by Region
```hcl
# Good: Use locals for region-specific settings
locals {
  region_config = {
    "eu-west-1" = {
      enable_encryption = true
      backup_retention  = 30
    }
    "us-east-1" = {
      enable_encryption = true
      backup_retention  = 7
    }
  }
}
```

### 4. High Availability Patterns
```hcl
# Multi-AZ by default for critical resources
resource "aws_db_instance" "main" {
  multi_az = var.environment == "prod" ? true : false
  
  # Always enable backups
  backup_retention_period = var.environment == "prod" ? 30 : 7
}
```

### 5. Security Group Standards
```hcl
# Always use clear descriptions
resource "aws_security_group" "alb" {
  description = "Allow inbound HTTPS, outbound to all"
  
  ingress {
    description = "HTTPS from internet"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### 6. Encryption Requirements
```hcl
# All storage must be encrypted
resource "aws_s3_bucket_server_side_encryption_configuration" "bucket" {
  bucket = aws_s3_bucket.main.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Database encryption
resource "aws_db_instance" "main" {
  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn
}
```

## Documentation Standards

Every module must include a README.md:
```markdown
# VPC Module

## Purpose
Creates a VPC with public/private subnets across multiple AZs.

## Usage
\```hcl
module "vpc" {
  source = "./modules/vpc"
  project_name = "my-project"
  region = "eu-west-1"
  cidr_block = "10.0.0.0/16"
}
\```

## Inputs
- project_name: Project identifier
- region: AWS region
- cidr_block: VPC CIDR block

## Outputs
- vpc_id: VPC ID

## Notes
- Multi-AZ by default
- Requires providers.tf with region alias
```

## Code Comments Standards

```hcl
# ============================================================================
# VPC Configuration - Primary infrastructure foundation
# 
# This VPC spans multiple availability zones for high availability.
# All subnets are created with proper tagging for cost allocation.
# ============================================================================

resource "aws_vpc" "main" {
  # ...
}

# Database subnet group for multi-AZ RDS deployment
resource "aws_db_subnet_group" "main" {
  # ...
}
```

## This Skill Should Generate

1. ✅ Properly structured terraform/ directory
2. ✅ providers.tf with multi-region configuration
3. ✅ Modular code using app-standard-v3 pattern
4. ✅ All resources properly tagged
5. ✅ Encryption enabled by default
6. ✅ Multi-AZ deployments
7. ✅ Clear documentation in README files
8. ✅ Validation rules in variables
9. ✅ Proper remote state configuration
10. ✅ Security best practices throughout
