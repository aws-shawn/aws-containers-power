# ECS to Kubernetes Transformation

This guide provides detailed instructions for transforming Amazon ECS services to Kubernetes manifests using the AWS Container Expert Power.

## Overview

The ECS to Kubernetes transformation converts:
- ECS Task Definitions → Kubernetes Deployments
- ECS Services → Kubernetes Services
- Application Load Balancers → Kubernetes Ingress
- ECS Secrets (Secrets Manager/SSM) → Kubernetes Secrets/ExternalSecrets
- IAM Task Roles → Kubernetes ServiceAccounts with IRSA

## Workflow

### Step 1: Discover ECS Resources

Use the ECS MCP server to list available clusters:

**MCP Tool**: `list_clusters`
**Server**: `ecs`
**Arguments**: `{ "region": "us-west-2" }`

Example request:
```
@AWS Container Expert List my ECS clusters in us-west-2
```

The Power will call the ECS MCP server and display available clusters.

### Step 2: Retrieve Service Details

Once you've identified the cluster and service, retrieve full details:

**MCP Tool**: `describe_service`
**Server**: `ecs`
**Arguments**: 
```json
{
  "cluster": "my-cluster",
  "service": "my-service",
  "region": "us-west-2"
}
```

This returns:
- Service configuration (desired count, deployment strategy)
- Load balancer configuration
- Network configuration
- Task definition ARN

### Step 3: Retrieve Task Definition

Get the task definition details:

**MCP Tool**: `describe_task_definition`
**Server**: `ecs`
**Arguments**:
```json
{
  "taskDefinition": "arn:aws:ecs:us-west-2:123456789012:task-definition/my-task:1",
  "region": "us-west-2"
}
```

This returns:
- Container definitions (image, ports, environment variables)
- CPU and memory allocation
- IAM roles (task role, execution role)
- Secret references
- Volume mounts

### Step 4: Detect Secret Sources

Parse secret ARNs to determine source:

**Secrets Manager ARN format**:
```
arn:aws:secretsmanager:region:account:secret:secret-name-xxxxx
```

**SSM Parameter Store ARN format**:
```
arn:aws:ssm:region:account:parameter/path/to/parameter
```

**Detection logic**:
```python
if "secretsmanager" in arn:
    source = "secrets_manager"
elif "ssm" in arn and "parameter" in arn:
    source = "ssm_parameter_store"
    # Check if SecureString or String
    if secret_type == "SecureString":
        k8s_type = "Secret"
    else:
        k8s_type = "ConfigMap"
```

### Step 5: Generate Kubernetes Deployment

Create a Deployment manifest with proper configuration:

**Critical Requirements**:
1. **Selector labels MUST match** between Deployment and Service
2. **Resource requests and limits** must be set
3. **Container ports** must match Service targetPort

**Template**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {service-name}
  namespace: {namespace}
  labels:
    app: {service-name}
spec:
  replicas: {desired-count}
  selector:
    matchLabels:
      app: {service-name}  # CRITICAL: Must match Service selector
  template:
    metadata:
      labels:
        app: {service-name}  # CRITICAL: Must match selector
    spec:
      serviceAccountName: {service-name}-sa
      containers:
      - name: {container-name}
        image: {image}
        ports:
        - containerPort: {port}
          protocol: TCP
        env:
        - name: {env-var-name}
          value: {env-var-value}
        envFrom:
        - secretRef:
            name: {secret-name}
        resources:
          requests:
            cpu: {cpu-requests}
            memory: {memory-requests}
          limits:
            cpu: {cpu-limits}
            memory: {memory-limits}
```

**Resource Conversion**:
- ECS CPU units to Kubernetes: `{ecs_cpu} / 1024` (e.g., 256 → "250m", 1024 → "1")
- ECS Memory to Kubernetes: `{ecs_memory}Mi` (e.g., 512 → "512Mi")

### Step 6: Generate Kubernetes Service

Create a Service manifest:

**Template**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {service-name}
  namespace: {namespace}
  labels:
    app: {service-name}
spec:
  type: ClusterIP  # Or LoadBalancer if no Ingress
  selector:
    app: {service-name}  # CRITICAL: Must match Deployment labels
  ports:
  - port: {service-port}
    targetPort: {container-port}
    protocol: TCP
    name: http
```

