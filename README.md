# R9700 ×4 本地推理部署

[English](README.en.md) · [全部报告](reports/README.md) · [硬件档案](hardware/README.md) · [测试方法](methodology/README.md)

记录一台配备四张 AMD Radeon AI PRO R9700 32 GB 的主机如何运行本地大模型。每篇报告标明实际使用的卡数、引擎、权重、上下文和并发设置，附可公开分享的配置与实测数据。

| 使用显卡 | 模型与方案 | 实测要点 | 报告 |
| --- | --- | --- | --- |
| 4 张 | Qwen3.8 Flash Next，Radiance 对比 Strata Q4 | Radiance 短输入单路 217.0 tok/s，16 路总吞吐 1,094.1 tok/s | [中文](reports/2026-11-08-r9700-radiance-vs-strata/README.zh-CN.md) · [English](reports/2026-11-08-r9700-radiance-vs-strata/README.md) |
| 2 张 | Qwen4‑35B‑A3B IQ4R‑V4，Radiance TP2 | 短输入单路 237.8 tok/s，8 路总吞吐 954.5 tok/s | [中文](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/README.zh-CN.md) · [English](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/README.md) |
| 1 张 | Qwen4‑35B‑A3B IQ4R‑V4，Radiance TP1 | 短输入单路 180.4 tok/s，8 路总吞吐 656.0 tok/s | [中文](reports/2026-12-07-r9700-radiance-tp1/README.zh-CN.md) · [English](reports/2026-12-07-r9700-radiance-tp1/README.md) |

单卡与双卡使用同一份 Qwen4 权重，有 19 条同题请求可对照。四卡报告用 Qwen3.8 评估两套不同的引擎和量化，测试条件见报告。
