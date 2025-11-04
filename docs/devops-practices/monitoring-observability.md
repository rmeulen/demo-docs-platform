# Monitoring and Observability

## The Difference

**Monitoring**: Checking predefined metrics and alerts
**Observability**: Understanding system behavior from outputs

```
Monitoring: "Is the system up?"
Observability: "Why is the system slow?"
```

## The Three Pillars

### 1. Metrics
Numerical measurements over time

```
CPU usage: 45%
Request rate: 1000 req/s
Error rate: 0.5%
Latency p99: 250ms
```

### 2. Logs
Timestamped events

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "ERROR",
  "service": "api",
  "message": "Database connection failed",
  "error": "connection timeout"
}
```

### 3. Traces
Request flow through distributed systems

```
User Request
└── API Gateway (15ms)
    └── Auth Service (45ms)
        └── User Service (120ms)
            └── Database (100ms)
Total: 280ms
```

## Monitoring Stack

### Metrics: Prometheus + Grafana

**Prometheus Configuration:**
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'application'
    static_configs:
      - targets: ['localhost:8080']
```

**Sample Metrics:**
```prometheus
http_requests_total{method="GET", status="200"} 1547
http_request_duration_seconds{quantile="0.99"} 0.250
```

### Logging: ELK Stack

**Elasticsearch**: Store logs
**Logstash**: Process logs  
**Kibana**: Visualize logs

**Example Log Query:**
```
service:api AND level:ERROR AND timestamp:[now-1h TO now]
```

### Tracing: Jaeger / Zipkin

Distributed tracing for microservices

## Key Metrics to Monitor

### Application Metrics
- Request rate
- Error rate
- Response time (p50, p95, p99)
- Saturation (queue depth)

### Infrastructure Metrics
- CPU usage
- Memory usage
- Disk I/O
- Network traffic

### Business Metrics
- Active users
- Transactions per second
- Revenue
- Conversion rate

## Alerting Best Practices

### 1. Alert on Symptoms, Not Causes
```
❌ Bad: "CPU > 80%"
✅ Good: "API response time p99 > 500ms"
```

### 2. Actionable Alerts
Every alert should require human action

### 3. Proper Severity Levels
- **Critical**: Immediate action required
- **Warning**: Action needed soon
- **Info**: For awareness

### 4. Avoid Alert Fatigue
Too many alerts = ignored alerts

## SLOs, SLIs, and SLAs

**SLI** (Service Level Indicator): Measurement
```
Availability = successful_requests / total_requests
```

**SLO** (Service Level Objective): Target
```
Availability SLO: 99.9% uptime
```

**SLA** (Service Level Agreement): Contract
```
We guarantee 99.9% uptime or you get a credit
```

## Observability in Practice

### Instrumentation Example

```python
from prometheus_client import Counter, Histogram
import time

request_count = Counter('http_requests_total', 'Total requests')
request_duration = Histogram('http_request_duration_seconds', 'Request duration')

@app.route('/api/users')
@request_duration.time()
def get_users():
    request_count.inc()
    return get_users_from_db()
```

### Distributed Tracing

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

def process_order(order_id):
    with tracer.start_as_current_span("process_order") as span:
        span.set_attribute("order.id", order_id)
        
        # Create child spans
        validate_order(order_id)
        charge_payment(order_id)
        ship_order(order_id)
```

## Dashboard Design

### Key Principles

1. **Top-down**: Start with high-level overview
2. **Red-Yellow-Green**: Use color meaningfully
3. **Context**: Show trends, not just current values
4. **Actionable**: Include links to runbooks

### Example Dashboard Layout

```
┌─────────────────────────────────────┐
│ System Health: ✓ All Systems OK     │
├─────────────────────────────────────┤
│ Request Rate │ Error Rate │ Latency │
│   1.2K/s     │   0.1%     │  150ms  │
├─────────────────────────────────────┤
│  Traffic Graph (24h)                │
├─────────────────────────────────────┤
│  Error Rate Graph (24h)             │
├─────────────────────────────────────┤
│  Latency Percentiles (24h)          │
└─────────────────────────────────────┘
```

## Tools Comparison

### Prometheus vs. Datadog
**Prometheus**: Open-source, pull-based, PromQL
**Datadog**: SaaS, agent-based, rich integrations

### ELK vs. Splunk
**ELK**: Open-source, flexible, self-hosted
**Splunk**: Enterprise, powerful, expensive

### Jaeger vs. Zipkin
**Jaeger**: CNCF project, Uber-developed
**Zipkin**: Twitter-developed, mature

## Next Steps

- [DevSecOps](devsecops.md)
- [DORA Metrics](../dora-metrics/index.md)
- [Continuous Integration](continuous-integration.md)
