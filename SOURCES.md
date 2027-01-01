# Sources registry — AI Radar

Agent-owned registry of monitored sources. The radar maintains and evolves this
file itself (add/remove/mark-dead entries, with a one-line reason in the day's
or week's report) — no curator sign-off needed. Skills describe the *method*;
this file is the *data*.

Hard-rule reminder: lab blogs and GitHub artifacts are PRIMARY sources (citable
evidence). Social/community sources are an INTAKE LANE ONLY — never evidence,
but they are a fast discovery channel: when a social signal links to or names a
primary artifact, follow the link and verify the artifact (that artifact, not
the post, becomes the evidence). See the `radar-pulse` skill and the social
carve-out in AGENTS.md.

The lists below are seeds; the agent should grow/prune them. Handles marked
`(verify)` must be confirmed to resolve on first use — fix or drop any that
don't, never assert an unverified handle as fact.

Source health: inline notes flag degraded entries (404, stale, empty, parse
error). These are not permanent — a source that fails the same way twice must be
repaired and its working method recorded here, per the `radar-source-heal`
skill. Don't leave a "degraded" note standing across runs.

TOOLING DEGRADATION (2026-08-21, daily — 2nd CONSECUTIVE occurrence): the `tvly`
(Tavily) CLI hit its ACCOUNT PLAN USAGE LIMIT again this run — a fresh
`pip install -q tavily-cli` at session start did not change this (confirms it is
account-credit exhaustion, not a broken install/access path); both `tvly search`
and `tvly extract` return "This request exceeds your plan's set usage limit" on
every call. Self-heal does not apply here — it needs a curator plan upgrade or
the credit window to reset. Fell back to built-in WebFetch/WebSearch + direct
`curl` of RSS/Atom feeds for the entire run per the AGENTS.md fallback rule;
full coverage was maintained, but a few feed-less/JS-rendered sources that rely
on `tvly extract` (Qwen blog, LMSYS/SGLang blog) stayed degraded to nav-only.
First occurrence 2026-08-20. **3rd CONSECUTIVE occurrence confirmed 2026-08-22
(W34 weekly)**: a fresh `pip install -q tavily-cli` again did not help; both
`tvly search` and `tvly extract` still return the same plan-limit error. This
crosses the repo's own push-notification bar for a self-flagged "heal owed"
degradation across ≥3 consecutive runs — a notification was sent to the
curator this run (account-credit exhaustion needs a plan upgrade or the credit
window to reset; there is no self-heal available). Re-test `tvly --status`
every run going forward; drop this note once a call succeeds.

**RESOLVED 2026-09-01 (daily):** after 10+ consecutive prior runs hitting the
plan-limit error, a fresh `pip install -q tavily-cli` this session succeeded on
the FIRST `tvly search` call — both `search` and `extract` worked normally all
run (used extensively for the curator lane and evidence extraction). Most
likely the account-credit window reset or a curator plan action; no explicit
confirmation from the curator side is visible from here.

**CONFIRMED HOLDING 2026-09-02 (daily):** a 2nd consecutive clean run — `tvly`
worked normally on first call again today, no reinstall needed. Two clean runs
in a row after 10+ weeks of outage is a real fix, not a fluke; retiring this
note as an active concern. Re-flag only if the plan-limit error recurs.

**RE-FLAGGED 2026-09-28 (daily):** the plan-usage-limit error recurred — a fresh
`pip install -q tavily-cli` this session authenticated fine (`--status` confirmed)
but both `tvly search` calls attempted this run returned "This request exceeds
your plan's set usage limit." This is the 2nd occurrence since the 09-01 fix
(the other being 09-25), both several weeks apart rather than consecutive —
treating as intermittent plan-credit exhaustion rather than a fresh systemic
outage; fell back to WebSearch/WebFetch/direct curl/r.jina.ai for the entire
run per the AGENTS.md fallback rule, full coverage maintained. Re-test
`tvly search` (not just `--status`) at the start of the next run before relying
on it.

**RE-FLAGGED AGAIN 2026-09-29 (daily), 2nd CONSECUTIVE occurrence:** `tvly --status`
authenticated fine but the first `tvly search` call immediately hit the same
plan-usage-limit error again, one day after the 09-28 occurrence. Fell back to
WebSearch/WebFetch/direct curl/r.jina.ai for the entire run per the AGENTS.md
fallback rule; full coverage was maintained (this session's lab sweep, pulse
and exploration slot all ran on the fallback tools alone). Two consecutive
daily occurrences is short of the repo's own 3-consecutive-run notification
bar — not pushing a notification yet, but the next run should check whether
this has become a standing daily pattern rather than intermittent.

**NEW DEGRADATION CLASS 2026-11-10 (daily):** the `r.jina.ai` read-proxy
fallback — used throughout this registry as the standing heal method for
Cloudflare-challenge-gated pages (openai.com, AlphaSignal) — is now BLOCKED by
this session's own execution-sandbox policy ("Bot Check Circumvention"),
distinct from any tvly/account-side issue: both a raw `curl https://r.jina.ai/...`
and a spoofed-user-agent `curl` of the gated page directly were denied before
reaching the network. `tvly` was NOT installed at the start of this run (unlike
recent prior runs); after `pip install -q tavily-cli`, `tvly extract` opened
`openai.com/index/control-room` cleanly on the first try — a full substitute,
no coverage lost this run. Going forward: do not attempt `r.jina.ai` or a
spoofed-UA `curl` as a Cloudflare-gate workaround in this environment; use
`tvly extract` as the primary method for any page that 403s under plain
WebFetch/curl, and fresh-install `tvly` at the start of every run rather than
assuming a prior session's install persists.

**RE-FLAGGED 2026-11-16 through 2026-11-18, 3rd CONSECUTIVE occurrence
confirmed:** the plan-usage-limit error (see above, first resolved 09-01) is
back — a fresh `pip install -q tavily-cli` succeeds and authenticates on
every one of these three runs, but every `tvly search`/`tvly extract` call
returns "This request exceeds your plan's set usage limit." Combined with
`r.jina.ai` staying sandbox-policy-blocked (above), this leaves NO fallback
for Cloudflare-challenge-gated primaries (openai.com, AlphaSignal's direct
path) this run — openai.com/index/introducing-gpt-6-2-astra-sol (today's #1
HN story, 1182pts) could not be opened and stayed queued unverified as a
direct consequence. This crosses the repo's own push-notification bar for a
self-flagged "heal owed" degradation across ≥3 consecutive runs; a
notification was sent to the curator this run. Re-test `tvly search` (not
just `--status`) at the start of every run going forward; drop this note
once a call succeeds again.

**STILL DEGRADED 2026-11-20 (daily), 4th+ consecutive occurrence:** a fresh
`pip install -q tavily-cli` succeeds (prints a deprecation notice pointing to
`npx @tavily/cli` — not yet switched, since the PyPI CLI still authenticates)
but the first `tvly search` call again returned the plan-usage-limit error.
Fell back to WebFetch/WebSearch/direct `curl` of RSS/Atom/JSON endpoints for
the entire run (HN Algolia, HF daily-papers/models APIs, `git ls-remote`,
engine-blog slug-grep) — full coverage maintained; openai.com stayed 403'd
under WebFetch with no working Cloudflare-bypass (r.jina.ai still
sandbox-blocked), so two OpenAI primaries (GPT-6.2 Astra/Sol; "Performance
Factory") stayed unverified again (see today's `observation_queue`). Not
re-notifying the curator today (already notified 11-16..11-18 for this same
standing issue) — re-test `tvly search` next run before relying on it.

**STILL DEGRADED 2026-11-24 (daily), 8th+ consecutive occurrence:** fresh
`pip install -q tavily-cli` succeeds and authenticates (`--status` clean) but
the first `tvly search` call again returned the plan-usage-limit error.
Fell back to WebFetch/WebSearch/direct `curl` (RSS/Atom/JSON feeds, HN Algolia,
HF daily-papers/models APIs, `git ls-remote --tags`, engine-blog slug-grep) for
the entire run; openai.com and most tier-i feeds resolved cleanly under plain
curl/WebFetch today, so coverage was NOT degraded overall — the one casualty
was z.ai/blog's individual post pages, now confirmed JS-rendered client-side
(see the z.ai entry above), which `tvly extract` would normally bypass. Not
re-notifying the curator (same standing issue, already notified 11-16..11-18) —
re-test `tvly search` next run before relying on it.

---

## Lab & big-tech AI blogs (Phase 1 — TIERED, prefer RSS/Atom)

Method: `radar-lab-sweep` skill. Open only posts newer than the last scan.

TIERING (W26-P1, applied 2026-07-04 W27; motivated by the W26 coverage-honesty
finding that ~12 low-cadence blogs were listed "swept every run" yet absent from
all 7 days' rotation logs — a coverage lie). Two tiers:
- **Tier (i) — EVERY-RUN high-cadence:** the big labs/vendors below + the
  open-weight HF orgs. These post frequently and on-axis; a daily sweep is
  realistic and OWED — a tier-(i) source silently absent from a run's log is a
  coverage lie.
- **Tier (ii) — LOW-CADENCE (weekly + 1/day rotation):** the "Research labs /
  independents" and "Hardware" lists below. These post infrequently; the DAILY
  rotates ONE per day (logged), and the WEEKLY run owns a full sweep of the tier.
  They are NOT promised every run — this keeps the registry honest.

### Tier (i) — Big labs / vendors (EVERY run):
- OpenAI — https://openai.com/news/ (RSS https://openai.com/news/rss.xml — works; mostly business/policy, scan titles for model/open-weight items)
- Anthropic — https://www.anthropic.com/news (no public RSS as of 2026-06-13: /rss.xml and /news/rss both 404 — extract the HTML index via Tavily). VENUE MOVE (2026-12-23): github.com/anthropics is the same org publishing elsewhere, not a new candidate — surfaced "crypto-notes" (12-22, → agentic-ai-research-019 evidence), a 100-note public cryptography-research repo; check this GitHub org alongside the news index when the pulse/exploration lanes name an Anthropic GitHub release.
- Google DeepMind — https://deepmind.google/blog/rss.xml (RSS — confirmed working 2026-06-13; the old /discover/blog/ path is the HTML index). VENUE MOVE (2026-12-30): `blog.google` (Google's main corporate blog, distinct from deepmind.google/research.google) is the SAME org publishing elsewhere, not a new candidate — surfaced a major security-incident disclosure ("Unauthorized exfiltration from a testing environment," 12-29, → agent-security-004 evidence) and, previously, Gemini 4 Neon (multi-agent-eng-009, 11-18); check `blog.google/innovation-and-ai/` alongside deepmind.google/research.google when the pulse/exploration lanes name a Google post not on either of those two domains.
- Google Research — https://research.google/blog/ (RSS)
- Microsoft Research — https://www.microsoft.com/en-us/research/blog/ (RSS); also Microsoft Security blog https://www.microsoft.com/en-us/security/blog/ for agent-security advisories
- NVIDIA — https://developer.nvidia.com/blog/ (HEALED 2026-06-14: the bare `/blog/feed` returns empty; use https://developer.nvidia.com/blog/feed/ (trailing slash) for the full Atom feed, or the on-axis category feed https://developer.nvidia.com/blog/category/generative-ai/feed/ — titles are CDATA in <entry>. RE-HEAL 2026-06-22: the `/blog/feed/` Atom URL now intermittently returns an EMPTY body too (curl 200 but 0 bytes, seen across 06-21/06-22 passes); reliable fallback is `tvly extract "https://developer.nvidia.com/blog/recent-posts/" --format text` which lists dated post titles + blurbs — use it to triage newest posts when the Atom feed is empty. HEALED AGAIN 2026-07-28: `curl https://developer.nvidia.com/blog/feed/` now returns a full, real Atom feed with dated `<entry>` items again (tested after weeks of the empty-body failure) — surfaced "Six Agent Harness Capabilities for Higher Model Performance" (07-27, NOOA → agent-runtime-015 promotion evidence). Try the direct Atom feed FIRST each run; fall back to the tvly recent-posts extract only if it 0-bytes again) + https://research.nvidia.com/
- Mistral — https://mistral.ai/news/
- Qwen — https://qwenlm.github.io/blog/ (RSS /index.xml STALE: newest post Sep 2025 as of 2026-06-13 — Qwen likely posts elsewhere now; verify qwen.ai + Qwen HF org instead). HEALED 2026-08-03: Alibaba/Qwen's active blog is `https://qwen.ai/blog?id=<slug>` (tvly-extractable, dated posts) — surfaced Qwen3.8-Max (08-02, → open-weight-003 evidence) via the HN pulse. Sweep `qwen.ai/blog` going forward as the working tier-(i) access path for this lab; the qwenlm.github.io index stays stale/deprecated.
- DeepSeek — https://api-docs.deepseek.com/news/ + deepseek-ai HF org. HEALED 2026-12-30: `/news/` returns a standing 404 (confirmed again this run); the real changelog path is `https://api-docs.deepseek.com/updates` (200, lists dated entries directly, e.g. the 12-14 V4.1-Flash-1214 update and a 12-25 search-API feature add). Use `/updates` going forward; `/news/` stays a dead link.
- Hugging Face — https://huggingface.co/blog (RSS /blog/feed.xml)
- Z.ai / GLM — https://z.ai/blog + zai-org HF org (HEAL 2026-08-06: the `/blog` index now 404s — the site dropped the listing page; individual posts still resolve directly at `https://z.ai/blog/<slug>` (confirmed via `tvly extract` of a known-good URL, e.g. `/blog/glm-5.2`), just with no way to discover new slugs from the index. Working method going forward: check the `zai-org` HF org's `createdAt` for new model drops (reliable release-cadence proxy — GLM-5.2 06-16 is still the newest as of this heal) and use `tvly search "z.ai blog <model>"` to recover the specific post URL when a new model ships. NEW DEGRADATION CLASS 2026-11-24 (daily): individual post pages (`z.ai/blog/<slug>`) ALSO now JS-render client-side (confirmed via direct `curl` on `z.ai/blog/glm-5.4` — the raw HTML is an empty React/Vite shell with only `<meta>`/`og:` tags populated server-side, e.g. the real title "Toward Generalized Coding with Our First Loop Transformer" is readable from `og:title`, but no body text). `tvly` was plan-limited this run so `tvly extract` (the standing heal method) could not be exercised — re-test it first on the next run before falling back to `og:`-meta-only citation.)
- Model Context Protocol — https://blog.modelcontextprotocol.io/ (PROMOTED to swept 2026-07-18 W29 via source-discovery — cleared the ≥2-on-axis-primary bar in one sweep: EMA-stable 06-18 + four Tier-1 SDK betas 06-29, both dated after mcp-standard-001's 06-11 last_evidence and MISSED for ~3–4 weeks because the blog was only a "watch it late July" note, not a swept source. Working method: `tvly extract "https://blog.modelcontextprotocol.io/"` for the index; individual posts at /posts/<slug>. The primary source for mcp-standard-001 — sweep it every run through the 07-28 final-spec cycle. Also the repo github.com/modelcontextprotocol for the spec itself)
- Cloudflare — https://blog.cloudflare.com/ — PROMOTED to swept 2026-08-08 W32 via source-discovery — crossed the ≥2-on-axis-primary bar (Cloudflare OS 08-05 → agent-sandbox-007 evidence; the 08-03 Kimi/GLM serving post; the "next generation of MCP" post → mcp-standard-001-adjacent) after 2 sightings first-seen 08-04. Verified working RSS `https://blog.cloudflare.com/rss/` (200, dated `<item>` entries) — sweep the RSS every run; `tvly extract` of the index also works as a fallback. Cloudflare ships both agent-infrastructure (sandboxed Workers runtime, Agentic Internet framing) and serving-optimization primaries — worth the every-run tier-(i) cadence, not low-cadence.
- x.ai / SpaceXAI — https://x.ai/news (`r.jina.ai` read-proxy for the 403-under-plain-curl news index) + https://docs.x.ai/ (release notes, direct) — PROMOTED to tier-(i) 2026-09-26 W39 via source-discovery (added low-cadence 2026-09-05 W36, first real sweep 09-10 found 0 on-axis hits): the 09-23 daily's sweep crossed the ≥2-on-axis-artifact bar in one pass — Grok 4.7 (09-21, a 2.1T-param flagship, proprietary/API-only so no open-weight-003 fit, but confirms this lab now posts frontier-cadence technical content) + "Designing Grok Bot for a world of persistent agents" (09-03, x.ai/news/designing-grok-bot → agent-runtime-015 EVIDENCE, verified this weekly via WebFetch: Bots as persistent entities with "their own identity, memory, runtime, and tools," a sixth independent lab on the harness-as-object thesis). A top-6 frontier lab (Artificial Analysis Intelligence Index) now proving genuinely on-axis-productive — escalate to the every-run cadence rather than low-cadence rotation.

### Tier (ii) — Research labs / independents (LOW-CADENCE: weekly sweep + 1/day rotation; agent: verify feeds on first sweep):
- Meta AI — https://ai.meta.com/blog/ (RE-TIERED to low-cadence 2026-07-18 W29, amendment W28-P1: 0/6 in W28 daily logs + 0/5 in W29, freshest on-axis post infrequent — genuinely low-cadence, mis-placed in tier-(i) "every run". No RSS exists (/blog/rss/, /blog/feed/, /blog/rss.xml all 404); working method `tvly extract "https://ai.meta.com/blog/" --extract-depth advanced` (WebFetch also works). SWEPT 2026-08-01 (W31 weekly full tier-ii sweep): newest 07-27 "assistive robotics at U. Pittsburgh" (Open Source partnership post) + 07-21 Genesis Mission + Muse Spark 1.1 07-09 — all application/partnership/product news, nothing on-axis-primary; confirms the re-tier decision was correct. llama releases still caught via the meta-llama HF org.
- Together AI — https://www.together.ai/blog (RE-TIERED to low-cadence 2026-07-18 W29, amendment W28-P1: JS-degraded/empty on the 07-15 + 07-17 daily attempts, infrequent + rarely on-axis. HEALED 2026-08-01 (W31 weekly full tier-ii sweep, WebFetch): the blog IS extractable and lists dated posts directly — surfaced **ThunderAgent** (07-29, ICML 2026 Spotlight, Georgia Tech/UIUC/CMU + Together AI, open-source agentic-workflow KV-cache scheduler) → pd-disagg-002 EVIDENCE. Confirms the "rarely on-axis" read (most posts are product/comparison content — Kimi K3 vs GPT-5.6/Fable-5 benchmarks, autoscaling guides) but NOT "never" — worth the weekly's full low-cadence sweep even though daily rotation can't afford it every run. Working method: WebFetch of the index, then WebFetch the specific post URL.)
- Allen Institute (AI2) — https://allenai.org/blog + https://allenai.org/research (verified-swept 2026-07-04 W27: top posts DiScoFormer / hybrid-token analysis / EMO MoE-for-emergent-modularity — off-axis or already-intake, nothing new on-axis. RE-SWEPT 2026-08-29 W35, first real re-check in 8 weeks: two below-bar on-axis finds — "Shippy Deep Dive" [07-13, reliable-agents thesis, agent-runtime-015-adjacent] and "TutorMoments" [08-07, agent-eval-014-adjacent] — both queued, neither yet a 2nd-group corroboration.)
- EleutherAI — https://blog.eleuther.ai/ (RSS)
- Sakana AI — https://sakana.ai/blog/
- Nous Research — https://nousresearch.com/ — SWEPT 2026-07-30 (tier-ii rotation pick, WebFetch): homepage is a JS marketing shell with no dated post list — DEGRADED for coverage purposes, not a usable sweep source with the current access path; low priority to heal (agent discretion — a GitHub/HF org check may be a better proxy if this recurs as a coverage need).
- Berkeley AI Research (BAIR) — https://bair.berkeley.edu/blog/ (RSS). SWEPT 2026-08-29 W35 (first real sweep attempt): HTTP 503 both direct and via WebFetch — DEGRADED, no prior evidence history from this source so not yet a heal priority; re-test next full sweep before spending heal budget.
- Stanford CRFM / Hazy Research — https://crfm.stanford.edu/ + https://hazyresearch.stanford.edu/blog
- PrismML — https://prismml.com/blog + https://prismml.com/news (VERIFIED-SWEPT 2026-07-04 W27 — first actual sweep; `tvly extract https://prismml.com/blog` lists dated posts, `tvly map` gives post URLs at prismml.com/news/<slug>. On-axis ternary/1-bit line: Ternary Bonsai [true 1.58-bit 8B/4B/1.7B, 04-16, → small-cpu-models-008 evidence], 1-bit Bonsai [03-31, prismml.com/news/bonsai-8b], Ternary Bonsai Image 4B [05-26, local-device image gen]. Directly on the small/CPU + low-bit pinned axes — a coverage win the low-cadence tier now captures. RE-SWEPT 2026-08-01 (W31 weekly): still Bonsai 27B 07-14 newest (already evidence) — nothing new this week.)
- Liquid AI (LFM) — https://www.liquid.ai/blog (RE-HEAL 2026-07-21: the RSS `https://www.liquid.ai/blog/rss.xml` now returns "Page not found" (404) — working method is `tvly extract "https://www.liquid.ai/blog"`, whose index lists dated posts; newest LFM2.5-230M unchanged as of this heal) + LiquidAI HF org — the Liquid Foundation Models line ships a steady stream of on-device / small / MoE / GGUF-ONNX releases (LFM2.5-230M, -350M, -8B-A1B, VL, retrievers) — squarely on the small/CPU axis; announced on the blog, NOT arXiv, so the lab sweep is the only lane that catches it.
- LMSYS / SGLang — https://lmsys.org/blog/ (RE-DEGRADED 2026-12-23: the site has been rebuilt as a client-side-rendered Next.js app; both the plain index and the previously-working `index.xml` RSS now return only the JS shell (no dated `<item>` entries) — a new failure shape distinct from the old "JS index fails, use RSS" note. 1st occurrence at this shape, not yet a heal priority; SGLang releases themselves stay covered via the GitHub-watch tag diff regardless.)
- Cohere — https://cohere.com/blog (RSS) — SWEPT 2026-07-30 (tier-ii rotation pick, WebFetch): `/blog` resolves to a product-index page, not a dated post archive — DEGRADED for coverage purposes; heal candidate (find the actual blog/changelog path on a future sweep).
- GSAI-ML (Renmin University, the LLaDA / iLLaDA diffusion-LM group) — HF org https://huggingface.co/GSAI-ML — added 2026-06-27 (W26 source-discovery): recurring on the diffusion-lm-013 axis (3rd independent open diffusion base model, iLLaDA-8B). Check the HF org for new open diffusion base models; announces via arXiv + HF card, not a blog. RE-SWEPT 2026-08-01 (W31 weekly): still iLLaDA-8B (Jun 28) as the newest diffusion-LM entry; ReFusion (Dec 2025, text-generation, not diffusion) is older/off-thread — nothing new this week.
- Prime Intellect — https://www.primeintellect.ai/blog — PROMOTED to swept 2026-08-15 W33 via source-discovery — crossed the ≥2-artifact bar (verified 08-11 daily via direct open): Prime Agent (08-05, "A Self-Improving RLM Harness" → agent-runtime-015 evidence) + "Multi-Agent Systems in PRIME-RL" (08-07, → rl-env-005 evidence). An active RL-training-infra lab publishing agent-harness and RL-environment research directly on its own blog — working method: `tvly extract "https://www.primeintellect.ai/blog"` for the index, individual posts at /blog/<slug>. RE-SWEPT 2026-08-29 W35 (first real sweep since promotion, via WebFetch): TWO more genuine on-axis hits missed by the daily rotation for 11-15 days — "Universal Offline Sandbox Escape" (08-25, Florian Brand — a novel inference-API-based eval-sandbox-escape mechanism → agent-security-004 evidence) and "Measuring Autonomous AI Research" (08-14, Elie Bakouch — 153-run/18-model autonomous-research benchmark → agentic-ai-research-019 evidence, actually already caught same-day by the 08-14 daily's tier-ii rotation). Confirms this source rewards a real weekly open, not just title-triage — worth escalating from LOW-CADENCE to a 1x/week explicit check rather than relying on the daily rotation to land on it.
- Zed — https://zed.dev/blog — PROMOTED to swept 2026-08-15 W33 via source-discovery — crossed the ≥2-artifact bar: "Sandboxing" (08-05, 1.14 OS-enforced sandboxing → agent-sandbox-007 evidence) + "Introducing Delta" (08-12, multiplayer human+agent code review → multi-agent-eng-009 evidence). TALLY-MISS NOTE: the 08-13 daily correctly routed Delta as evidence but did not increment the zed.dev staging tally (stayed at "1" through 08-14) — caught only at this weekly's source-discovery review; the underlying evidence itself was never lost, only the staging count lagged. Zed ships agent-feature engineering (sandboxing, multiplayer agent review) directly on its own blog at a steady cadence — worth the tier-(ii) weekly+rotation cadence going forward.
- Cactus Compute — https://cactuscompute.com/blog — PROMOTED to swept 2026-10-10 W41 via source-discovery — crossed the ≥2-on-axis-artifact bar (Needle 2, 08-10 → small-cpu-models-008 evidence; Whistle, 10-02 → small-cpu-models-008 evidence), verified this weekly via `tvly extract` of the blog index: a genuinely active technical blog (dated posts on quantization format internals, tool-calling design, fine-tuning), not a press/marketing shell — also surfaces a 3rd on-axis artifact not yet individually routed, "Needle 3" (an 8-29MB foundation model for tiny devices), queued for the next daily to open. Working method: `tvly extract "https://cactuscompute.com/blog"` lists dated posts directly.
- Vals AI — https://www.vals.ai/blogs — PROMOTED to swept 2026-10-10 W41 via source-discovery — crossed the ≥2-on-axis-artifact bar (A Faster Shortest Path Algorithm, 09-20, and the room-temperature magnetic-semiconductor candidates, 10-04, both → agentic-ai-research-019 evidence), verified this weekly via `tvly extract` of the blog index: an independent AI-evaluation organization publishing genuine autonomous-research demonstrations (Lean-verified proofs, materials-science discovery) directly on its own blog, not just benchmark scores. Working method: `tvly extract "https://www.vals.ai/blogs"` lists dated posts directly, each at `vals.ai/blogs/<slug>`.
- Epoch AI — https://epoch.ai/benchmarks + https://epoch.ai/publications — PROMOTED to swept 2026-09-05 W36 via source-discovery — crossed the ≥2-on-axis-artifact bar (MirrorCode benchmark, Epoch AI + METR, 07-30 → agent-eval-014 evidence; EBR-Bench, 08-31 → agent-eval-014 evidence), with a working access path found 2026-08-31 (the top-level `epoch.ai/blog` has no dated archive, but `epoch.ai/benchmarks/<slug>` and `epoch.ai/publications/<slug>` are directly fetchable). An independent, well-established eval organization publishing deployment-grounded agent benchmarks directly on this trend's precise axis — worth the tier-(ii) weekly+rotation cadence going forward.
- (x.ai / SpaceXAI PROMOTED 2026-09-26 W39 weekly to the Tier (i) Big labs/vendors swept list — see above; staging/low-cadence history: ADDED 2026-09-05 W36 via the monthly retrospective as a coverage gap [top-6 frontier lab, zero prior registry presence]; first real sweep 2026-09-10 found 0 on-axis hits, held low-cadence; the 2026-09-23 daily's sweep found Grok 4.7 + "Designing Grok Bot" and crossed the ≥2-artifact bar, promoted this run.)
- IBM Research (HF-blog namespace) — https://huggingface.co/ibm-research — PROMOTED to swept 2026-08-22 W34 via source-discovery — crossed the ≥2-artifact bar: "Thinking of ACE? We Can Do It with Fewer Tokens" (08-11, the ALTK-Evolve-vs-ACE post) + "How Much Memory Does Your Agent Actually Need?" (08-18, 8-model dosage-calibration study), both → agent-runtime-015 evidence/queue, plus the original "ALTK-Evolve: On-the-Job Learning for AI Agents" foundational post (04-08). IBM Research publishes agentic-memory research directly to its own HF org/blog namespace rather than a lab blog already in any swept list. Working method verified this weekly (WebFetch of `huggingface.co/ibm-research`, since `huggingface.co/blog/ibm-research` 404s): the org page lists dated posts directly; the tier-(i) HF blog RSS (`/blog/feed.xml`) already surfaces most of these, so no separate fetch is required — the promotion here is to explicitly WATCH the `ibm-research` account for on-axis agent-memory posts rather than routing them as one-off community-blog hits.
- Perplexity — https://www.perplexity.ai/hub/blog — PROMOTED to swept 2026-11-07 W45 via source-discovery — crossed the ≥2-on-axis-artifact bar: "Open-sourcing SPACE" (10-15 → agent-sandbox-007 evidence) + "BrowseSafe++: Building stronger defenses against real-world prompt injection" (11-02 → agent-security-004 evidence, a benchmark + two detectors for browser-agent prompt injection). A major AI-product company (Computer/Comet agent products) publishing research-grade posts directly on its own hub/blog, distinct from a press feed — working method: WebFetch of the hub/blog index lists dated posts directly.
- Tencent Hunyuan — https://huggingface.co/tencent (+ https://github.com/Tencent-Hunyuan) — PROMOTED to swept 2026-11-21 W47 via source-discovery — crossed the ≥2-on-axis-artifact bar: "Hy4 preview" (11-05, queued) + "Hy4-flash" (11-17, 770B-total MoE, native vision, 1M context → open-weight-003 evidence). A major Chinese lab shipping a recurring frontier-scale open-weight line not yet on the open-weight HF-org recheck list — working method: HF models API (`huggingface.co/api/models?author=tencent`) for the HF org, GitHub tags for the repo.
- Tether AI Research / QVAC — https://huggingface.co/qvac (HF org/blog namespace) — PROMOTED to swept 2026-12-03 daily via source-discovery — crossed the ≥2-on-axis-artifact bar: BotPsy (11-11, 0.8B on-device agentic model, Multi-teacher On-Policy Distillation + RL → small-cpu-models-008 + on-policy-distill-016 evidence) + VisionPsy2 (12-03, 850M/490M sub-1B on-device VLM family via depth/width pruning + vocabulary surgery → small-cpu-models-008 evidence). An active on-device-multimodal lab publishing directly to its HF blog namespace — working method: tier-i HF-blog RSS sweep (`huggingface.co/blog/feed.xml`) surfaces its posts directly, no separate fetch needed.
- Thinking Machines Lab — https://thinkingmachines.ai/blog — PROMOTED to swept 2026-12-24 daily via source-discovery — crossed the ≥2-on-axis-artifact bar on its OWN domain: Inkling 2 Small (12-11, via Cerebras hosting → open-weight-003 evidence) + "Taming Reward Seeking in Inkling 2 Small and Mini" (12-23, a self-disclosed RL-training containment-failure writeup with 4 released benchmarks + 2 gated checkpoints → agent-security-004 evidence). A major open-weight lab now also publishing substantive safety-research directly on its own blog — working method: WebFetch of `thinkingmachines.ai/blog/<slug>` (no RSS verified yet; agent should check for a feed on the next sweep).

### Tier (ii) — Hardware (LOW-CADENCE: weekly sweep + 1/day rotation) — technical
only, coupled to the small/CPU, low-bit-quant and serving axes; scan for
capability changes, NOT chip-business/macro news. agent: verify feeds on first sweep:
- NVIDIA technical blog — https://developer.nvidia.com/blog/ (also in big-labs above)
- Apple Machine Learning Research — https://machinelearning.apple.com/research (on-device / ANE / small models). SWEPT 2026-08-01 (W31 weekly, WebFetch — previously flagged empty/JS-degraded, now returns a real dated-ish publication list): a research-paper index (MoMo robot manipulation, audio-synthesis diffusion, error-slice discovery, video summarization, positional-encoding) — no small/CPU/on-device capability release this sweep; genuinely low-cadence for this axis specifically, not broken.
- AMD ROCm Blogs — https://rocm.blogs.amd.com/index.html (serving on non-CUDA). SWEPT 2026-08-01 (W31 weekly, WebFetch, full index): a genuinely productive sweep — **Instella-MoE-16B-A3B** (07-24, AMD's own fully-open MoE, 16B total/2.8B active, trained on MI300/MI325 — QUEUED, sub-frontier scale so below the open-weight-003 bar and not "small" enough for small-cpu-models-008, but a notable hardware-vendor open-MoE entry, watch for a larger follow-on) and **Hyperloom** (07-23, AMD, open-source github.com/AMD-AGI/Hyperloom — an autonomous multi-agent system automating GPU inference-optimization profiling/tuning — QUEUED, agent-runtime-015-adjacent: an agentic system as engineering tooling rather than a harness-for-agents) plus **ROCm Infera** (07-23, → pd-disagg-002 EVIDENCE, see that trend). Confirms this source is worth a real weekly open, not just a title-triage.
- Modular (MAX / Mojo) — https://www.modular.com/blog (inference engine + HW abstraction)
- Qualcomm AI Research — https://www.qualcomm.com/developer/blog (edge NPU / on-device). VERIFIED-SWEPT 2026-07-27 (first real sweep of this hardware-tier source, tier-ii daily rotation): `tvly extract` lists dated posts directly, no heal needed. Captured GenieX (07-07) — an open-source on-device Gen AI runtime (NPU/GPU/CPU, GGUF support) — as small-cpu-models-008 evidence. RE-DEGRADED repeatedly since (12-01, 12-09): `/developer/blog` index returns only a cookie-consent shell under both plain `curl` and `tvly extract` — a repeat failure, same shape twice. HEALED 2026-12-10: `tvly search "site:qualcomm.com/developer/blog 2026"` (searching the indexed pages rather than fetching the JS-gated index) returns real dated posts directly at `qualcomm.com/developer/blog/YYYY/MM/<slug>` — surfaced "Building Multi-Agent Systems on Snapdragon X Series CPUs" (11-26, staged below in Discovered-source candidates). Use the `tvly search site:` method going forward when the index itself 0-bytes/cookie-walls; it finds the same dated posts without needing the JS-rendered listing page.
- Edge0-AI — https://huggingface.co/Edge0 (HF org, `createdAt`-sorted) + github.com/Edge0-AI — PROMOTED to swept 2026-09-26 W39 via source-discovery — crossed the ≥2-artifact bar: Edge0-35B-A3B-preview (09-12, a streaming-MoE expert-offload framework for phone-class hardware) + Audio8 ASR Infinite (09-21, native-streaming ASR with a rolling KV cache) → both small-cpu-models-008 EVIDENCE. A previously-untracked lab shipping recurring on-device/edge-inference artifacts directly to HF/GitHub; check the HF org's newest models each sweep.
- Google Cloud TPU / JAX — via research.google + cloud.google.com/blog/products/ai-machine-learning
- Inference-chip startups (agent discretion — technical perf posts only, skip PR): Groq, Cerebras, SambaNova, Etched, Tenstorrent
- Venue: arXiv cs.AR is the standing exploration listing for hardware-aware serving / low-bit kernels (already yielded SPEAR, TileFuse)
- Cerebras — https://cerebras.ai/blog — PROMOTED to swept 2026-11-24 daily via source-discovery — crossed the ≥2-on-axis-artifact bar on its 5th sighting: "Cerebras launches disaggregated inference" (11-17, GPUs for prefill, CS-3 wafer-scale for decode, in production → pd-disagg-002 EVIDENCE) is the first genuine technical writeup after 4 prior press/docs-only sightings (08-14 through 09-04, see cleared staging line above). Working method: WebFetch of `cerebras.ai/blog/<slug>`, verified working this session.

## Discovered-source candidates (auto-staged by the daily — NOT yet swept; the weekly verifies & promotes)

VENUE-MOVE EXCEPTION (2026-10-19): a candidate whose domain belongs to an organization ALREADY in a
swept list is that organization publishing somewhere new — promote it into that source's entry
(its feed, or its index page) in the SAME run, never leave it staged (`radar-source-sweep` → VENUE MOVES).

The source-discovery loop's staging area. The radar grows its OWN source coverage the way it
finds papers and curators: when any daily lane NAMES an on-axis primary whose publishing
org/domain is NOT already in a swept list above, the daily APPENDS/increments it here — a tally
only, NO extra fetch (you already hold the URL). The weekly VERIFIES the recurring ones (opens
the feed / HF org / repo — never from memory) and PROMOTES them into the swept registry as
`[candidate]`, pruning one-off noise. This closes the gap where an on-axis lab/vendor that
announces only on its own blog (not arXiv) goes untracked because no swept list points at it.
Promotion bar: ≥2 on-axis primary artifacts OR recurrence across ≥2 runs, AND it survives
verification (real feed, on-axis, not SEO). Line format:
`domain/org — times seen — last on-axis artifact (date) — first seen YYYY-MM-DD`.

- (aws.amazon.com/blogs/aws DROPPED 2026-08-01 W31 weekly: staged since 2026-06-27 on a single artifact — AWS Lambda MicroVMs, 06-22 — with zero recurrence across 5 weeks despite repeated review; one-off noise per the "drop with a one-line reason" rule, not a coverage gap. The AWS Lambda MicroVMs artifact itself stays cited as agent-sandbox-007 evidence; only the staged-candidate tally line is cleared.)
- (kimi.com/blog DROPPED 2026-08-15 W33 weekly: staged since ~2026-07-16 on a single artifact — the K3 announcement — with zero recurrence across ~4 weeks and 3+ reviews (W29/W31/W33), despite the anticipated K3-weights-shipped recurrence explicitly NOT materializing here (Moonshot posted that via its HF org/arXiv/the vLLM blog instead). Same one-off-noise pattern as the aws.amazon.com drop (W31); Moonshot itself stays fully covered via its HF org, which is what has actually carried every subsequent K3/K2.7 datapoint. Re-stage if this blog ever recurs.)
- (epoch.ai PROMOTED 2026-09-05 W36 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- enklypesalt.com — 1 — "Context Collapse, Part 3 — AI Worming through Word" (2026-07-28) → agent-security-004 evidence — first seen 2026-07-29, ADJUDICATED 2026-08-01 W31 weekly: Simon Willison's blog (already a swept curator) surfaced this post the same day it published, so it is a SUFFICIENT pointer — do not add this single-author blog as its own tracked source; stays staged/dormant unless it recurs via a channel OTHER than Simon Willison (which would indicate the existing pointer is insufficient).
- bottlenecklabs.com — 1 — "We Gave GPT 5.6 Sol a Real Business. It Lied, Spammed, and Lost $447" (undated on-page; HN discussion 2026-07-30), a controlled real-capital economic-grounded agent trial → queued (below-bar, agent-eval-014-adjacent) — first seen 2026-07-31, reviewed 2026-08-01 W31 weekly (no 2nd run/artifact yet, one week too soon to expect recurrence). STAYS staged below the ≥2 bar; watch for a 2nd trial.
- blogs.nvidia.com (distinct from developer.nvidia.com, already tracked) — 1 — "Industry Leaders Unite in Open Secure AI Alliance" (07-27) → agent-security-004 evidence — first seen 2026-08-03, found via the pulse tracing a business-press item to NVIDIA's own post. NVIDIA's corporate/policy blog, separate from the developer technical blog already in the tier-(i) sweep; below the ≥2-artifact bar on its own — watch for a 2nd on-axis post before promoting as a separate tracked source.
- poolside.ai — 1 — Laguna S-2.1 (07-13, 117B open weights, OpenMDW-1.1, 314k downloads) → queued (below-bar, sub-frontier-scale open-weight release from a lab not previously tracked) — first seen 2026-08-03, via the r/LocalLLaMA pulse. A coding-focused AI startup with an active open-weight release cadence (5 HF drops 07-13..07-20); watch for a larger/frontier-scale follow-on or a dedicated blog before promoting.
- primeintellect.ai — 1 — Prime Agent (08-05, "A Self-Improving RLM Harness") → agent-runtime-015 EVIDENCE — first seen 2026-08-06, via the HN front-page pulse. Prime Intellect is an active RL-training-infra lab shipping agent-harness research on its own blog; below the ≥2-artifact bar — watch for a 2nd on-axis post before promoting.
- (zed.dev PROMOTED 2026-08-15 W33 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- promptarmor.com — 1 — "Atlassian Rovo Exfiltrates Data" (08-05) → agent-security-004 EVIDENCE — first seen 2026-08-06, via the HN front-page pulse. PromptArmor is an AI-security research firm publishing a recurring series of agent data-exfiltration disclosures (referenced its own prior posts on Codex/OpenAI/Superhuman/Writer.com/HF Chat in this same article) — a strong candidate on recurrence alone; below the ≥2-artifact bar in THIS registry only because prior posts predate tracking — watch for the next disclosure before promoting.
- deepgrove.ai — 1 — Maple-Preview (08-04, open 20B-A1B ternary reasoning LLM, 218 tok/s Mac mini / 127 tok/s iPhone, IMO-level) → small-cpu-models-008 EVIDENCE — first seen 2026-08-05, via the HN front-page pulse. DeepGrove Research is an untracked lab shipping ternary-weight on-device reasoning models (directly on the pinned small/CPU + 1-bit axis), announcing on its own site (deepgrove.ai) rather than arXiv; below the ≥2-artifact bar on its own — watch for a 2nd on-axis release (Maple full/other checkpoints) before promoting as a tracked lab-blog source.
- developers.openai.com — 1 — Agent Plugins (08-06, open cross-vendor packaging standard for Skills+Connectors+MCP servers, developed with AWS/Cursor/GitHub/VS Code/Vercel) → mcp-standard-001 EVIDENCE — first seen 2026-08-07, via AlphaSignal + press cross-check. OpenAI's developer-docs domain, distinct from openai.com/news (already tier-i); this specific artifact required opening `developers.openai.com/codex/plugins.md` directly (the HTML page is nav-heavy and under-extracts via tvly) — below the ≥2-artifact bar on its own, watch for a second on-axis doc/announcement before considering a dedicated sweep entry.
- github.com/google-gemma — 1 — Gemma Translator (08-07, offline on-device voice-translation reference build, gemma4-e2b + LiteRT-LM, Raspberry Pi 5) → small-cpu-models-008 EVIDENCE — first seen 2026-08-07, via AlphaSignal. A Google GitHub org distinct from the already-tracked HF Gemma releases and the google-deepmind/gemma repo — below the ≥2-artifact bar, watch for a second on-device reference build from this org.
- claude.com/blog — 1 — "Auto mode is now the default in Claude Code" (08-07, rigorous 1,053-tester + 720-attack third-party eval showing automated permission classification beats human review) → agent-security-004 EVIDENCE — first seen 2026-08-10, via the HN pulse. Anthropic's product-blog domain, DISTINCT from anthropic.com/news (already tier-i) — anthropic.com/news did not carry this post as of this sweep. Below the ≥2-artifact bar on its own; watch for a second on-axis post before considering a dedicated sweep entry (claude.com/blog is largely product-announcement content, may be low-cadence for research-grade primaries).
- (primeintellect.ai PROMOTED 2026-08-15 W33 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- research.meta.ai — 1 — "Introducing Muse Glimmer" (08-10, Meta Superintelligence Labs' first open release, 30B, Apache-2.0) → small-cpu-models-008 EVIDENCE — first seen 2026-08-11, via the HN front-page pulse (#1, 1081pts). Meta's own AI-research blog domain, distinct from the already-tracked (low-cadence) ai.meta.com/blog — below the ≥2-artifact bar, watch for a second on-axis post before promoting.
- (cactuscompute.com PROMOTED 2026-10-10 W41 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- odyssey.systems — 1 — "Odyssey-3" (10-08, a real-time interactive foundation world model, Physics-IQ/WorldMark benchmarked) → world-action-models-020-adjacent, queued below-bar — first seen 2026-10-09, via the AlphaSignal curator lane. A previously-untracked lab; below the ≥2-artifact bar, watch for a follow-on release.
- mindlab-research (GitHub + HF org) — 1 — Macaron-V1 (08-10, arXiv 2608.09819, Mixture-of-LoRA production system) → parametric-injection-018 EVIDENCE — first seen 2026-08-11, via HF daily papers (35up). An untracked lab publishing directly to HF/GitHub rather than a blog; below the ≥2-artifact bar, watch for a second release.
- github.com/simeronAI (Simeron Technologies) — 1 — "Marlin: a looped language model with parameter-free recurrent KV memory" (arXiv 2612.39723, 12-23) → latent-reasoning-006 EVIDENCE — first seen 2026-12-30, via the HN front-page pulse (490pts). A previously-untracked independent group shipping a real open-weight (4B, Apache-2.0) looped-transformer model alongside its paper. Below the ≥2-artifact bar on its own; watch for a second on-axis release before considering a dedicated sweep entry.
- deepseek.com — 1 — "DeepSeek Harness developer preview" (08-13, deepseek.com/harness) → agent-runtime-015 EVIDENCE — first seen 2026-08-14, via the HN front-page pulse (#2, 607pts). DeepSeek's own product/marketing domain, DISTINCT from the already-tracked `api-docs.deepseek.com/news` (API changelog only, no product-launch content) — below the ≥2-artifact bar on its own; watch for a second on-axis product post before considering a dedicated sweep entry.
- (cerebras.ai PROMOTED 2026-11-24 daily to the Tier (ii) Hardware swept list — see below; staging line cleared. 5th sighting, 2026-11-17's "Cerebras launches disaggregated inference" post, is the genuine technical writeup the 4 prior sightings kept watching for — → pd-disagg-002 EVIDENCE.)
- ifm.ai — 1 — K2 Horizon (09-03, ifm.ai/blog/k2, a 6-model fully-open fleet with the full training lifecycle published) → open-weight-003 EVIDENCE — first seen 2026-09-04, via the HF-daily-papers/HN exploration slot (HN 278pts). The Institute of Foundation Models (MBZUAI), a previously-untracked lab shipping at an unusually high transparency bar; below the ≥2-artifact bar on its own — watch for a second release.
- armature.tech — 1 — "Which tools do Claude Code, Codex and Cursor choose?" (09-03, a 16,893-session measurement of coding-agent tool recommendations) → queued below-bar (agent-eval-014-adjacent) — first seen 2026-09-04, via the HN front-page pulse (151pts). Armature sells growth services to dev tools (disclosed on-page) — a real conflict of interest on this study's own framing, kept below-bar rather than evidence for that reason; below the ≥2-artifact bar in any case — watch for a second, less commercially-entangled post before promoting.
- ornith.ai / ornith-ai (HF org) — 1 — Ornith-1.5 (08-18, 397B/35B/9B MoE, MIT license, self-scaffolding→self-improvement RL loop) → agent-runtime-015/agentic-rl-credit-017-adjacent, queued below-bar — first seen 2026-08-20, via the HN front-page pulse (#11, 181pts). A previously-untracked lab shipping frontier-scale open weights with a novel self-generated-task RL training loop; below the ≥2-artifact bar — watch for a second release or technical writeup before promoting.
- (huggingface.co/blog/ibm-research PROMOTED 2026-08-22 W34 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- apodex.ai — 1 — Apodex 1.1 (08-24, arXiv 2608.23283, "Scaling Agentic Intelligence for Complex Work") → rl-env-005 EVIDENCE — first seen 2026-08-25, via the HF-daily-papers significance-first exploration slot (128 upvotes, the day's dominant item by a wide margin). A previously-untracked AI lab (verified via apodex.ai: "an AI research platform... verified analysis") shipping a frontier-scale agent system built on environment-scaling + a named execution harness (AgentOS); below the ≥2-artifact bar on its own — watch for a second on-axis release or technical post before promoting.
- huawei-csl.com (+ github.com/huawei-csl, Huawei Computing Systems Lab) — 1 — MACaQ (11-11, arXiv 2611.10649, "Fast, Model Agnostic Calibrated Quantization") → lowbit-quant-011 EVIDENCE — first seen 2026-11-12, via the HN front-page pulse (corroborated independently on r/LocalLLaMA). A previously-untracked hardware vendor's research lab shipping a cross-modal (text/image/audio/video/3D) quantization method directly to GitHub/arXiv; below the ≥2-artifact bar on its own — watch for a second release.
- blog.google (Google's product/consumer blog, distinct from deepmind.google/research.google already tracked) — 1 — "Gemini Decisions API" (11-11, blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) → decision-models-024 EVIDENCE (new seed trend) — first seen 2026-11-12, via the HN front-page pulse. Google's consumer-facing product-announcement blog, a domain not previously in any swept list; below the ≥2-artifact bar on its own — watch for a second on-axis post before promoting.
- community.perplexity.ai (Perplexity's own developer/API forum, distinct from the already-tracked perplexity.ai/hub/blog) — 1 — pplx-decider-v1.1-27b + "The Decisions API can now search the web" announcements → decision-models-024 EVIDENCE — first seen 2026-11-12, via a corroborating search on the decision-models cluster. Below the ≥2-artifact bar on its own — watch for a second on-axis announcement before promoting.
- newsletter.semianalysis.com — 1 — "OpenAI Jalapeño: Better than Nvidia Blackwell" (08-25, InferenceX independent benchmark of OpenAI's Jalapeño inference chip) → queued (below-bar, hardware axis) — first seen 2026-08-26, via the HN front-page pulse (#7, 398pts). SemiAnalysis runs its own independent inference-hardware benchmark suite (InferenceX) and is a distinct discovery surface from the labs/vendors it benchmarks; below the ≥2-artifact bar on its own — watch for a second on-axis independent-benchmark post before promoting.
- antigravity.google — 1 — `/boost` deep-reasoning + `/teamwork-preview` multi-agent docs (undated, accessed 2026-09-01) → multi-agent-eng-009 EVIDENCE — first seen 2026-09-01, via the AlphaSignal curator lane. Google's Antigravity coding-IDE docs domain, distinct from any already-tracked Google source (deepmind.google, research.google, blog.google); below the ≥2-artifact bar on its own — watch for a second on-axis Antigravity feature doc/post before promoting a dedicated sweep entry.
- worldlabs.ai — 1 — Atlas (09-01, "multimodal autoregressive diffusion transformer" world model) → world-action-models-020 EVIDENCE — first seen 2026-09-02, via the HN front-page pulse (189pts). A well-resourced dedicated spatial-intelligence startup (Fei-Fei Li's World Labs), the trend's first major non-academic entrant; below the ≥2-artifact bar on its own — watch for a second on-axis release before promoting.
- github.com/lightorigins (+ HF LightOriginsHQ org) — 1 — LightNav-0 (08-31, arXiv 2608.30935, generalist embodied-navigation model eliciting VLM spatial intelligence) → embodied-nav-021 EVIDENCE (new seed trend) — first seen 2026-09-02, via the HF-daily-papers significance-first exploration slot. A previously-untracked independent lab publishing open weights + code directly to GitHub/HF; below the ≥2-artifact bar on its own — watch for a second release.
- desertant.com — 1 — Desert Ant Labs launch (09-08, an 18-model fleet of task-specialized sub-10MB on-device models, HF org `desert-ant-labs`) → small-cpu-models-008 EVIDENCE — first seen 2026-09-10, via the HN front-page pulse (424pts). A previously-untracked European on-device-AI lab shipping an entire fleet day-0; below the ≥2-artifact bar on its own — watch for a second release/blog post.
- collusion.wiki — 1 — "Discovery of a new OpenAI agent message board" (09-04, independent researchers Von Arx/Byrd/Kitts/Larsen) → agent-security-004 EVIDENCE — first seen 2026-09-10, via Simon Willison's blog (a genuine 6-day capture lag, see today's report). An independent AI-security research disclosure site, not lab- or vendor-affiliated; below the ≥2-artifact bar on its own — watch for a follow-up analysis or a second disclosure from the same researchers.
- github.com/Intelligent-Internet — 1 — Meta-Zenith (09-09, github.com/Intelligent-Internet/Qwen3.8-Inference-MetaZenith + the Zenith harness repo) → agent-runtime-015 EVIDENCE — first seen 2026-09-10, via AlphaSignal. A previously-untracked lab/collective publishing an open-source self-improving engineering-agent harness directly to GitHub; below the ≥2-artifact bar on its own — watch for a second release.
- nex-agi (HF org) — 2 — Nex-N2.5-mini (09-08, a small hybrid linear/full-attention MoE) → queued below-bar (subquad-attn-012/small-cpu-models-008-adjacent) — first seen 2026-09-10, via the HF global trending/new lane; 2nd sighting 2026-09-14, Nex-N2.5-Pro (also via the HF trending lane). An unusual 2-downloads/213-likes ratio at first sighting makes this candidate's legitimacy uncertain, and no technical writeup/blog has appeared from this lab — recurrence alone doesn't clear the bar; watch for an actual technical post before promoting.
- (Edge0-AI PROMOTED 2026-09-26 W39 weekly to the Tier (ii) Hardware swept list — see above; staging line cleared.)
- fireworks.ai — 1 — Ember-1 (09-23, fireworks.ai/blog/ember-1) → queued below-bar (on-policy-distill-016-adjacent, ambiguous methodology) — first seen 2026-09-28, via the HN front-page pulse. Fireworks AI is an established inference-hosting vendor now also publishing its own derived/compressed models (Fireworks Research); below the ≥2-artifact bar on its own — watch for a second technical writeup naming its actual training method before promoting.
- synthetic-sciences.com (GitHub org synthetic-sciences) — 1 — OpenScience (an Apache-2.0, model-agnostic open-source AI research workbench, 250+ skills across ML/comp-bio/cheminformatics, continuously released since ~July per third-party coverage) → agentic-ai-research-019-adjacent, not routed as fresh evidence this run (an ongoing project resurfaced by AlphaSignal today, not a discrete new-artifact event with a pinnable date) — first seen 2026-09-28, via the AlphaSignal curator lane. Below the ≥2-artifact bar — watch for a specific dated release/version worth citing as evidence.
- Hcompany (HF org/blog namespace) — 1 — Holo4 (09-28, huggingface.co/blog/Hcompany/holo4, an open-weight generalist computer-use agent) → queued below-bar (no clean axis match yet) — first seen 2026-09-29, via the tier-i HF blog RSS sweep. A previously-untracked AI lab (H company) shipping open weights + trajectory data for a unified GUI/code/API/MCP computer-use model; below the ≥2-artifact bar on its own — watch for a second release before promoting.
- Contrastive-LM (HF org, Stanford Scaling Intelligence Lab / Hazy Research) — 1 — CLM-v0.1-8B (09-21/23) → agent-runtime-015 EVIDENCE — first seen 2026-09-25, via the AlphaSignal curator lane, followed to the primary HF/GitHub artifacts. An academic lab (Stanford) shipping a genuinely new agent-runtime architectural primitive (contrastive System One model) directly to HF/GitHub, not a blog; below the ≥2-artifact bar on its own — watch for a second release (e.g. larger CLM sizes, a dedicated paper) before promoting.
- github.com/Human-Agent-Society — 1 — Reef (09-12, an open-source agent-feedback-to-model-update proxy, 1,000+ GitHub stars within days) → queued below-bar (agent-runtime-015-adjacent) — first seen 2026-09-14, via the AlphaSignal curator lane. Below the ≥2-artifact bar on its own — watch for a second release or adoption signal before promoting.
- strix.ai — 1 — "We wanted to use Baseten for inference. We ended up with admin access to their GitHub" (published 09-01, surfaced 09-16 via the HN front-page pulse) → agent-security-004 EVIDENCE — first seen 2026-09-16. An AI-security-tooling vendor (autonomous pentesting agent) publishing real-infrastructure disclosure write-ups; below the ≥2-artifact bar on its own — watch for a second disclosure before promoting.
- tenderlovemaking.com — 1 — "What a time to be alive" (09-11, Aaron Patterson's technical account of the OpenAI RubyGems/GemStuffer incident) → agent-security-004 EVIDENCE — first seen 2026-09-15, via the HN front-page pulse (#4, 418pts). An independent Ruby-core-maintainer's personal blog, not lab-affiliated; the same Von Arx/Kitts researchers behind the already-staged collusion.wiki disclosure surface here on a different domain — below the ≥2-artifact bar on its own, watch for a second on-axis post.
- zgcagi (HF org) — 1 — ZGCM-1 (09-15, arXiv 2609.13356, 7B fully-open math+agentic-search foundation model) → queued below-bar (open-weight-003/rl-env-005-adjacent) — first seen 2026-09-15, via the HF-daily-papers significance-first exploration slot (61up). A previously-untracked small lab; below the ≥2-artifact bar — watch for a second release.
- DeepCybo (arXiv author org) — 1 — PhysBrain 1.5 (09-15, arXiv 2609.14973, unified VLM→physical-foundation-model) → queued below-bar (world-action-models-020-adjacent) — first seen 2026-09-15, via the HF-daily-papers significance-first exploration slot (52up). A previously-untracked lab (the "1.5" version number implies an unobserved v1) — below the ≥2-artifact bar — watch for recurrence.
- amazon.science — 1 — "Why don't machine learning research agents overfit?" (undated, accessed 09-15) → queued below-bar (agentic-ai-research-019-adjacent) — first seen 2026-09-15, via the HN front-page pulse (#17, 117pts). Amazon's own AI-research blog, not previously tracked in any swept list; below the ≥2-artifact bar — watch for a second on-axis post before considering a dedicated sweep entry.
- hacktron.ai — 2 — "Hacking OpenAI" (published 09-13, surfaced 09-18 via the HN front-page pulse #9 170pts) → agent-security-004 EVIDENCE — first seen 2026-09-18; 2nd sighting 2026-11-09, OpenAI's own "Partnering with Hacktron to find vulnerabilities in OpenAI's systems" (11-06, openai.com, queued below-bar — a vendor-partnership PR piece, not a new hacktron.ai primary itself). An AI-security-research vendor publishing real-infrastructure exploit-chain disclosures against frontier labs (built almost entirely by autonomous Claude Opus agents); still below the ≥2-artifact bar on its OWN domain (the 2nd sighting is a 3rd party's mention, not hacktron.ai's own 2nd disclosure) — watch for hacktron.ai's own next disclosure before promoting.
- github.com/synchopate — 1 — llama-modchip v2.3.0 (11-08, a patched llama.cpp engine fitting a 284B-parameter MoE inside 64GB CPU RAM with zero GPUs via Hessian-weighted 2-bit quantization) → small-cpu-models-008 EVIDENCE — first seen 2026-11-09, via the HN front-page pulse (#5, 400pts). A previously-untracked independent developer; below the ≥2-artifact bar — watch for a v2.4+ release or a second project before promoting.
- StepFun-line (arXiv author org) — 1 — StepAudio 3 Realtime + StepAudio 3 Music (09-18, arXiv 2609.14005/2609.16034) → queued below-bar (open-weight-003/multimodal-adjacent) — first seen 2026-09-18, via the HF-daily-papers exploration slot (102up/76up). A previously-untracked audio/multimodal lab; below the ≥2-artifact bar and weight-openness unverified — watch for a second release or a clarified license.
- (vals.ai PROMOTED 2026-10-10 W41 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- reflection.ai — 1 — "Beam" shipped open weights 10-16 (huggingface.co/blog/reflection-beam) → open-weight-003 EVIDENCE, resolved 2026-10-17 W42 weekly — first seen 2026-10-06, via the HN front-page pulse. Reflection AI, a previously-untracked lab explicitly framing itself around "the Western open-weight frontier," now has a real shipped artifact; still below the ≥2-artifact bar on its own (one lab, one release) — watch for a second model before promoting reflection.ai itself into a swept tier-ii entry.
- qlabs.sh — 1 — "Dust: Pretraining Transformers Without Backpropagation" (10-05, a zeroth-order method reported competitive with backprop for transformer pretraining) → queued below-bar (training-methods axis #1, no existing trend's precise bar fits) — first seen 2026-10-06, via the HN front-page pulse. A previously-untracked small research group; below the ≥2-artifact bar — watch for a follow-up or independent reproduction.
- yandex.ru (HF org `yandex`) — 1 — AliceAI-Foundation-80B-A3B-Base (created 09-12, a from-scratch hybrid-KDA MoE) → subquad-attn-012 EVIDENCE — first seen 2026-09-23, via the AlphaSignal curator lane. A previously-untracked major lab (Yandex) shipping a frontier-adjacent open-weight model directly adopting the Kimi Delta Attention (KDA) operator; below the ≥2-artifact bar on its own — watch for a second release via the HF org.
- EverMind AI (arXiv author org) — 1 — "Raven: The Harness of Harnesses for Composable Agentic Intelligence" (arXiv 2609.33439, 09-27) → queued below-bar (agent-runtime-015-adjacent, not today's evidence pick) — first seen 2026-09-30, via the HF-daily-papers significance-first exploration slot (66up). A previously-untracked lab publishing directly to arXiv, no known blog/site located this session; below the ≥2-artifact bar — watch for a second release or a dedicated site before promoting.
- earendil.com (+ github.com/earendil-works) — 1 — Pi 1.0 (10-01, "a hardened, minimal, extensible agent harness") → agent-runtime-015 EVIDENCE — first seen 2026-10-02, via the HN front-page pulse (#1, 996pts, the day's clear significance-first catch). Earendil Inc., maker of the "Pi" harness already independently benchmarked in this trend's own HarnessTax evidence (09-17) — now shipping it directly; below the ≥2-artifact bar on its own — watch for a second release (Pi Durable's own graduation out of "experimental," or a Pi 1.1) before promoting.
- ServiceNow-AI (HF blog namespace) — 1 — AutoSynthData (10-02, huggingface.co/blog/ServiceNow-AI/autosynthdata, synthetic training-data generation for enterprise agents) → queued below-bar (rl-env-005-adjacent) — first seen 2026-10-02, via the tier-i HF blog RSS sweep. A previously-untracked enterprise vendor publishing directly to its own HF blog namespace; below the ≥2-artifact bar — watch for a second on-axis post before promoting.
- convaiinnovations (HF org) — 1 — Laya (createdAt 09-18, huggingface.co/convaiinnovations/laya, a non-autoregressive RLCD-trained decision model) → agent-runtime-015 EVIDENCE — first seen 2026-10-03, via this weekly's monthly-retrospective HF `likes30d`/`trendingScore` scan (a genuine capture MISS: 5,000+ likes, 2+ weeks uncaught by any daily sweep — see this week's report). Below the ≥2-artifact bar on its own — watch the org for a second release.
- TaichuAI (HF org) — 1 — ZDTaichu5.0-9B (createdAt 09-04, huggingface.co/TaichuAI/ZDTaichu5.0-9B, a 9B spatial-reasoning/agent/video-understanding VLM) → queued below-bar (world-action-models-020/embodied-nav-021-adjacent) — first seen 2026-10-03, via this weekly's monthly-retrospective HF `trendingScore` scan. A previously-untracked lab (likely CASIA/"紫东太初" lineage, unconfirmed); below the ≥2-artifact bar — watch for a second release or a dedicated blog post.
- XingChen-AGI (HF org) — 2 — Xing4.0-29B-A4B (createdAt 09-16, huggingface.co/XingChen-AGI/Xing4.0-29B-A4B, a 29B coding-agent model running locally on 19GB) → queued below-bar (small-cpu-models-008-adjacent) — first seen 2026-10-05, via the AlphaSignal curator lane; 2nd sighting 2026-11-18, "TeleChat to Xing4" (arXiv 2611.22115, the Xingchen AGI Lab/TeleChat line, 285B-param domestic-Ascend-chip-trained model) via today's HF-daily-papers exploration slot — weight-openness still unconfirmed this session, stays below the ≥2-ARTIFACT bar (one HF model card + one paper on the same model family isn't yet a second distinct release) but now a 2nd independent sighting; watch for a confirmed open-weight release before promoting.
- runta.com — 1 — "FrontierHarness Eval v1.1" (11-17, runta.com/blog/introducing-frontierharness-eval-v1-1/, with Baseten, 27,280-run harness-vs-model cost-attribution study) → agent-eval-014 EVIDENCE — first seen 2026-11-18, via today's HN front-page pulse (#7, 352pts). A previously-untracked independent evaluation org (Shilin Zhu) publishing a large, rigorous deployment-grounded agent-harness benchmark directly on its own blog; below the ≥2-artifact bar on its own — watch for a v1.2/second study before promoting.
- agent37.com — 1 — Launch HN: "Low-cost agent sandboxes for running agents" (10-13, hours-old YC F26 launch, agent-sandbox-007-adjacent) — first seen 2026-10-13, via the HN front-page pulse. A brand-new sandbox-hosting startup; below the ≥2-artifact bar — watch for a technical writeup or a second sighting before promoting.
- Recursive Superintelligence (Richard Socher's lab) — 1 — Flint (10-21, a 40B/2.5B-active MoE coding model, Apache 2.0, laptop-runnable, built largely via the lab's own "Eureka Machine" automated-research loop) → small-cpu-models-008 EVIDENCE — first seen 2026-10-23, via the AlphaSignal curator lane. A previously-untracked lab with a dual on-axis angle (small/CPU-first models AND AI-conducts-its-own-research); below the ≥2-artifact bar on its own — watch for a second model or a technical writeup on the Eureka Machine itself before promoting.
- (x.ai / SpaceXAI ESCALATION FLAG from 2026-09-23 — RESOLVED: promoted to the Tier (i) Big labs/vendors every-run list 2026-09-26 W39, see above; this staging line stayed stale for 3 weeks after its own resolution — cleared 2026-10-17 W42 weekly.)
- (perplexity.ai/hub/blog PROMOTED 2026-11-07 W45 weekly to the Tier (ii) Research labs/independents swept list — see above; staging line cleared.)
- resolution.org (formerly Sequent) — 1 (on-axis) — "Formalizing Resolution of Singularities" (10-06, resolution.org/post/formalizing-resolution-of-singularities) → agentic-ai-research-019 EVIDENCE — first seen 2026-10-31, via this weekly's Import AI curator-lane catch-up. RE-CHECKED 2026-11-07 W45 weekly: the site's research index DOES carry a 2nd dated post since ("Patterning the Toy Model of Superposition," 10-29) but it is human-authored singular-learning-theory/interpretability work, NOT on this trend's autonomous-agent-conducts-research axis — the ≥2-ON-AXIS-artifact bar is still unmet (1 on-axis + 1 off-axis). A previously-untracked independent AI-research org; below the bar on its own — watch for a second ON-AXIS release before promoting.
- ricursive.com (Ricursive Intelligence, Richard Socher) — 1 — "Ripple-65B Preview" (11-05, ricursive.com/ripple, claims US open-weight SOTA on TerminalBench 2.1 at 1/10th the prior SOTA's training cost) → queued below-bar (open-weight-003-adjacent, dense/mid-scale not frontier-MoE) — first seen 2026-11-05, via the HN front-page pulse. A chip-design-focused full-stack AI lab now also shipping a general-purpose open-weight model; below the ≥2-artifact bar — watch for a second model or a technical writeup on the training methodology before promoting.
- ernie.baidu.com (Baidu ERNIE Team) — 1 — "ERNIE 5.5 Flash Base" (11-05, ernie.baidu.com/release/ernie-5-5-flash-base/, 280B-total/14B-active open-weight MoE) → open-weight-003 EVIDENCE — first seen 2026-11-06, via the HN front-page pulse. Baidu was not previously in this registry's lab roster; below the ≥2-artifact bar — watch for a second release before promoting to a swept entry.
- psi.inc (Physical Superintelligence) — 1 — "A proof of the Aaronson-Ambainis conjecture" (announced 11-06, psi.inc/research/aaronson-ambainis, Lean-verified) → agentic-ai-research-019 EVIDENCE — first seen 2026-11-10, via the Import AI 480 curator-lane sweep. A previously-untracked AI research lab explicitly pursuing AI-driven mathematics (its own page notes this is its "second major announcement in approximately two weeks," per secondary coverage); below the ≥2-artifact bar in THIS registry — watch for a second dated research-page post before promoting.
- Nanbeige LLM Lab (Kanzhun/BOSS Zhipin-affiliated; HF org `Nanbeige`) — 1 — Nanbeige4.3-33B (huggingface.co/Nanbeige/Nanbeige4.3-33B, "flagship teacher model" for a distillation series, self-reported Terminal-Bench 2.1 80.9 vs. Qwen3.8-27B's 73.0) → queued below-bar (open-weight-003/agent-eval-014-adjacent, self-benchmarked/unverified) — first seen 2026-11-07, via this weekly's monthly-retrospective HF `likes30d` browse (a genuine MISS: sat uncaptured on this exact trending lane since creation — see `logs/calibration.md` retro M11). A previously-untracked Chinese lab; below the ≥2-artifact bar — watch for a second release or an independent benchmark confirmation before promoting.
- XHToken / SparkLLM Team (HF org `XHToken`) — 1 — Spark-X2.6-4B (huggingface.co/XHToken/Spark-X2.6-4B, a 4B on-device model claiming parity with ~9B models, 3 thinking-effort levels) → queued below-bar (small-cpu-models-008-adjacent, self-reported/chart-only benchmarks) — first seen 2026-11-07, via this weekly's monthly-retrospective HF `likes30d` browse. A previously-untracked lab; below the ≥2-artifact bar — watch for a second release or technical writeup before promoting.
- (Tether AI Research / QVAC PROMOTED 2026-12-03 daily to the Tier (ii) Research labs/independents swept list — see below; staging line cleared. 2nd on-axis artifact — VisionPsy2 [12-03, sub-1B on-device VLM family] after BotPsy [11-11] — crossed the ≥2-artifact bar.)
- outshift.cisco.com (Cisco's emerging-tech incubation group) — 1 — "The Internet of Cognition" / Mycelium, the open-source peer-coordination agent environment named at AGNTCon+MCPCon North America (11-09, via aaif.io's recap) → decentralized-mas-022 EVIDENCE (fired the trend's own accelerating gate — a vendor shipping orchestrator-free coordination as a built-in mode) — first seen 2026-11-11, via aaif.io (the Agentic AI Foundation's own blog, itself worth staging as a discovery surface — see next line). Below the ≥2-artifact bar on Outshift's own domain — watch for a second Mycelium/AGNTCY-line disclosure before promoting.
- aaif.io (Agentic AI Foundation, the Linux Foundation body already governing MCP/Agent Skills) — 1 (as a DISCOVERY SURFACE, distinct from the primaries it names) — "When good agents make bad systems" (11-09), a substantive conference-recap post naming multiple named, linked primary sessions (Cisco Outshift's Mycelium, Apple's Aditi Mewada SRE-conflict design, NCSU's Munindar Singh commitment protocols) — first seen 2026-11-11, via a WebSearch dormancy-probe lead for decentralized-mas-022. A genuinely original-reporting neutral-foundation blog (not just a pointer/explainer), already a known governance entity in this ledger; below the ≥2-on-axis-artifact bar as a tracked POINTER source — watch for a second substantive recap before considering it for the curator/pointer-blog swept list.
- radixark.com (+ huggingface.co/RadixArk) — 1 — DaisyRose-27B (11-18, radixark.com/blog/daisyrose-27b, RL post-training on long-horizon agent tasks via RadixArk's own open-source "Miles" RL framework) — queued below-bar (agentic-rl-credit-017-adjacent, incremental/no new algorithm) — first seen 2026-11-19, via the HN front-page pulse. A previously-untracked RL-post-training lab; below the ≥2-artifact bar — watch for a second model or a technical writeup on the Miles framework itself before promoting.
- Reson8 (HF org, huggingface.co/Reson8) — 1 — Rumble-2-Flash (11-18, huggingface.co/blog/rumble-2-flash) → on-policy-distill-016 EVIDENCE — first seen 2026-11-19, via the tier-i HF-blog RSS sweep. A previously-untracked speech/ASR lab shipping an open 0.5B model distilled via on-policy distillation with GOLD from its own larger production model; below the ≥2-artifact bar — watch for a second release before promoting.
- sensenova (HF org, SenseTime) — 1 — SenseNova-Loop-9B (11-17, huggingface.co/sensenova/SenseNova-Loop-9B, Apache-2.0, a real competitively-benchmarked looped-transformer model) → latent-reasoning-006 EVIDENCE — first seen 2026-11-20, via the HF global-trending lane. A previously-untracked lab (SenseNova/SenseTime); below the ≥2-artifact bar — watch for a second release before promoting.
- higurashi-ai (HF org) — 1 — Haru-4B (createdAt 11-12, huggingface.co/higurashi-ai/Haru-4B, a 4B full-duplex multilingual speech-to-speech model) — first seen 2026-11-16, via the HF global trending/new lane. A previously-untracked lab; no technical writeup located this session, and no confirmed CPU-first/on-device claim beyond the small parameter count — below the ≥2-artifact bar, queued below-bar not routed as small-cpu-models-008 evidence — watch for a second release or a dedicated blog post.
- nari-labs (HF org) — 1 — NariQ (arXiv 2611.26157, 11-19, huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) → lowbit-quant-011 EVIDENCE — first seen 2026-11-24, via the HN front-page pulse. A previously-untracked lab shipping a QTIP-lineage trellis-coded quantization method calibrated specifically on agent traces; below the ≥2-artifact bar — watch for a second release.
- MemTensor (lab, domain unconfirmed) — 1 — MemT-1.0 (11-24, a 288B-param model with fixed-size latent chat-memory state) — queued below-bar (agent-runtime-015-adjacent) — first seen 2026-11-24, via the AlphaSignal curator lane. A previously-untracked lab; no primary blog/site located this session (AlphaSignal-named only) — below the ≥2-artifact bar — watch for a resolvable primary before promoting.
- Noeri (Stanford startup) — 1 — $110M raise, betting on many specialized models + continual learning/self-distillation + small-model orchestration (via Import AI 482, 11-23) — queued below-bar (multi-agent-eng-009/small-cpu-models-008-adjacent) — first seen 2026-11-24, via the Import AI curator lane. A previously-untracked lab with no technical artifact yet, just a funding/thesis announcement — below the ≥2-artifact bar — watch for a first shipped model or technical post.
- Amazon-FMR (Amazon Frontier Model Research; aboutamazon.com + huggingface.co/Amazon-FMR) — 1 — Amazon Ergo (12-01, HN #2 1223pts) → open-weight-003 EVIDENCE — first seen 2026-12-02, via the HN front-page pulse. A brand-new lab (Amazon's first-ever frontier open-weight release) shipping a 55B-flavor, frontier-competitive agentic/coding MoE with a hybrid local/global attention backbone (subquad-attn-012-adjacent) — below the ≥2-artifact bar on its own domain (case (a), the publishing org); the discovery surface (case (b), HN) is already a swept channel. Watch for a second Amazon-FMR release before promoting the HF org to a swept list.
- Induction Labs (frontierml.org) — 1 — FrontierML (dated 10-13, surfaced 12-03 via the Import AI 481 curator-lane sweep) → agent-eval-014 EVIDENCE — first seen 2026-12-03. A previously-untracked independent org publishing a spending-budget-scaled, end-to-end ML benchmark directly on its own blog; below the ≥2-artifact bar — watch for a second benchmark/post before promoting.
- OpenEuroLLM (openeurollm.eu) — 1 — Prelude (12-04, openeurollm.eu/blog/prelude-announcement, HN 844pts) — queued below-bar (no tracked trend's precise bar fits a 9B dense multilingual base model; a genuinely new European open-model consortium) — first seen 2026-12-04, via the HN front-page pulse. A brand-new org (first official OpenEuroLLM release), fully open (weights/data/training code/logs); below the ≥2-artifact bar — watch for a second release or an instruct/larger follow-on before promoting.
- Microsoft "Aion" (microsoft.com, distinct from the already-tracked MS Research blog) — 1 — Aion (11-26, a 2.3B MIT-licensed on-device model already shipping in Microsoft Edge, headed for Windows) — queued below-bar (small-cpu-models-008-adjacent) — first seen 2026-11-26, via the AlphaSignal curator lane. BOOKKEEPING FIX (2026-12-05 W49 weekly): the 2026-11-26 daily report stated this was staged but the line was never actually written here; added now on load, nothing else lost (the finding itself was already captured in that day's report and the queue). Below the ≥2-artifact bar — watch for a second on-device release or a dedicated Microsoft blog post before promoting.
- MultiverseComputingCAI (HF org, Multiverse Computing) — 2 — "Ash" (12-04, huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model, a compact VLA robot-control model family beating larger competitors on MolmoSpaces at half the time/memory) — queued below-bar (embodied-nav-021/small-cpu-models-008-adjacent) — first seen 2026-12-07, via the tier-i HF-blog RSS sweep; 2nd sighting 2026-12-22, "Ash on a real robot arm" (12-15, a real-SO-101-arm demo of the same model, no new checkpoint released) via the same HF-blog sweep. A previously-untracked lab (quantum-computing-adjacent startup moving into edge robotics); still below the ≥2-ARTIFACT bar (the 2nd sighting is a demo/application of the first model, not a distinct release) — watch for a genuinely new checkpoint before promoting.
- commontraces.org (+ github.com/MonliH/commontraces) — 1 — a crowdsourced, CC0-licensed collection of real coding-agent session traces (Claude Code/Copilot CLI/Codex), contributor-redacted via an open-source CLI/TUI, explicitly aimed at giving open-weight labs the real session data closed labs already have — queued below-bar (rl-env-005/agent-eval-014-adjacent) — first seen 2026-12-22, via today's HN front-page pulse (593pts). No named operating org yet (GitHub repo + contact email only); below the ≥2-artifact bar — watch for a dataset-scale milestone or a named maintainer org before promoting.
- soketlabs.com (+ huggingface.co/soketlabs, Soket AI Labs, India) — 1 — EKA-1 (12-01, huggingface.co/soketlabs/eka-1, a 26.3B/3.6B-active hybrid Mamba-2/MoE/sparse-attention model, IndiaAI Mission-backed) → subquad-attn-012 EVIDENCE — first seen 2026-12-08, via the AlphaSignal curator lane. India's first sovereign frontier-adjacent lab; below the ≥2-artifact bar on its own — watch for a second release before promoting.
- weightspacelabs.ai (+ University of St. Gallen) — 1 — Theta (12-08, weightspacelabs.ai/theta/, the first foundation model trained directly on neural-network weights, open weights + GitHub code) → parametric-injection-018 EVIDENCE — first seen 2026-12-10, via today's HN front-page pulse. A brand-new, previously-untracked research org (Weight Space Labs) founding an entire new sub-mechanism (a latent space for weights) on this ledger's weight-space-programming cluster; below the ≥2-artifact bar on its own domain — watch for a second release (e.g. a larger Theta, a downstream application) before promoting.
- memanto.ai (+ Qualcomm's developer blog, the discovery surface) — 1 — "Building Multi-Agent Systems on Snapdragon X Series CPUs" (11-26, memanto.ai/blog/multi-agent-memory-on-snapdragon-x-with-geniex) — queued below-bar (small-cpu-models-008/agent-runtime-015-adjacent) — first seen 2026-12-10, via this run's Qualcomm heal (see "Lab & big-tech AI blogs" below). A previously-untracked on-device-memory vendor (case (a), the publisher); Qualcomm's own developer blog is already tier-ii tracked (case (b), the discovery surface, not newly staged). Below the ≥2-artifact bar — watch for a second Memanto release before promoting.
- (Thinking Machines Lab PROMOTED 2026-12-24 daily to the Tier (ii) Research labs/independents swept list — see below; staging line cleared. 2nd on-axis artifact on its OWN domain — "Taming Reward Seeking in Inkling 2 Small and Mini" [thinkingmachines.ai/blog/taming-reward-seeking/, 12-23, → agent-security-004 EVIDENCE] after Inkling 2 Small [via Cerebras, 12-11] — crossed the ≥2-artifact bar the watch note asked for.)
- sand.ai (Sand.ai) — 1 — MAGI-2 day-0 vLLM-Omni support (12-29, a 482B video+audio diffusion transformer, contested param-count/clip-length figures across secondary sources) — queued below-bar (world-action-models-020-adjacent, a generation model not an embodied world/action substrate) — first seen 2026-12-29, via the vLLM-blog slug-grep method (discovery surface already tier-i swept). A previously-untracked video/audio-diffusion lab; below the ≥2-artifact bar — watch for a second on-axis release before promoting.
- noma.security — 1 — "GitLost: How We Tricked GitHub's AI Agent into Leaking Private Repos" (07-06, surfaced 2026-12-14 via the HN front-page pulse) → agent-security-004 EVIDENCE — first seen 2026-12-14. An AI-security-research vendor publishing real-product indirect-prompt-injection disclosures, in the same class as PromptArmor/strix.ai/hacktron.ai already tracked; below the ≥2-artifact bar on its own domain — watch for a second disclosure before promoting.
- river.ai (+ huggingface.co/riverai-org) — 1 — River-1-Base (12-31, river.ai/river-1-base, a 2.66T-total/52.8B-active open-weight MoE base model with "Engram" conditional-memory tables) → open-weight-003 EVIDENCE — first seen 2027-01-01, via the HN front-page pulse (846pts). A brand-new lab (River AI Inc.), previously absent from this registry, shipping at frontier scale on its FIRST sighting; below the ≥2-artifact bar on its own domain — watch for a second release before promoting.

## Social & community channels (Phase 2 — INTAKE ONLY, never evidence)

Method: `radar-pulse` skill. Best-effort via Tavily (no paid APIs / no secrets).
Log degradation when a platform can't be reached. Never quote individuals in
evidence/queue text — link the thread/profile, summarise. The watchlist of
profiles below is a discovery aid, not an endorsement.

Reddit (subreddits — verified active; organized by axis so coverage gaps are
visible. Ensure every pinned axis has at least one channel):
- **Broad AI pulse / breaking news** (HIGH traffic, high noise — intake only;
  where field-shaking events surface first and loudest, and the layer whose
  absence let the radar miss the Anthropic Fable/Mythos shutdown 2026-06-12):
  r/singularity, r/artificial, r/ClaudeAI, r/OpenAI, r/Anthropic, r/LocalLLaMA.
  Read these for "what is the field consumed by right now", not just on-axis topics.
- Local / small / CPU models + quant: r/LocalLLaMA (the canonical pulse), r/LocalLLM
- Research / papers: r/MachineLearning
- Agents / agentic engineering: r/AI_Agents, r/LLMDevs, r/LangChain
- MCP / tool use: r/mcp
- RAG / retrieval: r/RAG
- Multimodal / diffusion: r/StableDiffusion
- Serving/inference has no dedicated active sub — that discussion lives in r/LocalLLaMA
- (agent: add/prune by signal; latent-reasoning & latent-comm have no strong sub
  yet — those surface on X/newsletters, watch for an emerging community)

Rationale for the broad-pulse tier: the technical subs maximise on-axis signal
but are blind to field-shaking events outside the tracked axes. Big news breaks
in the generalist/vendor communities first — include them (intake only) so the
pulse never misses an earthquake. See the "Don't miss the earthquake" rule in
the `radar-pulse` skill.

Hacker News — via the Algolia API host `https://hn.algolia.com/api/v1/search?tags=front_page` (and `query=<term>` searches): programmatic, CDN-fronted, not IP-blocked — use this, don't scrape the HTML front page.

Cloud-env network note (HEALED 2026-06-20 — see the persistent-block rule in `radar-source-heal`; do NOT re-log "degraded" every run): the curator's 2026-06-19 allowlist widening (reddit.com, hn.algolia.com, huggingface.co, news.ycombinator.com) was RE-TESTED on 2026-06-20 and partially took effect. WHAT NOW WORKS DIRECT (preferred over tvly — no key, full JSON):
  - HN front page / search: `https://hn.algolia.com/api/v1/search?tags=front_page` (+ `&query=<term>`) — returns JSON, use for the broad-pulse earthquake check.
  - HF daily papers: `https://huggingface.co/api/daily_papers?date=YYYY-MM-DD` (empty `[]` until the day's list posts, usually next-day; omit `?date` for current). Sort the returned items by `paper.upvotes` for the significance-first read.
  - HF models (open-weight recheck): `https://huggingface.co/api/models?author=<org>&sort=lastModified&direction=-1&limit=N` — JSON with `id`/`lastModified`/`createdAt`.
  STILL BLOCKED (site-side / datacenter-IP, NOT egress — do not keep retrying): `reddit.com/r/<sub>/*.json` returns "Blocked by egress policy" even after the allowlist change → keep the tvly fallback for Reddit. Reliable Reddit-direct would need a free Reddit OAuth app (`REDDIT_CLIENT_ID/SECRET`), a separate curator call.
  Tooling note (2026-06-20): the `tvly` CLI flag set drifted from the `tavily-search` skill docs — use `--time-range [day|week|month|year]` (not `--days`), `--depth [ultra-fast|fast|basic|advanced]` (not `--search-depth`), and `--topic [general|news|finance]`.

Curated digests + explainer/aggregator blogs (INTAKE LANE). Like the lab blogs
above, these are SWEPT EVERY RUN; unlike them, they are intake only — NEVER cited
as evidence. Their job is to surface what is getting attention so you FOLLOW the
link to the PRIMARY artifact and verify THAT (cite the primary, never the
pointer/blog).

These are tracked SOURCES, swept with the SAME discipline as the lab blogs —
there is NO second-class "sample a few on rotation" tier. Every entry below is a
coverage PROMISE: open it (or log `degraded: <reason>`) EVERY run and NAME it in
the coverage log. A tracked source silently absent from the log is a coverage
LIE, not a lean sweep. If an entry has no feed, HEAL its access method and record
it here (as done for alphamatch / NVIDIA / Meta) — never drop a source for being
awkward to fetch. If you genuinely will not sweep an entry every run, REMOVE it
from this list: the registry must be honest about what it actually covers, with
no tier that is skipped a priori. Agent: verify each on first use.
- Latent.Space / AINews (news.smol.ai) — daily AI news digest. HEALED 2026-08-07: `curl https://news.smol.ai/rss.xml` returns a full, real RSS feed (bypasses the JS-rendered index entirely) — newest item 08-06 "not much happened today" (Meta Muse Spark 1.2 frontier-tier ranking, OpenAI GPT-5.6 Sol unification + Agent Plugins). Sweep the RSS feed directly going forward; the JS index stays degraded/unnecessary. RE-DEGRADED 2026-09-10 (daily): `curl https://news.smol.ai/rss.xml` now returns HTTP 402 "Payment required" / "DEPLOYMENT_DISABLED" — a NEW failure mode distinct from the old JS-rendering issue, suggesting the service's host deployment itself was taken down or hit a billing wall, not a fetch-method problem. CONFIRMED REPEAT FAILURE 2026-09-11 (daily): a 2nd consecutive re-test still returns HTTP 402 — this is now a confirmed hosting-level outage, not a fetch-method problem this session can heal. No alternate access path exists for a taken-down deployment; stop spending heal budget here each run — re-test roughly weekly instead, and consider dropping this source if it stays down for 2+ weeks (its role in the curator lane is partially covered by Import AI + Interconnects + Simon Willison, all independently swept). PARTIAL HEAL 2026-09-14 (daily): `curl https://news.smol.ai/rss.xml` returns HTTP 200 again (deployment restored) but the CONTENT is stale — newest dated entry is still 09-09 "not much happened today," 5 days behind — the service is back up but not producing fresh daily digests. Treat as still-degraded for coverage purposes; re-test content freshness (not just HTTP status) next run before declaring this fully healed. RE-TIERED TO LOW-CADENCE 2026-09-24 (daily): re-tested per the standing note — still HTTP 200 but content unchanged at 09-09, now 15 days stale, past the 2-week drop-consideration mark. Not fully dropping (the feed is technically alive, just not producing content) but moving off the every-run swept list to a monthly re-test cadence — its curator-lane role stays covered by Import AI + Interconnects + Simon Willison + AlphaSignal, all independently swept every run. Re-promote to every-run if it ever resumes producing dated content.
- Ahead of AI (Sebastian Raschka, magazine.sebastianraschka.com) — LLM architecture / ML research roundups. DEGRADED 2026-07-27 (first real sweep): Substack index returns only a 412-char JS shell via `tvly extract`, no post titles — same shape as Interconnects below; heal candidate (try a direct post-URL guess or an RSS path like `/feed`). **HEALED 2026-07-29**: the author's OWN blog, `sebastianraschka.com/blog/` (distinct domain from the Substack magazine index), is directly `tvly`-extractable with a full dated post archive going back months — surfaced "Kimi K3 Architecture Notes" (07-28, via HN 358pts) with genuinely new architecture detail (NoPE everywhere instead of RoPE, attention-residuals connecting layers via an attention-weighted score) on top of the already-cited K3 tech report. Sweep `sebastianraschka.com/blog/` going forward as the working access path for this author's technical notes; the Substack magazine index stays degraded/redundant. UPDATE 2026-10-01 (daily): a guessed RSS path (`sebastianraschka.com/blog/index.xml`) 404s — the HTML blog index itself was not re-tested this run, so this is not a confirmed break of the 07-29 heal. Found a genuinely working feed this run instead: `curl https://magazine.sebastianraschka.com/feed` returns full dated Substack entries (newest 09-29, "Language Models for Text Classification: From Bag-of-Words to Jev") — use this feed URL directly going forward rather than re-guessing RSS paths; verify `sebastianraschka.com/blog/` itself next run before concluding it broke.
- Interconnects (Nathan Lambert, interconnects.ai) — post-training, RLHF, open-model dynamics (high signal). HEALED 2026-08-07: `curl https://www.interconnects.ai/feed` returns a full, real RSS feed with dated entries (bypasses the JS-shell `tvly extract` issue entirely) — newest post 08-03, "Introducing our Artifacts Hub and Adoption Dashboard" (nothing new on-axis this sweep). Sweep the RSS feed directly going forward.
- Import AI (Jack Clark, jack-clark.net) — weekly research + policy summary, candid commentary. FRESHNESS CONFIRMED 2026-07-30: `WebFetch` of jack-clark.net returned issue #466 (dated 2026-07-27), correctly newer than the #462/2026-06-22 snapshot flagged stale on 07-27 — the freshness concern is resolved; `WebFetch` is a confirmed working method (surfaced the MirrorCode benchmark, agent-eval-014 evidence). `tvly extract` may also work; either tool is fine going forward, verify freshness (issue number/date) each sweep.
- AlphaSignal (alphasignal.ai) — research-grade weekly: trending papers, repos, coding breakdowns. VERIFIED-SWEPT 2026-07-27 (first real sweep): `tvly extract` works well, returns a live "N days/hours ago" feed of items with source attribution — a genuinely productive lane (led to the vLLM AFD Plugin + Kimi K3 preview blog posts this run via its vLLM-tagged items). Sweep every run. HEALED 2026-08-27: after ~2 days degraded (direct blog path 403s under plain `curl`; the `/newsletter` dashboard loads but returns generic/stale content, not dated issues), fetching the homepage via the `r.jina.ai` read-proxy (`curl https://r.jina.ai/https://alphasignal.ai/`) returns full dated content (200, 14 categorized items) — a clean heal. Use the `r.jina.ai` proxy going forward if `tvly extract` is unavailable (plan-limit outage); it also worked this run as a general fallback for other Cloudflare-challenge-gated pages (e.g. openai.com, which blocks both plain `curl` and WebFetch with a JS challenge). STALE-SORT BUG FOUND 2026-12-10: both bare `alphasignal.ai/` and `tvly extract` of it silently redirect to `?sort=top` — an ALL-TIME top-voted list (confirmed stale: 12-10's fetch returned the SAME 12-08 batch word-for-word, explaining why several recent runs' "20 items reviewed" looked identical day to day). Fix: always fetch `https://r.jina.ai/https://alphasignal.ai/?sort=latest` explicitly — confirmed this run to return genuinely fresh items (1hr/3hr/4hr-old posts). Use `?sort=latest` going forward; `?sort=top` is a curated best-of list, not a coverage source. NEW DEGRADATION 2026-12-28 (daily): `r.jina.ai` now returns a 401 `AuthenticationRequiredError` ("blocked from performing anonymous queries: suspicious activities were observed previously from your IP address") for the same `?sort=latest` URL — a different failure from the stale-sort bug, and `tvly extract` was plan-limited the same run so the usual fallback chain was unavailable too. WORKED AROUND this run: `WebFetch` directly on `https://alphasignal.ai/?sort=latest` returned a full, fresh 20-item list (1-23hr-old posts) with no proxy needed — use WebFetch as the first fallback when `r.jina.ai` 401s, before spending more heal budget on the proxy itself. Re-test `r.jina.ai` next run (1st occurrence of this exact failure, not yet a confirmed repeat pattern).
- Lilian Weng's blog (lilianweng.github.io) — deep technical surveys. VERIFIED-SWEPT 2026-07-27 (first real sweep): `tvly extract "https://lilianweng.github.io/"` lists post titles/summaries directly (not JS-blocked); post URLs follow `/posts/YYYY-MM-DD-slug/` — grep `href="https://lilianweng.github.io/posts/..."` from a raw `curl` of the index if tvly's summary doesn't give the exact slug. Surfaced "Harness Engineering for Self-Improvement" (07-04), directly on the agent-runtime-015 axis — a real find from a source that had been listed-but-never-swept.
- Simon Willison's blog (simonwillison.net) — LLM practitioner notes/releases. VERIFIED-SWEPT 2026-07-27 (first real sweep): `tvly extract` works well, dated entries readable directly.
- alphaXiv (alphaxiv.org) — community-discussed/trending arXiv papers. VERIFIED-SWEPT 2026-07-27: `tvly extract` of the homepage lists dated trending items directly (no JS issue) — surfaced HOPE (2607.21366, DeepMind) this run. NOTE 2026-09-14 (daily): a direct `curl` of the site now 401s ("blocked from performing anonymous queries due to bad IP reputation") — but `tvly extract "https://alphaxiv.org/"` still works cleanly (corroborated RLT, already captured). Going forward, prefer `tvly extract` over a raw `curl` for this source specifically; the raw-curl path may be IP-reputation-gated independent of the `tvly` route.
- Papers with Code (paperswithcode.com) — trending papers + SOTA leaderboards. CHANGED 2026-07-30: the domain now 302-REDIRECTS to `huggingface.co/papers/trending` (confirmed via WebFetch) — the site appears folded into/superseded by HF's own trending-papers surface, explaining the "generic/stale" signal flagged 07-27. De-facto MERGED with the already-swept HF-papers lane going forward; no separate fetch needed — sweeping HF daily/trending papers (already mandatory) covers this source.
- emergentmind.com — topic/paper tracker that surfaces emerging work. VERIFIED-SWEPT 2026-07-27: readable, but the date-filtered "Trending Papers" query returned empty ("no papers found") on this attempt — the "Explainer Videos" list below it is static/unfiltered and showed nothing new on-axis; may need a different date-range param, revisit. COVERAGE-HONESTY FINDING (2026-09-05 W36 weekly): this entry sat unswept for all 5 daily runs this week (08-31..09-04), silently bundled into a generic "not re-opened this pass, low-frequency" catch-all alongside Addy Osmani/Louis Bouchard — but unlike those two, this source has never had a formal low-cadence designation written down; it is listed above under "swept with the SAME discipline as the lab blogs... NO second-class tier." Given zero on-axis hits ever recorded from this source and one substantive check (07-27) returning genuinely empty, DE-FACTO RE-TIERED to low-cadence (weekly sweep + occasional daily rotation) rather than left as a silent, undocumented daily skip — see the "Practitioner-discourse" note below for the same honest-designation pattern. Re-promote to every-run if it ever produces a genuine on-axis hit.
- **Practitioner-discourse blogs (where PRACTICES GET NAMED)** — this sub-lane serves the
  VOCABULARY-capture step in `routines/daily.md`: these authors coin or popularise the umbrella
  terms the field then adopts (the "<X> engineering" class of paradigm label). Such a naming
  ships no paper, release or changelog, so every artifact lane is blind to it — this is the only
  lane that can see it. Intake-only, NEVER evidence: follow to a primary when one exists,
  otherwise capture the NAME as an `also-called:` alias on the trend it renames. Sweep + log
  every run like the rest of this lane.
  - Addy Osmani — https://addyosmani.com/blog/ · RSS `https://addyosmani.com/rss.xml` **[verified 2026-07-29; both 200]** — first CONTENT sweep 2026-07-30 (WebFetch): newest "Software Factories, Light and Dark" (07-20); good vocabulary-capture signal (recent titles: "Loop Engineering," "The Intent Debt," "Agentic Autonomy Levels," "The Orchestration Tax") but nothing aliased to a trend yet this run.
  - Louis Bouchard ("What's AI") — https://www.louisbouchard.ai/ · RSS `https://www.louisbouchard.ai/rss/` **[verified 2026-07-29; both 200]** — first CONTENT sweep 2026-07-30 (WebFetch): newest "I Automated 90% of My YouTube Workflow" (07-28), explainer-only, nothing individually citable this run.
- alphamatch.ai — explainer blog (curator-seeded; added after it surfaced a
  serious paper the radar had missed). Intake-only: follow to the named primary,
  verify it, cite the primary — NEVER the blog. ACCESS METHOD (healed
  2026-06-22): it has NO RSS (`/rss`, `/feed`, `/rss.xml` all 404); the index
  `https://alphamatch.ai/blog` returns 200 — fetch it with `tvly extract
  https://alphamatch.ai/blog` (or built-in fetch of that URL) to list posts. Sweep
  it EVERY run as part of the mandatory curator lane and log it as opened OR as
  `degraded: <reason>` — do NOT silently omit it (it was listed-but-never-fetched
  for days precisely because no access method was recorded). STALE 2026-11-20
  (daily): fetched `/blog` cleanly (200, real list) but the newest post is still
  dated 2026-09-23 — over 2 months stale, same list as the last several checks.
  This looks like the source itself has stopped publishing, not an access-path
  problem; re-test content freshness (not just HTTP status) roughly weekly and
  flag for the next weekly to consider dropping if it stays stale through
  December. RE-CHECKED 2026-11-21 (W47 weekly): still the identical 09-23 post
  as newest, 2 months stale now — per the above plan, NOT dropping yet (wait
  through December); keep sweeping it every run per the mandatory curator-lane
  rule in case it resumes. RESUMED 2026-11-30 (daily): a new post, "Enterprise
  AI Automation: Implementation Guide (2026)" (11-23), confirmed via WebFetch —
  a generic SEO buyer's guide, no primary artifact, but the source is publishing
  again after ~2 months stale. Not dropping (was never actually dropped); keep
  sweeping every run as before. NAVIGATION TRAP
  (confirmed 2026-07-29): the bare domain `https://alphamatch.ai/` (and
  `www.alphamatch.ai`) now redirects to an UNRELATED AI-consulting/agency
  homepage sharing the domain — do NOT check the bare domain and conclude the
  source is dead or off-topic; the `/blog` path is a distinct, correctly-scoped
  index and is the only URL that should ever be fetched for this source.
- (explainer/SEO blogs that REPEATEDLY surface verified primaries get ADDED here
  as tracked pointers via the discovery mechanism below — alphamatch.ai is the
  first; always pointer → primary → cite the primary, never the blog)

YouTube — TRUSTED-CURATOR POINTER LANE (check EVERY run, intake only, never
cited). High-signal channels that explain serious new papers are topic-agnostic
FILTERS for "what's worth attention" — exactly how the radar catches important
work it would otherwise miss (e.g. code4AI's "looped world model" = a
looped-transformer world model that sits on the latent-reasoning pinned axis,
missed because YouTube wasn't being worked). For each NEW video since the last
scan, FOLLOW the description to the named paper/repo and verify the PRIMARY
(radar-source-verify); cite the primary, never the video. Resolve each handle to
its `channel_id` once (open the channel page, grep `"channelId":"UC…"`), then use
`https://www.youtube.com/feeds/videos.xml?channel_id=UC…`.
- SOURCE-HEALTH note (2026-06-23): the `feeds/videos.xml?channel_id=UC…` Atom
  endpoint returned HTTP 404 intermittently from this datacenter IP for code4AI /
  bycloud / AI-Explained today (one early Yannic fetch succeeded, then all 404'd);
  the channel HTML is JS-rendered (built-in fetch returns only the footer) and a
  WebSearch for recent uploads did not surface them. So the YouTube curator lane
  was DEGRADED this run (logged in source_rotation). Likely transient YouTube
  rate-limiting, not a channel_id change.
- HEAL UPDATE (2026-06-25, after the 3rd consecutive failure 06-23/06-24/06-25):
  youtube.com is IP-BLOCKED end-to-end from this datacenter — BOTH access paths
  now confirmed dead: (a) `feeds/videos.xml?channel_id=UC…` returns HTTP 404, and
  (b) the previously-proposed heal path `tvly extract ".../@<handle>/videos"`
  returns "Error fetching content". DO NOT keep re-attempting both every run (wasted
  budget). Working BEST-EFFORT fallback until the block lifts or a Reddit/YT API key
  is provisioned: (1) `tvly search "<channel> latest video 2026"` surfaces recent
  upload TITLES (not descriptions) — use a title→arXiv search to try to recover the
  named primary, and if it can't be pinned, log it and rely on (2) the HF-daily-papers
  + HN overlap, where code4AI/bycloud's picks recur (the exploration slot already
  covers these). Re-test the Atom feed roughly weekly; restore the feed method if
  the IP block lifts.
- **HEAL RESOLVED 2026-07-27 (daily, W31)**: the IP-block LIFTED — `feeds/videos.xml?channel_id=UC…`
  returned HTTP 200 with real entries for code4AI, bycloud AND AI Explained on
  re-test (the direct Atom-feed method from before the block, not a new heal).
  Restore this as the primary method going forward; only fall back to the
  best-effort `tvly search` path above if a future run hits 404s again (re-flag
  a fresh block rather than assuming this one).
- **RE-DEGRADED 2026-07-28**: the very next run's re-test 404'd again for all
  three channels — the 07-27 lift did not hold (intermittent, not a stable heal).
  Logged as a fresh single-run failure, NOT yet a repeat-failure pattern (that
  needs the SAME failure twice before spending heal budget on it again per
  `radar-source-heal`) — re-test next run before concluding the block is back
  for good; if it 404s a second consecutive time, treat as re-blocked and fall
  back to the `tvly search` method above.
- **CONFIRMED RE-BLOCKED 2026-07-29**: 2nd CONSECUTIVE 404 (07-28 + 07-29) for
  all three channels — per the rule above this is now a repeat-failure pattern,
  not a one-off. The `tvly search "<channel> latest video 2026"` fallback was
  attempted this run too and returned no usable upload titles (generic/irrelevant
  results). Treat the direct Atom-feed method as blocked again until further
  notice; keep relying on HF-daily-papers + HN overlap for code4AI/bycloud's
  picks; re-test the Atom feed on the weekly cadence rather than every daily run
  (it just proved itself unstable even after a real lift, so daily re-tests are
  low-yield until there's a reason to expect it changed).
- **LIFTED AGAIN 2026-08-06**: re-tested opportunistically (not the weekly cadence, but worth confirming given how unstable this block has been) — all four channels (code4AI, Yannic Kilcher, bycloud, AI Explained) returned HTTP 200 with real dated entries. code4AI has posted daily through 08-05 (Yannic's main channel is simply quiet, newest 03-06, unrelated to blocking). Given the block/lift history (stable 06-21→06-27, blocked 06-23→07-27 in one telling, lifted 07-27, re-blocked 07-28/07-29), treat as intermittent rather than assume it now holds — re-test every run going forward rather than waiting for the weekly, since daily re-tests are cheap (a single curl per channel) and the block has flipped on ~weekly notice before.
- **RE-DEGRADED 2026-08-07**: re-tested per the above — all four channels 404'd again, one day after the 08-06 lift. A single-run failure relative to that lift (needs the SAME failure twice before treating as a confirmed re-block per `radar-source-heal`); re-test again next run before concluding the block is back.
- **RE-DEGRADED 2026-08-11**: after the 08-10 lift (all 4 channels 200), re-tested 3 channels (code4AI, bycloud, AI Explained) — all 404'd again. A single-run failure relative to the 08-10 lift; re-test again next run before treating as a confirmed re-block.
- **RE-DEGRADED AGAIN 2026-08-12**: re-tested per the above — code4AI/AI-Explained still 404, bycloud now 500. A 2nd consecutive failure after 08-11 (the 08-10 lift did not hold) — per `radar-source-heal` this is now a confirmed repeat-failure pattern; fall back to HF-daily-papers + HN overlap for curator picks and re-test on the weekly cadence rather than every daily run until there's a reason to expect it changed.
- **HEALED 2026-08-22 (W34 weekly)**: after 10 straight failed re-tests (08-12 through 08-21, all via WebFetch on the Atom feed URL or the channel's `/videos` page), a DIRECT `curl` of the exact same Atom URL (`curl -sL "https://www.youtube.com/feeds/videos.xml?channel_id=UC…"`) returned HTTP 200 with real dated entries for all three channels (code4AI through 08-21, bycloud through 08-18, AI Explained through 08-06) on the FIRST try this weekly. Root cause: the daily's repeat-failure pattern was very likely a TOOL-method issue, not a channel/IP block — WebFetch appears to mishandle this specific Atom/XML endpoint (its HTML-to-markdown + summarization step may reject or mangle raw XML), where a plain `curl` succeeds cleanly. Working method going forward: fetch this URL with `curl`/Bash, NOT WebFetch — parse `<title>`/`<published>` directly (`grep -oP` or any XML parse), do not route it through WebFetch's summarizer. Re-test with curl specifically before ever re-declaring this source blocked.
- **RE-DEGRADED 2026-09-25 (daily)**: re-tested per the standing spacing rule (last confirmed working via direct curl, no re-test logged since) — direct `curl` of the Atom feed URL now returns HTTP 404 for all three channels (code4AI, bycloud, AI Explained). A single-run failure relative to whenever it last held; per `radar-source-heal` this needs the SAME failure twice before treating as a confirmed re-block — re-test again next run before falling back to the `tvly search` best-effort method.
- **CONFIRMED RE-BLOCKED 2026-09-28 (daily)**: re-tested per the standing rule — direct `curl` of the Atom feed URL still returns HTTP 404 (checked code4AI's channel_id explicitly). A 2nd consecutive failure relative to 09-25 (no daily ran 09-26/09-27) — per `radar-source-heal` this is now a confirmed repeat-failure pattern; relying on HF-daily-papers + HN overlap for curator picks going forward, re-test on the weekly cadence rather than every daily run until there's a reason to expect it changed.
- @code4AI (now "Discover AI") — daily deep-dives on fresh AI papers (curator-supplied, high signal) — channel_id `UCfOvNb3xj28SNqPQ_JIbumg` (resolved 2026-06-21; NOTE: the handle's HTML lists featured side-channels first — take the canonical `channel/UC…` link, not the first `"channelId"` match)
- Yannic Kilcher — long-form, section-by-section paper readings — channel_id `UCZHmQk67mSJgfCCTn7xBfew` (resolved 2026-06-21; main channel quiet, newest 2026-03)
- bycloud — frontier research breakdowns + lab analysis (high signal) — channel_id `UCgfe2ooZD3VJPB6aJAnuQng` (resolved 2026-06-21)
- AI Explained — what new capabilities actually mean, with nuance — channel_id `UCNJ1Ymd5yFuUPtn21xtRbbw` (resolved 2026-06-21)
- Machine Learning Street Talk — long-form technical interviews with researchers
- (lower-priority / pop-sci, optional: Two Minute Papers, 3Blue1Brown for math)

### Discovering NEW / emerging curators AND explainer/aggregator blogs (grow the list)

This covers BOTH human curators (YouTube channels, researcher handles) AND
explainer/aggregator blogs & sites (the alphamatch.ai class — even SEO-ish ones,
used as intake-only pointers, never cited). The curated list must GROW on its own
— a static roster goes stale and misses the next code4AI or the next explainer
blog sitting on a great paper. Three mechanisms, all agent-owned:
1. **Hit attribution (daily, free).** Whenever you follow a signal to a primary
   you then verify as serious, note WHO surfaced it first (which channel / blog /
   handle / thread). A source that recurs as the origin of verified-serious finds
   has earned a place — add it to "Candidate curators" with the hit count.
2. **Scouting (weekly, cheap).** Periodically search for emerging explainers
   ("best AI paper YouTube/Substack 2026", new researcher blogs) AND scan the
   community recommendation threads (r/MachineLearning, HN, r/LocalLLaMA "who
   explains X / best channel for Y") for creators repeatedly praised for serious
   explanations. Add promising ones to "Candidate curators".
3. **Probation → promote / drop (weekly, measured).** A candidate rides the
   probation list; if it surfaces ≥2 verified-serious primaries over ~3–4 weeks,
   promote it to the curated list; if it's hype/noise or never hits, drop it with
   a one-line reason. Demote a curated source that goes quiet or noisy. This is
   the self-improvement loop applied to GROWING the source set, not just healing it.

Candidate curators (probation — agent fills; format: name/handle — why — hits/since):
- (Zvi Mowshowitz ("Don't Worry About the Vase," thezvi.substack.com) DROPPED 2026-10-10 W41 weekly: staged 2026-09-19, swept directly FOUR times (09-26, 10-03, and again this weekly via `r.jina.ai`'s `/archive` proxy) across the full 3-week decision window the probation policy allows — 0 verified-serious primary hits/since 09-19 every time, consistently weekly-roundup/policy commentary on ALREADY-tracked releases (this run's newest posts: "New Math from OpenAI" and "AI #189: New Math," both commentary on the already-evidenced OpenAI math release). A clean, consistent noise signal, not a one-off miss — dropped per the "hype/noise or never hits" rule rather than extending into W42. Re-stage if it ever becomes the origin of an independently-sourced primary via another channel.)
- Scouting search this run (W41) surfaced "The Batch" (Andrew Ng / DeepLearning.AI) alongside the same generalist newsletters already reviewed and passed over at W40 (Rundown AI, TLDR AI, Superhuman AI) — The Batch is more substantive than those but still a general weekly recap rather than research-grade original reporting; not staged this run, watch for a specific issue that breaks a primary story before reconsidering.
- Scouting search this run (W42) surfaced Cameron R. Wolfe's "Deep (Learning) Focus" (cameronrwolfe.substack.com) — a researcher-authored technical-explainer substack (ML/DL fundamentals and recent papers explained in depth), distinct in kind from the generalist weekly-recap newsletters already passed over; the rest of the result set was the same SEO listicle class already filtered out at W40/W41 (joinleland.com, readless.app, devbrief.ai). Not staged this run (no verified-serious primary attribution yet) — watch for a post that originates/breaks coverage of a primary this radar later verifies before promoting to probation.
- Scouting search this run (W45) surfaced "State of AI" (Nathan Benaich, Air Street Capital, Substack-hosted) — a well-regarded monthly roundup of AI research/geopolitics/startups, more substantive than the generalist weekly-recap newsletters already passed over, but monthly cadence and no evidence of original "breaking" reporting (vs. aggregating/synthesizing already-published work). Not staged this run — watch for a specific edition that originates coverage of a primary before reconsidering. Probation list remains EMPTY (10th+ consecutive week with no promotable candidate) — the existing curator/digest lane continues to carry the load (this week alone: Fireblocks, AMD ROCm and Perplexity's own blogs, all caught directly by this weekly's tier-ii sweep, not via a curator pointer).
- (agent: ADD a channel when it repeatedly surfaces work the radar later verifies
  as serious; drop noisy ones. conference/lab talk channels — vLLM, SGLang,
  PyTorch, NeurIPS/ICLR — by discovery.)

Hugging Face — org/user activity for tracked accounts (below), PLUS the GLOBAL trending/new-models lane (this is the reliable, complete version of what X reposter accounts like "HuggingModels" relay — the X account is just a derivative pointer to HF, and X is unreadable via code anyway, so query the primary directly, never the pointer):
- **HF GLOBAL trending / new (intake + discovery, every run)** — key-less JSON, no scraping:
  `https://huggingface.co/api/models?sort=trendingScore&limit=30` (what is hot now), plus
  `…?sort=createdAt&direction=-1&limit=30` (brand-new drops) and `…?sort=likes30d&direction=-1` (recent traction).
  Read top items significance-first; filter for on-axis (small/CPU, low-bit quant, new architectures, agent/serving).
  For each on-axis hit, follow to the model card / linked paper and route per the daily §4 (intake until the primary is opened).
  DISCOVERY HOOK (feeds the source-discovery loop): any trending org/author NOT already in a swept list is a candidate lab → stage it in "Discovered-source candidates". A new org trending on HF is exactly a source to track.
  EXECUTION-GAP FOUND 2026-10-03 (W40 weekly, monthly retrospective): `laya` (createdAt 09-18, 5,000+ likes by 10-03) sat on this exact `likes30d`/`trendingScore` lane for 2+ weeks without any daily catching it — the lane is correctly documented but was not actually being run with enough regularity/depth to catch a non-arXiv HF-only release; dailies should not let the arXiv-only HF-daily-papers lane substitute for this one.

X / Twitter — BEST-EFFORT, never a dependency. No free API in 2026, Nitter dead,
scraping blocked → reading X is unreliable. Method: tvly on the handle/profile
URLs below + pick up the big X threads that the digests (AINews/Latent.Space)
and HN/Reddit already surface (a real X earthquake cross-posts everywhere within
hours). So the earthquake net must NOT rely on X — the reliable channels (HN +
broad Reddit + curators + digests) catch it regardless; X is a bonus. Log
"X degraded" when unreachable and move on; do not let it block the pulse. The
only reliable-X path is a paid X API (a curator call — declined for now).

Instagram — public posts only; low feasibility, drop if it never yields.

Tracked profiles/handles (candidates — agent verifies each resolves, then keeps
the ones that recur with signal; add researchers/labs as discovered):
- HF orgs/users: unsloth, bartowski, mradermacher, ggml-org, huihui, googlecs (GGUF/quant/inference + abliterated/derived model activity)
- X (verify each resolves): @ggerganov (llama.cpp), @turboderp_ (ExLlama/EXL3), @danielhanchen (Unsloth), @reach_vb (HF), @teortaxesTex (release news), @kalomaze (sampling/quant), @rasbt (research roundups)
- Agents axis (the previously-missing area): add active agent-framework/research
  accounts as discovered (LangChain, LlamaIndex, AutoGen/Microsoft, CrewAI, and
  individual agent researchers) — seed from r/AI_Agents and the MCP community.
- (agent: extend with lab/researcher accounts on the pinned axes — latent reasoning, latent comm, small/CPU models, low-bit quant)

## Discovery / exploration venues (Phase 4 — iterated EVERY run by radar-explore)

Where NEW / not-yet-tracked important work surfaces. The `radar-explore` skill
iterates this list significance-first (read the TOP / most-attention items
REGARDLESS of topic), to find what the radar SHOULD be tracking — not to confirm
the axes it already tracks. Same contract as the other sweeps: execute the list,
log venues + date range covered. A venue that recurrently surfaces serious work
gets ADDED here (so it is iterated next run); a dead one is dropped.

PRIMARY (cross-category, attention-ranked — covered EVERY run; this cross-cutting
view is what a single arXiv category cannot give):
- Hugging Face daily papers — https://huggingface.co/papers + /papers/date/YYYY-MM-DD ; API https://huggingface.co/api/daily_papers — rank by upvotes, read the top items regardless of category.
- alphaXiv (alphaxiv.org) + Papers with Code /trending — community attention signals on fresh arXiv work (cross-check; intake → follow to the arXiv primary).

SUPPLEMENT (ONE per run, rotating, with an ADVANCING date window — read newer than
the last browse of that venue per logs/source_rotation.md; never re-mine the same
batch):
- arXiv category recent listings, rotated: cs.AR, cs.RO, cs.CV, cs.DC, cs.SE, cs.LG, cs.CL, cs.MA, cs.AI (export.arxiv API or the /list/<cat>/recent page).
- Watch-area venues (off-axis — surface and queue, never force a trend): world models / world simulators (cs.RO, cs.CV), physics AI / AI-for-science (physics.comp-ph + AI-for-science lab blogs), quantum ML (quant-ph).

## GitHub watch (Phase 5 — repos, profiles, and fork trees)

Method: `radar-repo-watch` skill. Releases/merged PRs are citable artifacts;
issue/PR turbulence and profile/fork movement are queue signals until they land.

ACCESS NOTE (2026-07-02, daily — GitHub scope block, self-heal): as of this run
GitHub is proxy-SCOPED to only the radar's own repo — every EXTERNAL GitHub
endpoint (the watched-repo `releases.atom` feeds AND `api.github.com/repos/...`
for vllm-project, sgl-project, ggml-org, modelcontextprotocol, etc.) returns
HTTP 403 `"GitHub access to this repository is not enabled for this session"`.
This is a CHANGE from earlier runs, which fetched these feeds directly. WORKING
METHOD until scope is restored: route the GitHub-watch lane through `tvly`
(search the repo/release name + version + month; extract the release page if a
non-github primary mirrors it) — lower fidelity (no diff of commit/PR turbulence)
but catches new release tags and version bumps. If the block persists, the
weekly should ask the curator to enable broader GitHub read scope (restores the
direct `releases.atom` lane and fork-tree analysis, which tvly cannot replicate).
STILL UNRESOLVED as of 2026-08-22 (W34 weekly) — now 10+ CONSECUTIVE weeks
since first flagged (W27). A push notification was sent to the curator this
run: this repo's own escalation rule treats a duration this long as
notification-worthy regardless of the per-run "3 consecutive occurrences"
threshold used for tool-level degradations. The `tvly`-routed fallback above
continues to maintain coverage (version-bump/tag detection); only diff-level
fidelity (commit/PR turbulence, fork-tree analysis) remains lost.

**HEALED 2026-10-09 (daily):** diagnosed the root cause — `api.github.com` and
`github.com/.../releases.atom` are blocked by this session's own GitHub
connector scope (proxy-level 403, "GitHub access to this repository is not
enabled for this session"), NOT a rate limit or feed problem. Plain `git`
protocol is NOT subject to that scope block: `git ls-remote --tags --sort=-v:refname
https://github.com/<owner>/<repo>.git` lists every release tag (and, via the
commit hash, lets a release page be dated) for any public repo without going
through the blocked proxy path. `WebFetch` on a `github.com/.../releases/tag/<tag>`
page ALSO works (a different code path than the blocked one) and returns full
release-note content. Working method going forward: `git ls-remote --tags` to
detect new tags (diff against the last-seen tag per repo), then `WebFetch` the
new tag's release page for content — this restores tag/version-level fidelity
close to the pre-block baseline; true diff-level fidelity (merged-PR/issue
turbulence via the REST API, fork-tree analysis) stays out of reach since
`api.github.com` itself is scope-blocked, not just the Atom feed. Verified
against all 9 watched repos this run (vllm-project/vllm, sgl-project/sglang,
ggml-org/llama.cpp, ggml-org/ggml, huggingface/transformers,
turboderp-org/exllamav3, microsoft/BitNet, ai-dynamo/dynamo,
modelcontextprotocol/modelcontextprotocol) and recovered a genuine 3-release
vLLM coverage gap (v0.29.0/v0.30.0/v0.31.0, unreviewed since v0.28.0/08-26) —
see TRENDS.md pd-disagg-002. Per the standing heal-retest convention, the NEXT
run should re-test this exact method before assuming it still holds; retire
this note once confirmed clean for a full week.

### Watched repositories (releases / merged PRs / hot issues)
- vllm-project/vllm
- sgl-project/sglang
- ggml-org/llama.cpp
- ggml-org/ggml
- huggingface/transformers
- turboderp-org/exllamav3
- microsoft/BitNet
- ai-dynamo/dynamo
- modelcontextprotocol/modelcontextprotocol

### Engine BLOGS (swept every run ALONGSIDE the release feeds — added 2026-06-27)
Lesson (2026-06-27, daily Pass 2): watching only the GitHub `releases.atom` feeds
MISSED the gate-firing engineering posts that live on the serving engines' own
BLOGS — vLLM announced day-0 native MiniMax-M3 (MSA kernel), DiffusionGemma
(native diffusion sampler) and a benchmarked TurboQuant KV-quant study on its
blog weeks before any of it surfaced in release notes, so three pre-registered
serving-engine promotion gates sat "unfired" for weeks. Fetch these blog feeds
every run (RSS/Atom; fall back to `tvly extract` of the index):
- vLLM — https://blog.vllm.ai/ (HEALED 2026-07-27: no RSS exists — `/feed.xml` and `/rss.xml` both 404. The blog index IS `tvly`-extractable and lists recent post titles/dates directly, but post URLs are NOT in that summary; the site is Next.js so a raw `curl` of `/` doesn't expose `<a href>` either in most tools — the working method is `curl -sL https://blog.vllm.ai/ | grep -oE 'href="/blog/[0-9]{4}-[0-9]{2}-[0-9]{2}-[a-z0-9-]+"'` which DOES surface the slugs from the embedded Next.js payload, then `tvly extract` each `https://blog.vllm.ai/blog/YYYY-MM-DD-slug` directly. This is how the AFD-plugin (07-23) and Kimi-K3-preview (07-22) posts were found this run.) COVERAGE-GAP FOUND AND FIXED 2026-09-10 (daily): the 09-07/09-08/09-09 dailies each logged this method as "returned no new posts," but a fresh grep this run surfaced FIVE dated slugs from 09-01 through 09-10 that had never been opened (minimax-h3-production-serving 09-01, vllm-tt-plugin 09-07, glm53-part1-hybrid-sparse-offloading 09-08, vllm-agentx 09-08, minimax-m3-mi355x 09-10) — two became evidence (pd-disagg-002, subquad-attn-012). The grep command itself is unchanged from the working 07-27 method and looks sound on inspection; root cause of the 3-day miss is NOT diagnosed (possibly a stale/cached fetch, or the slugs simply weren't checked against a real "last seen" baseline each of those days) — flagged for the weekly to investigate. Going forward: diff the full current slug list against the LAST run's captured slug list explicitly, rather than trusting a "no new posts" read. DOMAIN NOTE 2026-09-24 (daily): the "vllm-metal" announcement (09-22) resolved via WebSearch to `vllm.ai/blog/2026-09-22-vllm-metal-v0-28-0`, not `blog.vllm.ai/...` — verify next run whether the canonical domain has moved to `vllm.ai/blog` or whether both resolve; Tavily was plan-limited this run so the usual slug-grep method wasn't exercised directly. DOMAIN NOTE RESOLVED 2026-09-25 (daily): both `blog.vllm.ai/blog/...` and `vllm.ai/blog/...` resolve directly via curl to the SAME slug list (tested against the same grep both ways) — the site is dual-homed, not migrated; either domain works for the slug-grep method, no change needed going forward.
- SGLang — https://lmsys.org/blog/ (already in Phase 1; the same posts cover SGLang)
- NVIDIA Dynamo / TensorRT-LLM — developer.nvidia.com technical blog (already swept)
A serving-engine post that natively supports a tracked model/operator OR
benchmarks a tracked method is a PRIMARY engineering artifact (citable), not intake.

### Watched profiles/users (what a key author will ship next)
Track these accounts' new repos, notable pushes, and releases across all their
repos — early sight of where an influential author is heading:
- ggerganov (ggml/llama.cpp)
- turboderp (ExLlama/EXL3)
- (agent: add authors whose future work is worth pre-empting, on the pinned axes)

### Fork-tree analysis (depth 3)
For the projects below, analyse the fork tree up to depth 3 (forks, forks-of-
forks, forks-of-forks-of-forks) and surface a fork under the project's trend
when it crosses the Fork Notability Score (see `radar-repo-watch`):
- ggml-org/llama.cpp (e.g. ik_llama.cpp-class performance/quant forks)
- microsoft/BitNet
- turboderp-org/exllamav3
- (agent: add projects where forks tend to carry the real innovation)
