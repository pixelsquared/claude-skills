# ES|QL Advanced Patterns and Optimization

Advanced query patterns, optimization techniques, and real-world scenarios.

## Time-Series Analysis Patterns

### Rolling Window Statistics

```esql
FROM metrics-*
| WHERE @timestamp > NOW() - 24 hours
| STATS
    avg_cpu = AVG(cpu.usage),
    max_cpu = MAX(cpu.usage),
    p95_cpu = PERCENTILE(cpu.usage, 95)
  BY BUCKET(@timestamp, 1 hour), host.name
| SORT host.name, bucket
```

### Rate Calculations

Calculate events per second/minute:

```esql
FROM logs-*
| WHERE @timestamp > NOW() - 1 hour
| STATS count = COUNT(*) BY bucket = BUCKET(@timestamp, 1 minute)
| EVAL events_per_second = count / 60
| SORT bucket
```

### Year-over-Year Comparison Setup

```esql
// Current period
FROM sales-*
| WHERE @timestamp >= "2024-01-01" AND @timestamp < "2024-02-01"
| STATS current_revenue = SUM(amount)

// Compare with ROW for previous period
ROW previous_revenue = 125000
| EVAL growth_pct = ((current_revenue - previous_revenue) / previous_revenue) * 100
```

### Detecting Anomalies with Standard Deviation

```esql
FROM metrics-*
| WHERE @timestamp > NOW() - 7 days
| STATS
    avg_val = AVG(response_time),
    std_val = STD_DEV(response_time)
  BY service.name
| EVAL upper_bound = avg_val + (3 * std_val)
| EVAL lower_bound = avg_val - (3 * std_val)
```

## Log Analysis Patterns

### Error Rate Monitoring

```esql
FROM logs-*
| WHERE @timestamp > NOW() - 1 hour
| STATS
    total = COUNT(*),
    errors = COUNT(*) WHERE log.level == "error",
    warnings = COUNT(*) WHERE log.level == "warn"
  BY service.name
| EVAL error_rate = ROUND(errors * 100.0 / total, 2)
| EVAL warning_rate = ROUND(warnings * 100.0 / total, 2)
| WHERE error_rate > 5
| SORT error_rate DESC
```

### Status Code Distribution

```esql
FROM logs-*
| WHERE @timestamp > NOW() - 24 hours
| EVAL status_class = CASE(
    status_code < 200, "1xx",
    status_code < 300, "2xx",
    status_code < 400, "3xx",
    status_code < 500, "4xx",
    "5xx"
  )
| STATS count = COUNT(*) BY status_class
| EVAL percentage = ROUND(count * 100.0 / SUM(count), 2)
```

### Parsing Unstructured Logs

Using DISSECT for common log formats:

```esql
// Apache Combined Log Format
FROM raw-logs-*
| DISSECT message "%{client_ip} %{ident} %{user} [%{timestamp}] \"%{method} %{path} %{protocol}\" %{status} %{bytes}"
| EVAL status = TO_INTEGER(status)
| EVAL bytes = TO_LONG(bytes)

// Nginx Error Log
FROM raw-logs-*
| DISSECT message "%{timestamp} [%{level}] %{pid}#%{tid}: %{message_text}"
```

Using GROK for complex patterns:

```esql
// Java Stack Trace First Line
FROM app-logs-*
| GROK message "%{JAVACLASS:exception}: %{GREEDYDATA:error_message}"

// Custom Application Log
FROM app-logs-*
| GROK message "\\[%{LOGLEVEL:level}\\] %{TIMESTAMP_ISO8601:ts} - %{DATA:component} - %{GREEDYDATA:msg}"
```

### Session Analysis

```esql
FROM events-*
| WHERE event.type == "session"
| STATS
    session_start = MIN(@timestamp),
    session_end = MAX(@timestamp),
    event_count = COUNT(*)
  BY session.id
| EVAL duration_minutes = DATE_DIFF("minute", session_start, session_end)
| STATS
    avg_duration = AVG(duration_minutes),
    median_duration = MEDIAN(duration_minutes),
    avg_events = AVG(event_count)
```

## Security Analysis Patterns

### Failed Login Detection

