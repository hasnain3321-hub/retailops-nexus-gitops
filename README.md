# RetailOps Nexus GitOps

Retail Service Monitoring and Automated Recovery.

## Infrastructure

- Kubernetes and Minikube
- Reusable Helm charts
- Argo CD ApplicationSets
- Git files generator
- Automated synchronization
- GitOps self-healing
- Non-root containers
- Startup, readiness and liveness probes

## Managed Applications

- retailops-pos
- retailops-billing
- retailops-inventory
- retailops-dashboard

## Verified Results

- Four RetailOps applications Synced and Healthy.
- Billing failure detection: PASS.
- Automatic recovery: PASS.
- Injection to observed recovery: 29.06 seconds.
- Detection to recovery: 27.65 seconds.
- POS and Inventory healthy during observed samples.
- Jenkins CI validation: SUCCESS.

## Troubleshooting

Initial liveness probe failures were resolved
through startup probes, CPU limit adjustments
and longer probe timeouts using GitOps.

## Application Repository

https://github.com/hasnain3321-hub/retailops-nexus

## Limitations

Local educational prototype using simulated
retail services and locally loaded Docker images.
Recovery results represent one local experiment.
Production readiness is not claimed.

## Author

Syed Muhammad Hasnain Abbas Naqvi
