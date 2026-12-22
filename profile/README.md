# FreeholdLabs

**Production-grade local AI infrastructure for NVIDIA DGX Spark (GB10) & Apple Silicon.**

Upstream model releases get you to `http://localhost:8888`. We build and open-source the missing operational layer that makes private on-premise AI fast, predictable, and safe to run every day — serving-pathology forensics, multi-turn KV prefix caching, Open WebUI tuning, memory/thermal guardrails, and verified hardware benchmarks.

- **Hugging Face:** [huggingface.co/FreeholdLabs](https://huggingface.co/FreeholdLabs)
- **Interactive Tools:**
  - [Served Model Biopsy Leaderboard & Comparator (HF Space)](https://huggingface.co/spaces/FreeholdLabs/model-biopsy-leaderboard)
  - [DGX Spark KV-Cache & Memory Fit Calculator (HF Space)](https://huggingface.co/spaces/FreeholdLabs/dgx-spark-kv-calculator)
- **Public Datasets:**
  - [Served Model Biopsies — Live Endpoint Receipts (HF Dataset)](https://huggingface.co/datasets/FreeholdLabs/served-model-biopsies)

### Open-Source Releases

| Project | Focus | Status |
|---|---|---|
| [`served-model-biopsy`](https://github.com/FreeholdLabs/served-model-biopsy) | Zero-dependency forensic CLI auditing live OpenAI endpoints across `<think>` loops, cold-vs-warm KV drift, concurrency bleed, JSON/tool survival & false refusals | **Live (v1.0.0)** |
| [`spark-1s-cache-kit`](https://github.com/FreeholdLabs/spark-1s-cache-kit) | Cut 150K-token Open WebUI waits from 64 s → 1.3 s (99%+ KV cache hits) + `earlyoom`-safe HF downloader | **Live (v1.0.0)** |
| `spark-hardening` | Tailscale/LAN lockdown, Docker egress rules & `memguard` audit scripts for private AI appliances | Planned |
| `spark-debate-openwebui` | Local & hybrid multi-model "Debate & Decide" synthesis pipe for Open WebUI | Planned |

---
*Need a locked-down private AI cluster or custom Open WebUI stack deployed for your business? Open an issue or reach out via [FreeholdLabs](https://github.com/FreeholdLabs).*
