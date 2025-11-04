# Continuous Delivery

## What is Continuous Delivery?

Continuous Delivery (CD) is a software development practice where code changes are automatically built, tested, and prepared for release to production. It extends Continuous Integration by ensuring that code is always in a deployable state and can be released at any time with minimal manual intervention.

## CD vs CI vs Continuous Deployment

```
Continuous Integration (CI)
└── Automate build and test

Continuous Delivery (CD)
└── CI + automate release preparation
    └── Manual approval for production

Continuous Deployment
└── CD + automate production deployment
    └── No manual approval (fully automated)
```

## Core Principles

### 1. Build Quality In
- Automated testing at every stage
- Code reviews
- Pair programming
- Test-driven development

### 2. Work in Small Batches
- Small, frequent releases
- Feature flags for large features
- Reduced risk per deployment

### 3. Automate Repetitive Tasks
- Build, test, deployment automation
- Infrastructure provisioning
- Configuration management

### 4. Continuous Improvement
- Monitor deployments
- Learn from failures
- Iterate on process

### 5. Shared Responsibility
- Everyone owns quality
- Collective code ownership
- Cross-functional teams

## CD Pipeline Stages

```
Code Commit
    ↓
Build & Unit Test (CI)
    ↓
Integration Tests
    ↓
Package Artifact
    ↓
Deploy to Dev
    ↓
Automated Tests (Dev)
    ↓
Deploy to Staging
    ↓
Automated Tests (Staging)
    ↓
Security & Compliance Scan
    ↓
Manual Approval (Optional)
    ↓
Deploy to Production
    ↓
Smoke Tests
    ↓
Monitor & Observe
```

## Deployment Strategies

### 1. Rolling Deployment

Update instances gradually:

```
v1 v1 v1 v1  → Start
v2 v1 v1 v1  → Replace 1
v2 v2 v1 v1  → Replace 2
v2 v2 v2 v1  → Replace 3
v2 v2 v2 v2  → Complete
```

**Pros:** Resource efficient, simple
**Cons:** Mixed versions temporarily

### 2. Blue-Green Deployment

Maintain two identical environments:

```
Blue (v1) - Live
Green (v2) - Idle

Deploy v2 to Green
Test Green
Switch traffic: Blue → Green
Keep Blue as rollback option
```

**Pros:** Zero downtime, instant rollback
**Cons:** Double resources required

### 3. Canary Deployment

Gradually route traffic to new version:

```
v1: 100% → 95% → 90% → 50% → 0%
v2: 0%   → 5%  → 10% → 50% → 100%
```

**Pros:** Risk mitigation, real user feedback
**Cons:** Complex monitoring needed

### 4. A/B Testing

Deploy multiple versions for testing:

```
v1 → 80% of users
v2 → 20% of users (specific criteria)

Measure metrics → Choose winner
```

## Implementation Example

### GitLab CI/CD Pipeline

```yaml
stages:
  - build
  - test
  - package
  - deploy-dev
  - deploy-staging
  - deploy-prod

variables:
  DOCKER_REGISTRY: registry.example.com

build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/

test:unit:
  stage: test
  script:
    - npm run test:unit

test:integration:
  stage: test
  services:
    - postgres:14
  script:
    - npm run test:integration

package:
  stage: package
  script:
    - docker build -t $DOCKER_REGISTRY/app:$CI_COMMIT_SHA .
    - docker push $DOCKER_REGISTRY/app:$CI_COMMIT_SHA

deploy:dev:
  stage: deploy-dev
  script:
    - kubectl set image deployment/app app=$DOCKER_REGISTRY/app:$CI_COMMIT_SHA
  environment:
    name: development
    url: https://dev.example.com

deploy:staging:
  stage: deploy-staging
  script:
    - kubectl set image deployment/app app=$DOCKER_REGISTRY/app:$CI_COMMIT_SHA
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - main

deploy:production:
  stage: deploy-prod
  script:
    - kubectl set image deployment/app app=$DOCKER_REGISTRY/app:$CI_COMMIT_SHA
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
```

## Release Management

### Versioning Strategy

**Semantic Versioning:**
```
MAJOR.MINOR.PATCH

1.0.0 → Initial release
1.0.1 → Bug fix
1.1.0 → New feature (backward compatible)
2.0.0 → Breaking changes
```

### Release Notes

Automatically generate from commits:

```markdown
# Release v1.5.0

## Features
- Add user profile page (#123)
- Implement dark mode (#145)

## Bug Fixes
- Fix login redirect issue (#134)
- Resolve memory leak in cache (#142)

## Breaking Changes
- API endpoint /users changed to /api/v2/users
```

## Database Migrations

### Migration Strategies

