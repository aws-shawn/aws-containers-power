# Troubleshooting Guide

This guide covers common issues you may encounter when using the AWS Container Expert Power and how to resolve them.

## MCP Server Issues

### MCP Server Not Starting

**Symptoms**:
- Error: "MCP server 'eks' not available"
- Error: "MCP server 'ecs' not available"
- Power commands fail immediately

**Causes**:
1. `uvx` not installed
2. AWS credentials not configured
3. Network connectivity issues
4. MCP server configuration incorrect

**Solutions**:

1. **Verify uvx installation**:
   ```bash
   uvx --version
   ```
   
   If not installed:
   ```bash
   # Install uv (includes uvx)
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. **Check AWS credentials**:
   ```bash
   aws sts get-caller-identity --profile default
   ```
   
   If fails, configure credentials:
   ```bash
   aws configure
   # OR for SSO:
   aws sso login --profile my-profile
   ```

3. **Check MCP server logs**:
   - Open Kiro Powers panel
   - Find AWS Container Expert Power
   - View MCP server logs
   - Look for authentication or connection errors

4. **Verify power.json configuration**:
   ```json
   {
     "mcpServers": {
       "eks": {
         "command": "uvx",
         "args": ["mcp-proxy-for-aws@latest", "..."],
         "env": {
           "AWS_REGION": "us-west-2",
           "AWS_PROFILE": "default"
         }
       }
     }
   }
   ```

5. **Restart MCP servers**:
   - In Kiro Powers panel, click "Restart" for each MCP server

### MCP Server Authentication Errors

**Symptoms**:
- Error: "AccessDenied"
- Error: "InvalidClientTokenId"
- Error: "ExpiredToken"

**Solutions**:

1. **Verify IAM permissions**:
   ```bash
   aws sts get-caller-identity
   ```
   
   Ensure the identity has permissions for:
   - ECS: `ecs:DescribeServices`, `ecs:DescribeTaskDefinition`, `ecs:ListClusters`
   - EKS: `eks:DescribeCluster`, `eks:ListClusters`

2. **Refresh SSO credentials**:
   ```bash
   aws sso login --profile my-profile
   ```

3. **Check token expiration**:
   - SSO tokens expire after a few hours
   - Re-authenticate if expired

4. **Verify region configuration**:
   - Ensure region in power.json matches your resources
   - Check AWS_REGION environment variable

### MCP Tool Execution Failures

**Symptoms**:
- Error: "Tool 'describe_service' failed"
- Timeout errors
- Partial results returned

**Solutions**:

1. **Check resource exists**:
   ```bash
   # For ECS
   aws ecs describe-services --cluster my-cluster --services my-service
   
   # For EKS
   aws eks describe-cluster --name my-cluster
   ```

2. **Verify region**:
   - Ensure you're querying the correct region
   - Resources may be in different region than configured

3. **Check network connectivity**:
   - VPN required for private resources?
   - Firewall blocking AWS API calls?

4. **Increase timeout**:
   - Large clusters may take longer to query
   - Wait and retry

## Transformation Issues

### Selector Labels Mismatch

**Symptoms**:
- Service has no endpoints
- Pods running but not receiving traffic
- Warning: "Selector labels don't match"

**Problem**: Deployment and Service selector labels don't match.

**Solution**:

Check generated manifests:

```yaml
# Deployment
spec:
  selector:
    matchLabels:
      app: my-service  # Must match Service
  template:
    metadata:
      labels:
        app: my-service  # Must match selector

# Service
spec:
  selector:
    app: my-service  # Must match Deployment
```

Fix by ensuring all three use identical labels.

### Missing Resource Limits

**Symptoms**:
- Pods stuck in Pending state
- Error: "Insufficient cpu" or "Insufficient memory"
- Cluster has resources but pods won't schedule

**Problem**: No resource requests/limits set.

**Solution**:

Add resource requests and limits to Deployment:

```yaml
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: "250m"
            memory: "512Mi"
          limits:
            cpu: "500m"
            memory: "1Gi"
