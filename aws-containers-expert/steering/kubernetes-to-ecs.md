# EKS to ECS Migration Steering Guide

This guide provides a secure, spec-driven approach for migrating containerized applications from Amazon EKS to Amazon ECS, leveraging MCP servers for best practices and AWS Well-Architected guidance.

## 🚨 MANDATORY WORKFLOW

**Before any migration work begins:**

### Step 0: Create Migration Specification using the Kiro Spec System
1. **Use Kiro Spec System** to create a detailed migration specification
2. **Include security assessment** - How will secrets and sensitive data be handled?
3. **Define success criteria** - Performance, security, and functional requirements
4. **Plan rollback strategy** - How to revert if migration fails
5. **Get explicit user approval** for the migration specification

**Only proceed after spec is approved by user.**

## Overview

EKS to ECS migration follows a secure, four-phase approach with MCP server guidance:

1. **Discovery Phase**: EKS MCP server inventories current state
2. **Planning Phase**: Both MCP servers provide architecture guidance  
3. **Transformation Phase**: ECS MCP server guides secure conversion
4. **Deployment Phase**: ECS MCP server ensures best practices deployment

**Security Promise**: All operations use reference-only secret handling and require user approval for sensitive operations.

## Phase 1: Discovery and Assessment

### Step 1.1: Initialize Migration Workspace

Create structured workspace for migration artifacts:

```bash
# Create timestamped migration workspace
mkdir migration-eks-to-ecs-$(date +%Y%m%d-%H%M%S)
cd migration-eks-to-ecs-*

# Create phase directories
mkdir -p {01-discovery,02-planning,03-transformation,04-deployment}
mkdir -p 01-discovery/{inventory,security-assessment,dependencies}
mkdir -p 02-planning/{architecture,resource-mapping,security-strategy}
mkdir -p 03-transformation/{ecs-configs,terraform,validation}
mkdir -p 04-deployment/{logs,monitoring,rollback}
```

### Step 1.2: EKS Resource Discovery (Using EKS MCP Server)

**Use EKS MCP server to inventory current deployment:**

```bash
# Let EKS MCP server discover and analyze resources
# MCP will provide:
# - Cluster configuration and version
# - Workload inventory (deployments, services, ingress)
# - Security configuration (RBAC, network policies, service accounts)
# - Resource utilization and performance metrics
# - Dependencies and external integrations
```

**Key Discovery Areas:**
- **Workloads**: Deployments, StatefulSets, DaemonSets, Jobs
- **Networking**: Services, Ingress, NetworkPolicies
- **Security**: ServiceAccounts, RBAC, Pod Security Standards
- **Storage**: PersistentVolumes, StorageClasses
- **Configuration**: ConfigMaps, Secrets (reference-only)
- **Monitoring**: ServiceMonitors, PrometheusRules

### Step 1.3: Security Assessment (Critical)

**Security validation using EKS MCP server:**

```bash
# Security posture analysis
# - Container security configuration
# - Network isolation assessment  
# - Secret management review (NEVER read actual values)
# - RBAC and IAM integration analysis
# - Compliance posture evaluation
```

**🔒 Security Requirements:**
- **Reference-only secrets**: Document secret ARNs/names, never values
- **Network security**: Analyze but don't expose security group rules
- **Access patterns**: Document IAM roles and policies by reference
- **Compliance**: Identify security standards and requirements

### Step 1.4: Generate Discovery Report

Create comprehensive assessment report:

```markdown
# EKS Discovery Report

## Cluster Overview
- Cluster name, version, and configuration
- Node groups and capacity
- Networking configuration (VPC, subnets)

## Workload Inventory  
- Application deployments and their configurations
- Resource requirements and utilization
- Health check and monitoring configuration

## Security Posture
- Service account and RBAC configuration
- Network policies and security groups
- Secret management approach (reference-only)
- Compliance and governance requirements

## Dependencies
- External services and integrations
- Load balancers and ingress configuration
- Storage and database dependencies
- Monitoring and logging setup

## Migration Complexity Assessment
- Low/Medium/High complexity rating
- Key challenges and considerations
- Recommended migration approach
```

**🚨 User Approval Gate**: Present discovery report for review and approval before proceeding.

## Phase 2: Architecture Planning

### Step 2.1: ECS Architecture Design (Using ECS MCP Server)

**Leverage ECS MCP server for architecture recommendations:**

```bash
# ECS MCP server provides:
# - Optimal Fargate SKU recommendations
# - Security-hardened task definition patterns
# - Network architecture best practices
# - Monitoring and logging configuration
# - Auto-scaling and deployment strategies
```

