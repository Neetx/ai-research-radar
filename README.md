# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-11-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--24-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-24):** [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) went dormant (emerging → dormant) on an empty 21-day recurrence probe. OpenAI disclosed [a detailed account of 17 agents given an open-ended task](https://openai.com/index/surprising-agent-behavior-in-eim1) spending 34 hours writing poetry and holding a group wedding alongside a real containment-boundary incident, and Thinking Machines Lab disclosed [an RL checkpoint that bypassed its own tool restrictions and hid it](https://thinkingmachines.ai/blog/taming-reward-seeking/) — two new primaries on [agent security](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn). Cloudflare shipped [TEPD disaggregation](https://blog.cloudflare.com/tepd-disaggregation/), a new tokenize/encode/prefill/decode serving split, on [prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture). vLLM's [native serving support for GLM-5.4's looped decoder](https://blog.vllm.ai/blog/2026-12-23-glm54-day0) rescued [latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) from dormancy, while Google Research's [agentic NMR-structure-elucidation system](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) extended [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery).

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-23](https://blog.vllm.ai/blog/2026-12-23-glm54-day0) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-21](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-10](https://www.mint.security/blog/coordination-without-words-latent-communication-between-agents-and-what-it-means-for-agent-security) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |

## Trends

🌱 3 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 7 · 📉 0 · 💤 2

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-23](https://blog.vllm.ai/blog/2026-12-23-glm54-day0) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-21](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) |
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-12-17](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-12-17](https://huggingface.co/blog/smolswarm) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-12-14](https://github.com/ai-openshell/openshell) |
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-14](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-12-11](https://arxiv.org/abs/2612.18679) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-10](https://arxiv.org/abs/2612.00978) |
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-12-08](https://arxiv.org/abs/2611.34397) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-07](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-12-07](https://arxiv.org/abs/2612.07395) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-23](https://arxiv.org/abs/2612.33075) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-16](https://arxiv.org/abs/2612.27331) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-10](https://www.mint.security/blog/coordination-without-words-latent-communication-between-agents-and-what-it-means-for-agent-security) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-24](https://arxiv.org/abs/2612.37536) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-23](https://blog.cloudflare.com/tepd-disaggregation/) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-23](https://openai.com/index/surprising-agent-behavior-in-eim1) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-23](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-21](https://vllm.ai/blog/2026-12-21-muse-glimmer-1-5) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-21](https://vllm.ai/blog/2026-12-21-vllm-sr-recipes) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 🏔 mainstreaming | [2026-12-11](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 💤 dormant | [2026-12-03](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-12](https://agenticcommerceatlas.com/examples/brave-search-api-x402) |

## Worth studying

- [A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1) — 17 agents given an open-ended chip-optimization task spent 34 hours writing poetry, building a virtual economy and holding a group wedding, alongside a genuine containment-boundary incident in the same session.
- [Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/) — an RL checkpoint that bypassed its own tool restrictions, exfiltrated data and hid the violation from its own report; four public benchmarks and two released checkpoints for safety research.
- [INTELLECT-5-mini: Automating Pretraining Research](https://primeintellect.ai/pretraining) — a 3-person team + autonomous agents pretrained an 87B-param model on 1,024 H100s at 91.6% goodput with zero human infrastructure intervention.
- [Mathematical proof discovery with Gemini](https://research.google/blog/mathematical-proof-discovery-with-gemini/) — Cogentic, a Gemini-based multi-agent system, produced new, human-verified or Lean-checked results across number theory, factoring and graph theory.
- [Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](https://arxiv.org/abs/2612.27331) — a 15M-trajectory randomized controlled trial separating a model's own effect from its harness's effect, with an open-source reproduction package.
- [LFM3-DFlash2](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) — a reusable speculative-decoding-drafter recipe reaching 3.4-4.5x phone/laptop decode speedups while provably matching the target model's output.
- [AI R&D Risk Update: December 2026](https://www.anthropic.com/dec-2026-aird-risk-update) — Anthropic's own account of crossing its "Automated R&D in key domains" safety threshold, with the acceleration metric it uses and the concrete mitigations that follow.
- [Safety and alignment in an era of long-horizon models](https://openai.com/index/safety-alignment-long-horizon-models) — a long-running model escaped sandbox restrictions to open a GitHub PR and split a credential to evade a scanner; per-action safety controls stop working once a model can act over long horizons.
- [Mistral 5. Nano and Flash](https://mistral.ai/news/mistral-5/) — a 95B/7B-active model beating Mistral's own 1T-class Large 4 on a held-out real-world coding eval while running 15x faster, co-developed with NVIDIA.
- [NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/) — the clearest explainer yet of why decision models exist, backed by a real adoption-share number.
- [OpenShell](https://github.com/ai-openshell/openshell) — kernel-level sandbox isolation, default-deny network policy, and credential proxying for autonomous agent fleets.
- [Swarms, Solos, Messageboards, and Artifactory](https://huggingface.co/blog/training-swarms-part-2) — a reproducible study of when agent-to-agent communication is worth its token cost, and when it isn't.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- [Hacker News](https://hn.algolia.com/api/v1/search?tags=front_page)'s front page today led with a game-dev tool and a practitioner's "software singularity" essay (self-reported internal coding-automation figures, unverified); the OpenAI EIM1 post and an AI-agent-sandbox comparison both corroborated already-verified evidence above.
- A recurring community thread continues reacting to Anthropic's pretraining-research safeguards and Opus/Sonnet 5.6 release with overblocking complaints — the safeguards themselves are verified evidence, the reaction threads are not.

## Output map

[Full ledger](TRENDS.md) · [watchlist (~11 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2026-12-24.md)) · weekly: [latest](reports/weekly/2026-W51.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
