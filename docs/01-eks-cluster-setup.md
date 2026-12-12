# 1. Creating the Amazon EKS Cluster

## 1.1 Cluster Creation

I started by setting up an Amazon Elastic Kubernetes Service (Amazon EKS) cluster to provide the Kubernetes environment required to deploy and run the OpenTelemetry Demo application.

I created the EKS cluster with the following details:

| Configuration | Value |
|---|---|
| Cluster Name | `otel-demo` |
| AWS Region | `us-east-1` |
| AWS Service | Amazon EKS |

## 1.2 Verifying the Cluster

After creating the cluster, I used the AWS CLI to verify that it was registered in my AWS account.

**Command:**

```bash
aws eks list-clusters
```

The command returned the cluster name:

```text
otel-demo
```

To verify the cluster's AWS region, I ran:

```bash
aws eks describe-cluster \
  --name otel-demo \
  --query "cluster.arn" \
  --output text
```

The command returned the cluster ARN:

```text
arn:aws:eks:us-east-1:723161922436:cluster/otel-demo
```

From the ARN, I confirmed that the cluster was created in the `us-east-1` region.

# 1. EKS Cluster Setup

I created an Amazon EKS cluster named `otel-demo` in the AWS `us-east-1` region to host my OpenTelemetry Demo application.

Once the cluster became active, I used my EC2 instance to connect to the EKS cluster and manage the Kubernetes resources.

I then proceeded with deploying the OpenTelemetry Demo using Helm.
