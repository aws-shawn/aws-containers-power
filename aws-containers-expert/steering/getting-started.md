# Getting Started with AWS Container Expert Power

This guide will help you quickly get started with the AWS Container Expert Power for transforming container orchestration specifications between Kubernetes and Amazon ECS.

## Prerequisites

Before using the AWS Container Expert Power, ensure you have:

1. **Kiro IDE** installed and running
2. **AWS Credentials** configured:
   - AWS SSO configured, OR
   - AWS access keys in `~/.aws/credentials`
3. **uvx** installed (for MCP servers):
   ```bash
   # Install uv (includes uvx)
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
4. **kubectl** installed (for Kubernetes operations):
   ```bash
   # macOS
   brew install kubectl
   
   # Linux
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   chmod +x kubectl
   sudo mv kubectl /usr/local/bin/
   
   # Windows
   choco install kubernetes-cli
   ```
5. **AWS CLI** configured (optional but recommended):
   ```bash
   aws configure
   ```

## Quick Start

### 1. Verify Installation

First, verify the Power is installed and MCP servers are available:

```
@AWS Container Expert help
```

You should see the Power respond with available capabilities.

### 2. Configure AWS Settings

The Power uses AWS region and profile settings from `power.json`. Default values:
- Region: `us-west-2`
- Profile: `default`

To use different settings, update `AWS Container Expert-power/power.json`:

```json
{
  "configuration": {
    "awsRegion": "eu-west-2",
    "awsProfile": "my-profile"
  }
}
```

### 3. Your First Transformation

#### ECS to Kubernetes

If you have an existing ECS cluster:

```
@AWS Container Expert Convert my ECS service "my-service" from cluster "my-cluster" in us-west-2 to Kubernetes
```

The Power will:
1. Connect to ECS using the ECS MCP server
2. Retrieve service and task definitions
3. Generate Kubernetes manifests
4. Save them to your workspace

#### Kubernetes to ECS

If you have Kubernetes manifests in your workspace:

```
@AWS Container Expert Convert my Kubernetes deployment to ECS Fargate
```

The Power will:
1. Discover YAML files in your workspace
2. Parse Kubernetes resources
3. Generate ECS task and service definitions
4. Create Terraform modules for deployment

## Common Workflows

### Workflow 1: Migrate ECS Service to EKS

1. **Convert the service**:
   ```
   @AWS Container Expert Convert ECS cluster "prod-cluster" to Kubernetes
   ```

2. **Review generated manifests** in the output directory (default: `./output`)

3. **Validate manifests**:
   ```
   @AWS Container Expert Validate the generated manifests for EKS cluster "my-eks-cluster"
   ```

4. **Deploy to EKS**:
   ```
   @AWS Container Expert Deploy to EKS cluster "my-eks-cluster"
   ```

### Workflow 2: Migrate Kubernetes to ECS

1. **Ensure Kubernetes manifests are in workspace**

2. **Convert to ECS**:
   ```
   @AWS Container Expert Convert Kubernetes to ECS Fargate
   ```

3. **Review generated Terraform modules** in output directory

4. **Apply Terraform** (manually):
   ```bash
   cd output/terraform
   terraform init
   terraform plan
   terraform apply
   ```

### Workflow 3: Validate Existing Manifests

```
@AWS Container Expert Validate my Kubernetes manifests against EKS best practices
```

The Power will:
- Check manifest syntax
- Verify selector labels match
- Check for missing prerequisites
- Validate against AWS best practices

## Understanding MCP Servers

The AWS Container Expert Power uses two AWS-managed MCP servers:

### ECS MCP Server

Provides tools for:
- `list_clusters` - List ECS clusters in region
- `describe_service` - Get service details
- `describe_task_definition` - Get task definition
- `list_secrets` - List secrets referenced by tasks

### EKS MCP Server

Provides tools for:
- `list_clusters` - List EKS clusters in region
- `validate_manifest` - Validate Kubernetes YAML
- `apply_manifest` - Deploy to cluster
- `get_pod_status` - Check pod status
- `list_installed_controllers` - Check for controllers

The Power orchestrates these MCP tools automatically based on your requests.

## Configuration Options

### Secrets Strategy

Choose how to handle secrets when converting ECS to Kubernetes:

- **external-secrets** (default): Generate ExternalSecret resources
  - Requires: External Secrets Operator installed in cluster
  - Best for: Production environments with dynamic secret rotation

- **csi-driver**: Generate SecretProviderClass resources
  - Requires: Secrets Store CSI Driver installed in cluster
  - Best for: Direct AWS Secrets Manager integration

- **manual**: Generate instructions for manual secret creation
  - Best for: Development/testing environments

- **fetch**: Fetch secrets from AWS and create Kubernetes Secrets
  - Best for: Quick migrations, non-production environments

Set in `power.json`:
```json
{
  "configuration": {
    "secretsStrategy": "external-secrets"
  }
}
```

### Output Directory

Customize where generated files are written:

```json
{
  "configuration": {
    "outputDirectory": "./k8s-manifests"
  }
}
```

## Next Steps

- **ECS to Kubernetes**: See [ecs-to-kubernetes.md](ecs-to-kubernetes.md) for detailed workflow
- **Kubernetes to ECS**: See [kubernetes-to-ecs.md](kubernetes-to-ecs.md) for detailed workflow
- **Troubleshooting**: See [troubleshooting.md](troubleshooting.md) for common issues

## Tips

1. **Start with validation**: Always validate manifests before deploying
2. **Check prerequisites**: Ensure required controllers are installed (ALB Controller, External Secrets)
3. **Review generated files**: Always review generated manifests before applying
4. **Use version control**: Commit generated manifests to git
5. **Test in dev first**: Test transformations in development environment before production

## Getting Help

If you encounter issues:

1. Check [troubleshooting.md](troubleshooting.md)
2. Review MCP server logs in Kiro
3. Verify AWS credentials: `aws sts get-caller-identity`
4. Check MCP server status in Kiro Powers panel

## Example Commands

```
# List available ECS clusters
@AWS Container Expert List my ECS clusters in us-west-2

# Convert specific service
@AWS Container Expert Convert ECS service "api-service" from cluster "prod" to Kubernetes

# Validate before deployment
@AWS Container Expert Validate manifests in ./output for cluster "my-eks-cluster"

# Deploy with monitoring
@AWS Container Expert Deploy to EKS cluster "my-eks-cluster" and monitor progress

# Check deployment status
@AWS Container Expert Check status of deployment "my-app" in namespace "default"

# Rollback if needed
@AWS Container Expert Rollback deployment "my-app" in cluster "my-eks-cluster"
```
