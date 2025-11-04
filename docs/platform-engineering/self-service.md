# Self-Service Capabilities

## What is Self-Service?

Self-service means developers can provision, configure, and manage the resources they need without requiring manual intervention from platform or operations teams. It's about enabling autonomy while maintaining standards and governance.

## Why Self-Service Matters

### Benefits

**For Developers:**
- Instant access to resources (no waiting for tickets)
- Experiment and iterate quickly
- Control over their development workflow
- Reduced dependencies on other teams

**For Platform Teams:**
- Reduced operational toil
- Focus on building capabilities instead of fulfilling requests
- Scalable support model
- More time for innovation

**For Organizations:**
- Faster time to market
- Increased developer productivity
- Better resource utilization
- Standardized practices

### The Cost of Manual Processes

Without self-service:
- Ticket submission and waiting (hours to days)
- Context switching for both requesters and responders
- Manual errors in provisioning
- Inconsistent configurations
- Undocumented tribal knowledge
- Limited scalability

## Core Self-Service Capabilities

### 1. Environment Provisioning

**What Developers Need:**
- Development environments
- Testing environments
- Staging/pre-production environments
- Production environments (with appropriate controls)

**Implementation Approaches:**

**Infrastructure as Code Templates:**
```yaml
# Example: Terraform module for standard environment
module "application_environment" {
  source = "github.com/company/terraform-app-environment"
  
  app_name    = "my-service"
  environment = "development"
  region      = "us-east-1"
  
  # Sensible defaults provided by platform
  auto_scaling  = true
  monitoring    = true
  backup        = true
}
```

**CLI Tool:**
```bash
# Platform CLI for quick environment creation
platform env create \
  --app my-service \
  --type development \
  --region us-east-1

# Environment created with:
# - Compute resources
# - Database
# - Cache
# - Monitoring
# - Logging
```

### 2. Application Deployment

**Deployment Pipeline as Code:**

Developers should be able to define deployments declaratively:

```yaml
# .platform/deployment.yml
version: 1
app_name: my-service

environments:
  development:
    auto_deploy: true
    branch: develop
    
  staging:
    auto_deploy: true
    branch: main
    approval: team-lead
    
  production:
    auto_deploy: false
    branch: main
    approval: two-reviewers
    
build:
  dockerfile: Dockerfile
  tests:
    - unit
    - integration
    
deploy:
  health_check: /health
  rollback: automatic
  strategy: blue-green
```

**One-Command Deployment:**
```bash
# Deploy to any environment
platform deploy --env staging

# Rollback if needed
platform rollback --env production --version v1.2.3
```

### 3. Database and Storage

**On-Demand Database Creation:**

```bash
# Create a database
platform db create \
  --type postgresql \
  --version 15 \
  --size medium \
  --backup daily

# Credentials automatically injected into app environment
```

**Storage Buckets:**
```bash
# Create object storage
platform storage create \
  --name user-uploads \
  --type s3 \
  --lifecycle-policy archive-after-90-days
```

### 4. Configuration Management

**Environment Variables:**
```bash
# Set configuration
platform config set \
  --app my-service \
  --env production \
  API_KEY=secret://vault/api-key \
  FEATURE_FLAG_X=true

# View current config
platform config list --app my-service
```

**Feature Flags:**
```bash
# Enable feature for specific users
platform feature enable new-ui \
  --rollout 10% \
  --users beta-testers
```

### 5. Secret Management

**Secure Secret Storage:**
```bash
# Store secrets securely
platform secret set \
  --name database-password \
  --value "..." \
  --app my-service \
  --env production

# Secrets automatically rotated
platform secret rotate database-password
```

### 6. Observability Setup

**Automatic Instrumentation:**

Platform automatically provides:
- Logging aggregation
- Metrics collection
- Distributed tracing
- Error tracking
- Performance monitoring

**Custom Dashboards:**
```bash
# Create dashboard from template
platform dashboard create \
  --app my-service \
  --template web-service \
  --metrics response_time,error_rate,throughput
```

### 7. Resource Management

**Scaling:**
```bash
# Scale application
platform scale my-service \
  --min 2 \
  --max 10 \
  --cpu-target 70%

# View current resources
platform resources list --app my-service
```

**Cost Management:**
```bash
# Set budget alerts
platform budget set \
  --app my-service \
  --monthly-limit 1000 \
  --alert 80%

# View costs
platform costs --app my-service --last-30-days
```

## Implementation Patterns

### 1. API-First Platform

Build APIs for all platform capabilities:

```
POST /api/v1/environments
GET  /api/v1/environments/{id}
DELETE /api/v1/environments/{id}

POST /api/v1/deployments
GET  /api/v1/deployments/{id}/status

POST /api/v1/databases
GET  /api/v1/databases
```

**Benefits:**
- Multiple interfaces (CLI, UI, integrations)
- Easy automation
- Consistent behavior
- Version control

### 2. GitOps Workflow

Infrastructure and config in Git:

```
my-service/
  ├── .platform/
  │   ├── environments/
  │   │   ├── dev.yml
  │   │   ├── staging.yml
  │   │   └── prod.yml
  │   ├── deployment.yml
  │   └── monitoring.yml
  ├── src/
  └── README.md
```

Changes trigger automatic updates:
- PR merged → deployment triggered
- Config changed → resources updated
- Review required → approval flow

