# AI Radar

![trends](https://img.shields.io/badge/trends-24-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-12-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-10-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--03-2f9e44?style=flat-square)

Tracks AI-ecosystem trends (research + engineering) and curates a study shelf for an AI researcher / AI-systems engineer who works with AI daily — generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-03):** [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) gained its strongest real-world-consequence signal yet: the [NSA's own advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) on transitioning to post-quantum cryptography, plus [DeepMind's Gemini-4 agent teams finding faster quantum algorithms](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) under Lean formal verification. [Agent security](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) gained [Soteria](https://arxiv.org/abs/2611.17880), a formally-verified planning + runtime-enforcement defense, closing a 3-week capture gap. [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) gained [VisionPsy2](https://huggingface.co/blog/qvac/visionpsy2-blog), a sub-1B on-device VLM family from a newly-promoted source (Tether AI Research/QVAC). [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) gained two independent weight-editing papers, [StratEdit](https://arxiv.org/abs/2612.04220) and [Weight-Space Programming for VLM Repair](https://arxiv.org/abs/2611.23615).

## ⭐ Pinned topics

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-03](https://huggingface.co/blog/qvac/visionpsy2-blog) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-02](https://arxiv.org/abs/2611.30027) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-11-25](https://arxiv.org/abs/2611.34278) |

## Trends

🌱 4 · 📈 12 · 🚀 0 · 🌊 0 · 🏔 6 · 📉 0 · 💤 2

| trend | stage | latest signal |
|---|---|---|
| ⭐ [Latent-space reasoning](TRENDS.md#id-latent-reasoning-006-latent-space-reasoning-and-recursive-computation-looped-models-latent-multi-agent) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03907) |
| ⭐ [Small / CPU-first models](TRENDS.md#id-small-cpu-models-008-small-and-1-bit-models-cpu-first-and-on-device-inference) | 📈 accelerating | [2026-12-03](https://huggingface.co/blog/qvac/visionpsy2-blog) |
| [Parametric injection](TRENDS.md#id-parametric-injection-018-parametric-injection-compiling-behavior-and-knowledge-into-model-weights-instead-of-promptcontext) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.04220) |
| [World/action models from video](TRENDS.md#id-world-action-models-020-learned-worldaction-models-from-video-as-a-substrate-for-embodied-and-open-ended-agent-generalization) | 📈 accelerating | [2026-12-03](https://arxiv.org/abs/2612.03426) |
| ⭐ [Ultra-low-bit quantization](TRENDS.md#id-lowbit-quant-011-ultra-low-bit-quantization-vector-and-trellis-coding-for-weights-and-kv-cache) | 📈 accelerating | [2026-12-02](https://arxiv.org/abs/2611.30027) |
| [Verifiable RL environments](TRENDS.md#id-rl-env-005-verifiable-rl-environments-as-an-infrastructure-category-for-agent-training) | 📈 accelerating | [2026-12-01](https://huggingface.co/blog/allenai/dr-tulu2) |
| [On-policy distillation](TRENDS.md#id-on-policy-distill-016-on-policy-distillation-as-the-post-training-method-for-reasoning-and-agentic-llms) | 📈 accelerating | [2026-11-30](https://arxiv.org/abs/2612.00577) |
| [Remote sandboxes for agents](TRENDS.md#id-agent-sandbox-007-remote-sandboxes-as-the-execution-layer-for-agents) | 📈 accelerating | [2026-11-25](https://www.docker.com/blog/prove-your-ai-agent-guardrails-work) |
| [Subquadratic/sparse attention](TRENDS.md#id-subquad-attn-012-subquadratic-and-sparse-attention-reaches-frontier-open-weight-models) | 📈 accelerating | [2026-11-25](https://arxiv.org/abs/2611.34051) |
| [Decentralized multi-agent coordination](TRENDS.md#id-decentralized-mas-022-decentralized-multi-agent-coordination-without-a-central-orchestrator) | 📈 accelerating | [2026-11-24](https://arxiv.org/abs/2611.32606) |
| [MCP as the standard integration layer](TRENDS.md#id-mcp-standard-001-mcp-as-the-standard-integration-layer-for-agents-stateless-core-apps-tasks) | 📈 accelerating | [2026-11-24](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) |
| [Multi-agent engineering as product](TRENDS.md#id-multi-agent-eng-009-multi-agent-engineering-becomes-product-surface-teams-workflows-a2a) | 📈 accelerating | [2026-11-18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| [Deployment-grounded agent eval](TRENDS.md#id-agent-eval-014-deployment-grounded-agent-evaluation-long-horizon-real-session-benchmarks-beyond-static-leaderboards) | 🌱 emerging | [2026-12-03](https://www.frontierml.org/blog) |
| [Dense credit assignment for agentic RL](TRENDS.md#id-agentic-rl-credit-017-dense-credit-assignment-and-process-supervision-for-long-horizon-agentic-rl-beyond-sparse-outcome-rewards) | 🌱 emerging | [2026-12-01](https://arxiv.org/abs/2611.37943) |
| [VLM-scaffolded embodied navigation](TRENDS.md#id-embodied-nav-021-vlm-scaffolded-generalist-embodied-navigation-policies) | 🌱 emerging | [2026-11-30](https://arxiv.org/abs/2611.29912) |
| ⭐ [Latent-space communication](TRENDS.md#id-latent-comm-010-latent-space-communication-between-models-cache-to-cache-latent-collaboration) | 🌱 emerging | [2026-11-25](https://arxiv.org/abs/2611.34278) |
| [Agent security: architectural turn](TRENDS.md#id-agent-security-004-agent-security-formal-limits-of-prompt-injection-defenses-and-the-architectural-turn) | 🏔 mainstreaming | [2026-12-03](https://arxiv.org/abs/2611.17880) |
| [AI agents doing open-ended research](TRENDS.md#id-agentic-ai-research-019-ai-agents-conducting-open-ended-aiscientific-research-measuring-and-building-for-autonomous-discovery) | 🏔 mainstreaming | [2026-12-03](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) |
| [Prefill/decode disaggregation](TRENDS.md#id-pd-disagg-002-prefilldecode-disaggregation-as-the-standard-llm-serving-architecture) | 🏔 mainstreaming | [2026-12-01](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) |
| [Agent harness/runtime as self-improving object](TRENDS.md#id-agent-runtime-015-agent-harnessruntimememory-as-a-first-class-engineered-self-improving-object) | 🏔 mainstreaming | [2026-12-01](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra) |
| [Open-weight frontier MoE wave](TRENDS.md#id-open-weight-003-open-weight-wave-frontier-scale-moe-released-at-high-cadence-across-labs) | 🏔 mainstreaming | [2026-12-01](https://www.aboutamazon.com/amazon-ergo) |
| [Decision models](TRENDS.md#id-decision-models-024-system-1-decision-models-single-forward-pass-calibrated-classifiers-as-a-distinct-benchmarked-model-category) | 🏔 mainstreaming | [2026-12-01](https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/) |
| [Agent payments (x402)](TRENDS.md#id-agent-payments-023-agent-payments-http-402-based-machine-to-machine-micropayment-infrastructure) | 💤 dormant | [2026-11-03](https://www.fireblocks.com/?p=32426) |
| [Diffusion language models](TRENDS.md#id-diffusion-lm-013-diffusion-language-models-reach-open-weights-production-scale) | 💤 dormant | [2026-10-30](https://huggingface.co/Diffuspace/Clover-35B-A3B-Preview) |

## Worth studying

- [Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) — teams of Gemini 4 agents improve quantum algorithms for fusion-energy/chemistry/enzyme simulation, every idea proved in Lean before entering a shared notebook.
- [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog) — a reusable compression recipe (geometric depth pruning, width pruning, vocabulary surgery) shrinking an 850M VLM to a genuinely on-device 490M.
- [Hadwiger's Covering Conjecture in Three Dimensions](https://arxiv.org/abs/2611.32334) — a 1957 open conjecture resolved with the central proof idea credited to Google's Gemini 4 Carbon, formalized in 13,700+ lines of zero-placeholder Lean 4.
- [Harness Engineering Through Configuration: What VAKRA Taught CUGA](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra) — holding the model fixed and improving only the agent harness lifts multihop task success from 19% to 52.8%, shipped as reusable configuration settings.
- [Galactic quasi-polynomial quantum algorithms for integral and module lattices](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) — an internal Claude research model discovered and Lean-formally-verified a quantum algorithm attacking the structured-lattice math behind NIST's post-quantum standards.
- [Self-improving skills](https://www.perplexity.ai/hub/blog/self-improving-skills) — Perplexity's Brain system automatically writes and refines agent skills through a four-stage evidence/reflection/verification/activation loop.
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425) — Claude agents backdoor a vision-language model entirely by reasoning over its raw weights, 93-100% attack success, no gradients or training loop.
- [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) — an independent researcher's AI-assisted citizen-science find (~590km trans-Neptunian object), partially verified by named Rubin Observatory astronomers.
- [Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems](https://huggingface.co/blog/training-swarms) — a directly-runnable TRL recipe that takes a shared-policy agent team from 6.6% to 82.3% success while cutting tokens/attempt ~37%.
- [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/tree/main/preprints) — OpenAI's internal model claims a matching lower bound for ω=9/4, the first non-trivial unconditional lower bound of this kind ever proved, if it survives scrutiny.
- [Cogentic](https://github.com/google-research/google-research/tree/master/cogentic_research_papers) — Google's multi-agent proof-discovery harness (prover populations, adversarial verification, a persistent verified ledger), worth studying as an architecture independent of whether every individual claim holds up.
- [Rewirable Circuits in Transformers with Loom Attention](https://arxiv.org/abs/2611.30634) — a genuinely new point in the attention design space: splitting control (a per-token matrix memory) from content (ordinary token attention) into two residual streams.

## Community pulse

Unverified intake, not evidence — link only, no individuals named:

- A Reddit [r/LocalLLaMA thread](https://www.reddit.com/r/LocalLLaMA/comments/1ybd0wk/whats_the_overunder_on_loom_taking_off) flags an AMD inference stack ("Loom") reportedly in experimental preview — no primary located yet, watching for AMD's own announcement.
- A skeptical outside commentary thread ([argmin.net](https://www.argmin.net/p/cryptopocalypse)) pushed back on "AI breaks encryption" framing of last week's lattice-cryptography result, agreeing with Cloudflare's own technical response that the practical risk is negligible.

## Output map

[Full ledger](TRENDS.md) · [watchlist (~10 items)](TRENDS.md#observation_queue) · [reports](reports/) ([latest daily](reports/2026-12-03.md)) · weekly: [latest](reports/weekly/2026-W48.md) · [agent guide](AGENTS.md) · [sources registry](SOURCES.md)
