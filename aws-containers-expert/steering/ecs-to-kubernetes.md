# ECS to EKS Migration Steering Guide

This guide provides a secure, spec-driven approach for migrating containerized applications from Amazon ECS to Amazon EKS, leveraging MCP servers for best practices and AWS Well-Architected guidance.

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

ECS to EKS migration follows a secure, four-phase approach with MCP server guidance:

1. **Discovery Phase**: ECS MCP server inventories current state
2. **Planning Phase**: Both MCP servers provide architecture guidance
3. **Transformation Phase**: EKS MCP server guides secure conversion
4. **Deployment Phase**: EKS MCP server ensures best practices deployment

**Security Promise**: All operations use reference-only secret handling and require user approval for sensitive operations.

## Phase 1: Discovery and Assessment

### Step 1.1: Initialize Migration Workspace

Create structured workspace for migration artifacts:

```bash
# Create timestamped migration workspace
mkdir migration-ecs-to-eks-$(date +%Y%m%d-%H%M%S)
cd migration-ecs-to-eks-*

# Create phase directories
mkdir -p {01-discovery,02-planning,03-transformation,04-deployment}
mkdir -p 01-discovery/{inventory,security-assessment,dependencies}
mkdir -p 02-planning/{architecture,resource-mapping,security-strategy}
mkdir -p 03-transformation/{k8s-manifests,helm-charts,validation}
mkdir -p 04-deployment/{logs,monitoring,rollback}
```

### Step 1.2: ECS Resource Discovery (Using ECS MCP Server)

**Use ECS MCP server to inventory current deployment:**

```bash
# Let ECS MCP server discover and analyze resources
# MCP will provide:
# - Cluster configuration and capacity providers
# - Service definitions and deployment strategies
# - Task definitions with container specifications
# - Load balancer and networking configuration
# - IAM roles and security configuration
# - Auto-scaling and monitoring setup
```

**Key Discovery Areas:**
- **Services**: Service definitions, desired count, deployment configuration
- **Task Definitions**: Container specs, resource allocation, environment variables
- **Networking**: VPC configuration, security groups, load balancers
- **Security**: IAM roles, secret references (reference-only), encryption
- **Storage**: EFS mounts, volume configurations
- **Monitoring**: CloudWatch configuration, Container Insights

### Step 1.3: Security Assessment (Critical)

**Security validation using ECS MCP server:**

```bash
# Security posture analysis
# - Container security configuration (user, filesystem, capabilities)
# - Network isolation assessment (VPC, security groups, subnets)
# - Secret management review (NEVER read actual values, only references)
# - IAM role and policy analysis (task roles, execution roles)
# - Compliance posture evaluation (encryption, logging, monitoring)
```

**🔒 Security Requirements:**
- **Reference-only secrets**: Document secret ARNs/parameter names, never values
- **Network security**: Analyze VPC and security group configuration by reference
- **IAM analysis**: Document role ARNs and policy attachments, not inline policies
- **Compliance**: Identify security standards and regulatory requirements

### Step 1.4: Generate Discovery Report

Create comprehensive assessment report:

```markdown
# ECS Discovery Report

## Cluster Overview
- Cluster name, capacity providers, and configuration
- Service count and resource utilization
- Networking configuration (VPC, subnets, security groups)

## Service Inventory
- Service definitions and deployment strategies
- Container specifications and resource requirements
- Health check and monitoring configuration
- Auto-scaling policies and thresholds

## Security Posture
- IAM roles and policies (by reference)
- Secret management approach (reference-only)
- Network isolation and security groups
- Encryption configuration (storage, transit, logs)

## Dependencies
- External services and integrations
- Load balancers and target group configuration
- Database and storage dependencies
- Monitoring and logging infrastructure

## Migration Complexity Assessment
- Low/Medium/High complexity rating
- Key challenges and Kubernetes-specific considerations
- Recommended migration approach and timeline
```

**🚨 User Approval Gate**: Present discovery report for review and approval before proceeding.

## Phase 2: Architecture Planning

### Step 2.1: EKS Architecture Design (Using EKS MCP Server)

**Leverage EKS MCP server for architecture recommendations:**

```bash
# EKS MCP server provides:
# - Optimal cluster configuration and node group sizing
# - Security-hardened Kubernetes manifest patterns
# - Network architecture best practices (CNI, security groups)
# - IRSA (IAM Roles for Service Accounts) configuration
# - Ingress controller and load balancer strategies
# - Monitoring and observability setup
```

**Architecture Decisions (User Input Required):**
- **Cluster Strategy**: New EKS cluster vs existing, version selection
- **Compute**: Managed node groups vs Fargate, instance types
- **Networking**: VPC CNI configuration, subnet strategy, security groups
- **Ingress**: AWS Load Balancer Controller vs other ingress solutions
- **Storage**: EBS CSI driver, EFS integration, storage classes
- **Monitoring**: Container Insights, Prometheus, logging strategy

### Step 2.2: Resource Mapping Strategy

**Define conversion approach with MCP guidance:**

