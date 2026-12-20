# FreeholdLabs

**Production-grade local AI infrastructure for NVIDIA DGX Spark (GB10) & Apple Silicon.**

Upstream model releases get you to `http://localhost:8888`. We build and open-source the missing operational layer that makes private on-premise AI fast, predictable, and safe to run every day — multi-turn KV prefix caching, Open WebUI tuning, memory/thermal guardrails, and verified benchmarks.

- **Hugging Face:** [huggingface.co/FreeholdLabs](https://huggingface.co/FreeholdLabs)
- **Interactive Tool:** [DGX Spark KV-Cache & Memory Fit Calculator (HF Space)](https://huggingface.co/spaces/FreeholdLabs/dgx-spark-kv-calculator)

### Open-Source Releases

| Project | Focus | Status |
|---|---|---|
| [`spark-1s-cache-kit`](https://github.com/FreeholdLabs/spark-1s-cache-kit) | Cut 150K-token Open WebUI waits from 64 s → 1.3 s (99%+ KV cache hits) + `earlyoom`-safe HF downloader | **Live (v1.0.0)** |
| `spark-hardening` | Tailscale/LAN lockdown, Docker egress rules & `memguard` audit scripts for private AI appliances | Planned |
| `spark-debate-openwebui` | Local & hybrid multi-model "Debate & Decide" synthesis pipe for Open WebUI | Planned |
| `spark-eval-card` | One-command licence check, HF LFS SHA-256 verifier & reproducible Spark benchmark card generator | Planned |

---
*Need a locked-down private AI cluster or custom Open WebUI stack deployed for your business? Open an issue or reach out via [FreeholdLabs](https://github.com/FreeholdLabs).*