```

### Secret Source Detection Errors

**Symptoms**:
- Secrets not converted correctly
- Wrong secret type generated
- Missing secrets in output

**Problem**: ARN parsing failed or ambiguous secret source.

**Solution**:

Verify ARN format:

**Secrets Manager**:
```
arn:aws:secretsmanager:region:account:secret:name-xxxxx
```

**SSM Parameter Store**:
```
arn:aws:ssm:region:account:parameter/path/to/param
```

If detection fails, manually specify secret strategy in power.json.

### Invalid Fargate SKU

**Symptoms**:
- Error: "Invalid CPU/Memory combination"
- Task definition registration fails
- ECS service won't start

**Problem**: CPU/Memory combination not valid for Fargate.

**Solution**:

Use valid Fargate SKU combinations:

| CPU (units) | Memory (MiB) |
|-------------|--------------|
| 256 | 512, 1024, 2048 |
| 512 | 1024, 2048, 3072, 4096 |
| 1024 | 2048-8192 (1GB increments) |
| 2048 | 4096-16384 (1GB increments) |
| 4096 | 8192-30720 (1GB increments) |

The Power should auto-select valid SKU, but verify in generated task definition.

## Validation Issues

### Missing Prerequisites

**Symptoms**:
- Warning: "AWS Load Balancer Controller not installed"
- Warning: "External Secrets Operator not installed"
- Ingress created but no ALB provisioned
- ExternalSecret created but Secret not populated

**Solutions**:

1. **Install AWS Load Balancer Controller**:
   ```bash
   helm repo add eks https://aws.github.io/eks-charts
   helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
     -n kube-system \
     --set clusterName=my-cluster \
     --set serviceAccount.create=false \
     --set serviceAccount.name=aws-load-balancer-controller
   ```

2. **Install External Secrets Operator**:
   ```bash
   helm repo add external-secrets https://charts.external-secrets.io
   helm install external-secrets external-secrets/external-secrets \
     -n external-secrets-system \
     --create-namespace
   ```

3. **Install Secrets Store CSI Driver**:
   ```bash
   helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
   helm install csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver \
     --namespace kube-system
   ```

4. **Verify installation**:
   ```bash
   kubectl get pods -n kube-system | grep aws-load-balancer-controller
   kubectl get pods -n external-secrets-system
   kubectl get pods -n kube-system | grep csi-secrets-store
   ```

### Manifest Validation Failures

**Symptoms**:
- Error: "Invalid manifest syntax"
- Error: "Unknown field"
- Validation fails with cryptic errors

**Solutions**:

1. **Check YAML syntax**:
   ```bash
   yamllint output/deployment.yaml
   ```

2. **Validate with kubectl**:
   ```bash
   kubectl apply --dry-run=client -f output/deployment.yaml
   ```

3. **Check API version**:
   - Ensure apiVersion matches cluster version
   - Some resources deprecated in newer Kubernetes versions

4. **Review error message**:
   - Error usually indicates which field is invalid
   - Check Kubernetes documentation for correct format

### Referenced Resources Don't Exist

**Symptoms**:
- Warning: "Secret 'my-secret' not found"
- Warning: "ConfigMap 'my-config' not found"
- Pods stuck in ContainerCreating

**Solutions**:

1. **Create missing Secrets**:
   ```bash
   kubectl create secret generic my-secret \
     --from-literal=key=value \
     -n my-namespace
   ```

2. **Create missing ConfigMaps**:
   ```bash
   kubectl create configmap my-config \
     --from-literal=key=value \
     -n my-namespace
   ```

3. **Use ExternalSecret**:
   - If using External Secrets Operator
   - Ensure SecretStore is configured
   - Verify IRSA permissions

4. **Check namespace**:
   - Secrets/ConfigMaps must be in same namespace as Deployment
   - Or use cross-namespace references (if supported)

## Deployment Issues

### Pods Not Starting

**Symptoms**:
- Pods stuck in Pending, ContainerCreating, or CrashLoopBackOff
- Error events on pod
- Application not accessible

**Solutions**:

1. **Check pod status**:
   ```bash
   kubectl get pods -n my-namespace
   kubectl describe pod <pod-name> -n my-namespace
   ```

2. **Check pod logs**:
   ```bash
   kubectl logs <pod-name> -n my-namespace
   kubectl logs <pod-name> -n my-namespace --previous  # For crashed pods
   ```

3. **Common issues**:
   - **ImagePullBackOff**: Image doesn't exist or no pull permissions
   - **CrashLoopBackOff**: Application crashing on startup
   - **Pending**: Insufficient resources or scheduling constraints
   - **ContainerCreating**: Waiting for volumes or secrets

4. **Check events**:
   ```bash
   kubectl get events -n my-namespace --sort-by='.lastTimestamp'
   ```

### IRSA Not Working

**Symptoms**:
- Pods can't access AWS resources
- Error: "AccessDenied" from AWS SDK
- ServiceAccount created but permissions not working

**Solutions**:

1. **Verify ServiceAccount annotation**:
   ```yaml
   apiVersion: v1
   kind: ServiceAccount
   metadata:
     name: my-app-sa
     annotations:
       eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-role
   ```

2. **Check IAM role trust policy**:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.region.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE"
         },
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
           "StringEquals": {
             "oidc.eks.region.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:sub": "system:serviceaccount:my-namespace:my-app-sa"
           }
         }
       }
     ]
   }
   ```

