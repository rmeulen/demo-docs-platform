# Platform Metrics

## Why Measure?

You can't improve what you don't measure. Platform metrics help you:
- Prove platform value
- Guide improvements
- Identify problems early
- Justify investments

## Key Metric Categories

### 1. Adoption Metrics

**Active Users:**
- Daily Active Users (DAU)
- Weekly Active Users (WAU)
- Monthly Active Users (MAU)

**Feature Adoption:**
- % of teams using feature
- Time to first use
- Frequency of use

### 2. Efficiency Metrics

**Time Savings:**
- Time to provision environment
- Time to first deployment
- Time to resolve incidents

**Automation:**
- % of deployments automated
- Manual vs automated tasks
- Toil reduction

### 3. Quality Metrics

**DORA Metrics:**
- Deployment frequency
- Lead time for changes
- Change failure rate
- Mean time to recover

**Platform Health:**
- API availability
- Response time
- Error rate

### 4. Satisfaction Metrics

**Net Promoter Score (NPS):**
```
"How likely are you to recommend 
our platform to a colleague?"

0-6: Detractors
7-8: Passives
9-10: Promoters

NPS = % Promoters - % Detractors
```

**Customer Satisfaction (CSAT):**
```
"How satisfied are you with 
[specific feature]?"

1-5 scale
CSAT = % rating 4-5
```

### 5. Business Impact

**Cost Metrics:**
- Cost per deployment
- Infrastructure cost per service
- Engineer time saved

**Productivity:**
- Deployments per engineer
- Features shipped per sprint
- Developer velocity

## Dashboard Example

```
Platform Health Dashboard
┌─────────────────────────────────────┐
│ Overall Health: ✓ Healthy           │
├─────────────────────────────────────┤
│ Active Users (7d): 247              │
│ Deployments (24h): 89               │
│ Platform Uptime: 99.9%              │
├─────────────────────────────────────┤
│ Developer Satisfaction (NPS): +45   │
│ Support Tickets (7d): 23            │
│ Avg Resolution Time: 2.3h           │
└─────────────────────────────────────┘
```

## Setting Targets

### Start with Baseline
Measure current state before setting goals

### SMART Goals
- **S**pecific: Clear metric
- **M**easurable: Quantifiable
- **A**chievable: Realistic
- **R**elevant: Aligned with goals
- **T**ime-bound: Deadline

**Example:**
"Increase deployment frequency from 5/week to 20/week in Q1"

## Avoiding Metric Pitfalls

### 1. Vanity Metrics
**Don't:** Total users ever
**Do:** Active users this week

### 2. Gaming Metrics
**Don't:** Deploy empty commits for frequency
**Do:** Deploy valuable changes

### 3. Too Many Metrics
**Don't:** Track 50+ metrics
**Do:** Focus on 5-10 key metrics

### 4. Metrics Without Action
**Don't:** Collect data, never act
**Do:** Review monthly, adjust course

## Resources

- [DORA Metrics](../dora-metrics/index.md)
- [Platform Engineering KPIs](https://platformengineering.org/blog/measuring-developer-productivity)

[← Back to Customer-Centric Design](index.md)
