---
name: aws-container-expert
displayName: AWS Container Expert
version: 0.1.0
description: Transform container orchestration specs between Kubernetes and Amazon ECS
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
mcpServers:
  - eks
  - ecs
---

# AWS Container Expert Power

Transform container orchestration specifications between Kubernetes and Amazon ECS.

## Overview

The AWS Container Expert Power enables seamless migration of containerized workloads between Amazon EKS (Kubernetes) and Amazon ECS (Fargate). It leverages AWS-managed MCP servers for EKS and ECS to provide intelligent transformations with built-in best practices validation.

## Complementary Powers

This power works standalone, but can be enhanced with:

- **cloud-architect**: Provides broader AWS knowledge, pricing information, and cross-service troubleshooting when container issues involve VPC, IAM, load balancers, or other AWS services beyond EKS/ECS. Particularly useful for:
  - Architecture decisions (Fargate vs EC2, networking design)
  - Cost optimization and pricing comparisons
  - Regional availability of AWS features
  - Troubleshooting issues that span multiple AWS services
  - AWS Well-Architected framework guidance

## Features

- **ECS → Kubernetes**: Convert ECS services to Kubernetes manifests
  - Deployments with proper resource limits
  - Services with correct selector labels
  - Ingress from Application Load Balancers
  - External Secrets from Secrets Manager/SSM
  - ServiceAccounts with IRSA annotations

- **Kubernetes → ECS**: Convert Kubernetes manifests to ECS resources
  - Task Definitions with Fargate configuration
  - Service Definitions with ALB integration
  - Terraform modules for infrastructure
  - SSM parameters from ConfigMaps/Secrets

- **Validation**: Validate manifests before deployment
  - Check for missing prerequisites
  - Verify selector label consistency
  - Validate against AWS best practices
  - Detect missing controllers

- **Deployment**: Deploy directly to EKS
  - Apply manifests in correct order
  - Monitor deployment progress
  - Retrieve service endpoints
  - Rollback on failure

## Onboarding

### Step 1: Validate Prerequisites

Before using this power, verify the following tools and permissions are configured:

#### Required Tools

1. **Python 3.10 or higher**: Required for the MCP servers
   - Verify with: `python3 --version`
   - If not installed or version is too old, guide user to install from https://www.python.org/downloads/
   - **CRITICAL**: Python 3.10+ is mandatory. Do not proceed with older versions.

2. **uv package manager**: Required to run the MCP servers
   - Verify with: `uvx --version`
   - If not installed, guide user to install from https://docs.astral.sh/uv/getting-started/installation/
   - The uv package manager automatically downloads and runs the MCP servers, no separate installation needed

3. **AWS CLI**: Required for AWS authentication
   - Verify with: `aws --version`
   - If not installed, guide user to install from https://aws.amazon.com/cli/

4. **AWS Credentials**: Must be configured with appropriate IAM permissions
   - Verify with: `aws sts get-caller-identity`
   - If not configured, guide user to run `aws configure` or set up AWS SSO
   - AWS credentials must be available in the environment (via `~/.aws/credentials`, environment variables, or SSO)

5. **kubectl**: Required for Kubernetes operations and EKS cluster interactions
   - Verify with: `kubectl version --client`
   - If not installed, guide user to install from https://kubernetes.io/docs/tasks/tools/
   - kubectl is needed to validate manifests, deploy to EKS, and check deployment status

#### Required IAM Permissions

The AWS profile/credentials must have the following IAM permissions:

**For EKS MCP Server:**
- `eks-mcp:InvokeMcp` - Required for initialization and retrieving available tools
- `eks-mcp:CallReadOnlyTool` - Required for read-only operations
- `eks-mcp:CallPrivilegedTool` - Required for write operations (cluster creation, modifications)
- EKS-related permissions for reading clusters, accessing CloudWatch logs, viewing Kubernetes resources

**For ECS MCP Server:**
- ECS read permissions (listing clusters, describing services and tasks)
- CloudWatch Logs read access (for container log retrieval)
- VPC and networking read permissions (for network configuration inspection)

