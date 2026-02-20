# ES|QL Functions Reference

Complete reference for all ES|QL functions organized by category.

## Aggregation Functions

Functions for use with the `STATS` command:

| Function | Syntax | Description |
|----------|--------|-------------|
| `AVG` | `AVG(number)` | Average of numeric values |
| `COUNT` | `COUNT(*)` or `COUNT(field)` | Count rows or non-null values |
| `COUNT_DISTINCT` | `COUNT_DISTINCT(field, precision?)` | Approximate distinct count (HyperLogLog++) |
| `MAX` | `MAX(field)` | Maximum value |
| `MIN` | `MIN(field)` | Minimum value |
| `MEDIAN` | `MEDIAN(number)` | 50th percentile (median) |
| `MEDIAN_ABSOLUTE_DEVIATION` | `MEDIAN_ABSOLUTE_DEVIATION(number)` | Variability measure |
| `PERCENTILE` | `PERCENTILE(number, percentile)` | Value at specified percentile |
| `STD_DEV` | `STD_DEV(number)` | Population standard deviation |
| `SUM` | `SUM(number)` | Sum of values |
| `TOP` | `TOP(field, limit, order)` | Collect top N values |
| `VALUES` | `VALUES(field)` | Collect all values as array |
| `WEIGHTED_AVG` | `WEIGHTED_AVG(number, weight)` | Weighted average |

### Spatial Aggregations (Preview)

| Function | Description |
|----------|-------------|
| `ST_CENTROID_AGG(geo)` | Geographic centroid of points |
| `ST_EXTENT_AGG(geo)` | Bounding box of geometries |

## Grouping Functions

| Function | Syntax | Description |
|----------|--------|-------------|
| `BUCKET` | `BUCKET(field, buckets, from?, to?)` | Create value buckets for grouping |
| `CATEGORIZE` | `CATEGORIZE(field)` | Group similar text patterns (Platinum) |

### BUCKET Examples

```esql
// Time buckets
STATS count = COUNT(*) BY BUCKET(@timestamp, 1 hour)
STATS count = COUNT(*) BY BUCKET(@timestamp, 50, "2024-01-01", "2024-12-31")

// Numeric buckets
STATS count = COUNT(*) BY BUCKET(bytes, 1000)
STATS count = COUNT(*) BY BUCKET(response_time, 10, 0, 1000)
```

## Conditional Functions

| Function | Syntax | Description |
|----------|--------|-------------|
| `CASE` | `CASE(cond1, val1, cond2, val2, ..., default)` | If-then-else logic |
| `COALESCE` | `COALESCE(val1, val2, ...)` | First non-null value |
| `GREATEST` | `GREATEST(val1, val2, ...)` | Maximum across arguments |
| `LEAST` | `LEAST(val1, val2, ...)` | Minimum across arguments |

### CASE Examples

```esql
EVAL severity = CASE(
  level == "error", 3,
  level == "warn", 2,
  level == "info", 1,
  0
)

EVAL category = CASE(
  status_code < 200, "informational",
  status_code < 300, "success",
  status_code < 400, "redirect",
  status_code < 500, "client_error",
  "server_error"
)
```

## Date/Time Functions

| Function | Syntax | Description |
|----------|--------|-------------|
| `NOW` | `NOW()` | Current timestamp |
| `DATE_DIFF` | `DATE_DIFF(unit, start, end)` | Difference between timestamps |
| `DATE_EXTRACT` | `DATE_EXTRACT(part, date)` | Extract date component |
| `DATE_FORMAT` | `DATE_FORMAT(format, date)` | Format date as string |
| `DATE_PARSE` | `DATE_PARSE(pattern, string)` | Parse string to date |
| `DATE_TRUNC` | `DATE_TRUNC(interval, date)` | Truncate to interval |

### Date Units and Parts

For `DATE_DIFF` units: `year`, `quarter`, `month`, `week`, `day`, `hour`, `minute`, `second`, `millisecond`

For `DATE_EXTRACT` parts: `year`, `month`, `day`, `hour`, `minute`, `second`, `day_of_week`, `day_of_year`

### Date Examples

```esql
// Time since event
EVAL age_hours = DATE_DIFF("hour", @timestamp, NOW())

// Extract components
EVAL hour_of_day = DATE_EXTRACT("hour", @timestamp)
EVAL day_name = DATE_FORMAT("EEEE", @timestamp)

// Truncate for grouping
STATS count = COUNT(*) BY DATE_TRUNC(1 hour, @timestamp)
```

## String Functions

