# OpenTelemetry Observability Project

## 1. Project Overview

I built this project to implement end-to-end observability for a microservices-based application running on Amazon EKS.

I used the OpenTelemetry Demo application and deployed it using the official OpenTelemetry Helm chart. After deploying the application, I configured and accessed Prometheus, Grafana and Jaeger to monitor application metrics and analyze distributed traces.

Throughout this project, I worked on creating Grafana dashboards, writing PromQL queries, configuring alert rules and establishing metrics-to-traces correlation.

## 2. Technologies I Used

- AWS EKS – to run the Kubernetes cluster.
- Kubernetes – to manage the application and observability components.
- Helm – to deploy the OpenTelemetry Demo.
- OpenTelemetry – to collect telemetry data.
- Prometheus – to collect and query metrics.
- Grafana – to visualize metrics and configure alerts.
- Jaeger – to explore distributed traces.

## 3. What I Implemented

I created an EKS environment and deployed the OpenTelemetry Demo using Helm. I then accessed the observability tools and worked on the following:

- Created a custom Grafana observability dashboard.
- Wrote PromQL queries to monitor application availability, request rate and latency.
- Explored application traces and service dependencies in Jaeger.
- Configured Grafana alert rules for service availability and high HTTP request latency.
- Configured metrics-to-traces correlation to navigate from metrics to corresponding traces.

## 📸 Project Evidence

Screenshots documenting the actual deployment, configuration, and validation of this project.

- [EKS Cluster](project-evidence/01-eks-cluster/)
- [Kubernetes Pods and Services](project-evidence/02-kubernetes/)
- [Application Frontend](project-evidence/03-application/)
- [Grafana Dashboards, Alerts and Trace Correlation](project-evidence/04-grafana/)
- [Jaeger Distributed Tracing](project-evidence/05-jaeger/)

## 📚 Implementation Documentation

Detailed documentation covering the project's implementation, configuration, deployment and validation.

[View Implementation Documentation](docs/)