### Step 7: Generate Ingress from ALB

If the ECS service has an Application Load Balancer, generate an Ingress. **CRITICAL**: The approach differs significantly between traditional AWS Load Balancer Controller and EKS Auto Mode.

#### Step 7a: Detect ALB Controller Type

**Check for EKS Auto Mode**:
```bash
kubectl get crd ingressclassparams.eks.amazonaws.com
```

If this CRD exists, the cluster uses **EKS Auto Mode**. If not, it uses the **traditional AWS Load Balancer Controller**.

#### Step 7b: EKS Auto Mode ALB Configuration (Recommended)

**Parse ALB Configuration**:
- Scheme (internet-facing or internal)
- Target type (ip or instance)
- Health check path and port
- Listener configuration (HTTP/HTTPS)
- Certificate ARN (for HTTPS)
- **Subnet selection** (CRITICAL for internet-facing ALBs)

**EKS Auto Mode Template**:

**1. IngressClassParams**:
```yaml
apiVersion: eks.amazonaws.com/v1
kind: IngressClassParams
metadata:
  name: alb
spec:
  scheme: {internet-facing|internal}
  subnets:
    ids:
      - {public-subnet-1}  # For internet-facing ALBs
      - {public-subnet-2}  # For internet-facing ALBs
    # OR for internal ALBs:
    # ids:
    #   - {private-subnet-1}
    #   - {private-subnet-2}
  # Optional: Certificate for HTTPS
  certificateARNs:
    - {certificate-arn}
  # Optional: Custom tags
  tags:
    Environment: production
    Team: platform
```

**2. IngressClass**:
```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: alb
  annotations:
    ingressclass.kubernetes.io/is-default-class: "true"
spec:
  controller: eks.amazonaws.com/alb
  parameters:
    apiGroup: eks.amazonaws.com
    kind: IngressClassParams
    name: alb
```

**3. Ingress (Simplified)**:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {service-name}
  namespace: {namespace}
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: {service-name}
            port:
              number: {service-port}
```

**CRITICAL Subnet Requirements for EKS Auto Mode**:
- **Internet-facing ALBs**: MUST use public subnets tagged `kubernetes.io/role/elb: 1`
- **Internal ALBs**: MUST use private subnets tagged `kubernetes.io/role/internal-elb: 1`
- **Common Error**: Using private subnets for internet-facing ALBs causes connectivity failures

**Subnet Discovery**:
```bash
# Find public subnets for internet-facing ALBs
aws ec2 describe-subnets --region {region} \
  --filters "Name=vpc-id,Values={vpc-id}" "Name=tag:kubernetes.io/role/elb,Values=1" \
  --query 'Subnets[*].{SubnetId:SubnetId,AvailabilityZone:AvailabilityZone}'

# Find private subnets for internal ALBs  
aws ec2 describe-subnets --region {region} \
  --filters "Name=vpc-id,Values={vpc-id}" "Name=tag:kubernetes.io/role/internal-elb,Values=1" \
  --query 'Subnets[*].{SubnetId:SubnetId,AvailabilityZone:AvailabilityZone}'
```

#### Step 7c: Traditional AWS Load Balancer Controller (Legacy)

**Traditional Template**:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {service-name}
  namespace: {namespace}
  annotations:
    alb.ingress.kubernetes.io/scheme: {internet-facing|internal}
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/subnets: {subnet-1},{subnet-2}
    alb.ingress.kubernetes.io/healthcheck-path: {health-check-path}
    alb.ingress.kubernetes.io/healthcheck-port: "{health-check-port}"
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    # For HTTPS:
    # alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS": 443}]'
    # alb.ingress.kubernetes.io/certificate-arn: {certificate-arn}
    # alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS-1-2-2017-01
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: {service-name}
            port:
              number: {service-port}
```

#### Step 7d: Configuration Migration Guide

**When migrating from Traditional to EKS Auto Mode**:

