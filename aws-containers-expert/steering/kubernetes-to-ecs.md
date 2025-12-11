# Kubernetes to ECS Migration Steering Guide

This guide provides a comprehensive, spec-driven approach for migrating containerized applications from Amazon EKS (Kubernetes) to Amazon ECS (Fargate), incorporating AWS best practices for security, monitoring, and operational excellence.

## Overview

The Kubernetes to ECS migration follows a structured, four-phase approach:
1. **Assessment Phase**: Comprehensive inventory and analysis of current EKS deployment
2. **Planning Phase**: Resource reuse strategy and migration plan development
3. **Transformation Phase**: Conversion of Kubernetes manifests to ECS configurations
4. **Deployment Phase**: ECS infrastructure deployment and validation

This approach ensures:
- Structured artifact management with version control
- User approval gates to minimize agent interruptions
- Adherence to AWS security and operational best practices
- Comprehensive validation and rollback capabilities
- Property-based testing for correctness verification

## Phase 1: Assessment and Inventory

### Step 1.1: Create Migration Artifacts Structure

Before starting any assessment, create a structured folder hierarchy for all migration outputs:

```
migration-artifacts-{timestamp}/
├── 01-assessment/
│   ├── inventory-data/
│   ├── dependency-analysis/
│   └── current-state-report.md
├── 02-planning/
│   ├── resource-strategy/
│   ├── migration-plan/
│   └── validation-rules/
├── 03-transformation/
│   ├── ecs-configurations/
│   ├── infrastructure-templates/
│   └── conversion-logs/
├── 04-deployment/
│   ├── deployment-logs/
│   ├── validation-reports/
│   └── rollback-procedures/
└── README.md
```

### Step 1.2: Execute Comprehensive EKS Inventory

Create and execute an inventory script that discovers:

**Kubernetes Resources**:
- Deployments, Services, Ingresses
- ConfigMaps, Secrets, ServiceAccounts
- PersistentVolumes, PersistentVolumeClaims
- NetworkPolicies, ResourceQuotas

**AWS Dependencies**:
- External Secrets Operator configurations
- AWS Load Balancer Controller resources
- IAM roles and policies (IRSA)
- ECR repositories and image tags

**Infrastructure Context**:
- VPC and subnet configurations
- Security groups and NACLs
- Route tables and NAT gateways
- Certificate Manager certificates

**Example Inventory Script Structure**:
```python
def inventory_eks_cluster(cluster_name, namespace):
    inventory = {
        'cluster_info': get_cluster_info(cluster_name),
        'kubernetes_resources': discover_k8s_resources(namespace),
        'aws_dependencies': analyze_aws_dependencies(namespace),
        'networking': analyze_networking_config(cluster_name),
        'security': analyze_security_config(cluster_name, namespace)
    }
    return inventory
```

### Step 1.3: Generate Assessment Report

Create a structured assessment report that includes:
- Current resource utilization and performance metrics
- Security posture analysis
- Dependency mapping and external service integrations
- Cost analysis and optimization opportunities
- Migration complexity assessment

**User Approval Gate**: Present the assessment report for user review and approval before proceeding.

## Phase 2: Migration Planning and Strategy

### Step 2.1: Resource Reuse Strategy Definition

Prompt user for decisions on resource reuse vs. creation:

**ECS Infrastructure**:
- Create new ECS cluster or use existing?
- Cluster name and configuration preferences
- Capacity provider strategy (Fargate vs. EC2)

**Networking**:
- Reuse existing VPC and subnets?
- Create new security groups or modify existing?
- Subnet placement strategy (public vs. private)

**Load Balancing**:
- Reuse existing ALB or create new?
- Certificate strategy (existing ACM certs vs. new)
- Domain and routing configuration

**Storage and Secrets**:
- ECR repository strategy
- SSM Parameter Store organization
- KMS key strategy for encryption

### Step 2.2: Migration Plan Development

Create a detailed migration plan that includes:

**Resource Mapping**:
```yaml
resource_mapping:
  kubernetes_deployment: ecs_task_definition
  kubernetes_service: ecs_service
  kubernetes_ingress: alb_configuration
  kubernetes_secrets: ssm_parameters
  kubernetes_configmaps: ssm_parameters
```

**Conversion Rules**:
- CPU/Memory conversion formulas
- Fargate SKU optimization logic
- Health check conversion mappings
- Environment variable transformation

