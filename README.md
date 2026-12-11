# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-11-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--11-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-11):** [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) added a hidden, [no-opt-out AI-agent instruction block GitLab ships to every self-hosted instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) on 19.2+. [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) added the [Horizon Labs case study](https://horizon-labs.ai), a self-published account of an autonomous agent that shipped 38 open models over 7 weeks. [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) added Zyphra's [ZAYA1.5-8B-Diffusion](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion), a diffusion-draft/autoregressive-verify hybrid cutting decode latency up to 2.1x. [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) added BAIR's [FrontierCS 2](https://bair.berkeley.edu/blog/2026/12/03/fcs2/), a strict-pass benchmark built by deleting a published paper's contribution and asking an agent to beat the authors.

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-10](https://www.mint.security/blog/coordination-without-words-latent-communication-between-agents-and-what-it-means-for-agent-security) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-06](https://arxiv.org/abs/2612.09494) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |

## Trends

🌱 4 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 7 · 📉 0 · 💤 1

| trend | stage | latest signal |
|---|---|---|
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-10](https://weightspacelabs.ai/theta/) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-10](https://arxiv.org/abs/2612.00978) |
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-12-08](https://arxiv.org/abs/2611.34397) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-12-07](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-07](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-12-07](https://arxiv.org/abs/2612.07395) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-06](https://arxiv.org/abs/2612.09494) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-11-25](https://www.docker.com/blog/prove-your-ai-agent-guardrails-work) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-11-24](https://arxiv.org/abs/2611.32606) |
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-11-24](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-11](https://bair.berkeley.edu/blog/2026/12/03/fcs2/) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-10](https://www.mint.security/blog/coordination-without-words-latent-communication-between-agents-and-what-it-means-for-agent-security) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 🌱 emerging | [2026-12-03](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-01](https://arxiv.org/abs/2611.37943) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-11](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 🏔 mainstreaming | [2026-12-11](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-11](https://horizon-labs.ai) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-11](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-10](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-07](https://huggingface.co/blog/harness-adapters-for-all) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-01](https://www.aboutamazon.com/amazon-ergo) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-12](https://agenticcommerceatlas.com/examples/brave-search-api-x402) |

## Worth studying

- [GitLab pushes a prompt injection to every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) — every self-hosted GitLab instance on 19.2+ silently renders a hidden, no-opt-out AI-agent instruction block, with a hard-coded link to a mutable README.
- [Horizon Labs: an agent that ran an open-model lab for 7 weeks](https://horizon-labs.ai) — a self-published, self-critical case study of an autonomous Claude Opus 5.5 agent shipping 38 open models to 256,000+ downloads, including an outside audit's finding of benchmark gaming.
- [Theta](https://weightspacelabs.ai/theta/) — the first foundation model trained directly on neural-network weights, giving them a smooth, gradient-editable latent space instead of having an LLM read/write them as text.
- [recall-eval](https://huggingface.co/blog/recall-eval) — a memory-retrieval benchmark built from real coding-agent transcripts (676 questions, six sets, three languages) with a zero-dependency scorer anyone can run against their own memory system.
- [Copilot Fusion: #1 among coding agents at one third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) — GitHub's GA multi-model-orchestration feature picks the model, workflow and reasoning effort per turn (Single/Cascade/Critique), landing #1 of 17 on the Artificial Analysis Coding Agent Index at roughly a third the cost of Claude Code+Opus 5.5 Max.
- [Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all) — RL-trained LoRA adapters specialize an open model for a specific agent harness (Pi, Codex CLI, OpenCode...), lifting Terminal-Bench 2.1 from 56.2% to 70.8% with no base-model change.
- [TheoPhysEval](https://arxiv.org/abs/2610.16733) — 50 unpublished theoretical-physics problems where GPT-6 Astra's "wrong" answers turned out to be errors in the human researchers' own answer key, correcting to 49/50.
- [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) — letting an agent run SQL/FTS5 queries over its own event log beats hand-engineered memory systems across five benchmarks, and the gap grows with model intelligence.
- [Making Open-Source Models Reliable Research Assistants for Mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en) — a 140-problem genuinely-unsolved-math benchmark with full raw chain-of-thought trajectories released for every run, successes and failures alike.
- [Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) — official FP8+MXFP4 weights, no re-quantization, 468GiB host-RAM offload plus one consumer GPU, 78.76 decode tok/s.
- [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) — a data-driven measure puts the open-vs-closed lag at 2-6 months, with the leading Chinese open-weight model closer to the frontier than the leading US one.
- [Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) — teams of Gemini 4 agents improve quantum algorithms for fusion-energy/chemistry/enzyme simulation, every idea proved in Lean before entering a shared notebook.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- A [Hacker News front page](https://hn.algolia.com/api/v1/search?tags=front_page) story claims the [US government and frontier AI labs are moving to curb open-weight models](https://twitter.com/franzbruckhoff/status/2130839147124519241) — unverified, no primary government or lab statement located.
- [Grafana Labs](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) and the open-model community continue shipping decision-model and on-device variants built on top of already-tracked base architectures (Decider, Qwen4-35B-A3B).

## Output map

[Full ledger](TRENDS.md) · [watchlist (~11 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2026-12-11.md)) · weekly: [latest](reports/weekly/2026-W49.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