| Function | Syntax | Description |
|----------|--------|-------------|
| `CONCAT` | `CONCAT(str1, str2, ...)` | Concatenate strings |
| `LEFT` | `LEFT(str, length)` | Left substring |
| `RIGHT` | `RIGHT(str, length)` | Right substring |
| `SUBSTRING` | `SUBSTRING(str, start, length?)` | Extract substring |
| `LENGTH` | `LENGTH(str)` | String length |
| `BIT_LENGTH` | `BIT_LENGTH(str)` | Length in bits |
| `BYTE_LENGTH` | `BYTE_LENGTH(str)` | Length in bytes |
| `TRIM` | `TRIM(str)` | Remove surrounding whitespace |
| `LTRIM` | `LTRIM(str)` | Remove leading whitespace |
| `RTRIM` | `RTRIM(str)` | Remove trailing whitespace |
| `TO_LOWER` | `TO_LOWER(str)` | Convert to lowercase |
| `TO_UPPER` | `TO_UPPER(str)` | Convert to uppercase |
| `REVERSE` | `REVERSE(str)` | Reverse string |
| `REPLACE` | `REPLACE(str, match, replacement)` | Replace substring |
| `REPEAT` | `REPEAT(str, count)` | Repeat string N times |
| `SPACE` | `SPACE(count)` | String of N spaces |
| `SPLIT` | `SPLIT(str, delimiter)` | Split into array |
| `LOCATE` | `LOCATE(substr, str, start?)` | Find substring position |
| `STARTS_WITH` | `STARTS_WITH(str, prefix)` | Check prefix |
| `ENDS_WITH` | `ENDS_WITH(str, suffix)` | Check suffix |

### Encoding Functions

| Function | Description |
|----------|-------------|
| `TO_BASE64(str)` | Encode to Base64 |
| `FROM_BASE64(str)` | Decode from Base64 |
| `MD5(str)` | MD5 hash |
| `SHA1(str)` | SHA1 hash |
| `SHA256(str)` | SHA256 hash |
| `HASH(str)` | Generic hash |

### String Examples

```esql
EVAL domain = RIGHT(email, LENGTH(email) - LOCATE("@", email))
EVAL initials = CONCAT(LEFT(first_name, 1), LEFT(last_name, 1))
EVAL words = SPLIT(message, " ")
```

## Mathematical Functions

### Basic Math

| Function | Syntax | Description |
|----------|--------|-------------|
| `ABS` | `ABS(n)` | Absolute value |
| `CEIL` | `CEIL(n)` | Round up |
| `FLOOR` | `FLOOR(n)` | Round down |
| `ROUND` | `ROUND(n, decimals?)` | Round to decimals |
| `ROUND_TO` | `ROUND_TO(n, points)` | Round to fixed points |
| `SIGNUM` | `SIGNUM(n)` | Sign (-1, 0, 1) |

### Power and Roots

| Function | Syntax | Description |
|----------|--------|-------------|
| `POW` | `POW(base, exp)` | Power function |
| `SQRT` | `SQRT(n)` | Square root |
| `CBRT` | `CBRT(n)` | Cube root |
| `EXP` | `EXP(n)` | e^n |
| `LOG` | `LOG(base, n)` | Logarithm |
| `LOG10` | `LOG10(n)` | Log base 10 |

### Trigonometric

| Function | Description |
|----------|-------------|
| `SIN(angle)` | Sine (radians) |
| `COS(angle)` | Cosine (radians) |
| `TAN(angle)` | Tangent (radians) |
| `ASIN(n)` | Arcsine |
| `ACOS(n)` | Arccosine |
| `ATAN(n)` | Arctangent |
| `ATAN2(y, x)` | Two-argument arctangent |
| `SINH(n)` | Hyperbolic sine |
| `COSH(n)` | Hyperbolic cosine |
| `TANH(n)` | Hyperbolic tangent |
| `HYPOT(a, b)` | Hypotenuse sqrt(a²+b²) |

### Constants

| Function | Value |
|----------|-------|
| `PI()` | 3.14159... |
| `E()` | 2.71828... |
| `TAU()` | 6.28318... (2π) |

### Angle Conversion

| Function | Description |
|----------|-------------|
| `TO_DEGREES(radians)` | Convert to degrees |
| `TO_RADIANS(degrees)` | Convert to radians |

## Type Conversion Functions

| Function | Target Type |
|----------|-------------|
| `TO_BOOLEAN(val)` | Boolean |
| `TO_DATETIME(val)` | Datetime |
| `TO_DATE_NANOS(val)` | Nanosecond datetime |
| `TO_DOUBLE(val)` | Double |
| `TO_INTEGER(val)` | Integer |
| `TO_LONG(val)` | Long |
| `TO_STRING(val)` | String |
| `TO_IP(val)` | IP address |
| `TO_VERSION(val)` | Version |
| `TO_GEOPOINT(val)` | Geographic point |
| `TO_GEOSHAPE(val)` | Geographic shape |
| `TO_CARTESIANPOINT(val)` | Cartesian point |
| `TO_CARTESIANSHAPE(val)` | Cartesian shape |
| `TO_UNSIGNED_LONG(val)` | Unsigned long (preview) |
| `TO_DATEPERIOD(val)` | Date period (preview) |
| `TO_TIMEDURATION(val)` | Time duration (preview) |

## Multi-Value Functions

For fields containing arrays/multi-values:

