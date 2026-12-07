# R9700 ×4 Local Inference

[简体中文](README.md) · [Reports](reports/README.md) · [Hardware](hardware/README.md) · [Methodology](methodology/README.md)

Deployment recipes and benchmark data for a host with four AMD Radeon AI PRO R9700 32 GB cards. Each report records the GPU count used, the weight build, the serving configuration and the requests actually tested.

| Active GPUs | Model and engine | Short-input results | Report |
| --- | --- | --- | --- |
| 4 | Qwen3.8 Flash Next, Radiance vs Strata Q4 | Radiance at 217.0 tok/s single-stream decode and 1,094.1 tok/s aggregate at 16 clients | [English](reports/2026-11-08-r9700-radiance-vs-strata/README.md) · [中文](reports/2026-11-08-r9700-radiance-vs-strata/README.zh-CN.md) |
| 2 | Qwen4‑35B‑A3B IQ4R‑V4, Radiance TP2 | 237.8 tok/s single-stream decode and 954.5 tok/s aggregate at 8 clients | [English](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/README.md) · [中文](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/README.zh-CN.md) |
| 1 | Qwen4‑35B‑A3B IQ4R‑V4, Radiance TP1 | 180.4 tok/s single-stream decode and 656.0 tok/s aggregate at 8 clients | [English](reports/2026-12-07-r9700-radiance-tp1/README.md) · [中文](reports/2026-12-07-r9700-radiance-tp1/README.zh-CN.md) |

The one- and two-GPU runs share one Qwen4 weight file and 19 matched prompts. The four-GPU report uses Qwen3.8 and compares two engine and quantization combinations. See the individual reports for measurement conditions.