| Traditional Controller | EKS Auto Mode | Notes |
|----------------------|---------------|-------|
| `alb.ingress.kubernetes.io/scheme` | `IngressClassParams.spec.scheme` | Move to IngressClassParams |
| `alb.ingress.kubernetes.io/subnets` | `IngressClassParams.spec.subnets.ids` | Move to IngressClassParams |
| `alb.ingress.kubernetes.io/certificate-arn` | `IngressClassParams.spec.certificateARNs` | Array format, move to IngressClassParams |
| `alb.ingress.kubernetes.io/target-type` | Not needed | EKS Auto Mode defaults to `ip` |
| `alb.ingress.kubernetes.io/healthcheck-*` | Not supported | Use Service health check configuration |
| `alb.ingress.kubernetes.io/listen-ports` | Not supported | Use IngressClassParams configuration |

**Deprecated Annotations in EKS Auto Mode**:
- `kubernetes.io/ingress.class` → Use `spec.ingressClassName`
- `alb.ingress.kubernetes.io/group.name` → Use IngressClassParams grouping
- `alb.ingress.kubernetes.io/waf-acl-id` → Not supported (use WAF v2)
- `alb.ingress.kubernetes.io/auth-type: oidc` → Not supported

**Prerequisites**: 
- **EKS Auto Mode**: Enabled by default on EKS clusters with Auto Mode
- **Traditional Controller**: AWS Load Balancer Controller must be installed manually

### Step 8: Generate Secret Resources

Based on the secrets strategy configuration:

#### Option A: External Secrets (Default)

**Template**:
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: {service-name}-secrets
  namespace: {namespace}
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: {service-name}-secrets
    creationPolicy: Owner
  data:
  - secretKey: {key-name}
    remoteRef:
      key: {secret-name}
      property: {property}  # Optional
```

**Prerequisites**: External Secrets Operator must be installed.

#### Option B: CSI Driver

**Template**:
```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: {service-name}-secrets
  namespace: {namespace}
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "{secret-arn}"
        objectType: "secretsmanager"
  secretObjects:
  - secretName: {service-name}-secrets
    type: Opaque
    data:
    - objectName: {secret-name}
      key: {key-name}
```

**Prerequisites**: Secrets Store CSI Driver must be installed.

#### Option C: SSM Parameters

For SSM Parameter Store parameters:

**SecureString → Secret**:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {service-name}-config
  namespace: {namespace}
type: Opaque
data:
  {key}: {base64-encoded-value}
```

**String → ConfigMap**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {service-name}-config
  namespace: {namespace}
data:
  {key}: {value}
```

### Step 9: Generate ServiceAccount with IRSA

If the ECS task has an IAM task role, create a ServiceAccount:

**Template**:
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {service-name}-sa
  namespace: {namespace}
  annotations:
    eks.amazonaws.com/role-arn: {iam-role-arn}
```

**Note**: The IAM role must have a trust policy allowing the EKS cluster's OIDC provider.

### Step 10: Validate Generated Manifests

Use the EKS MCP server to validate:

**MCP Tool**: `validate_manifest`
**Server**: `eks`
**Arguments**:
```json
{
  "manifest": "{yaml-content}",
  "cluster": "my-eks-cluster",
  "region": "us-west-2"
}
```

**Validation Checks**:
1. Syntax validation
2. Selector label consistency
3. Referenced secrets/configmaps exist
4. Required controllers installed

**MCP Tool**: `list_installed_controllers`
**Server**: `eks`
**Arguments**:
```json
{
  "cluster": "my-eks-cluster",
  "region": "us-west-2"
}
```

Check for:
- AWS Load Balancer Controller (if Ingress generated)
- External Secrets Operator (if ExternalSecret generated)
- Secrets Store CSI Driver (if SecretProviderClass generated)

### Step 11: Write to Workspace

Organize generated manifests in workspace:

```
output/
├── {namespace}/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── secrets.yaml
│   └── serviceaccount.yaml
└── README.md
```

Use Kiro file operations to write files.

### Step 12: Deploy (Optional)

If user requests deployment:

