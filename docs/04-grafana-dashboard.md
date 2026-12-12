# 4. Building the Grafana Observability Dashboard

## 4.1 Creating a Custom Dashboard

After configuring Prometheus as a data source in Grafana, I started building a custom dashboard to monitor the health and performance of my OpenTelemetry Demo application.

I created a dashboard named **OpenTelemetry Observability Dashboard** and started adding individual panels for different application metrics.

My objective was to create a centralized monitoring view where I could observe service availability, HTTP request traffic, request latency and active requests.

I used PromQL (Prometheus Query Language) to retrieve the required metrics from Prometheus.

## 4.2 Configuring Dashboard Panels and PromQL Queries

I created different panels, with each panel focusing on a specific monitoring requirement.

### 1. Target Availability

For monitoring the overall availability of Prometheus targets, I created a Stat panel.

**PromQL query:**

```promql
100 * avg(up)
```

I configured the panel to display the availability percentage. This provided a quick overview of the health of the monitored targets.

### 2. Request Rate by Service

I created a Time Series panel to visualize how the HTTP request rate changed over time across different services.

**PromQL query:**

```promql
sum by (service_name) (
  rate(http_server_request_duration_seconds_count[5m])
)
```

This helped me observe request traffic and compare activity across microservices.

### 3. Request Latency (P95)

I created another Time Series panel to monitor the 95th-percentile HTTP request latency.

**PromQL query:**

```promql
histogram_quantile(
  0.95,
  sum by (le, service_name) (
    rate(http_server_request_duration_seconds_bucket[5m])
  )
)
```

This helped me understand how long requests were taking across different services and identify potential latency issues.

### 4. Service Availability

I added a panel to monitor the availability of individual services.

**PromQL query:**

```promql
sum by (service_name) (up)
```

This allowed me to observe the reported availability status of services through Prometheus metrics.

### 5. Active HTTP Requests

I created a panel to monitor the number of active HTTP requests handled by the services.

**PromQL query:**

```promql
sum by (service_name) (
  http_server_active_requests
)
```

This helped me understand the active request activity across the microservices.

## 4.3 Exploring Grafana Visualization Options

While creating the dashboard, I explored different visualization options available in Grafana.

I understood that different metrics require different types of visual representation. Therefore, I selected panel types according to the purpose of each metric instead of using the same visualization throughout the dashboard.

Some of the visualization options I worked with included:

- **Time Series:** Used to visualize changes in metrics over time, such as request rates and latency.
- **Stat:** Used to display a single summarized value, such as overall target availability.
- **Gauge:** Explored for representing metric values against a defined range.

I also worked with panel settings such as titles, queries, units, thresholds and display configurations to make the dashboard easier to understand.

## 4.4 Dashboard Outcome

By combining PromQL queries with different Grafana visualization types, I created a centralized OpenTelemetry Observability Dashboard.

The dashboard helped me monitor:

- Overall target availability.
- HTTP request rate across services.
- 95th-percentile request latency.
- Individual service availability.
- Active HTTP requests.

Through this implementation, I gained practical experience in writing PromQL queries, selecting appropriate Grafana visualizations and building a monitoring dashboard for a microservices-based application.