```esql
FROM auth-logs-*
| WHERE @timestamp > NOW() - 1 hour
| WHERE event.outcome == "failure"
| STATS
    failed_attempts = COUNT(*),
    unique_users = COUNT_DISTINCT(user.name)
  BY source.ip
| WHERE failed_attempts > 10
| SORT failed_attempts DESC
```

### IP Reputation Check with CIDR

```esql
FROM network-*
| WHERE NOT CIDR_MATCH(source.ip, "10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16")
| STATS
    connections = COUNT(*),
    bytes_total = SUM(network.bytes)
  BY source.ip
| WHERE connections > 100
| SORT bytes_total DESC
| LIMIT 20
```

### Lateral Movement Detection

```esql
FROM auth-logs-*
| WHERE @timestamp > NOW() - 24 hours
| WHERE event.type == "authentication" AND event.outcome == "success"
| STATS
    unique_hosts = COUNT_DISTINCT(host.name),
    hosts = VALUES(host.name)
  BY user.name
| WHERE unique_hosts > 5
| SORT unique_hosts DESC
```

### Data Exfiltration Indicators

```esql
FROM network-*
| WHERE @timestamp > NOW() - 4 hours
| WHERE destination.port IN (80, 443, 53)
| STATS
    bytes_out = SUM(destination.bytes),
    connections = COUNT(*)
  BY source.ip, destination.ip
| WHERE bytes_out > 100000000  // 100MB
| SORT bytes_out DESC
```

## Performance Optimization

### Filter Early, Aggregate Late

Inefficient:
```esql
// BAD: Aggregates all data, then filters
FROM logs-*
| STATS count = COUNT(*) BY host.name
| WHERE host.name LIKE "prod-*"
```

Optimized:
```esql
// GOOD: Filters first, then aggregates
FROM logs-*
| WHERE host.name LIKE "prod-*"
| STATS count = COUNT(*) BY host.name
```

### Use Time Bounds

Always include time filters for time-series data:

```esql
// GOOD: Bounded time range
FROM logs-*
| WHERE @timestamp > NOW() - 1 day
| WHERE status_code >= 500
| STATS count = COUNT(*) BY service.name
```

### Limit Early for Exploration

```esql
// GOOD for exploration: Limits early
FROM logs-*
| WHERE @timestamp > NOW() - 1 hour
| LIMIT 100
| KEEP @timestamp, message, host.name
```

### Use KEEP to Reduce Column Overhead

```esql
// Only transfer needed columns
FROM large-dataset-*
| KEEP @timestamp, user.id, action, status
| WHERE status == "error"
| STATS count = COUNT(*) BY action
```

### Optimize Aggregation Granularity

Choose appropriate bucket sizes:

```esql
// Too fine for long periods (generates too many buckets)
// FROM metrics-* | STATS ... BY BUCKET(@timestamp, 1 second)

// Better: Match bucket size to time range
// 1 hour data -> 1 minute buckets
// 1 day data -> 5-15 minute buckets
// 1 week data -> 1 hour buckets
// 1 month data -> 1 day buckets

FROM metrics-*
| WHERE @timestamp > NOW() - 7 days
| STATS avg_val = AVG(value) BY BUCKET(@timestamp, 1 hour)
```

## Data Enrichment Patterns

### Geographic Enrichment

```esql
FROM network-*
| ENRICH geoip-info ON source.ip WITH geo.country_name, geo.city_name, geo.location
| STATS
    connections = COUNT(*),
    bytes = SUM(network.bytes)
  BY geo.country_name
| SORT connections DESC
```

### User Context Enrichment

```esql
FROM app-events-*
| ENRICH user-directory ON user.id WITH user.department, user.manager, user.location
| STATS
    events = COUNT(*),
    unique_users = COUNT_DISTINCT(user.id)
  BY user.department
```

### Asset Enrichment

```esql
FROM alerts-*
| ENRICH asset-inventory ON host.ip WITH asset.criticality, asset.owner, asset.business_unit
| WHERE asset.criticality == "critical"
| STATS alert_count = COUNT(*) BY asset.owner
| SORT alert_count DESC
```

## Multi-Index Patterns

### Querying Multiple Indices

