---
name: esql-query-language
description: This skill should be used when the user asks to "write an ES|QL query", "query Elasticsearch with ES|QL", "convert SQL to ES|QL", "filter Elasticsearch data", "aggregate data in ES|QL", "use STATS in ES|QL", mentions ES|QL commands (FROM, WHERE, KEEP, STATS, EVAL, SORT, LIMIT), or needs help with Elasticsearch piped query language syntax.
---

# ES|QL Query Language

ES|QL (Elasticsearch Query Language) is a piped query language for filtering, transforming, and analyzing data in Elasticsearch. It uses a pipe-based syntax where commands chain together to process data step-by-step.

## Basic Syntax Structure

Every ES|QL query follows this pattern:

```
source-command
| processing-command1
| processing-command2
| ...
```

The result is the table produced by the final processing command.

## Source Commands

Every query must start with a source command:

| Command | Purpose | Syntax |
|---------|---------|--------|
| `FROM` | Query indices/data streams | `FROM index_pattern [METADATA fields]` |
| `ROW` | Create literal rows | `ROW col1 = val1, col2 = val2` |
| `SHOW` | Display system info | `SHOW INFO` |

### FROM Examples

```esql
FROM logs-*
FROM metrics-2024.01.*
FROM logs-* METADATA _index, _id
FROM cluster_one:logs-*, cluster_two:logs-*
```

## Essential Processing Commands

### Filtering with WHERE

Filter rows based on conditions:

```esql
FROM logs-*
| WHERE status_code >= 400
| WHERE host.name == "server1" AND @timestamp > NOW() - 1 day
```

Supported operators: `==`, `!=`, `<`, `>`, `<=`, `>=`, `AND`, `OR`, `NOT`, `IN`, `LIKE`, `RLIKE`, `IS NULL`, `IS NOT NULL`

### Selecting Columns with KEEP

Specify which columns to return and their order:

```esql
FROM logs-*
| KEEP @timestamp, host.name, message
| KEEP host.*, @timestamp
```

### Removing Columns with DROP

Remove unwanted columns:

```esql
FROM logs-*
| DROP agent.*, ecs.*
```

### Renaming with RENAME

```esql
FROM logs-*
| RENAME old_name AS new_name
| RENAME source.ip AS src_ip, destination.ip AS dst_ip
```

### Sorting with SORT

```esql
FROM logs-*
| SORT @timestamp DESC
| SORT status_code ASC, response_time DESC NULLS LAST
```

### Limiting Results with LIMIT

```esql
FROM logs-*
| LIMIT 100
```

Default limit is 1000 rows. Maximum is 10,000.

## Aggregations with STATS

Group and aggregate data:

```esql
FROM logs-*
| STATS count = COUNT(*) BY host.name
| STATS avg_response = AVG(response_time), max_response = MAX(response_time) BY service.name
| STATS requests = COUNT(*) WHERE status_code < 400, errors = COUNT(*) WHERE status_code >= 400 BY host.name
```

### Aggregation Functions

| Function | Description |
|----------|-------------|
| `COUNT(*)`, `COUNT(field)` | Count rows/values |
| `COUNT_DISTINCT(field)` | Approximate distinct count |
| `SUM(number)` | Sum values |
| `AVG(number)` | Average value |
| `MIN(field)`, `MAX(field)` | Minimum/maximum |
| `MEDIAN(number)` | 50th percentile |
| `PERCENTILE(number, pct)` | Value at percentile |
| `STD_DEV(number)` | Standard deviation |
| `VALUES(field)` | Collect all values |
| `TOP(field, limit, order)` | Top N values |

### Time Bucketing

Use `BUCKET` for time-series aggregations:

```esql
FROM logs-*
| STATS count = COUNT(*) BY bucket = BUCKET(@timestamp, 1 hour)
| STATS avg_cpu = AVG(cpu.usage) BY BUCKET(@timestamp, 5 minutes), host.name
```

## Computed Columns with EVAL

Create new columns with expressions:

