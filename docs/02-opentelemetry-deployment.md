# 2. OpenTelemetry Demo Deployment

After setting up the EKS cluster, I added the official OpenTelemetry Helm repository and updated the chart information.

```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

I then deployed the OpenTelemetry Demo using Helm:

```bash
helm upgrade --install my-otel-demo open-telemetry/opentelemetry-demo
```

I deployed the application in the `default` namespace. Helm installed the demo application along with its supporting microservices and observability components.

## Deployment Verification

After deployment, I checked the Kubernetes pods using `kubectl get pods -n default`.

I verified that the application microservices and observability components, including Grafana, Jaeger, Prometheus and the OpenTelemetry Collector, were running successfully.

This confirmed that the OpenTelemetry Demo deployment was operational.

## 3. Accessing Application and Observability Services

After deploying the OpenTelemetry Demo, I checked the Kubernetes services to understand how the application and observability components were exposed.

I found that the frontend proxy and Grafana were configured with NodePort services, while Prometheus, Jaeger and the OpenTelemetry Collector were exposed internally through ClusterIP services.

To access the application and observability interfaces from outside the cluster, I used Kubernetes port forwarding from my EC2 instance.

I used the following service ports:

| Component | Service Port | Access Method |
|---|---:|---|
| Frontend Proxy | 8080 | NodePort / Port Forwarding |
| Grafana | 80 | NodePort / Port Forwarding |
| Prometheus | 9090 | Port Forwarding |
| Jaeger | 16686 | Port Forwarding |

This allowed me to access the application frontend and observability tools through a web browser while keeping the internal services within the Kubernetes cluster.
