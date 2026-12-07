# Run Qwen4 locally on one or two R9700s

[简体中文](README.md) · [All reports](reports/README.md) · [Hardware](hardware/README.md) · [Methodology](methodology/README.md)

Our R9700 recommendation is **Radiance 2.6.0 with Qwen4‑35B‑A3B IQ4R‑V4**. Both deployments serve the same weight file with a 262,144-token per-request context limit, eight request slots, and INT8 KV.

## Choose a deployment

| Deployment | Best fit | Short-prompt single-stream decode | Short-prompt total at 8 clients | Recipe and data |
| --- | --- | ---: | ---: | --- |
| **1 R9700 · TP1** | Everyday local inference on one card | 180.4 tok/s | 656.0 tok/s | [Deployment recipe](reports/2026-12-07-r9700-radiance-tp1/deploy/README.md) · [Benchmark](reports/2026-12-07-r9700-radiance-tp1/README.md) |
| **2 R9700s · TP2** | Concurrent agents and frequent long-context requests | 237.8 tok/s | 954.5 tok/s | [Deployment recipe](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/deploy/README.md) · [Benchmark](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/README.md) |

![Qwen4 on one and two R9700s, with short-prompt throughput, near-256K prefill and time to first token, plus a separate one-GPU BetterBench result](assets/r9700-qwen4-tp1-tp2-speed.png)

- **Long prompts** — time to first token on a single 260,120-token request fell from **29.12 s** on TP1 to **21.56 s** on TP2. TP2 also completed **8/8** requests in one batch at the same length in **186.36 s**.
- **One-card tuning** — adaptive DFlash2 with a maximum of 7 reached a mean single-stream decode rate of **261.3 tok/s** on the BetterBench Quick mixed workload. The deployment rows use a fixed draft depth of 3 and the same short writing prompts.

## Quality checks

The weight publisher measured **95.12%** top-1 token agreement with BF16 for IQ4R‑V4. Locally, TP2 passed **12/12** synthetic maintenance tasks at both one and eight clients and recovered **4/4** records in one near-256K retrieval test. TP1 passed checks for three reasoning modes and a tool-call round trip. [Model card](https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iqr-v4/blob/0eb178de4c0a6861f9889d183778761b321fdac6/README.md)

![Qwen4 IQ4R-V4 publisher token agreement, local TP2 agent and retrieval results, and TP1 functional checks](assets/r9700-qwen4-tp1-tp2-quality.png)
