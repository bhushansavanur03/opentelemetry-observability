# PromQL Queries Used in Grafana

During my project, I used PromQL queries in Grafana to monitor application availability, request rate, request latency and active requests.

## 1. Target Availability

**Purpose:** To check the overall availability of monitored targets.

```promql
100 * avg(up)
```

## 2. HTTP Request Rate by Service

**Purpose:** To monitor the number of HTTP requests handled by each service per second.

```promql
sum by (service_name) (
  rate(http_server_request_duration_seconds_count[5m])
)
```

## 3. P95 HTTP Request Latency

**Purpose:** To monitor the 95th percentile of HTTP request latency for each service.

```promql
histogram_quantile(
  0.95,
  sum by (le, service_name) (
    rate(http_server_request_duration_seconds_bucket[5m])
  )
)
```

## 4. Service Availability

**Purpose:** To check the availability of individual services.

```promql
sum by (service_name) (up)
```

## 5. Active HTTP Requests

**Purpose:** To monitor the number of active HTTP requests handled by each service.

```promql
sum by (service_name) (
  http_server_active_requests
)
```

## 6. Service Unavailable Alert

**Purpose:** I used this query in Grafana to identify service availability issues.

```promql
sum by (service_name) (up)
```

**Alert condition:** Below `1`.

## 7. High HTTP Request Latency Alert

**Purpose:** I used this query to monitor high P95 HTTP request latency.

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_request_duration_seconds_bucket[5m])
  )
)
```

**Alert condition:** Above `1 second`.

## Summary

These queries helped me monitor application availability, HTTP traffic, request latency and active requests using Prometheus and Grafana.
