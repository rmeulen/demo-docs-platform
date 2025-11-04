# DORA Metrics Overview

## What are DORA Metrics?

DORA (DevOps Research and Assessment) metrics are four key metrics that indicate the performance of software delivery. Based on six years of research, these metrics predict organizational performance and software delivery success.

## The Four Key Metrics

### 1. Deployment Frequency
**How often do you deploy to production?**

Elite: Multiple times per day
High: Once per day to once per week
Medium: Once per week to once per month
Low: Less than once per month

[Learn more →](deployment-frequency.md)

### 2. Lead Time for Changes
**How long from code commit to production?**

Elite: Less than one hour
High: One day to one week
Medium: One week to one month
Low: More than one month

[Learn more →](lead-time.md)

### 3. Change Failure Rate
**What percentage of deployments cause failures?**

Elite: 0-15%
High: 16-30%
Medium: 31-45%
Low: 46-100%

[Learn more →](change-failure-rate.md)

### 4. Time to Restore Service
**How long to recover from an incident?**

Elite: Less than one hour
High: Less than one day
Medium: One day to one week
Low: More than one week

[Learn more →](time-to-restore.md)

## Why DORA Metrics Matter

### Business Impact

**Speed:**
- Faster time to market
- Quick response to customer needs
- Competitive advantage

**Stability:**
- Reliable systems
- Happy customers
- Lower operational costs

**Profitability:**
- More efficient delivery
- Reduced waste
- Better resource utilization

### Performance Tiers

```
              Elite        High         Medium       Low
              ┌────┐      ┌────┐       ┌────┐      ┌────┐
Throughput    │ ██ │      │ ▓▓ │       │ ▒▒ │      │ ░░ │
(Speed)       └────┘      └────┘       └────┘      └────┘
              
Stability     │ ██ │      │ ▓▓ │       │ ▒▒ │      │ ░░ │
(Quality)     └────┘      └────┘       └────┘      └────┘
```

Elite performers excel at both speed AND stability.

## Key Findings from Research

### Elite Performers Are:
- **2x more likely** to exceed organizational performance goals
- **2x more likely** to exceed productivity and profitability goals
- Deploy **208x more frequently**
- Have **106x faster** lead times
- **7x lower** change failure rate
- Recover **2,604x faster** from incidents

### High Performance is Achievable
Any organization can improve by adopting:
- Continuous Integration/Delivery
- Trunk-based development
- Automated testing
- Monitoring and observability
- Loose coupling architecture

## Measuring Your Metrics

### Data Sources

**Deployment Frequency:**
```sql
SELECT 
  DATE(deployed_at) as date,
  COUNT(*) as deployments
FROM deployments
WHERE environment = 'production'
GROUP BY DATE(deployed_at)
```

**Lead Time:**
```sql
SELECT 
  AVG(TIMESTAMPDIFF(HOUR, committed_at, deployed_at)) as avg_lead_time_hours
FROM deployments
WHERE deployed_at >= NOW() - INTERVAL 30 DAY
```

**Change Failure Rate:**
```sql
SELECT 
  (SELECT COUNT(*) FROM deployments WHERE caused_incident = true) /
  (SELECT COUNT(*) FROM deployments) * 100 as failure_rate
```

**Time to Restore:**
```sql
SELECT 
  AVG(TIMESTAMPDIFF(MINUTE, detected_at, resolved_at)) as avg_mttr_minutes
FROM incidents
WHERE created_at >= NOW() - INTERVAL 30 DAY
```

### Tracking Tools

**Built-in CI/CD:**
- GitHub Actions analytics
- GitLab CI/CD analytics
- Jenkins metrics

**Dedicated Platforms:**
- Sleuth
- LinearB
- Haystack
- Jellyfish

**Custom Dashboards:**
- Grafana + Prometheus
- Datadog
- New Relic

## Improving Your Metrics

### Quick Wins

**Deployment Frequency:**
- Automate deployment
- Reduce batch sizes
- Implement feature flags

**Lead Time:**
- Smaller pull requests
- Faster code reviews
- Automated testing

**Change Failure Rate:**
- Comprehensive test coverage
- Staging environment testing
- Gradual rollouts

**Time to Restore:**
- Automated rollback
- Clear runbooks
- On-call processes

## Common Pitfalls

### 1. Gaming the Metrics
**Don't:** Deploy empty changes to increase frequency
**Do:** Focus on delivering value

### 2. Metrics in Isolation
**Don't:** Optimize one metric at the expense of others
**Do:** Balance speed and stability

### 3. Punitive Use
**Don't:** Punish teams for poor metrics
**Do:** Use metrics to identify improvement opportunities

### 4. One-Size-Fits-All
**Don't:** Apply same targets to all teams
**Do:** Consider context and set realistic goals

## Continuous Improvement

### The Improvement Cycle

```
1. Measure
   └── Collect current metrics
   
2. Analyze
   └── Identify bottlenecks
   
3. Improve
   └── Implement changes
   
4. Verify
   └── Measure impact
   
5. Repeat
   └── Continuous iteration
```

### Setting Goals

**Start Where You Are:**
- Baseline your current performance
- Set realistic improvement targets
- Celebrate progress

**Example Progression:**
```
Quarter 1: Low → Medium
Quarter 2: Medium → High
Quarter 3-4: High → Elite
```

## Resources

**Research:**
- [DORA State of DevOps Reports](https://dora.dev)
- "Accelerate" by Nicole Forsgren, Jez Humble, Gene Kim

**Tools:**
- [DORA Metrics Calculator](https://dora.dev/quickcheck/)
- Measurement platforms listed above

## Next Steps

Learn about each metric in detail:

- [Deployment Frequency](deployment-frequency.md)
- [Lead Time for Changes](lead-time.md)
- [Change Failure Rate](change-failure-rate.md)
- [Time to Restore Service](time-to-restore.md)
- [Measuring and Improving](measuring-improving.md)