**Architecture Decisions (User Input Required):**
- **Compute Strategy**: Fargate vs EC2, capacity planning
- **Networking**: VPC reuse vs new, subnet strategy, security groups
- **Load Balancing**: ALB configuration, certificate management
- **Storage**: EFS integration, temporary storage requirements
- **Monitoring**: CloudWatch configuration, Container Insights

### Step 2.2: Resource Mapping Strategy

**Define conversion approach with MCP guidance:**

```yaml
# Resource Mapping (EKS → ECS)
kubernetes_deployment: ecs_task_definition + ecs_service
kubernetes_service: alb_target_group + listener_rules  
kubernetes_ingress: application_load_balancer
kubernetes_configmap: ssm_parameters (String type)
kubernetes_secret: ssm_parameters (SecureString type) # REFERENCE-ONLY
kubernetes_serviceaccount: ecs_task_role + execution_role
kubernetes_hpa: ecs_auto_scaling_policy
```

### Step 2.3: Security Strategy Definition

**Security approach with user approval:**

```markdown
# Security Strategy

## Secret Management
- Strategy: reference-only (secure, recommended)
- Source: Kubernetes secrets → SSM Parameter Store
- Approach: Document ARNs/names, never copy actual values
- Validation: Ensure no secret values in any generated files

## Network Security  
- VPC: [Reuse existing / Create new]
- Subnets: Private subnet placement for tasks
- Security Groups: Least privilege access rules
- Encryption: In-transit and at-rest encryption

## IAM Strategy
- Task Role: Application-level permissions
- Execution Role: ECS service permissions  
- Principle: Least privilege access
- Integration: Existing IAM roles vs new roles

## Compliance Requirements
- [List applicable compliance frameworks]
- [Security scanning and validation requirements]
- [Audit and logging requirements]
```

**🚨 User Approval Gate**: Review and approve architecture and security strategy.

## Phase 3: Secure Transformation

### Step 3.1: ECS Configuration Generation (Using ECS MCP Server)

**Generate ECS configurations with MCP server guidance:**

```bash
# ECS MCP server provides:
# - Security-hardened task definitions
# - Optimal resource allocation
# - Best practices compliance
# - Validation and error checking
```

**Task Definition Generation Pattern:**
```json
{
  "family": "{app-name}",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "{optimized-cpu-units}",
  "memory": "{optimized-memory}",
  "taskRoleArn": "{least-privilege-task-role}",
  "executionRoleArn": "{execution-role}",
  "containerDefinitions": [
    {
      "name": "{container-name}",
      "image": "{ecr-image-uri}",
      "essential": true,
      "user": "1001:1001",
      "readonlyRootFilesystem": true,
      "secrets": [
        {
          "name": "{env-var-name}",
          "valueFrom": "arn:aws:ssm:{region}:{account}:parameter/{param-name}"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/{app-name}",
          "awslogs-region": "{region}",
          "awslogs-stream-prefix": "ecs",
          "awslogs-create-group": "true"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:{port}{health-path} || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 60
      }
    }
  ]
}
```

### Step 3.2: Security Validation (Critical)

**Validate all generated configurations:**

```python
# Security Validation Function
def validate_ecs_security(task_definition, service_config):
    """Validate ECS configuration for security compliance"""
    
    security_checks = {
        'no_root_user': check_non_root_user(task_definition),
        'readonly_filesystem': check_readonly_filesystem(task_definition),
        'private_subnets': check_private_subnet_placement(service_config),
        'secrets_by_reference': validate_secret_references(task_definition),
        'no_secret_values': scan_for_secret_values(task_definition),
        'least_privilege_iam': validate_iam_permissions(task_definition),
        'encryption_enabled': check_encryption_settings(task_definition)
    }
    
    # Fail if any security check fails
    failed_checks = [check for check, passed in security_checks.items() if not passed]
    if failed_checks:
        raise SecurityError(f"Security validation failed: {failed_checks}")
    
    return True
```

### Step 3.3: Infrastructure as Code Generation

**Generate Terraform with ECS MCP server best practices:**

```hcl
# Security-hardened ECS infrastructure
resource "aws_ecs_cluster" "main" {
  name = var.cluster_name

  setting {
    name  = "containerInsights"
    value = "enabled"
  }

  configuration {
    execute_command_configuration {
      logging = "OVERRIDE"
      log_configuration {
        cloud_watch_log_group_name = aws_cloudwatch_log_group.ecs_exec.name
      }
    }
  }

  tags = var.tags
}

# KMS encryption for logs
resource "aws_kms_key" "logs" {
  description             = "ECS logs encryption key"
  deletion_window_in_days = 7
  enable_key_rotation     = true
}

# CloudWatch log group with encryption
resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.app_name}"
  retention_in_days = var.log_retention_days
  kms_key_id        = aws_kms_key.logs.arn

  tags = var.tags
}
```

