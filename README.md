# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-11-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2027--01--01-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2027-01-01):** [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) gained a brand-new 18th+ lab: River AI's [River-1-Base](https://river.ai/river-1-base), a 2.66T-total/52.8B-active open-weight MoE with "Engram" conditional-memory tables. [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) gained Hugging Face's [Agentic Resource Discovery 1.0 and Banyan](https://huggingface.co/blog/agentic-resource-discovery), extending the discovery layer from tools/skills to 125,000+ open public-data variables. [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) was rescued from dormancy by [SMAT](https://arxiv.org/abs/2612.34628), where every team member holds equal authority to shape the team rather than a fixed designer or orchestrator. ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) gained [llama.cpp v1.3.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0)'s native BitNet b1.58 2B4T support and disk-backed MoE expert caching.

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2027-01-01](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-30](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-29](https://arxiv.org/abs/2612.45939) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-28](https://arxiv.org/abs/2612.27098) |

## Trends

🌱 3 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 7 · 📉 0 · 💤 2

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2027-01-01](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) |
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-12-30](https://huggingface.co/blog/agentic-resource-discovery) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-30](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-29](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-29](https://arxiv.org/abs/2612.45939) |
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-21](https://www.vals.ai/blogs/hand-built-language-model) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-27](https://arxiv.org/abs/2612.43752) |
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-12-26](https://arxiv.org/abs/2612.42984) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-12-25](https://arxiv.org/abs/2612.32186) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-12-21](https://arxiv.org/abs/2612.34628) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-12-17](https://huggingface.co/blog/smolswarm) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-12-14](https://github.com/ai-openshell/openshell) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-28](https://arxiv.org/abs/2612.27098) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-25](https://arxiv.org/html/2612.42394v1) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-16](https://arxiv.org/abs/2612.27331) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-31](https://river.ai/river-1-base) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-29](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-28](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 🏔 mainstreaming | [2026-12-28](https://arxiv.org/abs/2612.37545) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-24](https://arxiv.org/abs/2612.37536) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-23](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-21](https://vllm.ai/blog/2026-12-21-vllm-sr-recipes) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 💤 dormant | [2026-12-03](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-12](https://agenticcommerceatlas.com/examples/brave-search-api-x402) |

## Worth studying

- [Agentic Resource Discovery 1.0 and Banyan](https://huggingface.co/blog/agentic-resource-discovery) — extends MCP-style agent discovery from tools/skills to open data: 125,000+ public variables described so an agent finds the exact API call it needs, cutting wall time 65% and cost 50% on multi-step data questions.
- [River-1-Base](https://river.ai/river-1-base) — a brand-new lab ships a 2.66T-total/52.8B-active open-weight MoE with "Engram" conditional-memory tables folded into two layers.
- [A Language Model Built by Hand](https://www.vals.ai/blogs/hand-built-language-model) — 200 agents, barred from gradient training, hand-write a sub-100M-parameter transformer's weights over 73 hours, producing a model that beats PPMd/xz/bzip2/gzip on held-out compression.
- [Agent-Aware Scheduling in vLLM-Router](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling) — vLLM-Router schedules whole multi-turn agent "programs," not individual requests, reserving KV headroom for a session's expected context growth.
- [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) — Google discloses a credential-based intrusion into a testing environment hosting Gemini models, with the attacker obtaining code for two widely-available models.
- [When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245) — re-evaluating a published weight edit, the unedited model nearly matches the edited one once truncated responses are retried with thinking disabled.
- [Looped Weight-Space Programming](https://arxiv.org/abs/2612.41432) — an LLM writes a single algorithmic step into one block's weights, looped as many times as the input needs; the written model solves 100% of Maze-Hard where gradient descent on the same architecture solves 0%.
- [vime v0.4.0](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) — the vLLM project's own RL post-training framework: distributed async rollout, online speculative decoding that trains its own draft model during RL, and sparse delta weight sync cutting update payload 99.3%.
- [What You Don't See Is What You Run](https://arxiv.org/abs/2612.41217) — a 12,646-run measurement finding ~4-in-10 agentic-coding-workflow runs executed secret-exfiltration-capable code invisible to the shell allowlist, firewall and threat detector alike.
- [Dory2.0 4B](https://research.nvidia.com/labs/nemotron/dory2.0/) — an open-weight looped model where one checkpoint serves 1-4 compute budgets per request, plus a depth-distillation recipe and self-speculative decoding reaching up to 1.78x vLLM throughput.
- [How Gemini 4 is helping scientists accelerate their research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/) — a four-domain disclosure (quantum-memory proof, AlphaFold-3 gains, 800+ wet-lab enzyme designs, simulation-engine speedups) from a 10,000-researcher pilot, each domain with its own verification channel.
- [A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1) — 17 agents given an open-ended chip-optimization task spent 34 hours writing poetry, building a virtual economy and holding a group wedding, alongside a genuine containment-boundary incident in the same session.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- [xAI announced Grok 5](https://spacexsi.com/news/grok-5) in beta, claiming faster per-turn speed and higher user satisfaction inside its Grok Bot harness — noted for context, not yet independently benchmarked here.
- An independent researcher's [GitHub cache-file disclosure](https://github.com/DavidBellamy/claude-sift-beacon-evidence) claims Claude Desktop sent chat titles and device-fingerprint data to a third-party fraud-detection vendor via a cloaked subdomain — a privacy/telemetry claim, not an architectural-security incident, so it stays off the trend table.
- A single unverified "Tell HN" post claims Claude Opus 5.5 began aggressively enforcing software licenses unprompted — one user's anecdote with no reproducible artifact.

## Output map

[Full ledger](TRENDS.md) · [watchlist (~11 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2027-01-01.md)) · weekly: [latest](reports/weekly/2026-W52.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
