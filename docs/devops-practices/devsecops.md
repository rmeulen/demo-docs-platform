# DevSecOps

## What is DevSecOps?

DevSecOps integrates security practices into the DevOps process. Security is everyone's responsibility and is built into every phase of the development lifecycle, not bolted on at the end.

## Core Principles

### 1. Shift Left
Identify and fix security issues early in development

### 2. Automation
Automate security testing and compliance checks

### 3. Continuous Security
Security testing at every pipeline stage

### 4. Shared Responsibility
Everyone owns security, not just security team

## Security in CI/CD

### Build Stage

**Dependency Scanning:**
```yaml
- name: Dependency Check
  run: |
    npm audit --audit-level=moderate
    safety check  # Python
    bundle audit  # Ruby
```

**Static Application Security Testing (SAST):**
```yaml
- name: Code Security Scan
  uses: github/codeql-action/analyze@v2
  with:
    languages: javascript, python
```

### Test Stage

**Dynamic Application Security Testing (DAST):**
```yaml
- name: OWASP ZAP Scan
  run: |
    docker run -t owasp/zap2docker-stable zap-baseline.py \
      -t https://staging.example.com
```

### Deploy Stage

**Container Scanning:**
```yaml
- name: Scan Container Image
  run: |
    trivy image myapp:latest
    docker scan myapp:latest
```

**Infrastructure Scanning:**
```yaml
- name: Terraform Security Scan
  run: |
    tfsec .
    checkov -d ./terraform
```

## Security Best Practices

### 1. Secret Management

**❌ Never Do This:**
```python
# Hardcoded secrets - BAD!
API_KEY = "sk_live_abc123xyz"
DATABASE_URL = "postgresql://user:password@host/db"
```

**✅ Use Secret Management:**
```python
import os
API_KEY = os.environ['API_KEY']

# Or use a secret manager
from aws_secretsmanager import get_secret
API_KEY = get_secret('api_key')
```

### 2. Least Privilege Access

Grant minimum necessary permissions:

```yaml
# IAM Policy - minimal permissions
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "arn:aws:s3:::my-bucket/app-data/*"
}
```

### 3. Input Validation

Always validate and sanitize user input:

```python
from bleach import clean

def create_post(title, content):
    # Sanitize HTML input
    safe_title = clean(title, tags=[], strip=True)
    safe_content = clean(content, tags=['p', 'br', 'strong'])
    
    # Validate length
    if len(safe_title) > 200:
        raise ValueError("Title too long")
    
    return save_post(safe_title, safe_content)
```

### 4. Secure Dependencies

Keep dependencies updated:

```yaml
# Dependabot configuration
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

## Security Testing Tools

### SAST (Static Analysis)
- **SonarQube**: Code quality & security
- **Snyk Code**: Developer-first security
- **Checkmarx**: Enterprise SAST
- **Semgrep**: Lightweight static analysis

### DAST (Dynamic Analysis)
- **OWASP ZAP**: Free web app scanner
- **Burp Suite**: Web vulnerability scanner
- **Nessus**: Network vulnerability scanner

### Dependency Scanning
- **Snyk**: Open source security
- **Dependabot**: GitHub dependency updates
- **WhiteSource**: License & security
- **OWASP Dependency-Check**: Free scanner

### Container Security
- **Trivy**: Comprehensive scanner
- **Anchore**: Policy-based analysis
- **Clair**: CoreOS container scanner
- **Snyk Container**: Container vulnerabilities

## Compliance as Code

### Policy as Code

```rego
# OPA policy: Require HTTPS
package kubernetes.admission

deny[msg] {
  input.request.kind.kind == "Ingress"
  not input.request.object.spec.tls
  msg = "Ingress must use HTTPS"
}
```

### Infrastructure Compliance

```python
# AWS Config rule
def evaluate_compliance(configuration_item):
    if configuration_item['resourceType'] == 'AWS::S3::Bucket':
        encryption = get_bucket_encryption(configuration_item)
        if encryption:
            return 'COMPLIANT'
    return 'NON_COMPLIANT'
```

## Security Metrics

### Key Security Metrics

**Vulnerability Metrics:**
- Critical vulnerabilities: Target 0
- High vulnerabilities: < 5
- Mean time to remediate: < 7 days

**Compliance Metrics:**
- Policy violations: Trending down
- Security test coverage: > 80%
- Secrets in code: 0

**Incident Metrics:**
- Security incidents: Trending down
- Mean time to detect (MTTD): < 1 hour
- Mean time to respond (MTTR): < 4 hours

## Security Checklist

### Development
- [ ] No hardcoded secrets
- [ ] Input validation implemented
- [ ] Authentication & authorization in place
- [ ] Secure coding guidelines followed
- [ ] Security unit tests written

### Build
- [ ] SAST scan passing
- [ ] Dependency scan clean
- [ ] Code review completed
- [ ] Security-focused tests pass

### Deploy
- [ ] DAST scan completed
- [ ] Container scan passing
- [ ] Infrastructure scan clean
- [ ] Least privilege access configured
- [ ] Encryption enabled

### Production
- [ ] Security monitoring active
- [ ] Incident response plan ready
- [ ] Backup and recovery tested
- [ ] Regular security audits scheduled

## Common Vulnerabilities

### OWASP Top 10 (2021)

1. **Broken Access Control**
2. **Cryptographic Failures**
3. **Injection**
4. **Insecure Design**
5. **Security Misconfiguration**
6. **Vulnerable Components**
7. **Authentication Failures**
8. **Software & Data Integrity Failures**
9. **Logging & Monitoring Failures**
10. **Server-Side Request Forgery (SSRF)**

### Prevention Examples

**SQL Injection Prevention:**
```python
# ❌ Vulnerable
query = f"SELECT * FROM users WHERE username='{username}'"

# ✅ Safe - parameterized query
query = "SELECT * FROM users WHERE username=?"
cursor.execute(query, (username,))
```

**XSS Prevention:**
```javascript
// ❌ Vulnerable
element.innerHTML = userInput;

// ✅ Safe - escape HTML
element.textContent = userInput;
```

## Incident Response

### Response Plan

```
1. Detection
   └── Alert triggered
   
2. Triage
   └── Assess severity
   
3. Containment
   └── Isolate affected systems
   
4. Investigation
   └── Determine root cause
   
5. Remediation
   └── Fix vulnerability
   
6. Recovery
   └── Restore normal operations
   
7. Post-Incident
   └── Document and learn
```

### Blameless Postmortem

Focus on what happened, not who did it:
- Timeline of events
- Root cause analysis
- Action items to prevent recurrence
- What went well
- What could be improved

## Resources

**Standards:**
- [OWASP](https://owasp.org/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

**Tools:**
- [Snyk](https://snyk.io/)
- [OWASP ZAP](https://www.zaproxy.org/)
- [Trivy](https://github.com/aquasecurity/trivy)

## Next Steps

- [Continuous Integration](continuous-integration.md)
- [Continuous Delivery](continuous-delivery.md)
- [Monitoring and Observability](monitoring-observability.md)