**MCP Tool**: `apply_manifest`
**Server**: `eks`
**Arguments**:
```json
{
  "manifest": "{yaml-content}",
  "cluster": "my-eks-cluster",
  "namespace": "{namespace}",
  "region": "us-west-2"
}
```

**Deployment Order** (CRITICAL):
1. Namespace (if needed)
2. ServiceAccount
3. Secrets / ConfigMaps / ExternalSecrets
4. Deployment
5. Service
6. Ingress

**Monitor Deployment**:

**MCP Tool**: `get_pod_status`
**Server**: `eks`
**Arguments**:
```json
{
  "cluster": "my-eks-cluster",
  "namespace": "{namespace}",
  "labelSelector": "app={service-name}",
  "region": "us-west-2"
}
```

Poll until pods are Running.

## Common Issues and Fixes

### Issue 1: Selector Labels Mismatch

**Problem**: Deployment and Service selector labels don't match.

**Fix**: Ensure both use the same labels:
```yaml
# Deployment
spec:
  selector:
    matchLabels:
      app: my-service
  template:
    metadata:
      labels:
        app: my-service

# Service
spec:
  selector:
    app: my-service
```

### Issue 2: Missing Resource Limits

**Problem**: Pods fail to schedule due to missing resource requests.

**Fix**: Always set resource requests and limits:
```yaml
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "500m"
    memory: "1Gi"
```

### Issue 3: ALB Controller Not Installed

**Problem**: Ingress created but no ALB provisioned.

**Fix**: Install AWS Load Balancer Controller:
```bash
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster
```

### Issue 4: External Secrets Not Syncing

**Problem**: ExternalSecret created but Secret not populated.

**Fix**: 
1. Verify External Secrets Operator is installed
2. Create SecretStore:
```yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secrets-manager
  namespace: {namespace}
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-west-2
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
```

### Issue 5: IRSA Not Working

**Problem**: ServiceAccount created but pods can't access AWS resources.

**Fix**:
1. Verify IAM role has trust policy for EKS OIDC provider
2. Verify role ARN annotation is correct
3. Check pod has correct service account

### Issue 6: EKS Auto Mode ALB Connectivity Failures

**Problem**: ALB created but external connectivity fails (timeouts, connection refused).

**Root Cause**: Internet-facing ALB deployed in private subnets instead of public subnets.

**Symptoms**:
- ALB shows as "active" in AWS console
- Target health shows "healthy"
- External curl/browser requests timeout
- Internal cluster connectivity works

**Diagnosis**:
```bash
# Check ALB subnets
aws elbv2 describe-load-balancers --region {region} \
  --query 'LoadBalancers[?contains(DNSName, `{alb-name}`)].{Subnets:AvailabilityZones[*].SubnetId}'

# Check if subnets are public (should have kubernetes.io/role/elb: 1)
aws ec2 describe-subnets --region {region} --subnet-ids {subnet-id} \
  --query 'Subnets[*].Tags[?Key==`kubernetes.io/role/elb`]'
```

**Fix**:
1. Identify public subnets:
```bash
aws ec2 describe-subnets --region {region} \
  --filters "Name=vpc-id,Values={vpc-id}" "Name=tag:kubernetes.io/role/elb,Values=1"
```

2. Update IngressClassParams with public subnet IDs:
```yaml
apiVersion: eks.amazonaws.com/v1
kind: IngressClassParams
metadata:
  name: alb
spec:
  scheme: internet-facing
  subnets:
    ids:
      - {public-subnet-1}
      - {public-subnet-2}
```

3. Delete and recreate Ingress to pick up new configuration:
```bash
kubectl delete ingress {ingress-name} -n {namespace}
kubectl apply -f ingress.yaml
```

### Issue 7: EKS Auto Mode vs Traditional Controller Confusion

**Problem**: Ingress created with traditional annotations but ALB not provisioned.

**Symptoms**:
- Ingress shows no ADDRESS
- No ALB created in AWS console
- Events show no controller activity

**Diagnosis**:
```bash
# Check if EKS Auto Mode is enabled
kubectl get crd ingressclassparams.eks.amazonaws.com

# Check available ingress classes
kubectl get ingressclass

# Check for traditional AWS Load Balancer Controller
kubectl get deployment -n kube-system aws-load-balancer-controller
```

