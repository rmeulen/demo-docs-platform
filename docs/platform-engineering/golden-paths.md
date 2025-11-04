# Golden Paths

## What are Golden Paths?

Golden Paths (also called "paved roads" or "happy paths") are the recommended, well-supported ways to build and operate software within your organization. They represent opinionated, battle-tested solutions for common use cases that make the "right way" also the "easy way."

## Why Golden Paths?

### The Problem

Without golden paths, organizations face:
- **Decision Paralysis**: Too many choices for developers
- **Inconsistency**: Every team solves problems differently
- **Technical Debt**: Many custom solutions to maintain
- **Slow Onboarding**: New developers face a steep learning curve
- **Support Burden**: Platform teams support numerous variations

### The Solution

Golden paths provide:
- **Clarity**: Clear, recommended approaches
- **Speed**: Pre-built solutions for common needs
- **Quality**: Battle-tested, production-ready patterns
- **Support**: Well-documented and supported by platform team
- **Flexibility**: Options to deviate when truly necessary

## Core Principles

### 1. Opinionated but Not Mandatory

**Opinionated:**
- Clear recommendations
- Sensible defaults
- Best practices baked in

**Not Mandatory:**
- Teams can deviate with justification
- Escape hatches for edge cases
- Innovation encouraged

### 2. Make the Right Thing Easy

```
Easy Path = Secure + Performant + Well-Supported
```

If the golden path is harder than alternatives, it will be ignored.

### 3. Maintain, Don't Just Create

Golden paths require ongoing investment:
- Regular updates
- Deprecation of old patterns
- Migration support
- Continuous improvement

### 4. Start Small, Expand Thoughtfully

Begin with the most common use case:
1. Solve for 80% of needs first
2. Validate with early adopters
3. Iterate based on feedback
4. Gradually expand coverage

## Common Golden Paths

### 1. Application Scaffolding

**The Golden Path:**

```bash
# Create new service from template
platform new-service \
  --name user-service \
  --type rest-api \
  --language python \
  --database postgres
```

**What You Get:**
- Project structure following best practices
- Pre-configured build system
- Testing framework setup
- CI/CD pipeline ready
- Dockerfile optimized
- Monitoring and logging integrated
- Documentation template
- Security scanning enabled

**Example Output:**
```
user-service/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   ├── routes/
│   └── services/
├── tests/
│   ├── unit/
│   └── integration/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── .platform/
│   ├── deployment.yml
│   └── monitoring.yml
├── Dockerfile
├── requirements.txt
├── README.md
└── docs/
```

### 2. Deployment Pipeline

**The Golden Path:**

```yaml
# .platform/deployment.yml
# Standard deployment configuration

pipeline:
  stages:
    - lint
    - test
    - build
    - security-scan
    - deploy-dev
    - deploy-staging
    - deploy-production
    
  deploy-dev:
    trigger: push
    environment: development
    auto_deploy: true
    
  deploy-staging:
    trigger: merge-to-main
    environment: staging
    auto_deploy: true
    tests:
      - smoke-test
      - integration-test
    
  deploy-production:
    trigger: manual
    environment: production
    approval: required
    strategy: blue-green
    tests:
      - smoke-test
    rollback: automatic
```

**Benefits:**
- Consistent deployment process
- Security checks built-in
- Progressive rollout to environments
- Automatic rollback on failure
- No pipeline YAML to write

### 3. Observability

**The Golden Path:**

Automatic instrumentation when using standard templates:

```python
# Using platform SDK - observability automatic
from platform import app, logger, metrics

app = app.create("user-service")

@app.route("/users")
def get_users():
    logger.info("Fetching users")
    
    with metrics.timer("db.query"):
        users = db.query("SELECT * FROM users")
    
    return users
```

**Automatically Provides:**
- Request/response logging
- Distributed tracing
- Error tracking
- Performance metrics
- Custom dashboards
- Alerting setup

### 4. Data Storage