3. **Verify pod is using ServiceAccount**:
   ```bash
   kubectl get pod <pod-name> -n my-namespace -o yaml | grep serviceAccountName
   ```

4. **Check OIDC provider**:
   ```bash
   aws eks describe-cluster --name my-cluster --query "cluster.identity.oidc.issuer"
   ```

5. **Test from pod**:
   ```bash
   kubectl exec -it <pod-name> -n my-namespace -- env | grep AWS
   # Should see AWS_ROLE_ARN and AWS_WEB_IDENTITY_TOKEN_FILE
   ```

### ALB Not Provisioned

**Symptoms**:
- Ingress created but no ALB appears
- No external IP/hostname for Ingress
- Application not accessible from internet

**Solutions**:

1. **Check Ingress status**:
   ```bash
   kubectl get ingress -n my-namespace
   kubectl describe ingress <ingress-name> -n my-namespace
   ```

2. **Verify ALB Controller is running**:
   ```bash
   kubectl get pods -n kube-system | grep aws-load-balancer-controller
   kubectl logs -n kube-system deployment/aws-load-balancer-controller
   ```

3. **Check Ingress annotations**:
   ```yaml
   metadata:
     annotations:
       alb.ingress.kubernetes.io/scheme: internet-facing
       alb.ingress.kubernetes.io/target-type: ip
   spec:
     ingressClassName: alb  # Required!
   ```

4. **Verify subnets are tagged**:
   - Public subnets: `kubernetes.io/role/elb=1`
   - Private subnets: `kubernetes.io/role/internal-elb=1`

5. **Check ALB Controller IAM permissions**:
   - Controller needs permissions to create ALB, target groups, listeners
   - Verify IAM policy is attached

### External Secrets Not Syncing

**Symptoms**:
- ExternalSecret created but Secret not populated
- Error: "SecretStore not found"
- Error: "Failed to fetch secret"

**Solutions**:

1. **Check ExternalSecret status**:
   ```bash
   kubectl get externalsecret -n my-namespace
   kubectl describe externalsecret <name> -n my-namespace
   ```

