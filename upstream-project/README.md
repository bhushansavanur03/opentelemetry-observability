# Original Project Reference – OpenTelemetry Demo

## About the Original Project

For this project, I used the official OpenTelemetry Demo project as my base application.

The OpenTelemetry Demo is a microservices-based application designed to demonstrate how OpenTelemetry can be used to collect and understand application telemetry.

It includes multiple microservices that communicate with each other, making it useful for learning metrics, distributed tracing and observability.

## Original Project Source

**GitHub Repository:**

https://github.com/open-telemetry/opentelemetry-demo

**Official Helm Charts Repository:**

https://github.com/open-telemetry/opentelemetry-helm-charts

## How I Used This Project

I used the official OpenTelemetry Demo Helm chart to deploy the application on my AWS EKS cluster.

The original project provided the demo application and its deployment components.

After deploying it, I worked on the observability side of the project, including:

- Prometheus for metrics collection.
- Grafana for dashboards and alerting.
- Jaeger for distributed tracing.
- Grafana and Jaeger integration for metrics-to-traces investigation.

## My Contribution

I used the original OpenTelemetry Demo as the application foundation.

My work focused on deploying it on AWS EKS, accessing the observability components, creating Grafana dashboards, writing PromQL queries, configuring alert rules, exploring distributed traces and connecting metrics with traces.

The original project belongs to the OpenTelemetry community. This repository documents my implementation and learning based on that project.	