```yaml
# Resource Mapping (ECS → EKS)
ecs_task_definition: kubernetes_deployment + kubernetes_service
ecs_service: kubernetes_service + kubernetes_ingress
application_load_balancer: kubernetes_ingress + alb_annotations
ecs_task_role: kubernetes_serviceaccount + irsa_annotations
ecs_execution_role: kubernetes_serviceaccount (for image pulling)
ssm_parameters: kubernetes_secrets + external_secrets_operator
cloudwatch_logs: kubernetes_logging + fluent_bit_daemonset
ecs_auto_scaling: kubernetes_hpa + cluster_autoscaler
```

### Step 2.3: Security Strategy Definition

**Security approach with user approval:**

```markdown
# Security Strategy

## Secret Management
- Strategy: reference-only with External Secrets Operator (recommended)
- Source: ECS secrets → Kubernetes External Secrets
- Approach: Document ARNs/names, generate ExternalSecret resources
- Validation: Ensure no secret values in any generated manifests

## Network Security
- VPC: [Reuse existing / Create new]
- CNI: AWS VPC CNI with security group per pod (recommended)
- Ingress: AWS Load Balancer Controller with WAF integration
- Network Policies: Kubernetes NetworkPolicies for micro-segmentation

## IAM Strategy
- IRSA: IAM Roles for Service Accounts (recommended)
- Service Accounts: One per application with least privilege
- Pod Security: Pod Security Standards (restricted profile)
- RBAC: Role-based access control for cluster operations

## Compliance Requirements
- [List applicable compliance frameworks]
- [Pod security standards and admission controllers]
- [Audit logging and monitoring requirements]
```

**🚨 User Approval Gate**: Review and approve architecture and security strategy.

## Phase 3: Secure Transformation

### Step 3.1: Kubernetes Manifest Generation (Using EKS MCP Server)

**Generate Kubernetes manifests with MCP server guidance:**

```bash
# EKS MCP server provides:
# - Security-hardened Deployment manifests
# - Optimal resource requests and limits
# - Best practices compliance (labels, annotations)
# - IRSA configuration and validation
```

**Deployment Manifest Pattern:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {app-name}
  namespace: {namespace}
  labels:
    app: {app-name}
    version: {version}
spec:
  replicas: {replica-count}
  selector:
    matchLabels:
      app: {app-name}
  template:
    metadata:
      labels:
        app: {app-name}
        version: {version}
    spec:
      serviceAccountName: {app-name}-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        runAsGroup: 1001
        fsGroup: 1001
      containers:
      - name: {container-name}
        image: {ecr-image-uri}
        ports:
        - containerPort: {port}
          protocol: TCP
        env:
        - name: {env-var-name}
          value: {env-var-value}
        envFrom:
        - secretRef:
            name: {app-name}-secrets
        resources:
          requests:
            cpu: {cpu-requests}
            memory: {memory-requests}
          limits:
            cpu: {cpu-limits}
            memory: {memory-limits}
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL
        livenessProbe:
          httpGet:
            path: {health-path}
            port: {port}
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: {health-path}
            port: {port}
          initialDelaySeconds: 30
          periodSeconds: 10
```

### Step 3.2: External Secrets Configuration

**Generate External Secrets for secure secret management:**

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: {app-name}-secrets
  namespace: {namespace}
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: {app-name}-secrets
    creationPolicy: Owner
  data:
  - secretKey: {env-var-name}
    remoteRef:
      key: {ssm-parameter-name}
      property: {property-name}
---
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secrets-manager
  namespace: {namespace}
spec:
  provider:
    aws:
      service: SecretsManager
      region: {region}
      auth:
        jwt:
          serviceAccountRef:
            name: {app-name}-sa
```

### Step 3.3: IRSA Configuration

**Generate ServiceAccount with IAM Role for Service Accounts:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {app-name}-sa
  namespace: {namespace}
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::{account}:role/{app-name}-irsa-role
  labels:
    app: {app-name}
---
# Corresponding IAM Role (Terraform)
resource "aws_iam_role" "irsa_role" {
  name = "{app-name}-irsa-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRoleWithWebIdentity"
        Effect = "Allow"
        Principal = {
          Federated = "arn:aws:iam::{account}:oidc-provider/{oidc-provider}"
        }
        Condition = {
          StringEquals = {
            "{oidc-provider}:sub": "system:serviceaccount:{namespace}:{app-name}-sa"
            "{oidc-provider}:aud": "sts.amazonaws.com"
          }
        }
      }
    ]
  })

  tags = var.tags
}
```

### Step 3.4: Security Validation (Critical)

**Validate all generated manifests:**

```python
# Security Validation Function
def validate_kubernetes_security(manifests):
    """Validate Kubernetes manifests for security compliance"""
    
    security_checks = {
        'no_root_user': check_non_root_security_context(manifests),
        'readonly_filesystem': check_readonly_root_filesystem(manifests),
        'no_privileged_containers': check_no_privilege_escalation(manifests),
        'secrets_by_reference': validate_external_secrets(manifests),
        'no_secret_values': scan_manifests_for_secret_values(manifests),
        'resource_limits_set': validate_resource_limits(manifests),
        'security_context_set': validate_security_contexts(manifests),
        'irsa_configured': validate_irsa_annotations(manifests)
    }
    
    # Fail if any security check fails
    failed_checks = [check for check, passed in security_checks.items() if not passed]
    if failed_checks:
        raise SecurityError(f"Security validation failed: {failed_checks}")
    
    return True
