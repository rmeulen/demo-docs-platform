# Continuous Integration

## What is Continuous Integration?

Continuous Integration (CI) is a development practice where developers integrate code into a shared repository frequently, ideally several times a day. Each integration is automatically verified by building the application and running automated tests to detect integration errors as quickly as possible.

## Core Principles

### 1. Maintain a Single Source Repository
- All code in version control (Git)
- Everything needed to build the project
- Include tests, build scripts, and configuration

### 2. Automate the Build
- One command to build everything
- No manual steps required
- Fast and reliable builds

### 3. Make Builds Self-Testing
- Automated test execution
- Tests must pass for build to succeed
- Comprehensive test coverage

### 4. Every Commit Triggers a Build
- Immediate feedback on changes
- Catch integration issues early
- Maintain code quality continuously

### 5. Keep the Build Fast
- Target: under 10 minutes
- Parallel test execution
- Efficient build process

### 6. Test in a Clone of Production
- Environment parity
- Consistent testing conditions
- Catch environment-specific issues

### 7. Make It Easy to Get Deliverables
- Automated artifact storage
- Version management
- Easy access for deployment

### 8. Everyone Can See Results
- Visible build status
- Transparent failures
- Team awareness

## CI Workflow

```
Developer → Commit → Push → CI Server
                              ↓
                        Checkout Code
                              ↓
                        Install Dependencies
                              ↓
                        Build Application
                              ↓
                        Run Tests
                        ├── Unit Tests
                        ├── Integration Tests
                        └── Linting/Security
                              ↓
                        Generate Artifacts
                              ↓
                        Publish Results
                              ↓
                    Notify Team (Success/Failure)
```

## Implementing CI

### Basic CI Pipeline Example

**GitHub Actions:**
```yaml
name: CI Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Lint code
      run: npm run lint
    
    - name: Run tests
      run: npm test -- --coverage
    
    - name: Build application
      run: npm run build
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
    
    - name: Archive artifacts
      uses: actions/upload-artifact@v3
      with:
        name: dist
        path: dist/
```

### Advanced CI Pipeline

```yaml
name: Advanced CI

on: [push, pull_request]

jobs:
  # Parallel testing on multiple platforms
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [16, 18, 20]
    
    runs-on: ${{ matrix.os }}
    
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node }}
    
    - run: npm ci
    - run: npm test
  
  # Code quality checks
  quality:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: SonarCloud Scan
      uses: SonarSource/sonarcloud-github-action@master
    
    - name: Security audit
      run: npm audit --audit-level=moderate
    
    - name: Check code formatting
      run: npm run format:check
  
  # Build and publish
  build:
    needs: [test, quality]
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build
    
    - name: Publish artifacts
      run: npm publish
      if: github.ref == 'refs/heads/main'
```

## Testing in CI

### Test Pyramid

```
        /\
       /  \  E2E Tests (Few)
      /____\
     /      \
    / Integ- \ Integration Tests (Some)
   /  ration  \
  /____________\
 /              \
/  Unit Tests    \ Unit Tests (Many)
/________________\
```

### Unit Tests

Fast, isolated tests for individual components:

```javascript
// Example: Jest unit test
describe('UserService', () => {
  it('should create a new user', () => {
    const service = new UserService();
    const user = service.create({
      name: 'Alice',
      email: 'alice@example.com'
    });
    
    expect(user).toBeDefined();
    expect(user.name).toBe('Alice');
  });
});
```

**Characteristics:**
- Fast (milliseconds)
- No external dependencies
- High code coverage
- Run on every commit

### Integration Tests

Test interactions between components:

```javascript
// Example: Integration test
describe('API Integration', () => {
  it('should save user to database', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({
        name: 'Alice',
        email: 'alice@example.com'
      });
    
    expect(response.status).toBe(201);
    
    const user = await db.users.findOne({ 
      email: 'alice@example.com' 
    });
    expect(user).toBeDefined();
  });
});
```

**Characteristics:**
- Moderate speed (seconds)
- Test component interaction
- Use test database
- Run on every commit

### End-to-End Tests

Test complete user workflows:

```javascript
// Example: E2E test with Playwright
test('user registration flow', async ({ page }) => {
  await page.goto('/signup');
  
  await page.fill('[name="name"]', 'Alice');
  await page.fill('[name="email"]', 'alice@example.com');
  await page.fill('[name="password"]', 'SecurePass123');
  await page.click('button[type="submit"]');
  
  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('h1')).toContainText('Welcome, Alice');
});
```

**Characteristics:**
- Slower (minutes)
- Test full workflows
- Browser/API testing
- Run on main branch or scheduled

## Code Quality in CI

### Linting

Enforce code style and catch errors:

```yaml
- name: ESLint
  run: npx eslint src/ --max-warnings=0

- name: Prettier
  run: npx prettier --check "src/**/*.{js,ts,json}"

- name: TypeScript
  run: npx tsc --noEmit
```