**1. Forward-Compatible Changes:**
```sql
-- Phase 1: Add new column (nullable)
ALTER TABLE users ADD COLUMN email VARCHAR(255);

-- Phase 2: Migrate data
UPDATE users SET email = legacy_email;

-- Phase 3: Make required (next release)
ALTER TABLE users ALTER COLUMN email SET NOT NULL;

-- Phase 4: Remove old column (next release)
ALTER TABLE users DROP COLUMN legacy_email;
```

**2. Blue-Green for Databases:**
- Read replicas for new version
- Dual-write to both schemas
- Switch reads to new schema
- Stop writing to old schema

## Monitoring Deployments

### Key Metrics During Deployment

**Health Checks:**
```yaml
# Kubernetes liveness probe
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

# Readiness probe  
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

**Deployment Metrics:**
- Error rate
- Response time (p50, p95, p99)
- Request rate
- CPU/Memory usage
- Custom business metrics

### Automated Rollback

```yaml
# Rollback if error rate exceeds threshold
if error_rate > 5%:
  rollback_deployment()
  
# Rollback if response time degrades
if p99_latency > baseline * 1.5:
  rollback_deployment()
```

## CD Best Practices

### 1. Automate Everything
- Build, test, deploy all automated
- Infrastructure as Code
- Configuration as Code

### 2. Keep Environments Identical
- Same OS, dependencies, config structure
- Different values, not different structure
- Infrastructure as Code ensures consistency

### 3. Deploy the Same Artifact
- Build once, deploy everywhere
- Same binary/container across environments
- Only configuration changes

### 4. Smoke Test Everything
```bash
# Post-deployment tests
curl https://app.example.com/health
curl https://app.example.com/api/version
run_smoke_tests.sh
```

### 5. Make Rollback Easy
- Keep previous version ready
- Automated rollback triggers
- Practice rollback procedures

### 6. Use Feature Flags
```javascript
if (featureFlags.enabled('new-checkout')) {
  return <NewCheckout />;
}
return <OldCheckout />;
```

### 7. Monitor Continuously
- Real-time dashboards
- Alerting on anomalies
- Log aggregation

## CD Metrics

### Deployment Metrics

**Deployment Frequency:**
- Daily deployments
- Per-service deployment rate
- Trend over time

**Lead Time:**
- Commit to deploy time
- Target: < 1 hour for hotfixes
- Target: < 1 day for features

**Change Failure Rate:**
- % of deployments causing incidents
- Target: < 15%

**Mean Time to Recover (MTTR):**
- Time to restore service
- Target: < 1 hour

[Learn more about DORA Metrics →](../dora-metrics/index.md)

## Advanced Topics

### Multi-Region Deployment

```
Region 1 (Primary)
├── Deploy new version
├── Monitor for 1 hour
└── If healthy → proceed

Region 2 (Secondary)
├── Deploy new version
├── Monitor for 1 hour
└── If healthy → proceed

Region 3 (Tertiary)
└── Deploy new version
```

### Progressive Delivery

Combine multiple strategies:

```
1. Deploy to canary (5% traffic)
2. Monitor for 30 minutes
3. Increase to 25% traffic
4. Monitor for 1 hour
5. Full rollout if metrics good
6. Automatic rollback if issues
```

### Disaster Recovery

**Backup Strategy:**
- Automated database backups
- Configuration backups
- Infrastructure state backups

**Recovery Procedures:**
```bash
# Restore from backup
restore_database.sh --backup=2024-01-15
deploy_version.sh --version=v1.4.5
verify_system_health.sh
```

## Troubleshooting Failed Deployments

### Common Issues

**1. Health Check Failures:**
```bash
# Check pod logs
kubectl logs -f deployment/app

# Check readiness probe
kubectl describe pod <pod-name>
```

**2. Configuration Issues:**
```bash
# Verify config
kubectl get configmap app-config -o yaml

# Check secrets
kubectl get secret app-secret
```

**3. Resource Constraints:**
```bash
# Check resource usage
kubectl top pods
kubectl describe node
```

**4. Network Issues:**
```bash
# Test connectivity
kubectl exec -it <pod-name> -- curl http://service:8080
```

## Tools and Technologies

### CI/CD Platforms
- Jenkins
- GitLab CI/CD
- GitHub Actions
- CircleCI
- Azure DevOps

### Deployment Tools
- Kubernetes
- ArgoCD (GitOps)
- Spinnaker
- AWS CodeDeploy
- Octopus Deploy

### Feature Flag Platforms
- LaunchDarkly
- Split.io
- Unleash
- Flagsmith

## Resources

**Books:**
- "Continuous Delivery" by Jez Humble & David Farley
- "Release It!" by Michael Nygard

**Websites:**
- [Continuous Delivery Foundation](https://cd.foundation/)
- [GitOps Working Group](https://opengitops.dev/)

## Next Steps

- [Infrastructure as Code](infrastructure-as-code.md)
- [Monitoring and Observability](monitoring-observability.md)
- [DORA Metrics](../dora-metrics/index.md)
