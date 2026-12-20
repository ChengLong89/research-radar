# Research Radar

A weekly, automatically generated digest of public research and releases on:

- Agent fine-tuning (SFT, RL / GRPO, trajectory synthesis, distillation)
- Tool-calling and multi-step agent reliability
- Quantization and efficient inference for agents
- Enterprise / ERP agent benchmarks (ERP-Bench, τ²-bench, BFCL, EnterpriseBench, …)
- Releases of key open-source training and inference frameworks

**Read it as a website: https://chenglong89.github.io/research-radar/**

All content is drawn from public sources only (arXiv, Hugging Face, lab blogs, GitHub releases).

## Layout

| Path | Purpose |
|---|---|
| `digests/YYYY-MM-DD.md` | Weekly digest |
| `competitors/YYYY-MM-DD.md` | Bi-weekly roundup of public enterprise/ERP AI product announcements |
| `config/topics.yaml` | Topics, keywords, sources and relevance criteria — edit to steer the digest |
| `state/seen_papers.json` | Items already covered, used to avoid repeats |
| `PROMPT.md` | Instructions each scheduled run follows |

## Index

<!-- INDEX:START -->
- [2026-12-20](digests/2026-12-20.md) — EvoSynth 按“能力诊断”自进化地合成工具调用数据：Qwen3-8B 在 MCP-Atlas 上从 14.6% 提到 48.9%，全程无需真实执行工具
- [2026-12-13](digests/2026-12-13.md) — 微软 OPHD 离策略“后见蒸馏”：Qwen3-8B 在 τ²-bench 工具调用上比 GRPO 高 8.5 个点，步时仅多约 15%
- [2026-12-06](digests/2026-12-06.md) — ReAgent 用开源教师 + QLoRA 闭环修复工具调用智能体：τ²-bench 上 32B 开放模型从 14.5% 升到 60.0%，逼近 GPT-4.1
- [2026-11-29](digests/2026-11-29.md) — CARE-OPD 让长程智能体的在线蒸馏省一半算力：SWE-bench Verified 达 59.5%，训练时长与环境交互各减约 45%
- [2026-11-22](digests/2026-11-22.md) — 多轮在线蒸馏要挑“对得上”的成功轨迹：按动作序列对齐选参考，τ³-bench 航空域 Pass^4 提升约 12 个点
- [2026-11-15](digests/2026-11-15.md) — τ²-bench 上 LLM 评审与原生打分仅 56% 一致，无模型的“提交边界”检查抓住全部 11 次越权写入
- [2026-11-08](digests/2026-11-08.md) — ToolSpace 从真实 MCP 调用轨迹反推工具环境，Qwen3.6-35B-A3B 七项长程工具基准均值从 23.0 提到 43.2
- [2026-11-01](digests/2026-11-01.md) — Trajectory2Gym：只用“决策有据”的合成交互做 SFT，Qwen3 在 τ/τ²/BFCL 三基准均值提升 17–30 个点
- [2026-10-25](digests/2026-10-25.md) — StaGPO 直面“话说不全”的真实用户：按对话状态分组做步级信用分配，τ²-bench 与 ToolWOZ 上优于 GRPO
- [2026-10-18](digests/2026-10-18.md) — SpecAgent 让弱模型起草、强模型整段校验，τ²-bench 上近乎无损地把耗时减半
- [2026-10-11](digests/2026-10-11.md) — SAP Labs 用“仿真合成”造企业数据训练智能体，τ²-bench 航空域收益明显
<!-- INDEX:END -->
