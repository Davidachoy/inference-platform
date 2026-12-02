# inference-platform — Design Doc (v1)

Self-hosted LLM inference platform on EKS with vLLM, Karpenter autoscaling and cost-per-token observability.

## Problem

**Who:** A startup building a support chatbot for hospitals that currently uses the OpenAI API to process queries.

**Why not use the API:** Hospitals need to keep sensitive data inside their own infrastructure, and token costs grow as usage grows.

**What makes it hard:** A 70B model weighs about 140 GB (70B params × 2 bytes in FP16), and an H100 GPU has 80 GB of memory, so the model must be split across multiple GPUs to run. On top of that, each GPU costs several dollars per hour, even when there is no traffic.

**Success means:** TTFT under 2 seconds, GPUs that shut down automatically when there is no demand, and a measured cost per 1M tokens to compare against the OpenAI API and decide when self-hosting is worth it.

## Architecture

```mermaid
flowchart LR
    U[User / client app] -->|HTTPS request| ALB[AWS Application Load Balancer]
    I[Kubernetes Ingress] -. configures rules via AWS Load Balancer Controller .-> ALB
    ALB --> SVC[Kubernetes Service]
    SVC --> VLLM[vLLM pod<br/>7–8B model for v1]
    VLLM -->|Streaming tokens| U

    subgraph EKS[Amazon EKS cluster]
        I
        SVC
        VLLM
        K[Karpenter]
        GPU[EC2 GPU node]
        P[Prometheus]
        G[Grafana]
        A[Argo CD]
    end

    VLLM -->|runs on| GPU
    K -. creates a GPU node when a pod requesting a GPU is Pending .-> GPU
    P -->|scrapes /metrics| VLLM
    G -->|dashboards| P
    A -->|syncs manifests from Git| EKS
```

Request path: user → ALB → Kubernetes Service → vLLM pod → streaming response back to the user.

- **EKS:** AWS managed Kubernetes, where everything runs.
- **Ingress:** does not receive traffic itself; it defines the rules the AWS Load Balancer Controller uses to configure the ALB.
- **Service:** gives a stable address even when vLLM pods restart and change IP.
- **vLLM:** loads the model on the GPU and serves requests.
- **Karpenter:** does not create vLLM pods; it creates EC2 GPU nodes when a pod requesting `nvidia.com/gpu` cannot be scheduled. If no GPU node is available, the first request can hit a cold start of several minutes while the node boots and vLLM loads the model.
- **Prometheus / Grafana:** collect and visualize metrics.
- **Argo CD:** deploys everything from Git (GitOps).

## Metrics

The platform's goal is to serve self-hosted models with a fast experience, enough capacity for concurrent users, and transparent costs compared to an external API.

### 1. TTFT — Time To First Token
- **What:** time from when the server receives a request until the user receives the first token.
- **Why it matters:** hospital staff need fast answers; a high TTFT makes the system feel slow even if generation is fast afterwards.
- **Target:** TTFT < 2 s under a defined reference load.

### 2. ITL — Inter-Token Latency
- **What:** average time between one generated token and the next during a streaming response.
- **Why it matters:** low ITL makes answers appear smoothly, without awkward pauses.
- **Target:** average ITL < 50 ms (1 ÷ 0.05 s ≈ 20 tokens/s per sequence).

### 3. Tokens/s — Throughput
- **What:** total tokens the system generates per second across all concurrent requests.
- **Why it matters:** estimates how many concurrent users the infrastructure can serve before queues and latency grow. More users raise total throughput until the GPU saturates, but each user's TTFT goes up.
- **Target:** measure the max sustainable throughput of one GPU under a defined load test while keeping TTFT and ITL within targets.

### 4. Cost per 1M tokens
- **What:** infrastructure cost to generate 1M tokens = (GPU cost for the period ÷ tokens generated in that period) × 1,000,000. Example: US$4/h ÷ 3.6M tokens/h ≈ US$1.11 per 1M tokens.
- **Why it matters:** shows whether self-hosting is economically better than an external API.
- **Target:** calculate it and compare against the equivalent OpenAI API price, accounting for GPU cost, uptime and token volume.

### Collection and visualization
vLLM exposes inference metrics on a `/metrics` endpoint. Prometheus scrapes it periodically and Grafana shows dashboards for latency, throughput and resource utilization. This lets us observe the platform during load tests and check whether it meets its performance and cost targets.

## Out of scope for v1

v1 validates inference, observability and cost with one company, one model and one region. It does not include:

- Model training or fine-tuning.
- Multi-tenancy or isolation between customers.
- Multi-region deployment, disaster recovery or cross-region high availability.
- Complex enterprise auth (SSO, SAML, corporate OIDC, fine-grained RBAC).
- Real patient data; tests use synthetic or non-sensitive data.
- Production deployment of a 70B model split across GPUs. v1 demonstrates the flow with a 7–8B model on one GPU; the design must be able to evolve to 70B.
- Scale-to-zero without impact on the interactive experience. v1 measures the cold start and documents the cost vs. latency tradeoff.
- Per-customer billing, automated budgets or advanced chargeback.

## Open questions

1. **Cold start vs. cost:** keep one GPU always on to meet TTFT < 2 s, or let it shut down and accept that the first request takes minutes?
2. **Initial model:** is a 7–8B model good enough for hospital support? Evaluate before considering 70B.
3. **70B model:** weights take ~140 GB in FP16/BF16; are two 80 GB H100s enough once you add overhead and KV cache under real load? (The KV cache stores the attention keys/values of every token so they aren't recomputed; it grows with context length and concurrent users, and when it fills up vLLM must queue requests even if compute is free.)
4. **Pod scaling:** what scales vLLM replicas with demand — HPA, KEDA or manual during v1? Karpenter only handles nodes. KEDA can scale to zero and react to external signals like the request queue in Prometheus; HPA cannot scale to zero.
5. **Spot vs. on-demand:** spot is cheaper but interruptible. AWS gives a 2-minute warning, loading the model on a new node takes longer than that, so in-flight requests are lost. On-demand is pricier but predictable.
6. **Expected capacity:** how many concurrent users, tokens per request and requests per minute must the platform support for the test to count?
7. **Budget:** what is the monthly limit for GPUs, storage, network and EKS? It decides how long tests can run.
8. **Data and compliance:** what privacy, encryption, network and retention requirements apply before using sensitive data?
9. **Economic criterion:** which model and API price is the cost per 1M tokens compared against, and at what volume does self-hosting win?