```esql
FROM logs-*
| EVAL response_sec = response_time / 1000
| EVAL status_category = CASE(
    status_code < 300, "success",
    status_code < 400, "redirect",
    status_code < 500, "client_error",
    "server_error"
  )
| EVAL full_name = CONCAT(first_name, " ", last_name)
```

## Data Extraction

### DISSECT - Delimiter-based Parsing

```esql
FROM logs-*
| DISSECT message "%{client_ip} - %{user} [%{timestamp}] \"%{method} %{path}\""
```

### GROK - Regex-based Parsing

```esql
FROM logs-*
| GROK message "%{IP:client_ip} - %{USER:user} \\[%{HTTPDATE:timestamp}\\]"
```

## Data Enrichment with ENRICH

Add data from lookup indices:

```esql
FROM logs-*
| ENRICH geo_lookup ON client.ip WITH country, city
| ENRICH user_info ON user.id WITH department, manager
```

Requires pre-configured enrich policies.

## JOIN Operations

### LOOKUP JOIN

```esql
FROM events
| LOOKUP JOIN users ON user_id
```

### Other JOINs (Preview)

```esql
FROM orders
| LEFT JOIN customers ON orders.customer_id == customers.id
```

## Common Query Patterns

### Top N Analysis

```esql
FROM logs-*
| WHERE @timestamp > NOW() - 24 hours
| STATS count = COUNT(*) BY host.name
| SORT count DESC
| LIMIT 10
```

### Error Rate by Service

```esql
FROM logs-*
| WHERE @timestamp > NOW() - 1 hour
| STATS
    total = COUNT(*),
    errors = COUNT(*) WHERE status_code >= 500
  BY service.name
| EVAL error_rate = errors / total * 100
| SORT error_rate DESC
```

### Time-Series with Percentiles

```esql
FROM metrics-*
| WHERE @timestamp > NOW() - 6 hours
| STATS
    p50 = PERCENTILE(response_time, 50),
    p95 = PERCENTILE(response_time, 95),
    p99 = PERCENTILE(response_time, 99)
  BY BUCKET(@timestamp, 5 minutes)
| SORT bucket
```

## Literals and Types

### String Literals
- Double quotes: `"hello world"`
- Escape sequences: `\n`, `\t`, `\"`
- Triple quotes for complex strings: `"""contains "quotes" inside"""`

### Numeric Literals
- Integers: `42`, `-17`
- Decimals: `3.14`, `.5`
- Scientific: `1.2e-3`, `4E5`

### Date/Time
- ISO format: `"2024-01-15T10:30:00Z"`
- Relative: `NOW() - 1 day`, `NOW() - 2 hours`
- Timespans: `1day`, `2 hours`, `30 minutes`

### Comments
```esql
// Single line comment
/* Multi-line
   comment */
```

## Full-Text Search

```esql
FROM logs-*
| WHERE MATCH(message, "error timeout")
| WHERE MATCH_PHRASE(message, "connection refused")
| WHERE KQL("message: error AND host.name: server*")
| WHERE QSTR("message:error")
```

## Type Conversions

Common conversion functions:

```esql
| EVAL str_val = TO_STRING(numeric_field)
| EVAL int_val = TO_INTEGER(string_field)
| EVAL ts = TO_DATETIME(date_string)
| EVAL ip_addr = TO_IP(ip_string)
```

## Best Practices

1. **Filter early**: Apply WHERE clauses before aggregations to reduce data volume
2. **Use KEEP**: Select only needed columns to improve performance
3. **Limit results**: Always use LIMIT for exploratory queries
4. **Time bounds**: Include time filters for time-series data
5. **BUCKET wisely**: Choose appropriate bucket sizes for time aggregations

## API Usage

Execute ES|QL via the `_query` endpoint:

```bash
POST /_query
{
  "query": "FROM logs-* | WHERE status >= 400 | LIMIT 10"
}
```

Response formats: `json` (default), `csv`, `tsv`, `txt`

```bash
POST /_query?format=csv
```

## Additional Resources

For comprehensive function references and advanced patterns:

- **`references/functions.md`** - Complete function reference by category
- **`references/advanced-patterns.md`** - Complex query patterns and optimization
- **`examples/common-queries.esql`** - Ready-to-use query templates
