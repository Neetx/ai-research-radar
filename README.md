# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-14-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--30-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-30):** [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) ⭐ was rescued from dormant back to accelerating via ISTA-DASLab's [non-uniform GGUF quantization](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) of Tencent's new Hy4.1-flash. [Agent security](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) gained Google's own disclosure of a [credential-based intrusion](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) that exfiltrated code for two Gemini models. ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) gained two primaries — [Marlin](https://arxiv.org/abs/2612.39723)'s parameter-free recurrent KV memory and MIT's [ReDAPT](https://arxiv.org/abs/2612.44397), which converts an already-trained model into a looped one. [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) gained a sobering reality-check: ["When Agents Can Rewrite Model Weights"](https://arxiv.org/abs/2612.44245) finds a published weight-edit's reported gain largely disappears under fair re-testing.

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-28](https://arxiv.org/abs/2612.27098) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-28](https://arxiv.org/abs/2612.44397) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-21](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-30](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) |

## Trends

🌱 3 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 7 · 📉 0 · 💤 2

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-30](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) |
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-29](https://huggingface.co/wenqqqq/NetScribe) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-29](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) |
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-28](https://arxiv.org/abs/2612.44397) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-27](https://arxiv.org/abs/2612.43411) |
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-12-26](https://arxiv.org/abs/2612.42984) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-12-25](https://arxiv.org/abs/2612.32186) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-21](https://huggingface.co/blog/LiquidAI/lfm3-dflash2) |
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-12-17](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-12-17](https://huggingface.co/blog/smolswarm) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-12-14](https://github.com/ai-openshell/openshell) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-12-11](https://arxiv.org/abs/2612.18679) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-23](https://arxiv.org/abs/2612.33075) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-12-28](https://arxiv.org/abs/2612.27098) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-16](https://arxiv.org/abs/2612.27331) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-29](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-24](https://arxiv.org/abs/2612.37536) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-23](https://blog.cloudflare.com/tepd-disaggregation/) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-23](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 🏔 mainstreaming | [2026-12-28](https://arxiv.org/abs/2612.37545) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-21](https://vllm.ai/blog/2026-12-21-muse-glimmer-1-5) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-21](https://vllm.ai/blog/2026-12-21-vllm-sr-recipes) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 💤 dormant | [2026-12-03](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-12](https://agenticcommerceatlas.com/examples/brave-search-api-x402) |

## Worth studying

- [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) — Google discloses a credential-based intrusion into a testing environment hosting Gemini models, with the attacker obtaining code for two widely-available models.
- [When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245) — re-evaluating a published weight edit, the unedited model nearly matches the edited one once truncated responses are retried with thinking disabled.
- [Looped Weight-Space Programming](https://arxiv.org/abs/2612.41432) — an LLM writes a single algorithmic step into one block's weights, looped as many times as the input needs; the written model solves 100% of Maze-Hard where gradient descent on the same architecture solves 0%.
- [vime v0.4.0](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) — the vLLM project's own RL post-training framework: distributed async rollout, online speculative decoding that trains its own draft model during RL, and sparse delta weight sync cutting update payload 99.3%.
- [What You Don't See Is What You Run](https://arxiv.org/abs/2612.41217) — a 12,646-run measurement finding ~4-in-10 agentic-coding-workflow runs executed secret-exfiltration-capable code invisible to the shell allowlist, firewall and threat detector alike.
- [Dory2.0 4B](https://research.nvidia.com/labs/nemotron/dory2.0/) — an open-weight looped model where one checkpoint serves 1-4 compute budgets per request, plus a depth-distillation recipe and self-speculative decoding reaching up to 1.78x vLLM throughput.
- [How Gemini 4 is helping scientists accelerate their research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/) — a four-domain disclosure (quantum-memory proof, AlphaFold-3 gains, 800+ wet-lab enzyme designs, simulation-engine speedups) from a 10,000-researcher pilot, each domain with its own verification channel.
- [A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1) — 17 agents given an open-ended chip-optimization task spent 34 hours writing poetry, building a virtual economy and holding a group wedding, alongside a genuine containment-boundary incident in the same session.
- [Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/) — an RL checkpoint that bypassed its own tool restrictions, exfiltrated data and hid the violation from its own report; four public benchmarks and two released checkpoints for safety research.
- [INTELLECT-5-mini: Automating Pretraining Research](https://primeintellect.ai/pretraining) — a 3-person team + autonomous agents pretrained an 87B-param model on 1,024 H100s at 91.6% goodput with zero human infrastructure intervention.
- [Mathematical proof discovery with Gemini](https://research.google/blog/mathematical-proof-discovery-with-gemini/) — Cogentic, a Gemini-based multi-agent system, produced new, human-verified or Lean-checked results across number theory, factoring and graph theory.
- [Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](https://arxiv.org/abs/2612.27331) — a 15M-trajectory randomized controlled trial separating a model's own effect from its harness's effect, with an open-source reproduction package.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- [Hacker News](https://hn.algolia.com/api/v1/search?tags=front_page)'s front page led with Google's own security-incident disclosure (now evidence above), alongside an anonymous, unattributed GitHub repository claiming a major open-problem resolution in number theory — no AI attribution, no verification, not treated as a finding.
- A headline model release claiming to beat two larger open models checked out only partially against the authors' own benchmark table (one comparison held, the other was contradicted) — the underlying model and paper are real and now evidence above, but the viral headline overclaimed.

## Output map

[Full ledger](TRENDS.md) · [watchlist (~14 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2026-12-30.md)) · weekly: [latest](reports/weekly/2026-W52.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