### Code Coverage

Track test coverage:

```yaml
- name: Test with coverage
  run: npm test -- --coverage --coverageThreshold='{"global":{"branches":80,"functions":80,"lines":80,"statements":80}}'
```

### Static Analysis

Security and quality scanning:

```yaml
- name: CodeQL Analysis
  uses: github/codeql-action/analyze@v2

- name: Dependency Check
  run: npm audit --audit-level=high

- name: License Check
  run: npx license-checker --failOn 'GPL;AGPL'
```

## Build Optimization

### Caching Dependencies

```yaml
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

### Parallel Execution

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        test-group: [1, 2, 3, 4]
    steps:
      - run: npm test -- --shard=${{ matrix.test-group }}/4
```

### Conditional Steps

```yaml
- name: Deploy
  if: github.ref == 'refs/heads/main' && success()
  run: npm run deploy
```

## CI Best Practices

### 1. Commit Frequently
- Small, focused commits
- Easier to identify issues
- Faster feedback

### 2. Don't Break the Build
- Run tests locally before pushing
- Fix broken builds immediately
- Build status is team priority

### 3. Keep Builds Fast
- Under 10 minutes ideal
- Parallelize when possible
- Optimize slow tests
- Use build caching

### 4. Make Builds Deterministic
- Pin dependency versions
- Use fixed test data
- Control random behavior
- Consistent environments

### 5. Fail Fast
- Run fastest tests first
- Stop on first failure
- Quick feedback loop

### 6. Monitor Build Health
- Track build duration
- Flaky test detection
- Success rate trends
- Resource usage

## Handling Failures

### Build Failure Workflow

```
Build Fails → Investigate → Fix → Commit → Build Passes
     ↓            ↓           ↓
  Notify     Review Logs   Local Test
  Team        Find Root    Verify Fix
              Cause
```

### Debugging Failed Builds

**Check Build Logs:**
```bash
# Download logs
gh run view 12345 --log

# Search for errors
grep -i "error" build.log

# Check specific job
gh run view 12345 --job=test
```

**Reproduce Locally:**
```bash
# Run same commands as CI
npm ci
npm run lint
npm test
npm run build
```

**Common Failures:**
- Flaky tests → Improve test isolation
- Environment differences → Match CI environment
- Dependency issues → Lock versions
- Resource constraints → Optimize or scale

## CI Metrics

### Key Metrics to Track

**Build Health:**
- Build success rate (target: >95%)
- Build duration (target: <10 min)
- Time to fix broken build (target: <1 hour)

**Code Quality:**
- Test coverage (target: >80%)
- Code quality score
- Technical debt ratio

**Developer Productivity:**
- Commits per day
- PR merge time
- Build queue time

## CI Tools Comparison

### GitHub Actions
**Pros:** Native GitHub integration, generous free tier, matrix builds
**Cons:** YAML configuration can be complex
**Best for:** GitHub-hosted projects

### GitLab CI
**Pros:** Integrated with GitLab, powerful pipeline features, auto DevOps
**Cons:** Requires GitLab
**Best for:** GitLab users

### Jenkins
**Pros:** Highly customizable, large plugin ecosystem, self-hosted
**Cons:** Requires maintenance, complex setup
**Best for:** Complex requirements, on-premise

### CircleCI
**Pros:** Fast builds, good caching, easy setup
**Cons:** Cost at scale
**Best for:** Fast iteration needed

## Integration with CD

CI is the first part of the CI/CD pipeline:

```
CI → Build & Test → Artifacts → CD → Deploy
```

After successful CI:
1. Artifacts are created
2. Version is tagged
3. CD pipeline triggered
4. Deployment begins

[Learn more about Continuous Delivery →](continuous-delivery.md)

## Advanced Topics

### Trunk-Based Development

```
main (always deployable)
  ├── feature-1 (short-lived)
  ├── feature-2 (short-lived)
  └── hotfix (immediate merge)
```

**Benefits:**
- Simplified branching
- Faster integration
- Reduced merge conflicts

### Feature Flags

Decouple deployment from release:

```javascript
if (featureFlags.isEnabled('new-ui', user)) {
  return <NewUI />;
} else {
  return <OldUI />;
}
```

### Build Variants

Multiple build configurations:

```yaml
matrix:
  build-type: [debug, release]
  platform: [linux, windows, mac]
  
steps:
  - run: build.sh ${{ matrix.build-type }} ${{ matrix.platform }}
```

## Resources

**Documentation:**
- [GitHub Actions](https://docs.github.com/actions)
- [GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [Jenkins](https://www.jenkins.io/doc/)

**Books:**
- "Continuous Integration" by Paul Duvall
- "Continuous Delivery" by Jez Humble

## Next Steps

- [Continuous Delivery](continuous-delivery.md) - Automate deployments
- [Infrastructure as Code](infrastructure-as-code.md) - Manage infrastructure
- [DevSecOps](devsecops.md) - Integrate security
