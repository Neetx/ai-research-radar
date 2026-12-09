# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-10-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--09-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-09):** [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) confirmed a third major lab shipping a real looped-transformer model — Z.ai's [GLM-5.4 "Loop Transformer"](https://mistral.ai/news/glm-5-4), reusing 28 GLM-5 layers across two iterations, now day-0 hosted on Mistral Cloud. [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) added [GitHub Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/), now #1 on the Artificial Analysis Coding Agent Index at a third the cost of comparable agents. [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) added [Anthropic's new usage-policy ban on cryptographic attacks](https://www.anthropic.com/legal/aup) and [RSI-Exam 1.0](https://arxiv.org/abs/2612.12838), a benchmark testing whether an agent's self-revision of a working method actually generalizes. [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) added OpenAI's ["NemesIIS" coordinated vulnerability response](https://openai.com/index/vulnerability-response-with-ai) (CVE-2026-142748).

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-06](https://arxiv.org/abs/2612.09494) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-11-25](https://arxiv.org/abs/2611.34278) |

## Trends

🌱 4 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 7 · 📉 0 · 💤 1

| trend | stage | latest signal |
|---|---|---|
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-12-08](https://arxiv.org/abs/2611.34397) |
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-08](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-12-07](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-07](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-12-07](https://arxiv.org/abs/2612.07395) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-06](https://arxiv.org/abs/2612.09494) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-05](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.05086) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-11-25](https://www.docker.com/blog/prove-your-ai-agent-guardrails-work) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-11-24](https://arxiv.org/abs/2611.32606) |
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-11-24](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-06](https://arxiv.org/html/2612.05657v1) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 🌱 emerging | [2026-12-03](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-01](https://arxiv.org/abs/2611.37943) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-11-25](https://arxiv.org/abs/2611.34278) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-08](https://docs.nvidia.com/nemo/automodel/recipes-e2e-examples/nemotron-3-5-decision) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-08](https://openai.com/index/vulnerability-response-with-ai) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-07](https://huggingface.co/blog/harness-adapters-for-all) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-09](https://arxiv.org/abs/2612.12838) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 🏔 mainstreaming | [2026-12-03](https://arxiv.org/abs/2612.06003) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-01](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-01](https://www.aboutamazon.com/amazon-ergo) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-12](https://agenticcommerceatlas.com/examples/brave-search-api-x402) |

## Worth studying

- [Copilot Fusion: #1 among coding agents at one third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) — GitHub's GA multi-model-orchestration feature picks the model, workflow and reasoning effort per turn (Single/Cascade/Critique), landing #1 of 17 on the Artificial Analysis Coding Agent Index at roughly a third the cost of Claude Code+Opus 5.5 Max.
- [Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all) — RL-trained LoRA adapters specialize an open model for a specific agent harness (Pi, Codex CLI, OpenCode...), lifting Terminal-Bench 2.1 from 56.2% to 70.8% with no base-model change.
- [TheoPhysEval](https://arxiv.org/abs/2610.16733) — 50 unpublished theoretical-physics problems where GPT-6 Astra's "wrong" answers turned out to be errors in the human researchers' own answer key, correcting to 49/50.
- [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) — letting an agent run SQL/FTS5 queries over its own event log beats hand-engineered memory systems across five benchmarks, and the gap grows with model intelligence.
- [Making Open-Source Models Reliable Research Assistants for Mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en) — a 140-problem genuinely-unsolved-math benchmark with full raw chain-of-thought trajectories released for every run, successes and failures alike.
- [Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) — official FP8+MXFP4 weights, no re-quantization, 468GiB host-RAM offload plus one consumer GPU, 78.76 decode tok/s.
- [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) — a data-driven measure puts the open-vs-closed lag at 2-6 months, with the leading Chinese open-weight model closer to the frontier than the leading US one.
- [Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) — teams of Gemini 4 agents improve quantum algorithms for fusion-energy/chemistry/enzyme simulation, every idea proved in Lean before entering a shared notebook.
- [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog) — a reusable compression recipe (geometric depth pruning, width pruning, vocabulary surgery) shrinking an 850M VLM to a genuinely on-device 490M.
- [Hadwiger's Covering Conjecture in Three Dimensions](https://arxiv.org/abs/2611.32334) — a 1957 open conjecture resolved with the central proof idea credited to Google's Gemini 4 Carbon, formalized in 13,700+ lines of zero-placeholder Lean 4.
- [Harness Engineering Through Configuration: What VAKRA Taught CUGA](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra) — holding the model fixed and improving only the agent harness lifts multihop task success from 19% to 52.8%, shipped as reusable configuration settings.
- [Galactic quasi-polynomial quantum algorithms for integral and module lattices](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) — an internal Claude research model discovered and Lean-formally-verified a quantum algorithm attacking the structured-lattice math behind NIST's post-quantum standards.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- A [Hacker News front page](https://hn.algolia.com/api/v1/search?tags=front_page) essay argues [restricting LLM use for cryptography research](https://web.eecs.umich.edu/~paulgrub/essay.html) could harm independent academic cryptography — commentary on the NSA/lab policy response already tracked above.
- A Reddit r/singularity thread on [Anthropic's updated usage policy](https://www.anthropic.com/legal/aup) surfaced the new cryptographic-attack ban now tracked above.

## Output map

[Full ledger](TRENDS.md) · [watchlist (~10 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2026-12-09.md)) · weekly: [latest](reports/weekly/2026-W49.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
