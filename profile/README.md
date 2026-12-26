# FreeholdLabs

**Production-grade local AI infrastructure for NVIDIA DGX Spark (GB10) & Apple Silicon.**

Upstream model releases get you to `http://localhost:8888`. We build and open-source the operational layer that makes private on-premise AI fast, deterministic, and safe to run every day — serving-pathology forensics, multi-stream SSE jitter oscilloscopes, live KV prefix-cache inspection, MCP quota/privacy connectors, zero-cloud container hardening, and verified hardware benchmarks.

- **Architecture & Advisory:** [freeholdlabs.org](https://freeholdlabs.org) · [freeholdlabs.org/advisory](https://freeholdlabs.org/advisory)
- **Hugging Face:** [huggingface.co/FreeholdLabs](https://huggingface.co/FreeholdLabs)
- **Interactive `< 300 ms` Browser Instruments (7 Static HF Spaces):**
  - [Served Model Biopsy Leaderboard & Comparator](https://huggingface.co/spaces/FreeholdLabs/model-biopsy-leaderboard)
  - [Token Smoothness & Prefill-Bomb Oscilloscope](https://huggingface.co/spaces/FreeholdLabs/token-smoothness-scope)
  - [DGX Spark KV-Cache & Memory Fit Calculator](https://huggingface.co/spaces/FreeholdLabs/dgx-spark-kv-calculator)
  - [KV Prefix-Cache Diff Inspector](https://huggingface.co/spaces/FreeholdLabs/kv-cache-diff-inspector)
  - [Air-Gap MCP 3-Lane PII Vault Demo](https://huggingface.co/spaces/FreeholdLabs/pii-vault-demo)
  - [Abliteration Tax Stock-vs-DERISKED Comparator](https://huggingface.co/spaces/FreeholdLabs/abliteration-tax-leaderboard)
  - [60-Second Sovereign Stack Builder](https://huggingface.co/spaces/FreeholdLabs/freehold-stack-builder)
- **Public Datasets:**
  - [Served Model Biopsies — Live Endpoint Receipts (HF Dataset)](https://huggingface.co/datasets/FreeholdLabs/served-model-biopsies)

### Open-Source Releases (12 MIT-Licensed Suites)

| Project | Focus | Status |
|---|---|---|
| [`spark-1s-cache-kit`](https://github.com/FreeholdLabs/spark-1s-cache-kit) | Cut 150K-token Open WebUI waits from 64 s → 1.3 s (99%+ KV cache hits) + `earlyoom`-safe HF downloader | **Live (v1.0.1)** |
| [`served-model-biopsy`](https://github.com/FreeholdLabs/served-model-biopsy) | Zero-dependency forensic CLI auditing live OpenAI endpoints across `<think>` loops, cold-vs-warm KV drift, concurrency bleed, JSON/tool survival & false refusals | **Live (v1.0.1)** |
| [`stream-jitter-scope`](https://github.com/FreeholdLabs/stream-jitter-scope) | Zero-dependency SSE multi-stream inter-token jitter, mid-decode prefill-bomb stall & real-time voice-cadence oscilloscope | **Live (v1.0.0)** |
| [`prompt-cache-xray`](https://github.com/FreeholdLabs/prompt-cache-xray) | Pure Python stdlib proxy + dark-lab paged-attention block ruler & Turn `N-1` vs `N` UTF-8 byte waterfall pinpointing exact KV prefix-cache busts | **Live (v1.0.0)** |
| [`spark-preflight`](https://github.com/FreeholdLabs/spark-preflight) | 15-second preflight auditor catching all 7 GB10 silent killers (CX7 13–16 Gbps bug, MTU/RDMA, NCCL TCP fallback, `kho=off`, stuck clocks, PTX JIT & UMA starvation) | **Live (v1.0.0)** |
| [`local-offload-mcp`](https://github.com/FreeholdLabs/local-offload-mcp) | Cache-safe MCP server offloading noisy git/log/symbol/test/UI prep to local Metal/CUDA with inline SEP-1865 Quota Shield HUD | **Live (v1.0.0)** |
| [`airgap-mcp-bridge`](https://github.com/FreeholdLabs/airgap-mcp-bridge) | Streamable HTTP + stdio MCP proxy with HMAC session pseudonymisation (NHS/NI/Postcode/IBAN/PII), stream rehydration & 3-lane SEP-1865 Vault HUD | **Live (v1.0.0)** |
| [`sealed-agent-hub`](https://github.com/FreeholdLabs/sealed-agent-hub) | Mount-free zero-trust multi-agent VM appliance with 3-door `nftables` egress lockdown, host key forwarder & Seen-First provenance web gateway | **Live (v0.1.0-alpha)** |
| [`abliteration-tax-bench`](https://github.com/FreeholdLabs/abliteration-tax-bench) | Paired Stock vs. Uncensored / `DERISKED` live serving biopsies quantifying CoT exit, JSON/tool decay & logic-trap retention against refusal reduction | **Live (v1.0.0)** |
| [`sovereign-lockdown-kit`](https://github.com/FreeholdLabs/sovereign-lockdown-kit) | Reversible Docker `DOCKER-USER` UFW-bypass lockdown, KV radix side-channel check, Trojan-Source MCP config scanner & Zero-Cloud Proof Report | **Live (v1.0.0)** |
| [`lan-mesh-router`](https://github.com/FreeholdLabs/lan-mesh-router) | Native Python OpenAI-compatible router for mixed CUDA `sm_121` + Apple Silicon Metal with KV-prefix session affinity & 98 °C thermal/lease failover | **Live (v1.0.0)** |
| [`local-ai-quickstack`](https://github.com/FreeholdLabs/local-ai-quickstack) | `< 300 ms` interactive stack builder & 60-second compiler enforcing Commercial-Clean MIT/Apache-2.0 licence filtering & live UMA headroom floors | **Live (v1.0.0)** |

---
*Private air-gap attestation, custom MCP PII vault connectors, or sovereign enclave deployment: [freeholdlabs.org/advisory](https://freeholdlabs.org/advisory) · `advisory@freeholdlabs.org` (4-field zero-tracker scoping brief; optional PGP key available).*
