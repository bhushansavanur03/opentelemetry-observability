# 7. Grafana Alerting and Monitoring

## 7.1 Configuring Grafana Alert Rules

After building the dashboard and establishing metrics-to-traces correlation, I moved on to configuring alert rules in Grafana.

My objective was to monitor important application conditions and identify situations such as service unavailability and increased HTTP request latency.

I created an **Observability** alert folder and an evaluation group named `observability-alerts` to organize the alert rules.

## 7.2 Service Unavailable Alert

I created an alert rule named **Service Unavailable** to identify when a monitored service becomes unavailable.

I used the following PromQL query:

```promql
sum by (service_name) (up)
```

I configured the alert condition to trigger when the value fell below `1`, with a pending period of `1 minute`.

This rule helped me identify services that were not reporting as available through Prometheus.

## 7.3 High HTTP Request Latency Alert

I created another alert rule named **High HTTP Request Latency** to monitor increased request latency.

I used the following PromQL query:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_request_duration_seconds_bucket[5m])
  )
)
```

I configured the alert condition to trigger when the P95 latency exceeded `1 second`, with a pending period of `2 minutes`.

This helped me monitor latency increases and identify potential performance issues.

## 7.4 Testing Grafana Alerting

To understand how Grafana alert evaluation works, I also created a temporary test alert named **Observability Test Alert**.

I used the following query:

```promql
vector(1)
```

I configured the condition to trigger when the value was above `0`, with a pending period of `1 minute`.

The test alert successfully entered the **Firing** state, confirming that Grafana was evaluating the alert condition.

I also observed the Normal state of my two main alert rules during the validation.

## 7.5 Alert Notifications

I worked on configuring email notifications through Grafana using Gmail SMTP settings.

During the process, I encountered an SMTP configuration error indicating that email delivery was not configured correctly. I worked on the SMTP settings using Gmail application credentials and restarted the Grafana deployment after updating the configuration.

## 7.6 Implementation Outcome

Through this implementation, I gained practical experience in:

- Creating and organizing Grafana alert rules. - Writing PromQL expressions for alert conditions. - Configuring evaluation groups and pending 
periods. - Monitoring service availability. - Monitoring P95 HTTP request latency. - Testing alert evaluation using a test expression. - Working on 
email notification configuration.
