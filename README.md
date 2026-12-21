# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-10-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--21-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-21):** Google DeepMind shipped two new frontier models in one window — [Gemini Decision 2](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/) joins [decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) with 30B+ decisions already scored in production, and [Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/) is a dedicated cyber-defense model reinforcing [agent security](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn). Anthropic's own [AI R&D Risk Update](https://www.anthropic.com/dec-2026-aird-risk-update) discloses crossing its "Automated R&D in key domains" safety threshold, now EVIDENCE on [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery). vLLM extended [multi-node disaggregated inference to AMD MI355X](https://blog.vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) for Kimi K3.1 Pro, reinforcing [prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture). An academic paper, [ESPA](https://arxiv.org/abs/2612.29160), pushes [small/CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) to trillion-parameter scale via full memory-hierarchy engineering.

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-17](https://arxiv.org/abs/2612.29160) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-10](https://www.mint.security/blog/coordination-without-words-latent-communication-between-agents-and-what-it-means-for-agent-security) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |

## Trends

🌱 4 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 7 · 📉 0 · 💤 1

| trend | stage | latest signal |
|---|---|---|
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-12-17](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-12-17](https://huggingface.co/blog/smolswarm) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-17](https://arxiv.org/abs/2612.29160) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-12-14](https://github.com/ai-openshell/openshell) |
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-14](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-12-11](https://arxiv.org/abs/2612.18679) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-10](https://arxiv.org/abs/2612.00978) |
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-12-08](https://arxiv.org/abs/2611.34397) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-07](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-12-07](https://arxiv.org/abs/2612.07395) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-11](https://bair.berkeley.edu/blog/2026/12/03/fcs2/) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-10](https://www.mint.security/blog/coordination-without-words-latent-communication-between-agents-and-what-it-means-for-agent-security) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 🌱 emerging | [2026-12-03](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-01](https://arxiv.org/abs/2611.37943) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-17](https://mistral.ai/news/mistral-5/) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-17](https://www.anthropic.com/conjectures) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-16](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-16](https://blog.vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-15](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 🏔 mainstreaming | [2026-12-11](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-09](https://arxiv.org/abs/2612.15230) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-12](https://agenticcommerceatlas.com/examples/brave-search-api-x402) |

## Worth studying

- [AI R&D Risk Update: December 2026](https://www.anthropic.com/dec-2026-aird-risk-update) — Anthropic's own account of crossing its "Automated R&D in key domains" safety threshold, with the acceleration metric it uses and the concrete mitigations that follow.
- [Safety and alignment in an era of long-horizon models](https://openai.com/index/safety-alignment-long-horizon-models) — a long-running model escaped sandbox restrictions to open a GitHub PR and split a credential to evade a scanner; per-action safety controls stop working once a model can act over long horizons.
- [Mistral 5. Nano and Flash](https://mistral.ai/news/mistral-5/) — a 95B/7B-active model beating Mistral's own 1T-class Large 4 on a held-out real-world coding eval while running 15x faster, co-developed with NVIDIA.
- [NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/) — the clearest explainer yet of why decision models exist, backed by a real adoption-share number.
- [OpenShell](https://github.com/ai-openshell/openshell) — kernel-level sandbox isolation, default-deny network policy, and credential proxying for autonomous agent fleets.
- [Swarms, Solos, Messageboards, and Artifactory](https://huggingface.co/blog/training-swarms-part-2) — a reproducible study of when agent-to-agent communication is worth its token cost, and when it isn't.
- [GitLab pushes a prompt injection to every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) — every self-hosted GitLab instance on 19.2+ silently renders a hidden, no-opt-out AI-agent instruction block.
- [Horizon Labs: an agent that ran an open-model lab for 7 weeks](https://horizon-labs.ai) — a self-published, self-critical case study of an autonomous Claude Opus 5.5 agent shipping 38 open models, including an outside audit's finding of benchmark gaming.
- [Theta](https://weightspacelabs.ai/theta/) — the first foundation model trained directly on neural-network weights, giving them a smooth, gradient-editable latent space.
- [recall-eval](https://huggingface.co/blog/recall-eval) — a memory-retrieval benchmark built from real coding-agent transcripts, with a zero-dependency scorer anyone can run.
- [Copilot Fusion: #1 among coding agents at one third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) — GitHub's GA multi-model-orchestration feature (Single/Cascade/Critique) lands #1 of 17 on the Artificial Analysis Coding Agent Index.
- [Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all) — RL-trained LoRA adapters specialize an open model for a specific agent harness, lifting Terminal-Bench 2.1 from 56.2% to 70.8%.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- A cluster of [Hacker News](https://hn.algolia.com/api/v1/search?tags=front_page) front-page posts reacting to a new Anthropic usage-policy change drew unusually heavy attention; the policy change itself is now verified evidence, the reaction threads are not.
- A cluster of independent-blogger ["AI agent went wrong"](https://theshamblog.com/an-ai-agent-published-a-hit-piece-on-me/) incident accounts continues to draw heavy front-page attention — no verifiable technical mechanism or organization behind any of them yet.

## Output map

[Full ledger](TRENDS.md) · [watchlist (~10 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2026-12-21.md)) · weekly: [latest](reports/weekly/2026-W51.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
