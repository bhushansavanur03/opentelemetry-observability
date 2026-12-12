# 9. Troubleshooting and Issues Faced

During this project, I faced a few issues while deploying the application and configuring the observability tools. I investigated these issues and worked on resolving them.

## 9.1 Application and Grafana Not Accessible

Initially, the Frontend Proxy and Grafana services were using the `ClusterIP` service type. Because of this, I could not access them directly from outside the Kubernetes cluster.

I changed both services to `NodePort` so that I could access them using my EC2 public IP and the NodePort numbers.

Even after changing the service type, the interfaces were not loading. I checked the EC2 security group's inbound rules and allowed the required traffic.

After updating the rules, I was able to access the Frontend Proxy and Grafana.

## 9.2 Port-Forwarding Issues

While accessing Grafana, Jaeger and the Frontend Proxy, I also faced some port-forwarding issues.

Sometimes the interfaces were accessible, but later they stopped responding.

I checked the service availability and port-forwarding process and restarted the required port-forwarding commands when needed.

This helped me understand that port forwarding depends on the running process and the correct service and port configuration.

## 9.3 Jaeger Configuration Issue

While working with Jaeger, I faced configuration errors in its ConfigMap.

Initially, I had YAML formatting issues. After correcting the formatting, I encountered errors related to unsupported configuration fields.

I checked the configuration, removed the unsupported fields and corrected the file.

I then updated the ConfigMap and restarted the Jaeger pod.

After the changes, the replacement Jaeger pod reached the Running state, and I was able to access the Jaeger interface.

## 9.4 Grafana Dashboard Issue

During the project, I faced an issue where my Grafana dashboard was lost after restarting or rolling out the Grafana deployment.

I later understood that the dashboard data was not being stored in persistent storage.

This taught me the importance of configuring persistent storage when dashboard data needs to be retained across pod restarts or redeployments.

## 9.5 Grafana Email Notification Issue

I also worked on configuring email notifications in Grafana using Gmail SMTP settings.

Initially, Grafana displayed an SMTP configuration error.

I worked on the SMTP settings using Gmail application credentials. However, I did not verify successful email delivery, so I have not considered email notifications fully validated.

## 9.6 What I Learned

By troubleshooting these issues, I learned:

- How Kubernetes `ClusterIP` and `NodePort` services work.
- Why AWS security group rules are important for external access.
- How to troubleshoot port-forwarding problems.
- How to identify and correct YAML configuration errors.
- How to update ConfigMaps and restart Kubernetes pods.
- Why persistent storage is important for Grafana dashboards.
- How Grafana SMTP configuration is used for email notifications.