**Security Requirements**:
- Non-root container configuration
- Private subnet placement
- Encryption requirements (storage, secrets)
- IAM role and policy definitions

**User Approval Gate**: Present the migration plan for user review and approval.

## Phase 3: Resource Transformation

### Step 3.1: Kubernetes to ECS Conversion Engine

Implement conversion logic following these patterns:

#### CPU/Memory Conversion
```python
def convert_k8s_resources_to_fargate(k8s_resources):
    """Convert Kubernetes resource specs to valid Fargate SKUs"""
    cpu_millicores = parse_cpu_spec(k8s_resources.cpu)
    memory_mib = parse_memory_spec(k8s_resources.memory)

    # Convert to ECS units
    ecs_cpu = int(cpu_millicores * 1.024)  # 1000m = 1024 ECS units
    ecs_memory = memory_mib

    # Find valid Fargate SKU
    return calculate_optimal_fargate_sku(ecs_cpu, ecs_memory)

FARGATE_SKUS = {
    256: [512, 1024, 2048],
    512: [1024, 2048, 3072, 4096],
    1024: [2048, 3072, 4096, 5120, 6144, 7168, 8192],
    2048: [4096, 5120, 6144, 7168, 8192, 9216, 10240, 11264, 12288, 13312, 14336, 15360, 16384],
    4096: [8192, 9216, 10240, 11264, 12288, 13312, 14336, 15360, 16384, 17408, 18432, 19456, 20480, 21504, 22528, 23552, 24576, 25600, 26624, 27648, 28672, 29696, 30720]
}
```

#### ECS Task Definition Generation
```json
{
  "family": "{app-name}",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "{cpu-units}",
  "memory": "{memory-mib}",
  "taskRoleArn": "{task-role-arn}",
  "executionRoleArn": "{execution-role-arn}",
  "containerDefinitions": [
    {
      "name": "{container-name}",
      "image": "{ecr-image-uri}",
      "essential": true,
      "user": "1001:1001",
      "readonlyRootFilesystem": true,
      "portMappings": [
        {
          "containerPort": {port},
          "protocol": "tcp"
        }
      ],
      "secrets": [
        {
          "name": "{env-var-name}",
          "valueFrom": "arn:aws:ssm:{region}:{account}:parameter/{parameter-name}"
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

#### Security-Hardened Service Configuration
```json
{
  "serviceName": "{app-name}",
  "cluster": "{cluster-name}",
  "taskDefinition": "{task-definition-arn}",
  "desiredCount": {replica-count},
  "launchType": "FARGATE",
  "platformVersion": "1.4.0",
  "networkConfiguration": {
    "awsvpcConfiguration": {
      "subnets": ["{private-subnet-1}", "{private-subnet-2}"],
      "securityGroups": ["{security-group-id}"],
      "assignPublicIp": "DISABLED"
    }
  },
  "loadBalancers": [
    {
      "targetGroupArn": "{target-group-arn}",
      "containerName": "{container-name}",
      "containerPort": {port}
    }
  ],
  "deploymentConfiguration": {
    "maximumPercent": 200,
    "minimumHealthyPercent": 100,
    "deploymentCircuitBreaker": {
      "enable": true,
      "rollback": true
    }
  },
  "enableExecuteCommand": false,
  "enableLogging": true
}
```

### Step 3.2: Infrastructure as Code Generation

Generate Terraform modules for repeatable deployments:

**Main Infrastructure Module**:
```hcl
# ECS Cluster with Fargate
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
}

# Security-hardened task definition
resource "aws_ecs_task_definition" "app" {
  family                   = var.app_name
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = var.cpu
  memory                   = var.memory
  task_role_arn            = aws_iam_role.task_role.arn
  execution_role_arn       = aws_iam_role.execution_role.arn

  container_definitions = jsonencode([
    {
      name      = var.app_name
      image     = var.image_uri
      essential = true
      user      = "1001:1001"
      readonlyRootFilesystem = true

      portMappings = [
        {
          containerPort = var.container_port
          protocol      = "tcp"
        }
      ]

      secrets = var.secrets

      logConfiguration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.app.name
          "awslogs-region"        = var.region
          "awslogs-stream-prefix" = "ecs"
          "awslogs-create-group"  = "true"
        }
      }

      healthCheck = {
        command     = ["CMD-SHELL", "curl -f http://localhost:${var.container_port}${var.health_check_path} || exit 1"]
        interval    = 30
        timeout     = 5
        retries     = 3
        startPeriod = 60
      }
    }
  ])

  # Enable ephemeral storage encryption
  ephemeral_storage {
    size_in_gib = 21
  }
}

