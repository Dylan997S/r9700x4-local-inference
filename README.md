# R9700 本地部署 Qwen4

[English](README.en.md) · [全部报告](reports/README.md) · [硬件档案](hardware/README.md) · [测试方法](methodology/README.md)

R9700 的推荐方案是 **Radiance 2.6.0 + Qwen4‑35B‑A3B IQ4R‑V4**。单卡与双卡使用同一份权重，均配置 262,144 token 单请求上下文、8 个请求槽和 INT8 KV。

## 单卡还是双卡

| 部署 | 适用场景 | 短输入单路 decode | 短输入 8 路总吞吐 | 配置与数据 |
| --- | --- | ---: | ---: | --- |
| **1 张 R9700 · TP1** | 日常本地推理，优先用一张卡 | 180.4 tok/s | 656.0 tok/s | [部署配方](reports/2026-12-07-r9700-radiance-tp1/deploy/README.md) · [实测报告](reports/2026-12-07-r9700-radiance-tp1/README.zh-CN.md) |
| **2 张 R9700 · TP2** | 多 Agent 并发、频繁处理长上下文 | 237.8 tok/s | 954.5 tok/s | [部署配方](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/deploy/README.md) · [实测报告](reports/2026-12-07-r9700-qwen4-35b-a3b-iq4r-v4-tp2/README.zh-CN.md) |

![Qwen4 单卡 TP1 与双卡 TP2 的短输入吞吐、近 256K 首字延迟及 prefill 对比，另列单卡 BetterBench 调优成绩](assets/r9700-qwen4-tp1-tp2-speed.png)

- **长上下文**｜单路 260,120 token 输入的首字延迟从 TP1 的 **29.12 秒**降至 TP2 的 **21.56 秒**。TP2 还在一批同长度的八路请求中完成 **8/8**，整批耗时 **186.36 秒**。
- **单卡调优**｜自适应 DFlash2（上限 7）在 BetterBench Quick 混合题库上达到 **261.3 tok/s** 单路平均 decode。表中的部署速度使用固定 3 和同一批短写作题。

## 质量检查

发布方测得 IQ4R‑V4 与 BF16 的首选 token 一致率为 **95.12%**。本地 TP2 在单路和八路下各通过 **12/12** 道合成 Agent 维护题，另在一次近 256K 检索中找回 **4/4** 条记录。TP1 完成三档思考和一次工具调用回传检查。[模型卡](https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iqr-v4/blob/0eb178de4c0a6861f9889d183778761b321fdac6/README.md)

![Qwen4 IQ4R-V4 的 BF16 首选 token 一致率、本机 TP2 Agent 与检索成绩、TP1 功能检查](assets/r9700-qwen4-tp1-tp2-quality.png)