**Sample IAM Policy:**
Refer to the AWS documentation for complete policy examples:
- EKS: https://docs.aws.amazon.com/eks/latest/userguide/security_iam_service-with-iam.html
- ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security_iam_service-with-iam.html

**CRITICAL**: If any prerequisite is missing or IAM permissions are insufficient, DO NOT proceed. Explain what's missing and provide installation/configuration guidance.

### Step 2: Configure MCP Server Credentials

The MCP servers require explicit AWS credential configuration to authenticate with AWS services. This is the most common setup issue.

#### Automatic Configuration (Recommended)

When you activate this power, Kiro automatically configures the MCP servers with your current AWS credentials. However, if you encounter "Unable to locate credentials" errors, follow the manual configuration steps below.

#### Manual Configuration

If the MCP servers show "Unable to locate credentials" errors, you need to manually add AWS credentials to the MCP configuration:

1. **Locate your MCP configuration file**:
   - User-level: `~/.kiro/settings/mcp.json`
   - Workspace-level: `.kiro/settings/mcp.json`

2. **Get your current AWS credentials**:
   ```bash
   # Check your current AWS profile
   echo $AWS_PROFILE

   # Check your current AWS region
   echo $AWS_REGION
   aws configure get region

   # Verify credentials work
   aws sts get-caller-identity
   ```

3. **Update the MCP configuration**:

   The power's `mcp.json` includes placeholder values that need to be replaced with your actual AWS credentials:

   ```json
   {
     "mcpServers": {
       "eks": {
         "command": "uvx",
         "args": ["awslabs.eks-mcp-server"],
         "env": {
           "FASTMCP_LOG_LEVEL": "ERROR",
           "AWS_PROFILE": "REPLACE_WITH_YOUR_AWS_PROFILE",
           "AWS_REGION": "REPLACE_WITH_YOUR_AWS_REGION"
         }
       },
       "ecs": {
         "command": "uvx",
         "args": ["--from", "awslabs-ecs-mcp-server", "ecs-mcp-server"],
         "env": {
           "FASTMCP_LOG_LEVEL": "ERROR",
           "AWS_PROFILE": "REPLACE_WITH_YOUR_AWS_PROFILE",
           "AWS_REGION": "REPLACE_WITH_YOUR_AWS_REGION"
         }
       }
     }
   }
   ```

   **Replace the placeholder values** with your actual AWS credentials:
   - `REPLACE_WITH_YOUR_AWS_PROFILE` → Your AWS profile name (e.g., "default", "AdministratorAccess-123456789")
   - `REPLACE_WITH_YOUR_AWS_REGION` → Your AWS region (e.g., "us-west-2", "eu-west-1")

   If you're using Kiro's power system, the configuration may be in your user-level MCP config at `~/.kiro/settings/mcp.json` under the `powers.mcpServers` section.

4. **Save the configuration file**

5. **Restart the MCP servers**:
   - In Kiro, go to the MCP Server panel
   - Restart both the EKS and ECS servers
   - Or restart Kiro entirely

#### Alternative: Environment Variables

Instead of modifying the MCP configuration, you can set environment variables before starting Kiro:

```bash
export AWS_PROFILE=your-profile-name
export AWS_REGION=your-region

# Then start Kiro from this terminal
```

#### Verification

After configuration, test the MCP server connectivity:

1. **Test ECS server**:
   - Try listing ECS clusters
   - Should return cluster ARNs without credential errors

2. **Test EKS server**:
   - Try listing API versions for an existing cluster
   - Should return Kubernetes API versions without credential errors

### Step 3: Verify MCP Server Connectivity

After prerequisites and credentials are configured:

- The EKS and ECS MCP servers use AWS SigV4 authentication via mcp-proxy-for-aws
- They connect to AWS-hosted endpoints: `https://eks-mcp.us-west-2.api.aws/mcp` and `https://ecs-mcp.us-west-2.api.aws/mcp`
- Authentication uses the configured AWS credentials from Step 2