# IAM roles with least privilege
resource "aws_iam_role" "task_role" {
  name = "${var.app_name}-task-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ecs-tasks.amazonaws.com"
        }
      }
    ]
  })
}

# CloudWatch monitoring
resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.app_name}"
  retention_in_days = var.log_retention_days
  kms_key_id        = aws_kms_key.logs.arn
}
```

## Phase 4: Deployment and Validation

### Step 4.1: Pre-Deployment Validation

Before deployment, validate:

**Security Compliance**:
- No containers running as root
- No elevated privileges or host access
- Encryption enabled for storage and secrets
- Private subnet placement
- Security group least privilege

**Resource Validation**:
- Valid Fargate CPU/memory combinations
- ECR image accessibility
- IAM role permissions
- VPC and subnet compatibility

**Configuration Validation**:
- Health check endpoint accessibility
- Environment variable completeness
- Secret parameter availability
- Load balancer configuration

### Step 4.2: Deployment with Monitoring

Deploy ECS infrastructure with comprehensive monitoring:

**Deployment Steps**:
1. Create SSM parameters for secrets
2. Deploy ECS cluster and task definition
3. Create and configure ALB and target groups
4. Deploy ECS service with health checks
5. Enable Container Insights and GuardDuty
6. Configure CloudWatch dashboards and alarms

**Monitoring Configuration**:
```python
def setup_comprehensive_monitoring(cluster_name, service_name):
    # Enable Container Insights
    enable_container_insights(cluster_name)

    # Create CloudWatch dashboards
    create_ecs_dashboard(cluster_name, service_name)

    # Set up alarms
    create_service_alarms(cluster_name, service_name)

    # Enable GuardDuty Runtime Monitoring
    enable_guardduty_runtime_monitoring(cluster_name)

    # Configure log aggregation
    setup_structured_logging(service_name)
```

### Step 4.3: Post-Deployment Validation

Verify migration success:

**Functional Testing**:
- All API endpoints accessible
- Database connectivity preserved
- External service integrations working
- Performance metrics within acceptable ranges

**Security Validation**:
- Container security posture verified
- Network isolation confirmed
- Secret access properly restricted
- Audit logging enabled

**Operational Readiness**:
- Monitoring dashboards functional
- Alerting rules configured
- Auto-scaling policies active
- Backup and recovery procedures documented

## Best Practices Integration

### Security Best Practices
- **Container Security**: Non-root users, read-only filesystems, minimal base images
- **Network Security**: Private subnets, security group least privilege, VPC endpoints
- **Data Protection**: Encryption at rest and in transit, secure secret management
- **Runtime Security**: GuardDuty integration, container image scanning

### Operational Excellence
- **Monitoring**: Container Insights, structured logging, comprehensive dashboards
- **Automation**: Infrastructure as Code, automated deployments, rollback procedures
- **Scalability**: Auto-scaling policies, performance optimization, cost management
- **Reliability**: Health checks, circuit breakers, multi-AZ deployment

### Performance Optimization
- **Resource Sizing**: Optimal Fargate SKU selection based on actual usage
- **Launch Optimization**: Image optimization, task placement strategies
- **Network Optimization**: ALB configuration, connection draining, health check tuning
- **Cost Optimization**: Right-sizing recommendations, reserved capacity planning

## Migration Validation and Testing

### Property-Based Testing
Implement property-based tests to verify:
- Resource conversion accuracy
- Security configuration compliance
- Network configuration validity
- Functional equivalence preservation

### Integration Testing
- End-to-end migration workflow testing
- AWS service integration validation
- Rollback procedure verification
- Performance benchmark comparison

### Security Testing
- Container security posture validation
- Network isolation verification
- Secret management compliance
- Runtime security monitoring validation

## Rollback Procedures

### Rollback Strategy
1. **Traffic Routing**: Immediate traffic redirection to original EKS deployment
2. **Service Cleanup**: ECS service and task definition cleanup
3. **Infrastructure Cleanup**: ALB, security groups, and other resources
4. **Data Consistency**: Verify no data loss or corruption
5. **Monitoring Restoration**: Restore original monitoring and alerting

### Rollback Triggers
- Health check failures exceeding threshold
- Performance degradation beyond acceptable limits
- Security policy violations
- Critical functionality failures
- User-initiated rollback request