**The Golden Path:**

```bash
# Create database following standards
platform db create \
  --app user-service \
  --type postgres \
  --size medium

# Platform automatically:
# - Creates database with secure defaults
# - Enables automated backups
# - Sets up replication
# - Configures monitoring
# - Injects connection credentials
# - Applies encryption at rest
# - Configures network security
```

### 5. Authentication & Authorization

**The Golden Path:**

```python
# Use platform auth middleware
from platform.auth import require_auth, require_role

@app.route("/admin")
@require_auth
@require_role("admin")
def admin_panel():
    return render_admin()
```

**Provides:**
- SSO integration
- JWT validation
- Role-based access control
- Audit logging
- Session management
- Security best practices

### 6. API Development

**The Golden Path:**

Standard API structure and conventions:

```
RESTful API Standards:
- Resource naming: /api/v1/users
- HTTP methods: GET, POST, PUT, DELETE
- Status codes: 200, 201, 400, 404, 500
- Pagination: ?page=1&limit=20
- Filtering: ?status=active
- Sorting: ?sort=created_at&order=desc
- Versioning: /api/v1/, /api/v2/

Automatic Features:
- OpenAPI spec generation
- API documentation
- Request validation
- Rate limiting
- CORS handling
- Error responses
```

### 7. Configuration Management

**The Golden Path:**

```bash
# Configuration hierarchy
platform config set DATABASE_URL "..." --env production
platform config set FEATURE_X true --env staging

# Precedence (highest to lowest):
# 1. Environment-specific secrets
# 2. Environment-specific config
# 3. Application-level config
# 4. Platform defaults
```

## Designing Golden Paths

### Discovery Process

**1. Understand Current State:**
```bash
# Survey current practices
- What languages are teams using?
- What deployment patterns exist?
- What databases are in use?
- What pain points do teams face?
```

**2. Identify Common Patterns:**
```
Survey Results:
- 70% of services are REST APIs
- 60% use PostgreSQL
- 80% deploy to Kubernetes
- 90% use similar CI/CD steps

→ Focus golden path on REST + PostgreSQL + K8s
```

**3. Research Best Practices:**
- Industry standards
- Security guidelines
- Performance patterns
- Operational excellence

**4. Prototype and Validate:**
- Build MVP golden path
- Test with pilot team
- Gather feedback
- Iterate

### Design Guidelines

**Keep It Simple:**
```
Good: platform deploy
Bad:  platform deployment execute --with-config ./deploy-config.yaml --environment production --strategy blue-green --health-check-url /health
```

**Provide Sensible Defaults:**
```yaml
# Developers specify only what's unique
app_name: my-service
language: python

# Platform provides defaults:
# - Health check: /health
# - Metrics: /metrics
# - Port: 8080
# - Logging: JSON to stdout
# - Replicas: 3
# - CPU: 500m
# - Memory: 512Mi
```

**Progressive Disclosure:**
```
Level 1: platform deploy
         → Uses all defaults

Level 2: platform deploy --env staging
         → Override environment

Level 3: platform deploy --env production --strategy canary --traffic 10%
         → Advanced controls
```

## Documentation for Golden Paths

### Essential Documentation

**1. Quick Start (5 minutes):**
```markdown
# Deploy Your First Service

1. Install platform CLI:
   curl -sSL https://platform.company.com/install.sh | sh

2. Create new service:
   platform new-service my-api --type rest-api

3. Deploy to dev:
   cd my-api && platform deploy --env dev

4. View your service:
   platform status my-api
```

**2. Step-by-Step Tutorial (30 minutes):**
- Build a complete example
- Explain each step
- Show expected output
- Link to reference docs

**3. Reference Documentation:**
- All available options
- Configuration reference
- API specifications
- Architecture diagrams

**4. Migration Guides:**
- Moving from old patterns
- Step-by-step migration
- Rollback procedures
- Support resources

## Adoption Strategy

