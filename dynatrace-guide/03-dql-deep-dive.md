# Part 3: DQL Deep Dive

## Table of Contents

1. [DQL Fundamentals](#dql-fundamentals)
2. [Basic Queries](#basic-queries)
3. [Log Queries](#log-queries)
4. [Metric Queries](#metric-queries)
5. [Entity Queries](#entity-queries)
6. [Business Events Queries](#business-events-queries)
7. [Security Queries](#security-queries)
8. [Advanced Query Patterns](#advanced-query-patterns)
9. [Time Series Functions](#time-series-functions)
10. [String Functions](#string-functions)
11. [Array and Object Functions](#array-and-object-functions)
12. [Mathematical Functions](#mathematical-functions)
13. [Conditional Functions](#conditional-functions)
14. [Query Optimization](#query-optimization)

---

## DQL Fundamentals

### What is DQL?

DQL (Dynatrace Query Language) is a SQL-like language designed specifically for observability data. Introduced with Grail, DQL replaces older query interfaces with a unified, powerful query language.

**Key Characteristics:**

- **Pipeline-Based:** Queries are composed of stages connected by pipes (`|`)
- **Type-Safe:** Strong typing with automatic type inference
- **Optimized:** Leverages Grail's columnar storage for fast queries
- **Flexible:** Supports metrics, logs, traces, events, and entities

### Query Structure

```dql
fetch <data-type>                    // Data source
| filter <condition>                 // Filter rows
| fields <field-list>                // Select columns
| summarize <aggregation>            // Aggregate data
| sort <field> <direction>           // Order results
| limit <number>                     // Limit results
```

### Data Types

**Primary Data Types:**

| Data Type | Description | Example |
|-----------|-------------|---------|
| `logs` | Log records | Application logs, system logs |
| `dt.entity.*` | Entity topology | Hosts, services, processes |
| `dt.*.metrics` | Time series metrics | CPU usage, response time |
| `bizevents` | Business events | Orders, transactions |
| `events` | Platform events | Deployments, alerts |
| `dt.distributed_traces` | Distributed traces | PurePaths |
| `spans` | Trace spans | Individual service calls |

---

## Basic Queries

### Query 1: Fetch Recent Logs

**Use Case:** View the most recent log entries for debugging

```dql
fetch logs
| sort timestamp desc
| limit 100
```

### Query 2: Filter by Time Range

**Use Case:** Analyze logs from the last hour

```dql
fetch logs
| filter timestamp >= now() - 1h
| sort timestamp desc
| limit 1000
```

### Query 3: Filter by Field Value

**Use Case:** Find all ERROR level logs

```dql
fetch logs
| filter status == "ERROR"
| filter timestamp >= now() - 6h
| fields timestamp, content, dt.entity.service
| sort timestamp desc
```

### Query 4: Multiple Filter Conditions

**Use Case:** Find production errors in specific service

```dql
fetch logs
| filter status == "ERROR"
| filter dt.entity.service == "SERVICE-ABC123"
| filter matchesValue(content, "*timeout*")
| filter timestamp >= now() - 24h
| fields timestamp, content, loglevel
| limit 500
```

### Query 5: Count Records

**Use Case:** Count total error logs

```dql
fetch logs
| filter status == "ERROR"
| filter timestamp >= now() - 1h
| summarize count()
```

### Query 6: Group By and Count

**Use Case:** Count errors by service

```dql
fetch logs
| filter status == "ERROR"
| filter timestamp >= now() - 24h
| summarize errorCount = count(), by: {dt.entity.service}
| sort errorCount desc
```

### Query 7: Select Specific Fields

**Use Case:** Display only relevant columns

```dql
fetch logs
| filter timestamp >= now() - 1h
| fields timestamp, 
         status, 
         dt.entity.service, 
         content
| limit 100
```

### Query 8: Rename Fields

**Use Case:** Create more readable column names

```dql
fetch logs
| filter status == "ERROR"
| fields timestamp, 
         service = dt.entity.service, 
         message = content,
         severity = loglevel
| limit 100
```

---

## Log Queries

### Query 9: Parse JSON Logs

**Use Case:** Extract fields from JSON-formatted logs

```dql
fetch logs
| filter matchesValue(content, "*{*}*")
| parse content, "JSON:parsed"
| fields timestamp, 
         parsed[userId], 
         parsed[action], 
         parsed[duration]
| filter isNotNull(parsed[userId])
```

### Query 10: Parse with LD (Line Data) Pattern

**Use Case:** Extract structured data from unstructured logs

```dql
fetch logs
| parse content, "LD 'User' SPACE userId:WORD SPACE 'action:' SPACE action:WORD"
| filter isNotNull(userId)
| summarize actionCount = count(), by: {userId, action}
| sort actionCount desc
```

### Query 11: Parse Apache Access Logs

**Use Case:** Analyze web server access logs

```dql
fetch logs
| filter dt.entity.process_group == "PROCESS_GROUP-NGINX"
| parse content, """IPADDR:clientIp SPACE '-' SPACE LD SPACE 
                   '[' TIMESTAMP('dd/MMM/yyyy:HH:mm:ss Z'):timestamp ']' SPACE
                   '\"' DATA:method SPACE DATA:path SPACE DATA:protocol '\"' SPACE
                   INT:statusCode SPACE INT:bytes"""
| summarize requests = count(),
            totalBytes = sum(bytes),
            by: {path, statusCode}
| sort requests desc
```

### Query 12: Extract Error Stack Traces

**Use Case:** Find and group exceptions by type

```dql
fetch logs
| filter status == "ERROR"
| filter matchesValue(content, "*Exception*")
| parse content, "LD exception:DATA 'at' SPACE location:LD"
| summarize occurrences = count(),
            sampleLog = takeLast(content, 1),
            by: {exception}
| sort occurrences desc
```

### Query 13: Log Volume by Service

**Use Case:** Identify services generating most logs

```dql
fetch logs
| filter timestamp >= now() - 1h
| summarize logCount = count(),
            errorCount = countIf(status == "ERROR"),
            warnCount = countIf(status == "WARN"),
            by: {dt.entity.service, bin(timestamp, 5m)}
| fieldsAdd errorRate = errorCount / logCount * 100
| sort timestamp, errorRate desc
```

### Query 14: Find Logs by Request ID

**Use Case:** Trace all logs for a specific request

```dql
fetch logs
| filter matchesValue(content, "*request_id=abc123*")
| parse content, "LD 'request_id=' requestId:WORD"
| sort timestamp asc
| fields timestamp, dt.entity.service, content
```

### Query 15: Log Pattern Analysis

**Use Case:** Identify common log patterns

```dql
fetch logs
| filter timestamp >= now() - 1h
| parse content, "LD level:UPPER SPACE message:LD"
| summarize count(), by: {level, take(message, 50)}
| sort count desc
| limit 50
```

### Query 16: Multiline Log Parsing

**Use Case:** Parse stack traces spanning multiple lines

```dql
fetch logs
| filter status == "ERROR"
| filter matchesValue(content, "*Exception*")
| parse content, "MULTI:exception 'at' SPACE stackTrace:LD"
| fields timestamp, exception, stackTrace
| limit 100
```

### Query 17: Time-Based Log Distribution

**Use Case:** Visualize log volume over time

```dql
fetch logs
| filter timestamp >= now() - 6h
| summarize count(), 
            by: {bin(timestamp, 10m), status}
| sort timestamp asc
```

### Query 18: Log Level Distribution

**Use Case:** Understand log severity distribution

```dql
fetch logs
| filter timestamp >= now() - 24h
| summarize count(), by: {loglevel}
| fieldsAdd percentage = count / sum(count) * 100
| sort count desc
```

---

## Metric Queries

### Query 19: Basic Metric Fetch

**Use Case:** Retrieve CPU usage for all hosts

```dql
fetch dt.host.cpu.usage
| filter timestamp >= now() - 1h
| fields timestamp, dt.entity.host, value
```

### Query 20: Aggregate Metrics

**Use Case:** Calculate average response time

```dql
fetch dt.service.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| summarize avgResponseTime = avg(value),
            maxResponseTime = max(value),
            minResponseTime = min(value)
```

### Query 21: Percentile Analysis

**Use Case:** Calculate P95 response time

```dql
fetch dt.service.response_time
| filter timestamp >= now() - 1h
| summarize p50 = percentile(value, 50),
            p95 = percentile(value, 95),
            p99 = percentile(value, 99),
            by: {dt.entity.service}
| sort p95 desc
```

### Query 22: Metric Over Time

**Use Case:** Time series of CPU usage with 5-minute buckets

```dql
fetch dt.host.cpu.usage
| filter dt.entity.host == "HOST-1234567890"
| summarize avg(value), by: {bin(timestamp, 5m)}
| sort timestamp asc
```

### Query 23: Compare Metrics Across Hosts

**Use Case:** Identify hosts with highest CPU usage

```dql
fetch dt.host.cpu.usage
| filter timestamp >= now() - 1h
| summarize avgCpu = avg(value),
            maxCpu = max(value),
            by: {dt.entity.host}
| sort avgCpu desc
| limit 20
```

### Query 24: Memory Usage Analysis

**Use Case:** Find hosts with memory pressure

```dql
fetch dt.host.memory.used, dt.host.memory.available
| summarize used = avg(dt.host.memory.used),
            available = avg(dt.host.memory.available),
            by: {dt.entity.host}
| fieldsAdd total = used + available
| fieldsAdd usedPercent = (used / total) * 100
| filter usedPercent > 80
| sort usedPercent desc
```

### Query 25: Disk I/O Performance

**Use Case:** Identify disk bottlenecks

```dql
fetch dt.host.disk.read_time, dt.host.disk.write_time
| summarize avgReadTime = avg(dt.host.disk.read_time),
            avgWriteTime = avg(dt.host.disk.write_time),
            maxReadTime = max(dt.host.disk.read_time),
            by: {dt.entity.host, disk.name}
| fieldsAdd totalTime = avgReadTime + avgWriteTime
| filter totalTime > 100
| sort totalTime desc
```

### Query 26: Service Error Rate

**Use Case:** Calculate and monitor error rates

```dql
fetch dt.service.request.count, dt.service.failure.count
| summarize requests = sum(dt.service.request.count),
            failures = sum(dt.service.failure.count),
            by: {dt.entity.service, bin(timestamp, 5m)}
| fieldsAdd errorRate = (failures / requests) * 100
| filter errorRate > 1
| sort timestamp, errorRate desc
```

### Query 27: Throughput Analysis

**Use Case:** Monitor request volume per service

```dql
fetch dt.service.request.count
| filter timestamp >= now() - 1h
| summarize totalRequests = sum(value),
            avgRPS = avg(value / 60),
            by: {dt.entity.service}
| sort totalRequests desc
```

### Query 28: Database Response Time

**Use Case:** Analyze database query performance

```dql
fetch dt.service.database.response_time
| filter timestamp >= now() - 1h
| summarize avgTime = avg(value),
            p95Time = percentile(value, 95),
            maxTime = max(value),
            queryCount = count(),
            by: {database.name, database.type}
| sort avgTime desc
```

### Query 29: Network Bandwidth Usage

**Use Case:** Monitor network traffic

```dql
fetch dt.host.net.bytes_rx, dt.host.net.bytes_tx
| summarize bytesReceived = sum(dt.host.net.bytes_rx),
            bytesSent = sum(dt.host.net.bytes_tx),
            by: {dt.entity.host, bin(timestamp, 1m)}
| fieldsAdd totalBytes = bytesReceived + bytesSent
| fieldsAdd mbps = (totalBytes * 8) / (1024 * 1024 * 60)
| sort timestamp, mbps desc
```

### Query 30: Custom Metric Analysis

**Use Case:** Query custom metrics sent via API

```dql
fetch custom.checkout.cart_value
| filter environment == "production"
| summarize avgCartValue = avg(value),
            totalRevenue = sum(value),
            orderCount = count(),
            by: {region, bin(timestamp, 1h)}
| sort timestamp desc
```

### Query 31: Metric Comparison

**Use Case:** Compare current vs previous period

```dql
fetch dt.service.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| summarize current = avg(value[timestamp >= now() - 1h]),
            previous = avg(value[timestamp >= now() - 2h and timestamp < now() - 1h])
| fieldsAdd change = ((current - previous) / previous) * 100
| fields current, previous, change
```

### Query 32: Multi-Metric Dashboard

**Use Case:** Combined infrastructure health view

```dql
fetch dt.host.cpu.usage, 
      dt.host.memory.used,
      dt.host.disk.used
| filter dt.entity.host == "HOST-1234567890"
| summarize cpu = avg(dt.host.cpu.usage),
            memory = avg(dt.host.memory.used),
            disk = avg(dt.host.disk.used),
            by: {bin(timestamp, 5m)}
| sort timestamp asc
```

---

## Entity Queries

### Query 33: List All Hosts

**Use Case:** Inventory of monitored hosts

```dql
fetch dt.entity.host
| fields entity.name, 
         osType, 
         cpuCores, 
         memoryTotal,
         hostGroup
| sort entity.name
```

### Query 34: Find Services by Name

**Use Case:** Locate specific services

```dql
fetch dt.entity.service
| filter matchesValue(entity.name, "*Payment*")
| fields entity.name, 
         serviceType,
         agentTechnologyType,
         managementZones
```

### Query 35: Entity Relationships

**Use Case:** Find all services running on specific host

```dql
fetch dt.entity.service
| filter runs_on[dt.entity.host == "HOST-1234567890"]
| fields entity.name, 
         serviceType,
         dt.entity.process_group
```

### Query 36: Process Groups with High CPU

**Use Case:** Identify resource-intensive process groups

```dql
fetch dt.entity.process_group
| lookup [
    fetch dt.process_group.cpu.usage
    | summarize avgCpu = avg(value), by: {dt.entity.process_group}
  ], sourceField: entity.id, lookupField: dt.entity.process_group
| filter avgCpu > 50
| fields entity.name, avgCpu, hostGroup
| sort avgCpu desc
```

### Query 37: Kubernetes Workload Inventory

**Use Case:** List all K8s deployments and resource usage

```dql
fetch dt.entity.cloud_application_workload
| filter cloudApplicationWorkloadKind == "Deployment"
| fields entity.name,
         namespace = cloudApplicationNamespace,
         replicas = cloudApplicationWorkloadReplicasDesired,
         labels = cloudApplicationLabels
| sort namespace, entity.name
```

### Query 38: Database Entities

**Use Case:** Inventory all monitored databases

```dql
fetch dt.entity.service
| filter serviceType == "DATABASE_SERVICE"
| fields entity.name,
         databaseVendor,
         databaseName,
         port,
         hostGroup
| sort databaseVendor, entity.name
```

### Query 39: Cloud Resources

**Use Case:** List AWS EC2 instances with metadata

```dql
fetch dt.entity.ec2_instance
| fields entity.name,
         awsInstanceId,
         awsInstanceType,
         awsRegion,
         awsAvailabilityZone,
         awsSecurityGroup,
         publicIpAddress
| sort awsRegion, entity.name
```

### Query 40: Services by Technology

**Use Case:** Group services by technology stack

```dql
fetch dt.entity.service
| summarize serviceCount = count(),
            services = collectArray(entity.name),
            by: {agentTechnologyType}
| sort serviceCount desc
```

### Query 41: Entities with Specific Tag

**Use Case:** Find all entities tagged as "critical"

```dql
fetch dt.entity.service
| filter contains(tags, "critical")
| fields entity.name, 
         tags,
         managementZones
```

### Query 42: Management Zone Inventory

**Use Case:** Count entities per management zone

```dql
fetch dt.entity.service
| expand managementZones
| summarize entityCount = count(), 
            by: {managementZones}
| sort entityCount desc
```

---

## Business Events Queries

### Query 43: Fetch Business Events

**Use Case:** Analyze order placement events

```dql
fetch bizevents
| filter event.type == "order.placed"
| filter timestamp >= now() - 24h
| fields timestamp, 
         orderId = event.orderId,
         userId = event.userId,
         amount = event.amount,
         currency = event.currency
| sort timestamp desc
| limit 1000
```

### Query 44: Revenue Analysis

**Use Case:** Calculate total revenue by region

```dql
fetch bizevents
| filter event.type == "order.placed"
| filter timestamp >= now() - 24h
| summarize totalRevenue = sum(event.amount),
            orderCount = count(),
            avgOrderValue = avg(event.amount),
            by: {event.region}
| sort totalRevenue desc
```

### Query 45: Conversion Funnel Analysis

**Use Case:** Track user journey through checkout

```dql
fetch bizevents
| filter timestamp >= now() - 24h
| filter event.type in ("cart.viewed", "checkout.started", "payment.completed", "order.placed")
| summarize count(), by: {event.type}
| sort count desc
```

### Query 46: Failed Transaction Analysis

**Use Case:** Analyze payment failures

```dql
fetch bizevents
| filter event.type == "payment.failed"
| filter timestamp >= now() - 7d
| summarize failures = count(),
            by: {event.failureReason, event.paymentMethod}
| sort failures desc
```

### Query 47: User Behavior Analysis

**Use Case:** Identify high-value customers

```dql
fetch bizevents
| filter event.type == "order.placed"
| filter timestamp >= now() - 30d
| summarize totalSpent = sum(event.amount),
            orderCount = count(),
            avgOrderValue = avg(event.amount),
            by: {event.userId}
| filter totalSpent > 1000
| sort totalSpent desc
| limit 100
```

### Query 48: Time-Based Revenue Trends

**Use Case:** Revenue by hour for capacity planning

```dql
fetch bizevents
| filter event.type == "order.placed"
| filter timestamp >= now() - 7d
| summarize hourlyRevenue = sum(event.amount),
            hourlyOrders = count(),
            by: {bin(timestamp, 1h)}
| sort timestamp asc
```

---

## Security Queries

### Query 49: Vulnerability Summary

**Use Case:** List vulnerabilities by severity

```dql
fetch dt.security.vulnerabilities
| summarize vulnCount = count(),
            affectedEntities = countDistinct(dt.entity.service),
            by: {vulnerabilitySeverity, cveId}
| sort vulnerabilitySeverity, vulnCount desc
```

### Query 50: Runtime Vulnerabilities

**Use Case:** Identify actively exploited vulnerabilities

```dql
fetch dt.security.vulnerabilities
| filter runtimeExploitability == "EXPLOITABLE"
| fields cveId,
         vulnerabilitySeverity,
         dt.entity.service,
         affectedTechnology,
         remediationStatus
| sort vulnerabilitySeverity
```

### Query 51: Third-Party Library Analysis

**Use Case:** Audit dependencies with known vulnerabilities

```dql
fetch dt.security.vulnerabilities
| filter vulnerabilityType == "THIRD_PARTY_LIBRARY"
| summarize count(),
            by: {libraryName, libraryVersion, vulnerabilitySeverity}
| sort count desc
```

### Query 52: Security Events

**Use Case:** Monitor security-related events

```dql
fetch events
| filter event.type == "SECURITY_EVENT"
| filter timestamp >= now() - 24h
| fields timestamp,
         event.name,
         dt.entity.service,
         event.severity,
         event.description
| sort timestamp desc
```

---

## Advanced Query Patterns

### Query 53: Join Logs with Metrics

**Use Case:** Correlate errors with performance degradation

```dql
fetch logs
| filter status == "ERROR"
| filter timestamp >= now() - 1h
| summarize errorCount = count(), 
            by: {dt.entity.service, bin(timestamp, 5m)}
| lookup [
    fetch dt.service.response_time
    | summarize avgResponseTime = avg(value), 
                by: {dt.entity.service, bin(timestamp, 5m)}
  ], sourceField: [dt.entity.service, timestamp], 
     lookupField: [dt.entity.service, timestamp]
| fields timestamp, 
         dt.entity.service, 
         errorCount, 
         avgResponseTime
| sort timestamp desc
```

### Query 54: Lookup Join Pattern

**Use Case:** Enrich service data with entity metadata

```dql
fetch dt.service.response_time
| summarize avgResponseTime = avg(value), 
            by: {dt.entity.service}
| lookup [
    fetch dt.entity.service
    | fields entity.id, entity.name, serviceType, managementZones
  ], sourceField: dt.entity.service, lookupField: entity.id
| fields entity.name, 
         serviceType, 
         avgResponseTime, 
         managementZones
| sort avgResponseTime desc
```

### Query 55: Union Pattern

**Use Case:** Combine data from multiple sources

```dql
fetch logs
| filter status == "ERROR"
| fields timestamp, 
         source = "logs", 
         message = content, 
         dt.entity.service
| append [
    fetch events
    | filter event.type == "ERROR_EVENT"
    | fields timestamp, 
             source = "events", 
             message = event.name, 
             dt.entity.service
  ]
| sort timestamp desc
| limit 500
```

### Query 56: Window Functions

**Use Case:** Calculate running averages

```dql
fetch dt.service.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| sort timestamp asc
| fieldsAdd runningAvg = avg(value) over (order by timestamp rows between 10 preceding and current row)
| fields timestamp, value, runningAvg
```

### Query 57: Complex Filtering with Subqueries

**Use Case:** Find services with above-average error rates

```dql
fetch dt.service.failure.count, dt.service.request.count
| summarize failures = sum(dt.service.failure.count),
            requests = sum(dt.service.request.count),
            by: {dt.entity.service}
| fieldsAdd errorRate = (failures / requests) * 100
| filter errorRate > [
    fetch dt.service.failure.count, dt.service.request.count
    | summarize totalFailures = sum(dt.service.failure.count),
                totalRequests = sum(dt.service.request.count)
    | fieldsAdd avgErrorRate = (totalFailures / totalRequests) * 100
    | fields avgErrorRate
  ][avgErrorRate]
| sort errorRate desc
```

### Query 58: Pivot-Like Transformation

**Use Case:** Create matrix of metrics by service and time

```dql
fetch dt.service.response_time
| filter timestamp >= now() - 6h
| summarize avg(value), 
            by: {dt.entity.service, bin(timestamp, 1h)}
| sort dt.entity.service, timestamp
```

### Query 59: Text Pattern Matching

**Use Case:** Advanced log parsing with regex

```dql
fetch logs
| filter matchesPhrase(content, "failed", "timeout", "error")
| parse content, """LD 'request_id=' requestId:WORD SPACE
                   'user=' userId:WORD SPACE
                   'duration=' duration:INT 'ms'"""
| filter duration > 5000
| fields timestamp, requestId, userId, duration
```

### Query 60: Conditional Aggregation

**Use Case:** Count events by category with conditions

```dql
fetch logs
| summarize totalLogs = count(),
            errors = countIf(status == "ERROR"),
            warnings = countIf(status == "WARN"),
            timeouts = countIf(matchesValue(content, "*timeout*")),
            by: {dt.entity.service}
| fieldsAdd errorPercentage = (errors / totalLogs) * 100
| sort errorPercentage desc
```

---

## Time Series Functions

### Query 61: makeTimeseries

**Use Case:** Create time series with consistent intervals

```dql
fetch dt.service.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| makeTimeseries avg(value), time: timestamp, interval: 5m
| fieldsAdd trend = avg over (order by time rows between 6 preceding and current row)
```

### Query 62: Time-Based Bucketing

**Use Case:** Aggregate data into time buckets

```dql
fetch logs
| filter timestamp >= now() - 24h
| summarize count(), 
            by: {bin(timestamp, 1h), status}
| sort timestamp, status
```

### Query 63: Time Window Comparisons

**Use Case:** Compare this hour vs last hour

```dql
fetch dt.service.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| summarize 
    currentHour = avg(value[timestamp >= now() - 1h]),
    lastHour = avg(value[timestamp >= now() - 2h and timestamp < now() - 1h]),
    lastDay = avg(value[timestamp >= now() - 25h and timestamp < now() - 24h])
| fieldsAdd hourChange = ((currentHour - lastHour) / lastHour) * 100
| fieldsAdd dayChange = ((currentHour - lastDay) / lastDay) * 100
```

### Query 64: Rolling Aggregations

**Use Case:** Calculate moving averages

```dql
fetch dt.host.cpu.usage
| filter dt.entity.host == "HOST-1234567890"
| sort timestamp asc
| fieldsAdd movingAvg5m = avg(value) over (
    order by timestamp 
    range between duration(5m) preceding and current row
  )
| fields timestamp, value, movingAvg5m
```

### Query 65: Time Since Last Event

**Use Case:** Calculate time since last error

```dql
fetch logs
| filter status == "ERROR"
| summarize lastError = max(timestamp), 
            by: {dt.entity.service}
| fieldsAdd timeSinceError = now() - lastError
| fieldsAdd minutesSince = timeSinceError / duration(1m)
| sort lastError desc
```

---

## String Functions

### Query 66: String Manipulation

**Use Case:** Clean and format log messages

```dql
fetch logs
| fieldsAdd contentLower = lower(content)
| fieldsAdd contentUpper = upper(content)
| fieldsAdd contentTrimmed = trim(content)
| fieldsAdd first50Chars = substring(content, 0, 50)
| fields timestamp, contentTrimmed, first50Chars
| limit 100
```

### Query 67: String Matching

**Use Case:** Find logs matching patterns

```dql
fetch logs
| filter contains(content, "error") or contains(content, "exception")
| filter startsWith(content, "[ERROR]")
| filter endsWith(content, "failed")
| fields timestamp, content
```

### Query 68: String Concatenation

**Use Case:** Build custom identifiers

```dql
fetch dt.entity.service
| fieldsAdd serviceKey = concat(entity.name, "-", serviceType, "-", toString(entity.id))
| fields serviceKey, entity.name, serviceType
```

### Query 69: Extract Substrings

**Use Case:** Parse structured strings

```dql
fetch logs
| fieldsAdd firstWord = substring(content, 0, indexOf(content, " "))
| fieldsAdd afterColon = substring(content, indexOf(content, ":") + 1)
| filter isNotNull(firstWord)
| fields timestamp, firstWord, afterColon
```

### Query 70: Regular Expression Matching

**Use Case:** Match complex patterns

```dql
fetch logs
| filter matchesValue(content, regex:".*error.*", caseSensitive: false)
| parse content, "LD code:INT SPACE message:LD"
| fields timestamp, code, message
```

---

## Array and Object Functions

### Query 71: Array Operations

**Use Case:** Work with array fields

```dql
fetch dt.entity.service
| expand managementZones
| summarize services = collectArray(entity.name), 
            by: {managementZones}
| fieldsAdd serviceCount = arraySize(services)
| sort serviceCount desc
```

### Query 72: Array Contains

**Use Case:** Filter by array membership

```dql
fetch dt.entity.service
| filter arrayContains(tags, "production")
| fields entity.name, tags
```

### Query 73: Array Aggregation

**Use Case:** Collect unique values

```dql
fetch logs
| filter timestamp >= now() - 1h
| summarize uniqueHosts = collectDistinct(dt.entity.host),
            uniqueServices = collectDistinct(dt.entity.service),
            by: {status}
| fieldsAdd hostCount = arraySize(uniqueHosts)
| fieldsAdd serviceCount = arraySize(uniqueServices)
```

### Query 74: Flatten Nested Structures

**Use Case:** Expand nested JSON objects

```dql
fetch logs
| parse content, "JSON:data"
| fieldsFlatten data
| fields timestamp, data.userId, data.action, data.metadata
```

### Query 75: Object Field Access

**Use Case:** Access nested object properties

```dql
fetch bizevents
| fields timestamp,
         userId = event.user.id,
         userName = event.user.name,
         orderTotal = event.order.total,
         items = arraySize(event.order.items)
```

---

## Mathematical Functions

### Query 76: Statistical Functions

**Use Case:** Calculate comprehensive statistics

```dql
fetch dt.service.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| summarize 
    count = count(),
    sum = sum(value),
    avg = avg(value),
    min = min(value),
    max = max(value),
    stddev = stddev(value),
    variance = variance(value),
    p50 = percentile(value, 50),
    p95 = percentile(value, 95),
    p99 = percentile(value, 99)
```

### Query 77: Mathematical Operations

**Use Case:** Perform calculations on metrics

```dql
fetch dt.host.cpu.usage, dt.host.cpu.idle
| summarize avgUsage = avg(dt.host.cpu.usage),
            avgIdle = avg(dt.host.cpu.idle),
            by: {dt.entity.host}
| fieldsAdd calculatedUsage = 100 - avgIdle
| fieldsAdd difference = abs(avgUsage - calculatedUsage)
| fields dt.entity.host, avgUsage, calculatedUsage, difference
```

### Query 78: Rate Calculations

**Use Case:** Calculate rates and ratios

```dql
fetch dt.service.request.count, dt.service.failure.count
| summarize requests = sum(dt.service.request.count),
            failures = sum(dt.service.failure.count),
            by: {dt.entity.service, bin(timestamp, 5m)}
| fieldsAdd successRate = ((requests - failures) / requests) * 100
| fieldsAdd failureRate = (failures / requests) * 100
| sort timestamp, failureRate desc
```

### Query 79: Rounding and Formatting

**Use Case:** Format numbers for display

```dql
fetch dt.service.response_time
| summarize avg = avg(value), by: {dt.entity.service}
| fieldsAdd avgRounded = round(avg, 2)
| fieldsAdd avgCeil = ceil(avg)
| fieldsAdd avgFloor = floor(avg)
| fields dt.entity.service, avgRounded, avgCeil, avgFloor
```

### Query 80: Growth Rate Calculation

**Use Case:** Calculate period-over-period growth

```dql
fetch dt.service.request.count
| summarize 
    thisWeek = sum(value[timestamp >= now() - 7d]),
    lastWeek = sum(value[timestamp >= now() - 14d and timestamp < now() - 7d]),
    by: {dt.entity.service}
| fieldsAdd growth = ((thisWeek - lastWeek) / lastWeek) * 100
| sort growth desc
```

---

## Conditional Functions

### Query 81: If-Else Logic

**Use Case:** Categorize based on conditions

```dql
fetch dt.service.response_time
| summarize avg = avg(value), by: {dt.entity.service}
| fieldsAdd performance = if(avg < 100, "Excellent",
                            else: if(avg < 500, "Good",
                              else: if(avg < 1000, "Acceptable",
                                else: "Poor")))
| sort avg desc
```

### Query 82: Case-When Pattern

**Use Case:** Complex conditional categorization

```dql
fetch logs
| fieldsAdd severity = if(status == "ERROR", "Critical",
                         else: if(status == "WARN", "Warning",
                           else: if(status == "INFO", "Informational",
                             else: "Unknown")))
| summarize count(), by: {severity, dt.entity.service}
```

### Query 83: Null Handling

**Use Case:** Handle missing data gracefully

```dql
fetch logs
| parse content, "LD 'user=' userId:WORD"
| fieldsAdd userIdClean = if(isNull(userId), "anonymous", else: userId)
| summarize count(), by: {userIdClean}
```

### Query 84: Conditional Aggregation

**Use Case:** Aggregate with conditions

```dql
fetch dt.service.request.count
| summarize 
    totalRequests = sum(value),
    highTrafficServices = countIf(value > 1000),
    mediumTrafficServices = countIf(value > 100 and value <= 1000),
    lowTrafficServices = countIf(value <= 100)
```

---

## Query Optimization

### Query 85: Efficient Filtering

**Use Case:** Optimize query performance

```dql
// BAD: Filter after aggregation
fetch logs
| summarize count(), by: {dt.entity.service}
| filter dt.entity.service == "SERVICE-ABC123"

// GOOD: Filter before aggregation
fetch logs
| filter dt.entity.service == "SERVICE-ABC123"
| summarize count()
```

### Query 86: Field Selection Optimization

**Use Case:** Select only needed fields early

```dql
// GOOD: Select fields early to reduce data processing
fetch logs
| fields timestamp, status, dt.entity.service, content
| filter status == "ERROR"
| filter timestamp >= now() - 1h
```

### Query 87: Time Range Filtering

**Use Case:** Always specify time ranges

```dql
// GOOD: Explicit time range
fetch logs
| filter timestamp >= now() - 1h
| filter status == "ERROR"

// BETTER: More specific time range
fetch logs
| filter timestamp >= toTimestamp("2026-05-13T10:00:00Z")
| filter timestamp < toTimestamp("2026-05-13T11:00:00Z")
| filter status == "ERROR"
```

### Query 88: Limit Early

**Use Case:** Use limits to prevent large result sets

```dql
fetch logs
| filter timestamp >= now() - 24h
| sort timestamp desc
| limit 1000  // Limit early to reduce processing
| filter status == "ERROR"
```

### Query 89: Efficient Joins

**Use Case:** Optimize lookup joins

```dql
// Ensure lookup table is smaller than source
fetch dt.service.response_time
| filter timestamp >= now() - 1h
| summarize avg(value), by: {dt.entity.service}
| lookup [
    fetch dt.entity.service
    | fields entity.id, entity.name  // Select only needed fields
  ], sourceField: dt.entity.service, lookupField: entity.id
```

### Query 90: Summarize Before Join

**Use Case:** Reduce data volume before expensive operations

```dql
// Summarize first to reduce rows
fetch logs
| filter timestamp >= now() - 1h
| summarize errorCount = countIf(status == "ERROR"),
            totalCount = count(),
            by: {dt.entity.service}
| lookup [...]
```

---

## Production Query Library

### Query 91: Service Health Dashboard

**Use Case:** Complete service health overview

```dql
fetch dt.service.response_time, 
      dt.service.request.count, 
      dt.service.failure.count
| summarize 
    avgResponseTime = avg(dt.service.response_time),
    p95ResponseTime = percentile(dt.service.response_time, 95),
    totalRequests = sum(dt.service.request.count),
    totalFailures = sum(dt.service.failure.count),
    by: {dt.entity.service}
| fieldsAdd 
    errorRate = (totalFailures / totalRequests) * 100,
    successRate = ((totalRequests - totalFailures) / totalRequests) * 100
| fieldsAdd health = if(errorRate < 1 and avgResponseTime < 500, "Healthy",
                       else: if(errorRate < 5 and avgResponseTime < 1000, "Degraded",
                         else: "Critical"))
| sort health, errorRate desc
```

### Query 92: Infrastructure Capacity Report

**Use Case:** Capacity planning analysis

```dql
fetch dt.host.cpu.usage, 
      dt.host.memory.used,
      dt.host.memory.available,
      dt.host.disk.used,
      dt.host.disk.available
| summarize 
    avgCpu = avg(dt.host.cpu.usage),
    maxCpu = max(dt.host.cpu.usage),
    memUsed = avg(dt.host.memory.used),
    memAvailable = avg(dt.host.memory.available),
    diskUsed = avg(dt.host.disk.used),
    diskAvailable = avg(dt.host.disk.available),
    by: {dt.entity.host}
| fieldsAdd 
    memTotal = memUsed + memAvailable,
    diskTotal = diskUsed + diskAvailable,
    memUtilization = (memUsed / (memUsed + memAvailable)) * 100,
    diskUtilization = (diskUsed / (diskUsed + diskAvailable)) * 100
| fieldsAdd capacityAlert = if(avgCpu > 80 or memUtilization > 85 or diskUtilization > 90, 
                               "Critical", 
                               else: if(avgCpu > 60 or memUtilization > 70 or diskUtilization > 75,
                                 "Warning",
                                 else: "OK"))
| sort capacityAlert, avgCpu desc
```

### Query 93: Error Trend Analysis

**Use Case:** Track error trends over time

```dql
fetch logs
| filter status == "ERROR"
| filter timestamp >= now() - 7d
| parse content, "LD exception:WORD"
| summarize errorCount = count(),
            by: {bin(timestamp, 1h), exception, dt.entity.service}
| sort timestamp asc
```

### Query 94: Top Slow Transactions

**Use Case:** Identify slowest transactions for optimization

```dql
fetch dt.distributed_traces
| filter timestamp >= now() - 24h
| filter duration > 1000
| fields trace_id,
         duration,
         root_span_name,
         service_count = span_count,
         error_count
| lookup [
    fetch spans
    | filter span.kind == "SERVER"
    | fields trace_id, service_name = dt.entity.service
  ], sourceField: trace_id, lookupField: trace_id
| sort duration desc
| limit 50
```

### Query 95: Deployment Impact Analysis

**Use Case:** Analyze impact of deployments

```dql
fetch events
| filter event.type == "CUSTOM_DEPLOYMENT"
| filter timestamp >= now() - 7d
| fields deploymentTime = timestamp,
         dt.entity.service,
         version = event.version
| lookup [
    fetch dt.service.response_time, dt.service.failure.count
    | summarize avgResponseTime = avg(dt.service.response_time),
                errorCount = sum(dt.service.failure.count),
                by: {dt.entity.service, bin(timestamp, 5m)}
  ], sourceField: [dt.entity.service], 
     lookupField: [dt.entity.service],
     prefix: "post_deploy_"
| fields deploymentTime, dt.entity.service, version, 
         post_deploy_avgResponseTime, post_deploy_errorCount
```

### Query 96: User Experience Score

**Use Case:** Calculate aggregate user experience metric

```dql
fetch dt.application.user_action.duration
| filter timestamp >= now() - 1h
| summarize 
    excellent = countIf(value < 1000),
    good = countIf(value >= 1000 and value < 3000),
    fair = countIf(value >= 3000 and value < 12000),
    poor = countIf(value >= 12000),
    total = count(),
    by: {dt.entity.application}
| fieldsAdd apdex = (excellent + (good * 0.5)) / total
| fieldsAdd experienceScore = apdex * 100
| sort experienceScore desc
```

### Query 97: Database Slow Query Report

**Use Case:** Identify and rank slow database queries

```dql
fetch dt.service.database.calls
| filter timestamp >= now() - 24h
| filter response_time > 1000
| summarize 
    avgTime = avg(response_time),
    maxTime = max(response_time),
    callCount = count(),
    by: {database.name, database.statement}
| fieldsAdd totalTime = avgTime * callCount
| sort totalTime desc
| limit 100
```

### Query 98: Network Traffic Analysis

**Use Case:** Identify network-intensive services

```dql
fetch dt.service.network.bytes_sent, dt.service.network.bytes_received
| filter timestamp >= now() - 1h
| summarize 
    bytesSent = sum(dt.service.network.bytes_sent),
    bytesReceived = sum(dt.service.network.bytes_received),
    by: {dt.entity.service}
| fieldsAdd totalBytes = bytesSent + bytesReceived
| fieldsAdd totalMB = totalBytes / (1024 * 1024)
| fieldsAdd totalGB = totalMB / 1024
| sort totalBytes desc
```

### Query 99: Multi-Service Transaction Flow

**Use Case:** Analyze request flow across services

```dql
fetch spans
| filter trace_id == "abc123xyz789"
| sort span.start_time asc
| fields span.start_time,
         span.duration,
         span.name,
         service = dt.entity.service,
         span.kind,
         parent_span_id
```

### Query 100: Cost Optimization Analysis

**Use Case:** Identify DDU consumption by data source

```dql
fetch dt.system.ddu.consumption
| filter timestamp >= now() - 30d
| summarize totalDDU = sum(value),
            by: {dataSource, dt.entity.service}
| fieldsAdd costEstimate = totalDDU * 0.001  // Approximate cost per DDU
| sort totalDDU desc
| limit 50
```

---

## Best Practices

### Query Writing Guidelines

1. **Always specify time ranges:** Use `filter timestamp >= now() - 1h` to limit data scanned
2. **Filter early:** Apply filters before expensive operations like joins or aggregations
3. **Select fields early:** Use `fields` to reduce data volume
4. **Use appropriate limits:** Add `limit` to prevent accidentally large result sets
5. **Optimize joins:** Ensure lookup tables are smaller than source tables
6. **Use indexes:** Filter on indexed fields (entity IDs, timestamps) when possible

### Performance Tips

**Fast Queries:**
```dql
fetch logs
| filter timestamp >= now() - 1h              // Time filter first
| filter dt.entity.service == "SERVICE-123"  // Indexed field filter
| fields timestamp, content, status           // Select only needed fields
| limit 1000                                  // Limit results
```

**Slow Queries (Avoid):**
```dql
fetch logs                                    // No time filter
| summarize count()                           // Aggregate all data
| filter count > 100                          // Filter after aggregation
```

### Common Patterns

**Pattern 1: Time Series Analysis**
```dql
fetch <metric>
| filter timestamp >= now() - <timerange>
| summarize avg(value), by: {bin(timestamp, <interval>)}
| sort timestamp asc
```

**Pattern 2: Top N Analysis**
```dql
fetch <data>
| filter timestamp >= now() - <timerange>
| summarize <aggregation>, by: {<dimension>}
| sort <aggregation> desc
| limit <N>
```

**Pattern 3: Correlation Analysis**
```dql
fetch <data1>
| summarize <agg1>, by: {<key>, bin(timestamp, <interval>)}
| lookup [
    fetch <data2>
    | summarize <agg2>, by: {<key>, bin(timestamp, <interval>)}
  ], sourceField: [<key>, timestamp], lookupField: [<key>, timestamp]
```

---

## Summary

This chapter provided a comprehensive DQL reference with 100 production-ready queries covering:

**Key Takeaways:**

1. **Query Structure:** Pipeline-based syntax for flexible data analysis
2. **Data Sources:** Logs, metrics, entities, bizevents, security data
3. **Advanced Patterns:** Joins, unions, window functions, conditional logic
4. **Optimization:** Best practices for performant queries
5. **Real-World Use Cases:** Production-ready queries for operations teams

**Next Steps:**

Part 4 will cover automation and integration, including API usage, Monaco configuration-as-code, Terraform provider, and workflow automation.