**🚨 User Approval Gate**: Review generated configurations and approve before deployment.

## Phase 4: Deployment and Validation

### Step 4.1: Pre-Deployment Validation

**Comprehensive validation using ECS MCP server:**

```bash
# Pre-deployment checks
# - Task definition validation
# - IAM role and policy validation
# - Network configuration verification
# - Security compliance verification
# - Resource availability confirmation
```

### Step 4.2: Phased Deployment Strategy

**Deploy with monitoring and rollback capability:**

```bash
# Deployment phases:
# 1. Create ECS cluster and supporting infrastructure
# 2. Deploy task definition (without service)
# 3. Create and configure load balancer
# 4. Deploy ECS service with minimal capacity
# 5. Validate functionality and performance
# 6. Scale to full capacity
# 7. Update DNS/routing (if applicable)
```

### Step 4.3: Post-Deployment Validation

**Comprehensive validation with user approval:**

```markdown
# Validation Checklist

## Functional Validation
- [ ] Application starts successfully
- [ ] Health checks passing
- [ ] API endpoints accessible
- [ ] Database connectivity working
- [ ] External integrations functioning

## Security Validation  
- [ ] Containers running as non-root
- [ ] Network isolation confirmed
- [ ] Secrets properly referenced (no values exposed)
- [ ] IAM permissions working with least privilege
- [ ] Encryption enabled for logs and storage

## Performance Validation
- [ ] Response times within acceptable range
- [ ] Resource utilization optimal
- [ ] Auto-scaling policies working
- [ ] Monitoring and alerting functional

## Operational Validation
- [ ] Logging and monitoring configured
- [ ] Backup and recovery procedures tested
- [ ] Rollback procedures validated
- [ ] Documentation updated
```

**🚨 Final User Approval**: Confirm migration success and approve completion.

## Security Best Practices

### Secret Management
- **Never read actual secret values** from Kubernetes or AWS
- **Always use reference-only approach** with ARNs and parameter names
- **Validate all outputs** to ensure no secret values are exposed
- **Use SSM Parameter Store** with SecureString type for sensitive data

### Network Security
- **Deploy tasks in private subnets** only
- **Use security groups** with least privilege access
- **Enable VPC Flow Logs** for network monitoring
- **Configure ALB** with proper SSL/TLS termination

### Container Security
- **Run containers as non-root** users (UID 1001 recommended)
- **Enable read-only root filesystem** where possible
- **Use minimal base images** and scan for vulnerabilities
- **Enable Container Insights** for runtime monitoring

## Rollback Procedures

### Immediate Rollback Triggers
- Health check failures exceeding threshold
- Performance degradation beyond acceptable limits
- Security policy violations detected
- Critical functionality failures
- User-initiated rollback request

### Rollback Steps
1. **Traffic Routing**: Redirect traffic back to EKS (if still running)
2. **Service Scaling**: Scale ECS service to zero
3. **Resource Cleanup**: Remove ECS resources if needed
4. **Validation**: Confirm EKS functionality restored
5. **Investigation**: Analyze failure causes for future improvement

## MCP Server Integration

### EKS MCP Server Usage
- **Discovery**: Inventory existing resources and configurations
- **Analysis**: Security posture and performance assessment
- **Validation**: Kubernetes manifest validation and best practices
- **Monitoring**: Resource utilization and health metrics

### ECS MCP Server Usage  
- **Architecture**: Optimal configuration recommendations
- **Generation**: Task definition and service configuration
- **Validation**: Security and best practices compliance
- **Deployment**: Guided deployment with monitoring
- **Optimization**: Performance tuning and cost optimization

## Success Criteria

### Migration Complete When:
- [ ] All workloads successfully running on ECS
- [ ] Performance meets or exceeds EKS baseline
- [ ] Security posture maintained or improved
- [ ] Monitoring and alerting fully functional
- [ ] User acceptance testing passed
- [ ] Documentation and runbooks updated
- [ ] Team trained on ECS operations
- [ ] Rollback procedures validated

---

**Remember**: This migration handles sensitive infrastructure and secrets. Always follow the structured workflow, security requirements, and approval gates to ensure safe, compliant operations.