### 3. Templates and Scaffolding

**Project Templates:**
```bash
# Initialize new service from template
platform init \
  --template microservice \
  --language python \
  --database postgres

# Creates:
# - Application structure
# - Dockerfile
# - CI/CD pipeline
# - Platform configuration
# - Tests
# - Documentation
```

### 4. Policy as Code

Define guardrails programmatically:

```rego
# OPA policy: Require tagging
package platform.tagging

deny[msg] {
  not input.tags.owner
  msg = "All resources must have an 'owner' tag"
}

deny[msg] {
  not input.tags.environment
  msg = "All resources must have an 'environment' tag"
}
```

## Governance and Controls

### Enabling Self-Service Safely

**1. Default to Secure:**
- Security best practices built-in
- Least privilege access
- Encrypted by default
- Audit logging enabled

**2. Guardrails, Not Gates:**
- Allow actions by default
- Block dangerous operations
- Warn on suboptimal choices
- Guide toward best practices

**3. Approval Workflows:**
```yaml
# Approval required for production
production:
  approvals:
    required: true
    approvers:
      - team-lead
      - security-team
    conditions:
      - security-scan-passed
      - performance-test-passed
```

**4. Resource Quotas:**
```yaml
# Prevent resource overuse
quotas:
  max_environments: 5
  max_cpu_per_env: 16
  max_memory_per_env: 64Gi
  max_storage: 1Ti
  monthly_budget: $2000
```

**5. Audit and Compliance:**
- Log all platform actions
- Track who did what when
- Regular compliance reports
- Automated security scans

## Progressive Enhancement

Start simple and evolve:

### Phase 1: Basic Self-Service
- Standard environment templates
- Simple deployment workflows
- Basic observability

### Phase 2: Enhanced Capabilities
- Custom configurations
- Advanced deployment strategies
- Custom dashboards and alerts

### Phase 3: Advanced Features
- Multi-region deployments
- A/B testing frameworks
- Advanced cost optimization
- Custom integrations

## Developer Portal Integration

Provide a unified interface:

**Service Catalog:**
- Browse available templates
- View service dependencies
- Check service health

**Action Center:**
- Deploy applications
- Manage environments
- View logs and metrics

**Documentation Hub:**
- Getting started guides
- API references
- Best practices

## Measuring Self-Service Success

### Key Metrics

**Efficiency Metrics:**
- Time to provision environment (target: < 5 minutes)
- Time to first deployment (target: < 1 hour)
- Number of manual tickets (target: declining)
- Self-service adoption rate (target: > 80%)

**Quality Metrics:**
- Configuration error rate
- Security policy violations
- Cost overruns
- Deployment success rate

**Satisfaction Metrics:**
- Developer satisfaction surveys
- Platform NPS score
- Support ticket sentiment
- Feature request volume

## Common Challenges

### 1. Complexity Leakage

**Problem:** Self-service becomes too complex
**Solution:** 
- Provide sensible defaults
- Progressive disclosure
- Excellent documentation
- Helper wizards for complex tasks

### 2. Shadow IT

**Problem:** Developers bypass platform if too restrictive
**Solution:**
- Understand why they're going around
- Provide escape hatches for valid cases
- Balance governance with flexibility

### 3. Security Concerns

**Problem:** Fear of giving developers too much access
**Solution:**
- Built-in security controls
- Clear audit trails
- Automated compliance checks
- Regular security reviews

### 4. Cost Control

**Problem:** Uncontrolled resource provisioning
**Solution:**
- Resource quotas
- Budget alerts
- Automatic cleanup of unused resources
- Cost attribution and reporting

## Best Practices

1. **Start with Common Use Cases:** Address the 80% before the edge cases
2. **Provide Escape Hatches:** Allow exceptions for valid reasons
3. **Default to Best Practices:** Make the right thing the easy thing
4. **Document Everything:** Self-service requires excellent docs
5. **Gather Feedback:** Continuously improve based on usage
6. **Automate Cleanup:** Remove abandoned resources automatically
7. **Make It Fast:** Self-service should be faster than tickets
8. **Provide Examples:** Show, don't just tell

## Example: Complete Self-Service Flow

```bash
# Day 1: Developer starts new service

# 1. Create new service from template
platform init my-new-api --template rest-api

# 2. Platform creates:
#    - Git repository
#    - CI/CD pipeline
#    - Development environment
#    - Monitoring dashboards
#    - Service documentation

# 3. Developer makes changes
git commit -m "Add user endpoint"
git push

# 4. Automatic deployment to dev
# Platform automatically:
#    - Runs tests
#    - Builds container
#    - Deploys to dev
#    - Runs health checks

# 5. Promote to staging
platform promote --from dev --to staging

# 6. Deploy to production (with approval)
platform deploy --env production
# → Triggers approval workflow
# → Security scan runs
# → Approval received
# → Deploys with blue-green strategy
# → Monitors for issues
# → Automatically rolls back if problems detected

# Total time from idea to production: < 1 day
# Manual intervention required: 1 approval
```

## Next Steps

- [Golden Paths](golden-paths.md) - Create opinionated workflows
- [Developer Portal](developer-portal.md) - Build the unified interface
- [Infrastructure as Code](../devops-practices/infrastructure-as-code.md) - Automate infrastructure