### Making Golden Paths Successful

**1. Early Adopter Program:**
- Select friendly teams
- Provide white-glove support
- Gather detailed feedback
- Create case studies

**2. Demonstrate Value:**
```
Before Golden Path:
- 2 weeks to set up new service
- 20+ tools to configure
- Inconsistent security
- High cognitive load

After Golden Path:
- 5 minutes to set up
- Zero configuration needed
- Security built-in
- Just write code
```

**3. Create Momentum:**
- Start with greenfield projects
- Gradually migrate existing services
- Celebrate migrations
- Share success metrics

**4. Incentivize Adoption:**
- Faster approvals for golden path services
- Priority support
- Better resource allocation
- Recognition and visibility

### Measuring Success

**Adoption Metrics:**
- % of new services using golden path
- % of existing services migrated
- Time to create new service
- Developer satisfaction

**Impact Metrics:**
- Deployment frequency increase
- Lead time reduction
- MTTR improvement
- Security incident reduction

**Quality Metrics:**
- Test coverage
- Security scan results
- Performance benchmarks
- Operational incidents

## Evolving Golden Paths

### Deprecation Process

When updating or replacing a golden path:

**1. Announce Early:**
```
Timeline:
T+0:   Announce deprecation, introduce new path
T+3m:  Stop recommending old path
T+6m:  Stop actively supporting old path
T+12m: Remove old path
```

**2. Provide Migration Path:**
- Automated migration tools
- Clear documentation
- Support during transition
- Compatibility layer if needed

**3. Support Migration:**
- Office hours for questions
- Pair programming sessions
- Team-by-team migration assistance

### Continuous Improvement

**Feedback Loops:**
```
Weekly:  Review support tickets
Monthly: Developer satisfaction survey
Quarterly: Golden path retrospective
Yearly:  Major version planning
```

**Innovation Process:**
- Experimental paths for new technologies
- Beta programs for major changes
- Regular technology evaluations
- Community input

## Anti-Patterns to Avoid

### 1. Too Many Golden Paths
**Problem:** Defeats the purpose of standardization
**Solution:** One golden path per use case, clear guidelines on when to deviate

### 2. Outdated Paths
**Problem:** Golden paths using old technology/practices
**Solution:** Regular reviews and updates

### 3. Inflexible Paths
**Problem:** No way to deviate for valid reasons
**Solution:** Documented exception process

### 4. Undocumented Paths
**Problem:** Exists but no one knows how to use it
**Solution:** Documentation as important as implementation

### 5. Abandoned Paths
**Problem:** Created but not maintained
**Solution:** Commitment to ongoing support or deprecation

## Case Study: REST API Golden Path

### Before
- 15 different API frameworks in use
- Inconsistent logging and monitoring
- No standard authentication
- Varied deployment processes
- 2-3 weeks to production

### Implementation
1. Analyzed most common patterns
2. Built standard template with best practices
3. Created comprehensive documentation
4. Piloted with 3 teams
5. Iterated based on feedback
6. Launched to all teams
7. Provided migration support

### After
- 85% of APIs using golden path
- Consistent monitoring across all services
- Standard auth integration
- Automated deployments
- 1 day to production
- 40% reduction in API-related incidents

## Resources and Examples

**Example Templates:**
- [REST API Template](https://github.com/company/template-rest-api)
- [Web Application Template](https://github.com/company/template-web-app)
- [Background Worker Template](https://github.com/company/template-worker)

**Documentation:**
- [Golden Path Catalog](https://docs.platform.company.com/golden-paths)
- [Migration Guides](https://docs.platform.company.com/migrations)
- [Video Tutorials](https://learn.platform.company.com)

## Next Steps

- [Developer Portal](developer-portal.md) - Discover and use golden paths
- [Self-Service Capabilities](self-service.md) - Enable autonomous development
- [Infrastructure as Code](../devops-practices/infrastructure-as-code.md) - Automate golden paths