2. **Create SecretStore**:
   ```yaml
   apiVersion: external-secrets.io/v1beta1
   kind: SecretStore
   metadata:
     name: aws-secrets-manager
     namespace: my-namespace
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

3. **Verify ServiceAccount has IRSA**:
   ```bash
   kubectl get sa external-secrets-sa -n my-namespace -o yaml
   ```

4. **Check IAM permissions**:
   - ServiceAccount role needs `secretsmanager:GetSecretValue`
   - For SSM: `ssm:GetParameter`

5. **Test secret access**:
   ```bash
   aws secretsmanager get-secret-value --secret-id my-secret --region us-west-2
   ```

## Workspace Issues

### Files Not Discovered

**Symptoms**:
- Power says "No Kubernetes files found"
- Files exist but not detected
- Wrong files selected

**Solutions**:

1. **Check file location**:
   - Files must be in workspace root or subdirectories
   - Check file extensions: `.yaml` or `.yml`

2. **Verify file format**:
   - Must contain `apiVersion:` and `kind:`
   - Must be valid YAML

3. **Specify files explicitly**:
   ```
   @AWS Container Expert Convert the Kubernetes files in ./k8s directory to ECS
   ```

4. **Check file permissions**:
   - Ensure files are readable
   - Check for hidden files (starting with `.`)

### File Overwrite Conflicts

**Symptoms**:
- Warning: "File already exists"
- Prompt to overwrite or create new file
- Unsure which option to choose

**Solutions**:

1. **Review existing file**:
   - Check if it's from previous transformation
   - Determine if safe to overwrite

2. **Backup existing files**:
   ```bash
   cp -r output output.backup
   ```

3. **Use version control**:
   - Commit existing files before transformation
   - Easy to revert if needed

4. **Choose "create new"**:
   - Power will append timestamp or number
   - Compare files manually later

### Permission Denied Errors

**Symptoms**:
- Error: "Permission denied writing to output/"
- Files not created
- Partial output

**Solutions**:

1. **Check directory permissions**:
   ```bash
   ls -la output/
   ```

2. **Create directory manually**:
   ```bash
   mkdir -p output
   chmod 755 output
   ```

3. **Check disk space**:
   ```bash
   df -h
   ```

4. **Run Kiro with correct permissions**:
   - Ensure Kiro has write access to workspace

## Best Practices to Avoid Issues

1. **Always validate before deploying**
2. **Check prerequisites before transformation**
3. **Review generated manifests manually**
4. **Test in development environment first**
5. **Use version control for all manifests**
6. **Keep MCP servers updated**
7. **Monitor AWS credentials expiration**
8. **Document custom configurations**
9. **Use consistent naming conventions**
10. **Tag resources for easy identification**

## Getting Additional Help

If issues persist:

1. **Check MCP server logs** in Kiro Powers panel
2. **Review AWS CloudTrail** for API errors
3. **Check Kubernetes events** for deployment issues
4. **Verify AWS service quotas** haven't been exceeded
5. **Consult AWS documentation** for service-specific issues
6. **Open GitHub issue** with:
   - Error messages
   - MCP server logs
   - Generated manifests (sanitized)
   - Steps to reproduce

## Common Error Messages

### "Cluster not found"

**Cause**: Cluster doesn't exist in specified region or account.

**Fix**: Verify cluster name and region, check AWS credentials.

### "Invalid selector"

**Cause**: Selector labels syntax error or mismatch.

**Fix**: Ensure labels are valid Kubernetes labels (alphanumeric, hyphens, dots).

### "Resource quota exceeded"

**Cause**: Namespace resource quota exceeded.

**Fix**: Increase quota or reduce resource requests.

### "Forbidden: User cannot create resource"

**Cause**: Insufficient Kubernetes RBAC permissions.

**Fix**: Grant necessary permissions or use different kubeconfig.

### "Task definition registration failed"

**Cause**: Invalid task definition or IAM permissions issue.

**Fix**: Validate task definition JSON, check ECS permissions.

### "Health check failed"

**Cause**: Application not responding on health check path.

**Fix**: Verify health check path, port, and application is running.