**If connection still fails, check**:
1. AWS credentials are valid: `aws sts get-caller-identity`
2. IAM permissions are correctly configured
3. Network connectivity to AWS services
4. Python and uv are correctly installed
5. MCP server logs in Kiro for specific error messages

## When to Load Steering Files

Load the appropriate steering file based on the user's task:

- **Getting started or general questions** → `steering/getting-started.md`
- **Converting ECS to Kubernetes** → `steering/ecs-to-kubernetes.md`
- **Converting Kubernetes to ECS** → `steering/kubernetes-to-ecs.md`
- **Troubleshooting errors or issues** → `steering/troubleshooting.md`

## Configuration Options

### Secrets Strategy

When converting ECS to Kubernetes, you can choose how to handle secrets:

- `external-secrets`: Generate ExternalSecret resources (requires External Secrets Operator)
- `csi-driver`: Generate SecretProviderClass (requires Secrets Store CSI Driver)
- `manual`: Generate instructions for manual secret creation
- `fetch`: Fetch from AWS and create Kubernetes Secrets (default)

### Output Directory

By default, generated files are written to `./output` in your workspace. Users can specify a different location when requesting a transformation.

## MCP Servers

This Power requires AWS-managed MCP servers:

- **EKS MCP Server**: For EKS operations and validation
- **ECS MCP Server**: For ECS resource retrieval

These are configured in `mcp.json` and launched by Kiro when the Power is activated.

## Best Practices

The Power leverages AWS best practices through MCP servers:

- **EKS Best Practices**: https://docs.aws.amazon.com/eks/latest/best-practices/
- **ECS Best Practices**: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-best-practices.html

The MCP servers provide:
- Validation against best practices
- Recommendations for improvements
- Auto-fix suggestions

## Troubleshooting

See [troubleshooting.md](steering/troubleshooting.md) for common issues and solutions.

### MCP Server Credential Issues

**Problem**: "Unable to locate credentials" errors when using MCP servers

**Solution**:
1. Verify AWS CLI works: `aws sts get-caller-identity`
2. Check environment variables: `echo $AWS_PROFILE $AWS_REGION`
3. Follow the manual MCP configuration steps in Step 2 above
4. Restart MCP servers in Kiro
5. Check MCP server logs for specific error details

### MCP Server Not Available

If MCP servers fail to start:

1. Verify `uvx` is installed:
   ```bash
   uvx --version
   ```

2. Check AWS credentials:
   ```bash
   aws sts get-caller-identity --profile <your-profile>
   ```

3. Check MCP server logs in Kiro

### Validation Errors

If manifests fail validation:

1. Review error messages from EKS MCP server
2. Check for missing prerequisites (controllers)
3. Verify selector labels match between Deployment and Service
4. Ensure referenced Secrets/ConfigMaps exist

### Deployment Failures

If deployment fails:

1. Check pod logs using EKS MCP server
2. Verify cluster has sufficient resources
3. Check IAM permissions for IRSA
4. Review security group configurations

## Examples

Example transformations are documented in the steering files:
- See `steering/ecs-to-kubernetes.md` for ECS to Kubernetes examples
- See `steering/kubernetes-to-ecs.md` for Kubernetes to ECS examples
- See `steering/getting-started.md` for quick start examples

## Power Structure

```
AWS Container Expert-power/
├── mcp.json               # MCP server configuration
├── POWER.md              # This file
└── steering/             # AI agent guidance files
    ├── getting-started.md
    ├── ecs-to-kubernetes.md
    ├── kubernetes-to-ecs.md
    └── troubleshooting.md
```

This Power is documentation-only. The AI agent reads the steering files and orchestrates MCP server calls to perform transformations.

## License

Apache 2.0 - See LICENSE file

## Support

- GitHub Issues: <repository-url>/issues
- Documentation: See `steering/` directory
- AWS Best Practices: Provided through MCP servers