```esql
FROM logs-*, metrics-*, traces-*
| WHERE @timestamp > NOW() - 1 hour
| KEEP @timestamp, service.name, _index
| STATS count = COUNT(*) BY _index, service.name
```

### Cross-Cluster Queries

```esql
FROM cluster_east:logs-*, cluster_west:logs-*
| WHERE @timestamp > NOW() - 1 hour
| STATS count = COUNT(*) BY _index
```

## JOIN Patterns

### Lookup Enrichment

```esql
FROM orders
| LOOKUP JOIN products ON product_id
| EVAL revenue = quantity * price
| STATS total_revenue = SUM(revenue) BY category
```

### Conditional Logic After Join

```esql
FROM events
| LOOKUP JOIN users ON user.id
| EVAL user_tier = COALESCE(users.tier, "unknown")
| EVAL is_premium = user_tier == "premium"
| STATS
    premium_events = COUNT(*) WHERE is_premium,
    standard_events = COUNT(*) WHERE NOT is_premium
```

## Nested Aggregation Pattern

Two-stage aggregation for complex analysis:

```esql
// Stage 1: Aggregate by time and host
FROM metrics-*
| WHERE @timestamp > NOW() - 24 hours
| STATS avg_cpu = AVG(cpu.usage) BY BUCKET(@timestamp, 1 hour), host.name

// Stage 2: Find peak across hosts (using inline stats in newer versions)
| STATS
    overall_avg = AVG(avg_cpu),
    peak_host_avg = MAX(avg_cpu)
  BY bucket
```

## Handling NULL Values

### COALESCE for Defaults

```esql
FROM logs-*
| EVAL region = COALESCE(cloud.region, geo.region, "unknown")
| EVAL response_time = COALESCE(response_time_ms, response_time_s * 1000, 0)
```

### Filtering NULLs

```esql
FROM logs-*
| WHERE user.id IS NOT NULL
| STATS count = COUNT(*) BY user.id
```

### NULL-Safe Comparisons

```esql
FROM logs-*
| EVAL has_error = CASE(
    error.message IS NOT NULL, true,
    status_code >= 500, true,
    false
  )
```

## Output Format Considerations

### For Dashboards (JSON)

Default format, structured for visualization tools.

### For Spreadsheets (CSV)

```
POST /_query?format=csv
```

### For Terminal Display (TXT)

```
POST /_query?format=txt
```

Produces formatted ASCII table output.

### For Data Pipelines (TSV)

```
POST /_query?format=tsv
```

Tab-separated for easy parsing.

## Query Debugging Tips

### Check Intermediate Results

Add LIMIT after each stage to debug:

```esql
FROM logs-*
| WHERE @timestamp > NOW() - 1 hour
| LIMIT 10  // Check raw data
// | EVAL ...
// | STATS ...
```

### Use ROW for Testing Functions

```esql
ROW test_value = "2024-01-15T10:30:00Z"
| EVAL parsed = TO_DATETIME(test_value)
| EVAL hour = DATE_EXTRACT("hour", parsed)
| EVAL formatted = DATE_FORMAT("yyyy-MM-dd HH:mm", parsed)
```

### Verify Field Types

```esql
FROM my-index-*
| LIMIT 1
| EVAL
    ts_type = TYPEOF(@timestamp),
    status_type = TYPEOF(status_code),
    bytes_type = TYPEOF(bytes)
| KEEP *_type
```

## Common Pitfalls

### Integer Division

```esql
// Problem: Integer division truncates
EVAL ratio = errors / total  // May be 0 if errors < total

// Solution: Cast to double
EVAL ratio = errors::double / total
// Or multiply first
EVAL ratio = errors * 100 / total  // Percentage as integer
```

### Multi-Value Field Handling

```esql
// Problem: Multi-value fields need explicit handling
// Solution: Use MV_* functions or MV_EXPAND
FROM logs-*
| MV_EXPAND tags
| STATS count = COUNT(*) BY tags
```

### Time Zone Awareness

ES|QL works in UTC by default. Handle time zones explicitly:

```esql
EVAL local_hour = DATE_EXTRACT("hour", DATE_ADD(@timestamp, "hours", -5))  // EST
```