```

**🚨 User Approval Gate**: Review generated manifests and approve before deployment.

## Phase 4: Deployment and Validation

### Step 4.1: Pre-Deployment Validation

**Comprehensive validation using EKS MCP server:**

```bash
# Pre-deployment checks
# - Kubernetes manifest validation (syntax, best practices)
# - RBAC and ServiceAccount validation
# - Network policy and security group verification
# - External Secrets Operator availability
# - IRSA configuration validation
```

### Step 4.2: Phased Deployment Strategy

**Deploy with monitoring and rollback capability:**

```bash
# Deployment phases:
# 1. Deploy External Secrets Operator (if not present)
# 2. Create namespace and RBAC resources
# 3. Deploy ServiceAccount with IRSA configuration
# 4. Deploy External Secrets and validate secret creation
# 5. Deploy application with minimal replicas
# 6. Validate functionality and health checks
# 7. Deploy Ingress and configure load balancer
# 8. Scale to full capacity
# 9. Update DNS/routing (if applicable)
```

### Step 4.3: Post-Deployment Validation

**Comprehensive validation with user approval:**

```markdown
# Validation Checklist

## Functional Validation
- [ ] Pods starting successfully
- [ ] Health checks passing (liveness and readiness)
- [ ] Service endpoints accessible
- [ ] Ingress routing working correctly
- [ ] External service integrations functioning

## Security Validation
- [ ] Pods running as non-root user
- [ ] Security contexts properly configured
- [ ] External Secrets creating secrets successfully
- [ ] IRSA authentication working
- [ ] Network policies enforced (if configured)

## Performance Validation
- [ ] Resource utilization within expected ranges
- [ ] Response times comparable to ECS deployment
- [ ] Auto-scaling policies working (HPA/VPA)
- [ ] Cluster autoscaler functioning

## Operational Validation
- [ ] Logging and monitoring configured
- [ ] Prometheus metrics available
- [ ] Alerting rules configured
- [ ] Backup and disaster recovery tested
```

**🚨 Final User Approval**: Confirm migration success and approve completion.

## Security Best Practices

### Secret Management
- **Use External Secrets Operator** for dynamic secret management
- **Never embed secret values** in Kubernetes manifests
- **Always use reference-only approach** with ARNs and parameter names
- **Validate all manifests** to ensure no secret values are exposed

### Pod Security
- **Run containers as non-root** users (UID 1001 recommended)
- **Enable read-only root filesystem** where possible
- **Drop all capabilities** and use minimal privileges
- **Set resource limits** to prevent resource exhaustion

### Network Security
- **Use AWS VPC CNI** with security groups per pod
- **Deploy in private subnets** with NAT gateway for egress
- **Configure Network Policies** for micro-segmentation
- **Use AWS Load Balancer Controller** with WAF integration

### IRSA Best Practices
- **One ServiceAccount per application** with least privilege IAM role
- **Use OIDC provider** for secure token exchange
- **Validate IRSA configuration** before deployment
- **Monitor IAM role usage** and permissions

## Rollback Procedures

### Immediate Rollback Triggers
- Pod startup failures or crash loops
- Health check failures exceeding threshold
- Performance degradation beyond acceptable limits
- Security policy violations detected
- User-initiated rollback request

### Rollback Steps
1. **Traffic Routing**: Redirect traffic back to ECS (if still running)
2. **Pod Scaling**: Scale Kubernetes deployment to zero
3. **Resource Cleanup**: Remove Kubernetes resources if needed
4. **Validation**: Confirm ECS functionality restored
5. **Investigation**: Analyze failure causes for future improvement

## MCP Server Integration

### ECS MCP Server Usage
- **Discovery**: Inventory existing ECS services and task definitions
- **Analysis**: Security posture and performance assessment
- **Configuration**: Extract container and networking specifications
- **Validation**: ECS best practices and compliance checking

### EKS MCP Server Usage
- **Architecture**: Optimal Kubernetes configuration recommendations
- **Generation**: Deployment, Service, and Ingress manifest creation
- **Validation**: Security and best practices compliance
- **Deployment**: Guided deployment with health monitoring
- **Optimization**: Performance tuning and resource optimization

## Success Criteria

### Migration Complete When:
- [ ] All workloads successfully running on EKS
- [ ] Performance meets or exceeds ECS baseline
- [ ] Security posture maintained or improved
- [ ] External Secrets Operator managing all secrets
- [ ] IRSA authentication working for all services
- [ ] Ingress and load balancing functional
- [ ] Monitoring and alerting fully operational
- [ ] User acceptance testing passed
- [ ] Documentation and runbooks updated
- [ ] Team trained on Kubernetes operations
- [ ] Rollback procedures validated

---

**Remember**: This migration handles sensitive infrastructure and secrets. Always follow the structured workflow, security requirements, and approval gates to ensure safe, compliant operations.