| Function | Syntax | Description |
|----------|--------|-------------|
| `MV_COUNT` | `MV_COUNT(mv)` | Count values |
| `MV_FIRST` | `MV_FIRST(mv)` | First value |
| `MV_LAST` | `MV_LAST(mv)` | Last value |
| `MV_MIN` | `MV_MIN(mv)` | Minimum value |
| `MV_MAX` | `MV_MAX(mv)` | Maximum value |
| `MV_SUM` | `MV_SUM(mv)` | Sum of values |
| `MV_AVG` | `MV_AVG(mv)` | Average value |
| `MV_MEDIAN` | `MV_MEDIAN(mv)` | Median value |
| `MV_PERCENTILE` | `MV_PERCENTILE(mv, pct)` | Percentile value |
| `MV_MEDIAN_ABSOLUTE_DEVIATION` | `MV_MEDIAN_ABSOLUTE_DEVIATION(mv)` | MAD |
| `MV_SORT` | `MV_SORT(mv, order?)` | Sort values |
| `MV_DEDUPE` | `MV_DEDUPE(mv)` | Remove duplicates |
| `MV_SLICE` | `MV_SLICE(mv, start, end?)` | Extract slice |
| `MV_CONCAT` | `MV_CONCAT(mv, delim)` | Join as string |
| `MV_APPEND` | `MV_APPEND(mv, val)` | Append value |
| `MV_ZIP` | `MV_ZIP(mv1, mv2, delim?)` | Combine two arrays |
| `MV_PSERIES_WEIGHTED_SUM` | `MV_PSERIES_WEIGHTED_SUM(mv, p)` | Weighted power series sum |

### Multi-Value Examples

```esql
// Expand multi-value field to rows
FROM logs-*
| MV_EXPAND tags

// Work with arrays
EVAL tag_count = MV_COUNT(tags)
EVAL first_tag = MV_FIRST(tags)
EVAL all_tags = MV_CONCAT(tags, ", ")
```

## IP Functions

| Function | Syntax | Description |
|----------|--------|-------------|
| `CIDR_MATCH` | `CIDR_MATCH(ip, cidr1, cidr2, ...)` | Check IP in CIDR ranges |
| `IP_PREFIX` | `IP_PREFIX(ip, v4_len, v6_len)` | Get network prefix |

### IP Examples

```esql
WHERE CIDR_MATCH(client.ip, "10.0.0.0/8", "192.168.0.0/16")
EVAL network = IP_PREFIX(source.ip, 24, 64)
```

## Spatial/Geo Functions

| Function | Syntax | Description |
|----------|--------|-------------|
| `ST_DISTANCE` | `ST_DISTANCE(p1, p2)` | Distance between points |
| `ST_INTERSECTS` | `ST_INTERSECTS(g1, g2)` | Check if geometries intersect |
| `ST_DISJOINT` | `ST_DISJOINT(g1, g2)` | Check if geometries are disjoint |
| `ST_CONTAINS` | `ST_CONTAINS(g1, g2)` | Check if g1 contains g2 |
| `ST_WITHIN` | `ST_WITHIN(g1, g2)` | Check if g1 is within g2 |
| `ST_X` | `ST_X(point)` | Extract X/longitude |
| `ST_Y` | `ST_Y(point)` | Extract Y/latitude |

### Spatial Preview Functions

| Function | Description |
|----------|-------------|
| `ST_ENVELOPE(shape)` | Bounding rectangle |
| `ST_XMAX(shape)` | Maximum X value |
| `ST_XMIN(shape)` | Minimum X value |
| `ST_YMAX(shape)` | Maximum Y value |
| `ST_YMIN(shape)` | Minimum Y value |

### Geo Examples

```esql
// Find nearby events
WHERE ST_DISTANCE(location, TO_GEOPOINT("POINT(-122.4 37.8)")) < 10000

// Filter by region
WHERE ST_WITHIN(location, TO_GEOSHAPE("POLYGON((...))"))
```

## Search Functions

Full-text search capabilities:

| Function | Syntax | Description |
|----------|--------|-------------|
| `MATCH` | `MATCH(field, query, options?)` | Full-text match |
| `MATCH_PHRASE` | `MATCH_PHRASE(field, phrase)` | Phrase matching |
| `KQL` | `KQL(query)` | Kibana Query Language |
| `QSTR` | `QSTR(query)` | Query string syntax |

### Search Examples

```esql
WHERE MATCH(message, "error timeout")
WHERE MATCH_PHRASE(message, "connection refused")
WHERE KQL("message: error AND severity: high")
WHERE QSTR("status:>=400 AND response_time:>1000")
```

## Operators

### Arithmetic
`+`, `-`, `*`, `/`, `%` (modulo)

### Comparison
`==`, `!=`, `<`, `>`, `<=`, `>=`

### Logical
`AND`, `OR`, `NOT`

### Null Checks
`IS NULL`, `IS NOT NULL`

### Pattern Matching
- `LIKE` - SQL-like patterns (`%` = any chars, `_` = single char)
- `RLIKE` - Regular expressions

### Membership
`IN (val1, val2, ...)`

### Type Cast
`::type` - e.g., `field::integer`

### Operator Examples

```esql
WHERE status_code IN (200, 201, 204)
WHERE host.name LIKE "prod-*"
WHERE message RLIKE "error.*timeout"
WHERE bytes::double / 1024 > 100
```
