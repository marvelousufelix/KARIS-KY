# EKS autoscaling baseline

This is a starting point for the stateless Python backend on EKS with Karpenter.
It is not a production-ready cluster bootstrap: the repository does not publish
a backend image or define the AWS account, region, EKS cluster, IAM roles, or
subnets. Fill in those environment-specific values before applying it.

## Prerequisites

- EKS with at least three worker-eligible Availability Zones and the
  Kubernetes Metrics Server installed.
- Karpenter v1 controller and CRDs installed with its controller permissions,
  interruption handling, and an `EC2NodeRole` trust/policy setup.
- VPA recommender and admission components installed. VPA is in `Off` mode so
  it recommends right-sized resources without competing with HPA's CPU target
  or evicting live pods. Review recommendations before updating requests.
- Three or more baseline on-demand worker nodes spread across three AZs (for
  example, an EKS managed node group). Keep enough spare allocatable CPU and
  memory on this baseline to absorb the first burst; a newly launched EC2 node
  is not guaranteed to be ready within two minutes.
- Private subnets in all intended AZs and security groups tagged
  `karpenter.sh/discovery: <cluster-name>`. Replace the `karis-ky-eks` selector
  and `KarisKyKarpenterNodeRole` in `aws/karpenter.yaml` with the actual cluster
  discovery tag and Karpenter node IAM role.
- A published, immutable backend image. Replace `karis-ky-backend:latest` in
  `base/backend.yaml` with the registry URI and digest/tag produced by your
  build pipeline.

The backend binds to `0.0.0.0:8000` by default and supports `HOST` and `PORT`
overrides. Its handler uses a threaded HTTP server so concurrent I/O-bound
requests do not queue behind a single request.

## Apply

Install the prerequisites above, then apply Karpenter capacity resources and
the app:

```sh
kubectl apply -f deploy/k8s/aws/karpenter.yaml
kubectl apply -k deploy/k8s/base
```

The NodePool can provision burst capacity from current-generation compute,
general-purpose, or memory-optimized instances, using Spot or On-Demand. Karpenter
consolidates underutilized nodes after two minutes and limits voluntary
disruptions to 10% at a time. Pod topology spread requires the backend replicas
to distribute evenly by AZ; with fewer than three eligible AZs, scheduling may
remain pending rather than silently losing the requested fault isolation.

HPA starts at three replicas, targets 60% CPU, and can add up to four pods or
100% per 30 seconds. Scale-down is stabilized for five minutes and limited to
25% per minute. The PDB keeps two pods available during voluntary disruptions.
These settings are initial guardrails, not tuned values; update them from load
test and VPA data.

## Validate service objectives

Autoscaling configuration alone cannot guarantee either a 30% cost reduction,
sub-two-minute scale-up, or a latency objective. Establish the current
cost-per-request and p95/p99 latency baseline, then load-test representative
spikes while observing HPA decisions, pending-pod time, Karpenter launch/ready
time, and backend latency. Use reserved baseline capacity to meet the
sub-two-minute objective; Karpenter node launches can take longer. Compare
equivalent traffic and availability periods in AWS Cost and Usage Reports
before claiming the 30% savings target. Alert on latency/error SLOs and on
HPA-at-max or unschedulable pods.

The HPA CPU metric requires Metrics Server. If CPU is not predictive of this
workload, add a properly instrumented external/custom metric before using it as
the scaling signal. The VPA remains recommendation-only because HPA scales on
CPU utilization; enabling automatic CPU request changes can change HPA behavior.
