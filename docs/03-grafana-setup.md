# 3. Exposing and Accessing Application Services

## 3.1 Changing ClusterIP to NodePort

Initially, both Grafana and Frontend Proxy were deployed with the Kubernetes service type `ClusterIP`. This allowed access only from within the Kubernetes cluster.

To access these services externally, I changed their service types from `ClusterIP` to `NodePort`.

After the changes, the services were exposed through the following ports:

| Service | Service Type | NodePort |
|---|---|---:|
| Frontend Proxy | NodePort | 32613 |
| Grafana | NodePort | 32048 |

## 3.2 Troubleshooting EC2 Security Group Access

After changing the services to NodePort, I initially tried accessing them using my EC2 instance's public IP address and the respective NodePort numbers. However, the interfaces were not loading.

I investigated the issue and checked the inbound rules of the EC2 instance's security group.

I found that the required NodePort traffic was not allowed through the security group. I added inbound rules to allow access to the application and Grafana ports.

After updating the security group rules, I tried accessing the services again through the EC2 public IP address. Both interfaces became accessible.

This helped me understand that exposing a Kubernetes service through NodePort alone is not sufficient. The required network traffic must also be permitted by the AWS security group.

## 3.3 Port Forwarding and Connectivity Issues

During the project, I also used `kubectl port-forward` to access services such as the frontend application, Grafana, Prometheus and Jaeger from my EC2 instance.

I faced intermittent connectivity issues during port forwarding. At different stages, the application and Grafana interfaces became inaccessible even after they had worked successfully.

I had to investigate the port-forwarding process, service availability and connectivity before restoring access.

These issues helped me understand the difference between Kubernetes service exposure, port forwarding and AWS security group access.

## 3.4 Configuring Prometheus as a Data Source

After accessing Grafana, I configured Prometheus as a data source to retrieve application metrics from the Kubernetes environment.

I opened Grafana's Data Sources settings, selected Prometheus and configured its internal Kubernetes service URL:

```text
http://prometheus.default.svc.cluster.local:9090
```

I used the Kubernetes internal DNS name because Prometheus was running as a ClusterIP service inside the cluster.

After configuring the connection, I tested the data source to verify that Grafana could communicate with Prometheus.

Once the connection was successful, I used Prometheus as the primary metrics source for creating Grafana dashboards and monitoring application performance.
