# Testing Guide

Comprehensive testing strategies for KServe model serving on OpenShift AI.

---

## Directory Structure

```
testing/
├── README.md                      # This file
├── CONTAINER.md                   # Containerized k6 testing guide
│
├── 01-functional/                 # Functional validation tests
│   ├── test-distilbert.sh        # Predictive (InferenceService)
│   └── test-generative.sh        # Generative (LLMInferenceService)
│
├── 02-load-predictive/            # Performance tests for predictive models
│   ├── k6-scripts/               # k6 JavaScript test scripts
│   ├── manifests/                # OpenShift Job manifests
│   └── run-k6-*.sh               # Test execution scripts
│
├── 03-load-generative/            # Performance tests for generative models (future)
│   └── (GuideLLM scripts - planned)
│
└── 04-guardrails/                 # NeMo Guardrails in the MaaS gateway
    └── test-guardrails.sh
```

## Table of Contents

1. [Functional Testing](#1-functional-testing) - Verify models respond correctly
2. [Performance Testing - Predictive Models](#2-performance-testing---predictive-models) - HPA autoscaling
3. [Performance Testing - Generative Models](#3-performance-testing---generative-models) - GuideLLM (future)

---

## 1. Functional Testing

**Goal**: Verify that deployed models respond to inference requests correctly and return valid predictions.

### 1.1 Predictive Models (InferenceService)

Test predictive models using KServe v2 inference protocol (e.g., DistilBERT, OpenVINO models):

```bash
./testing/01-functional/test-distilbert.sh
```

**What it does:**
- Sends a sample inference request via KServe v2 protocol
- Validates HTTP 200 response
- Displays the inference output (predictions/scores)
- Checks response time

**Example output:**
```json
{
  "model_name": "distilbert",
  "outputs": [
    {
      "name": "output",
      "shape": [1, 2],
      "data": [0.95, 0.05],
      "datatype": "FP32"
    }
  ]
}
```

**Custom model:**
```bash
MODEL=my-model NAMESPACE=my-namespace ./test-distilbert.sh
```

### 1.2 Generative Models (LLMInferenceService)

Test generative models using OpenAI-compatible API (e.g., vLLM-based LLMs):

```bash
./testing/01-functional/test-generative.sh <namespace> <llmis-name>

# Example: Test Qwen3-8B
./testing/01-functional/test-generative.sh model-qwen3 qwen3-8b
```

**What it does:**
- Sends chat completion request via OpenAI-compatible API
- Auto-detects model name from `spec.model.name`
- Validates response structure
- Displays generated text

**Arguments:**
1. `namespace` - Namespace containing the LLMInferenceService
2. `llmis-name` - LLMInferenceService metadata.name (chart `name`, not Helm release)
3. `openai-model-id` (optional) - Override model ID

**Note:** If only one LLMInferenceService exists in the namespace, the script auto-selects it.

---

## 2. Performance Testing - Predictive Models

**Goal**: Test HPA autoscaling under load for CPU/GPU predictive models.

### Load Testing Framework Comparison

| Framework | Best For | Complexity | Prometheus | Distributed |
|-----------|----------|------------|------------|-------------|
| **k6** ⭐ | HPA, production testing | Medium | ✓ Yes | Yes (paid) |
| **Vegeta** | Quick benchmarks, simple HPA tests | Low | ✗ No | No |
| **Locust** | Complex workflows, Python teams | High | ~ Plugin | ✓ Yes |

**Recommendation**: Use **k6** for HPA testing because:
- Native Prometheus export
- Flexible load patterns (ramping)
- High performance for GPU workload testing

**Official k6 Container Image**: [`docker.io/grafana/k6`](https://hub.docker.com/r/grafana/k6)

### Containerized k6 Testing (No Local Installation)

**Two approaches for running k6 without local installation:**

#### Option 1: Podman/Docker (Local Container)

Run k6 in a container with scripts mounted as volumes:

```bash
cd testing

# HPA test
./run-k6-container-hpa.sh

# Custom model
MODEL=my-model NAMESPACE=my-namespace ./run-k6-container-hpa.sh
```

**How it works:**
- Mounts `k6-scripts/` directory into container
- Passes environment variables (MODEL, ROUTE_URL, TOKEN)
- No local k6 installation needed
- Uses official `grafana/k6` image

#### Option 2: OpenShift Job (Cloud-Native)

Run k6 as a Kubernetes Job directly in OpenShift:

```bash
cd testing

# HPA test
./run-k6-job-hpa.sh

# Custom model
MODEL=my-model NAMESPACE=my-namespace ./run-k6-job-hpa.sh
```

**How it works:**
- Creates ConfigMap with k6 scripts (`manifests/configmap-k6-scripts.yaml`)
- Creates Secret with auth token
- Launches Job with `grafana/k6` image
- Follows job logs automatically
- Runs entirely in OpenShift (no local dependencies)

**OpenShift Best Practices Applied:**
- ✓ Non-root container (k6 runs as UID 12345)
- ✓ Read-only script volumes (`:ro`)
- ✓ Security context with dropped capabilities
- ✓ Resource limits (CPU: 1 core, Memory: 512Mi)
- ✓ Auto-cleanup with `ttlSecondsAfterFinished`
- ✓ Seccomp profile (RuntimeDefault)
- ✓ No privilege escalation

**Job Manifests:**
- `manifests/configmap-k6-scripts.yaml` - k6 test scripts
- `manifests/job-k6-hpa.yaml` - HPA test Job

### 2.1 HPA Testing (CPU-based Autoscaling)

**Scenario**: CPU-based predictive model with Kubernetes HPA (e.g., DistilBERT on CPU).

**How HPA works:**
1. k6 generates ramping load (0 → 50 virtual users)
2. CPU utilization increases (targets 80% of request)
3. HPA detects CPU > 80% → scales from 1 to 5 replicas
4. Load decreases → HPA scales down after cooldown (~5 min)

**Run HPA test (containerized - recommended):**
```bash
# Option 1: Run with podman/docker
./testing/02-load-predictive/run-k6-container-hpa.sh

# Option 2: Run as OpenShift Job
./testing/02-load-predictive/run-k6-job-hpa.sh

# Custom model
MODEL=my-model NAMESPACE=my-namespace ./testing/02-load-predictive/run-k6-container-hpa.sh
```

**Alternative: Local k6 installation (legacy)**
```bash
sudo dnf install -y k6
./testing/02-load-predictive/test-k6-hpa.sh  # Requires local k6 binary
```

**Monitor in another terminal:**
```bash
watch -n 2 'oc get hpa,pods -n model-distilbert'
```

**What to expect:**
- Initial: 1 pod, CPU 0-5%
- After 1-2 min: CPU > 80%, HPA triggers scale-up
- After 2-3 min: 2-5 pods running
- After load ends: Gradual scale-down over ~5 minutes

**Alternative: Vegeta (simpler, no Prometheus)**
```bash
# Quick benchmark with Vegeta
RATE=50/1s DURATION=180s ./testing/02-load-predictive/test-vegeta.sh
```

### Load Testing Tips

**CPU request sizing for HPA testing:**
- Too high (1 CPU): Hard to trigger 80% utilization
- Too low (10m): Every request triggers scaling (unstable)
- **Sweet spot**: 50-100m CPU request for demo/testing
- **Production**: Size based on actual model CPU usage

**Request rate guidelines:**
```bash
# Light load (warm-up)
RATE=10/1s DURATION=60s

# Medium load (trigger HPA)
RATE=50/1s DURATION=180s

# Heavy load (stress test)
RATE=100/1s DURATION=300s
```

**Monitoring commands:**
```bash
# HPA status
oc get hpa -n <namespace>
oc describe hpa <hpa-name> -n <namespace>

# Pod CPU usage (requires metrics-server)
oc adm top pods -n <namespace>

# Prometheus metrics from pod
oc exec -n <namespace> <pod> -c kserve-container -- curl -s localhost:8001/metrics
```

---

## 3. Performance Testing - Generative Models

**Status**: Future implementation (theory documented below)

### GuideLLM Overview

**GuideLLM** is a specialized benchmarking tool designed specifically for **Large Language Model (LLM)** inference workloads.

**GitHub**: https://github.com/neuralmagic/guidellm

**Key Features:**
- **LLM-specific metrics**: Tokens/second, time-to-first-token (TTFT), inter-token latency
- **OpenAI API compatible**: Works with vLLM, TGI, any OpenAI-compatible endpoint
- **Automated benchmarking**: Runs multiple scenarios with different concurrency levels
- **Request profiles**: Supports various input/output token distributions
- **Detailed reports**: JSON, CSV, and HTML output with visualizations

### Why GuideLLM for Generative Models?

| Metric | GuideLLM | k6/Vegeta |
|--------|----------|-----------|
| **Tokens/second** | ✓ Native | ✗ Manual calculation |
| **TTFT** | ✓ Native | ✗ Not measured |
| **Inter-token latency** | ✓ Native | ✗ Not measured |
| **Request latency** | ✓ Yes | ✓ Yes |
| **Streaming support** | ✓ Yes | ~ Partial |
| **LLM-aware scenarios** | ✓ Built-in | ✗ Manual |

**Why NOT GuideLLM for predictive models:**
- ❌ Designed for text generation (tokens), not classification/embeddings
- ❌ Expects OpenAI chat/completions API, not KServe v2 protocol
- ❌ Metrics (TTFT, tokens/s) don't apply to predictive workloads

### GuideLLM Use Cases (Future)

1. **Generative model serving** (`serving.type: generative`)
   - vLLM-based LLMInferenceService
   - OpenAI-compatible endpoints
   - Chat completions and text generation

2. **Router testing** (llm-d integration)
   - Multi-replica routing
   - Load balancing strategies
   - Request scheduling

### Future Implementation Plan

When we implement generative model testing with GuideLLM:

```bash
# Install GuideLLM
pip install guidellm

# Run benchmark against vLLM model
./testing/03-load-generative/test-guidellm.sh \
  --model qwen3-8b \
  --namespace model-qwen3 \
  --max-concurrency 50 \
  --duration 300
```

**GuideLLM will measure:**
- Output token throughput (tokens/second)
- Time to first token (TTFT)
- End-to-end latency
- Request success rate

**Target metrics for generative models:**
- **TTFT**: < 500ms (good UX for chat)
- **Throughput**: > 1000 tokens/s (per GPU)
- **P95 latency**: < 2s for short prompts

---

## Summary

| Test Type | Tool | Target | Metrics |
|-----------|------|--------|---------|
| **Functional - Predictive** | curl/bash | InferenceService | Response correctness |
| **Functional - Generative** | curl/bash | LLMInferenceService | OpenAI API compatibility |
| **Performance - HPA** | k6 | CPU models | CPU %, replica count |
| **Performance - Generative** | GuideLLM | vLLM models | Tokens/s, TTFT, latency |

**Quick Start:**
1. Functional test (predictive): `./testing/01-functional/test-distilbert.sh`
2. Functional test (generative): `./testing/01-functional/test-generative.sh <namespace> <llmis-name>`
3. Performance test (HPA): `./testing/02-load-predictive/run-k6-container-hpa.sh`
4. Performance test (generative): (Coming soon - see `testing/03-load-generative/`)
