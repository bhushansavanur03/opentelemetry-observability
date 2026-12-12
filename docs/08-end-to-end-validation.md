# 8. End-to-End Testing and Validation

After completing the deployment and configuration, I started checking whether everything was working properly.

## 8.1 Checking the Application

First, I opened the Frontend Proxy through my EC2 instance to check whether the application was accessible.

I tested the application by sending multiple requests. All 20 requests returned HTTP 200 responses.

This confirmed that the application was responding successfully during my testing.

## 8.2 Checking Prometheus

Next, I opened Prometheus and ran the `up` query to check whether the targets were reporting data.

I received metric results from Prometheus.

I also ran a request-rate query and confirmed that it was returning data.

This helped me verify that Prometheus was collecting metrics from the application.

## 8.3 Checking Grafana

After that, I opened Grafana and checked the dashboard I had created.

I verified the panels for:

- Target availability.
- HTTP request rate.
- Request latency.
- Service availability.
- Active HTTP requests.

I could see metric data and graphs in the dashboard. I also checked the alert rules I had created and their evaluation status.

## 8.4 Checking Jaeger Traces

Then I opened Jaeger and searched for traces from the Frontend Proxy.

I was able to see trace results. I opened individual traces and explored the services, operations and spans involved in each request.

I also checked the service dependency graph to understand how requests were moving between different microservices.

## 8.5 Understanding Trace ID and Span ID

While exploring traces in Jaeger, I learned about two important identifiers: **Trace ID and Span ID**.

- **Trace ID:** It is a unique ID given to a complete request. When a request travels through multiple microservices, the same Trace ID helps identify all the related operations belonging to that request.
- **Span ID:** Each individual operation within a trace has its own Span ID. It helps identify a particular operation performed by a service.

For example, when a request travels from the Frontend Proxy to other microservices, the complete request is identified by one Trace ID, while each operation has its own Span ID.

This helped me understand how Jaeger follows a request across multiple services.

## 8.6 Connecting Grafana with Jaeger

After exploring traces in Jaeger, I worked on connecting Grafana with Jaeger.

I configured Jaeger as a data source in Grafana. I also worked on the Prometheus exemplar settings and configured the trace ID label as `trace_id`.

After completing the configuration, I could see trace-related information, including Trace IDs and Span IDs, through Grafana.

I used the trace links to move from Grafana to Jaeger and investigate the corresponding traces.

This helped me understand how I could start with a metric in Grafana and move to Jaeger to investigate the actual request and its operations.

## 8.7 Final Verification

After completing these checks, I verified that:

1. My application was accessible through the Frontend Proxy.
2. Prometheus was collecting metrics.
3. Grafana was displaying dashboard data.
4. Jaeger was showing distributed traces.
5. The service dependency graph was available.
6. Trace IDs and Span IDs could be explored through the tracing workflow.
7. Grafana and Jaeger were connected for trace investigation.
8. My Grafana alert rules were saved and evaluated.

With these checks, I completed the main testing of my observability project.
