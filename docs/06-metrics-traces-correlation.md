# 6. Connecting Metrics and Distributed Traces

## 6.1 Objective

After creating the Grafana dashboard and exploring traces in Jaeger, I wanted to connect both tools so that I could move from metric-level monitoring to individual request-level investigation.

Prometheus was providing application metrics, Grafana was visualizing those metrics, and Jaeger was storing and displaying distributed traces.

My objective was to establish a correlation between these metrics and traces using Trace IDs.

## 6.2 Configuring Jaeger as a Grafana Data Source

I started by opening Grafana and navigating to **Connections → Data Sources**.

I added Jaeger as a data source and configured it to communicate with the Jaeger service running inside my Kubernetes cluster.

I used the internal Kubernetes service and its Jaeger query port, `16686`, for the connection.

After configuring the data source, I tested the connection to verify that Grafana could communicate with Jaeger.

This allowed Grafana to access trace information from Jaeger.

## 6.3 Configuring Prometheus Exemplars

After connecting Jaeger, I moved to the Prometheus data source configuration in Grafana.

I worked on the exemplar settings to establish a link between Prometheus metrics and the corresponding distributed traces.

I configured Jaeger as the trace data source for exemplar navigation and used `trace_id` as the trace identifier label.

I also configured the trace link label so that the trace information could be accessed through Grafana.

## 6.4 Verifying Metrics-to-Traces Correlation

After completing the configuration, I verified the connection between Grafana and Jaeger.

I could see trace-related information, including Trace IDs and Span IDs, associated with the relevant observability data.

Using the trace navigation link, I could move from Grafana to Jaeger and inspect the corresponding distributed trace.

In Jaeger, I explored the trace details, participating microservices, span hierarchy and request duration.

This helped me understand how a metric observation could lead to an investigation of an individual request across multiple services.

## 6.5 Implementation Outcome

Through this implementation, I connected Grafana's metrics monitoring with Jaeger's distributed tracing capabilities.

I established a workflow in which:

1. Prometheus collected application metrics.
2. Grafana displayed and visualized those metrics.
3. Jaeger provided distributed trace information.
4. Trace IDs helped connect metric-related information with individual traces.
5. I used Jaeger to investigate the request flow and individual spans.

This integration provided a more complete observability workflow by combining metrics and distributed tracing in the same environment.
