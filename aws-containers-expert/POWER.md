---
name: aws-containers-expert
displayName: AWS Containers Expert
version: 0.2.0
description: Transform container orchestration specs between Amazon EKS and Amazon ECS
keywords:
  - kubernetes
  - ecs
  - containers
  - migration
  - aws
  - fargate
  - eks
author: Shawn OConnor
license: Apache-2.0
requiresPlanning: true
securityLevel: high
secretHandling: reference-only
mcpServers:
  - eks
  - ecs
---

# AWS Containers Expert Power

Transform container orchestration specifications between Amazon EKS and Amazon ECS with built-in security validation and best practices.

## Overview

The AWS Containers Expert Power enables seamless migration of containerized workloads between Amazon EKS and Amazon ECS (Fargate). It leverages AWS-managed MCP servers for EKS and ECS to provide intelligent transformations with built-in best practices validation.

**🔒 Security Notice**: This power handles sensitive infrastructure and secrets. All operations require structured planning and follow strict security protocols.

## Key Capabilities

- **ECS → EKS**: Convert ECS services to Kubernetes manifests with IRSA integration
- **EKS → ECS**: Convert Kubernetes manifests to ECS Task Definitions with Fargate
- **Security Validation**: Reference-only secret handling with validation gates
- **Best Practices**: Built-in AWS Well-Architected framework guidance
- **Deployment Support**: Guided deployment with rollback capabilities

## Workflow

**All migrations follow this structured process:**

1. **Load Steering File** - Understand migration methodology
2. **Create Migration Plan** - Structured planning with security assessment  
3. **Execute with Validation** - Phased implementation with approval gates

## Available Steering Files

Load the appropriate steering file based on your migration:

- **Getting started**: `#steering/getting-started.md` - Setup and first migration
- **ECS → EKS**: `#steering/ecs-to-kubernetes.md` - ECS to Kubernetes conversion
- **EKS → ECS**: `#steering/kubernetes-to-ecs.md` - Kubernetes to ECS conversion
- **Troubleshooting**: `#steering/troubleshooting.md` - Common issues and solutions

## MCP Servers

This power includes AWS-managed MCP servers:

### eks
- **Purpose**: EKS cluster operations, manifest validation, and deployment
- **Command**: `uvx awslabs.eks-mcp-server`
- **Authentication**: Uses your configured AWS credentials automatically

### ecs  
- **Purpose**: ECS resource retrieval, task definition generation
- **Command**: `uvx --from awslabs-ecs-mcp-server ecs-mcp-server`
- **Authentication**: Uses your configured AWS credentials automatically

## Prerequisites

**Required Tools:**
- Python 3.10+ (`python3 --version`)
- uv package manager (`uvx --version`)
- AWS CLI configured (`aws sts get-caller-identity`)
- kubectl (`kubectl version --client`)

**AWS Configuration:**
- AWS credentials configured (CLI, SSO, or environment variables)
- Optional: Set specific profile (`export AWS_PROFILE=your-profile`)
- Optional: Set specific region (`export AWS_REGION=your-region`)

**Required Permissions:**
- EKS cluster access for Kubernetes operations
- ECS read permissions for service discovery
- Secrets Manager/SSM read access for secret references
- CloudWatch Logs access for troubleshooting

## Configuration

### Secrets Strategy

Choose how to handle secrets during migration:

- `reference-only`: Use ARNs/names only (default, secure)
- `external-secrets`: Generate ExternalSecret resources
- `csi-driver`: Generate SecretProviderClass resources
- `manual`: Generate setup instructions

**Security**: The deprecated `fetch` strategy has been removed due to security risks.

### Output Directory

Generated files are written to `./migration-output/` by default. Specify custom location when requesting transformations.

## Security Features

- **Reference-only secrets**: Never exposes actual secret values
- **Validation gates**: Security checks at each migration phase
- **Approval requirements**: User consent for security-sensitive operations
- **Audit trail**: Complete logging of all operations

## Best Practices

The power enforces AWS best practices through MCP servers:

- **EKS Best Practices**: https://docs.aws.amazon.com/eks/latest/best-practices/
- **ECS Best Practices**: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-best-practices.html
- **Security**: AWS Well-Architected security pillar compliance
- **Cost Optimization**: Resource right-sizing recommendations

## Example Workflows

### ECS to EKS Migration
```bash
# 1. Load steering guidance
#steering/ecs-to-kubernetes.md

# 2. Create migration plan with security assessment
# 3. Convert ECS services to Kubernetes manifests
# 4. Validate and deploy with approval gates
```

### EKS to ECS Migration  
```bash
# 1. Load steering guidance
#steering/kubernetes-to-ecs.md

# 2. Create migration plan with resource inventory
# 3. Convert Kubernetes manifests to ECS Task Definitions
# 4. Deploy to Fargate with validation
```

## Complementary Powers

This power works standalone but can be enhanced with:

- **cloud-architect**: Broader AWS knowledge, pricing, cross-service troubleshooting
- **terraform**: Infrastructure as Code for supporting resources
- **aws-infrastructure-as-code**: CDK-based infrastructure deployment

## Configuration

### AWS Credentials

The power automatically uses your configured AWS credentials. No manual MCP configuration required.

**Setup Options:**
1. **AWS CLI**: `aws configure` (recommended)
2. **AWS SSO**: `aws sso login --profile your-profile`
3. **Environment variables**: `AWS_PROFILE`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, etc.

**For specific profiles/regions:**
```bash
export AWS_PROFILE=your-profile-name
export AWS_REGION=us-west-2
```

### Verification

Test your setup:
```bash
# Verify AWS access
aws sts get-caller-identity

# Test MCP servers (after power activation)
# ECS: List clusters should return without errors
# EKS: List API versions should return Kubernetes versions
```

## Support

- **Documentation**: See `steering/` directory for detailed guides
- **AWS Best Practices**: Provided through MCP servers
- **Security Issues**: Report immediately following incident response procedures

## Power Structure

```
aws-container-expert/
├── mcp.json               # MCP server configuration
├── POWER.md              # This overview file
└── steering/             # Detailed guidance files
    ├── getting-started.md
    ├── ecs-to-kubernetes.md
    ├── kubernetes-to-ecs.md
    └── troubleshooting.md
```

This power is documentation-only with security controls. The AI agent reads steering files for guidance and orchestrates MCP server calls with validation gates and user approval requirements.

## License

Apache 2.0 - See LICENSE file