**Fix**: Convert to EKS Auto Mode configuration (see Step 7d: Configuration Migration Guide)

### Issue 8: Missing IngressClass or IngressClassParams

**Problem**: Ingress created but no ALB provisioned in EKS Auto Mode.

**Symptoms**:
- Ingress shows `ingressClassName: alb` but no ADDRESS
- No ALB created
- Missing IngressClass or IngressClassParams resources

**Fix**:
1. Create IngressClassParams:
```yaml
apiVersion: eks.amazonaws.com/v1
kind: IngressClassParams
metadata:
  name: alb
spec:
  scheme: internet-facing
  subnets:
    ids: [{public-subnet-ids}]
```

2. Create IngressClass:
```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: alb
spec:
  controller: eks.amazonaws.com/alb
  parameters:
    apiGroup: eks.amazonaws.com
    kind: IngressClassParams
    name: alb
```

3. Apply resources and recreate Ingress

## Best Practices

1. **Always validate before deploying**: Use EKS MCP validation
2. **Check prerequisites**: Verify required controllers are installed
3. **Use namespaces**: Organize resources by environment
4. **Set resource limits**: Prevent resource exhaustion
5. **Use External Secrets**: For production secret management
6. **Enable IRSA**: For secure AWS access from pods
7. **Configure health checks**: Match ECS health check configuration
8. **Use proper labels**: Consistent labeling for observability

### EKS Auto Mode Specific Best Practices

9. **Detect ALB Controller Type Early**: Always check if cluster uses EKS Auto Mode vs traditional controller
   ```bash
   kubectl get crd ingressclassparams.eks.amazonaws.com
   ```

10. **Verify Subnet Tags Before ALB Creation**: Ensure proper subnet tagging exists
    ```bash
    # For internet-facing ALBs
    aws ec2 describe-subnets --filters "Name=tag:kubernetes.io/role/elb,Values=1"
    
    # For internal ALBs  
    aws ec2 describe-subnets --filters "Name=tag:kubernetes.io/role/internal-elb,Values=1"
    ```

11. **Use IngressClassParams for ALB Configuration**: Move all ALB-specific configuration from Ingress annotations to IngressClassParams
    - Scheme (internet-facing/internal)
    - Subnet selection
    - Certificate ARNs
    - Custom tags

12. **Create Reusable IngressClass Resources**: Define IngressClass once per cluster, reference from multiple Ingress resources

13. **Test ALB Connectivity from Multiple Sources**: 
    - External (internet) connectivity for internet-facing ALBs
    - Internal (cluster/VPC) connectivity for internal ALBs
    - Health check endpoints specifically

14. **Monitor ALB Provisioning Time**: EKS Auto Mode ALB provisioning typically takes 3-5 minutes
    ```bash
    kubectl get ingress -w  # Watch for ADDRESS field population
    ```

15. **Use Proper API Versions**: Always use `eks.amazonaws.com/v1` for EKS Auto Mode resources, not `elbv2.k8s.aws/v1beta1`

16. **Plan for Configuration Migration**: When migrating from traditional controller to EKS Auto Mode, prepare conversion scripts for annotation-to-IngressClassParams migration

## Example Transformation

**Input**: ECS Service "api-service" in cluster "prod-cluster"

**Generated Files**:
- `output/default/deployment.yaml` - Deployment with 3 replicas
- `output/default/service.yaml` - ClusterIP Service on port 80
- `output/default/ingress.yaml` - ALB Ingress with HTTPS
- `output/default/external-secret.yaml` - ExternalSecret for DB credentials
- `output/default/serviceaccount.yaml` - ServiceAccount with IRSA

**Validation**: All manifests validated successfully, ALB Controller detected

**Deployment**: Applied in order, pods running, ALB endpoint: `https://api.example.com`

## Next Steps

After successful transformation:
1. Review generated manifests
2. Commit to version control
3. Test in development environment
4. Update CI/CD pipelines
5. Plan production migration
6. Monitor application performance
7. Decommission ECS resources (after validation)
