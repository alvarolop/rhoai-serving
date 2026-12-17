# Load Testing for Predictive Models

Test HPA autoscaling with k6 load tests.

## Quick Start

```bash
# From repo root
./testing/02-load-predictive/run-k6.sh

# Monitor scaling
watch -n 2 'oc get hpa,pods -n model-distilbert'
```

## Custom Model

```bash
MODEL=my-model NAMESPACE=my-namespace ./testing/02-load-predictive/run-k6.sh
```

## Requirements

- `podman` or `docker` installed
- OpenShift cluster access (`oc` configured)
- Model deployed with route

## Scaling

**HPA** (CPU-based): 25 VUs for 3 minutes, targets 70% CPU

## Legacy Scripts

- `run-k6-container-hpa.sh` - Old separate script
- `run-k6-job-*.sh` - Run as OpenShift Job
- `test-k6-*.sh` - Local k6 (requires install)
- `test-vegeta.sh` - Alternative tool
