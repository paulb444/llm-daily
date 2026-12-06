---
layout: issue
title: "LLM Industry Daily — December 6, 2026"
date: 2026-12-06 08:00:00 -0500
teaser: "OpenAI and Anthropic say unreleased models exposed weaknesses in internet cryptography; migration moves to H1 2027"
---
# LLM Industry Daily — December 6, 2026


## ⚡ What Matters Today

- **OpenAI and Anthropic say unreleased models exposed weaknesses in some internet cryptography.** The labs say the flaws lie in the underlying mathematics, leave NIST post-quantum standards unaffected and pose no immediate public threat ([OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography), [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)).
  **Take:** Labs now handle capability findings like zero-days, briefing government first and keeping methods private; their H1 2027 migration deadline is a concrete benchmark for security teams.
- **Anthropic's four lattice-cryptography papers: faster as keys grow, costlier than known attacks at real sizes.** Anthropic published the papers with Lean formalization on November 30 ([Cloudflare](https://blog.cloudflare.com/pq-is-still-safe)). The algorithm beats known methods on some ML-KEM and ML-DSA math problems as key sizes grow ([The Hacker News](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html?m=1)).
  **Take:** Anthropic says the joint-disclosure weaknesses are unrelated ([Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)), which separates theoretical pressure on the standards from practical flaws elsewhere; the case for migrating still holds.
- **Nocera signs a binding deal for 142MW of containerized data centers in Japan.** Per Archi Home, 142MW total, comprising Ehime 110MW and Fukuroi, Shizuoka 32MW ([Data Center Dynamics](https://www.datacenterdynamics.com/en/news/nocera-partners-with-getworks-archi-home-to-deploy-containerized-data-centers-in-japan/)).
  **Take:** Repurposed industrial sites are a route to capacity, but power dates reaching December 2029 show how slow even that route is.

## 🚀 Model Releases & Research

- **Crypto disclosure, update on the post-quantum story:** the labs reported the weaknesses to the US government, restricted access to the findings and are withholding methods and discovery timelines ([OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography), [Simon Willison](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/)). They are moving their own post-quantum migration to the first half of 2027, critical systems earlier. FT headline only: "OpenAI and Anthropic disclosures triggered US encryption warning" ([FT](https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1)).
- **Anthropic lattice papers:** per Anthropic's statement, the joint-disclosure weaknesses are unrelated to these papers ([Anthropic](https://www.anthropic.com/news/joint-statement-cryptography)). Commentary is collected in a [Zvi post](https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography).

## 🏗️ Data Center Infrastructure

- **Nocera Ehime site**, Ohe Mill former paper mill, Ehime Prefecture, Japan: 110MW on about 132,000 sqm; power as soon as November 2027, per Archi Home ([DCD](https://www.datacenterdynamics.com/en/news/nocera-partners-with-getworks-archi-home-to-deploy-containerized-data-centers-in-japan/)).
- **Nocera Fukuroi site**, Shizuoka, Japan: 32MW on about 16,780 sqm; power scheduled for December 2029, per Archi Home ([DCD](https://www.datacenterdynamics.com/en/news/nocera-partners-with-getworks-archi-home-to-deploy-containerized-data-centers-in-japan/)). Nocera or an affiliate funds and owns land, buildings and equipment; Archi Home handles permitting, leasing and operations.
- **Airsys cooling column** (sponsored, vendor-authored): CMO Michael Robinson argues for three cooling loops matched to heat grade. The article says OCP accepted a Power Compute Effectiveness white paper in October 2026; its example has 79 MW for compute out of 100 MW, PCE 0.790 ([DCD](https://www.datacenterdynamics.com/en/opinions/thermal-triage-not-every-watt-needs-intensive-care/)).

## ⚙️ Hardware & Chips

- **Intel Arc Pro B65 Super:** 2.75GHz (+15% over the B65), TDP up to 260W vs 200W, same 32GB 19Gbps GDDR6. Intel says up to 91% of the Arc Pro B70's AI performance; no official MSRP, partners set pricing ([ServeTheHome](https://www.servethehome.com/intel-arc-pro-b65-super/)). **Take:** A 32GB card with partner pricing could suit cheap local inference if partners price well below the B70.

## 🤖 Coding Agent Changelog

### Claude Code

- **Claude in Chrome regression, reported and unconfirmed:** it blocks amazon.com and Seller Central; introducing version not stated ([issue](https://github.com/anthropics/claude-code/issues/114393)).

### oh-my-pi

- **v19.4.5:** `usage.refreshInterval` sets usage polling (`off` stops it), `/resume` folds rewinds and retries into one row, and Claude/Codex accounts are no longer skipped after a saved reset was spent ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.5)).

### t3-code

- **v0.1.15-nightly.20261206.5812:** headless machines can be approved later from a signed-in device, T3 Connect auto-connects to account machines, and environment renames sync across devices ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15-nightly.20261206.5812)).
- **v0.1.14:** OpenCode 1.x threads keep streaming after worktree handoff, Codex 0.171+ no longer gets T3 context twice after compaction, and OpenCode 2 sessions keep their own titles ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14)).
- **v0.1.14-nightly.20261205.5772:** Claude background work survives idle cleanup, the Usage tab loads faster, and agent MCP servers can be imported (beta) ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261205.5772)).
- **Compare:** t3-code orchestrates OpenCode, Codex and Claude sessions across machines, while oh-my-pi manages Claude/Codex subscription accounts and usage. Both are converging on multi-agent account and usage management ([t3-code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14), [oh-my-pi](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.5)).

### herdr

- **OSC 7501:** herdr now honors OSC 7501 program status, with follow-up fixes ([PR 6349](https://github.com/herdrdev/herdr/pull/6349), [PR 6352](https://github.com/herdrdev/herdr/pull/6352)).

### Hermes

- **Plugin seams:** webhook and cron policy seams merged ([commit](https://github.com/NousResearch/hermes-agent/commit/ca6c4aaa67731612530eeb59d77baa9895b51bd6)).
- **Browser file rename:** spot-editor saves now coordinate with in-place file and folder renames ([commit](https://github.com/NousResearch/hermes-agent/commit/0847902309f0bb7f85e4d8c57cb7863b70494eb8), [follow-up](https://github.com/NousResearch/hermes-agent/commit/7cc7fee50442262477af9236e2af726c48d5e869)).

### Codex

- **Foundational defaults changed:** skill descriptions are now off by default and web-search instructions compact by default ([PR 65812](https://github.com/openai/codex/pull/65812), [PR 65811](https://github.com/openai/codex/pull/65811)).
- **Subagents and settings:** subagent limits save as defaults with session-level concurrency adjustment, and a settings tool sets reasoning effort ([PR 65907](https://github.com/openai/codex/pull/65907), [PR 65897](https://github.com/openai/codex/pull/65897), [PR 65909](https://github.com/openai/codex/pull/65909)).

### llama.cpp

- **b13026 (and 7 earlier builds):** optimized Hexagon Gated Delta Net prefill, and SVE Q5_K gemv at 1.5-1.6x tg128 on 4-8 threads ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13026)).
- **Regression, confirmed:** non-AVX x86 builds fail on -Werror=unused-variable since PR #33714 ([b13016](https://github.com/ggml-org/llama.cpp/releases/tag/b13016)).

### vLLM

- **Regression, reported and unconfirmed:** direct weight reload, now on by default, adds about 0.94 GiB/GPU and halves KV cache, since PR #71565 ([issue](https://github.com/vllm-project/vllm/issues/72183)).

## 🛠️ Tools & Community

- **HF trending models:** AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF is new at #6 with 857 likes and 1876298 downloads, per the December 6 pull ([HF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, week as of Dec 5, 2026** (token volumes, rank changes): DeepSeek V4.1 Flash 1017 leads at 97.4T tokens, then DeepSeek V4.1 Flash 13.4T, GLM 5.3 Flash 12.3T, Hy4 flash 12.2T, Claude Opus 5.5 8.66T and GPT-6 Luna 7.38T, all unchanged in rank.
- **OpenRouter movers:** Kimi K3.1 Pro 4.85T moved up from #8 to #7; MiniMax M3.1 Flash 4.71T fell from #7 to #8 ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Philipneri column:** Clarence Philipneri argues power is now a central concern for data center CFOs. He relays an NBC News report that local opposition blocked or delayed at least 75 projects worth around $130 billion in Q1 2026 ([DCD](https://www.datacenterdynamics.com/en/opinions/why-every-cfo-in-the-data-center-industry-is-suddenly-worried-about-energy/)).

## ⚖️ Legislation & Regulation

### Executive & Agency

- **NSA advisory and joint ONCD/NSA/CISA statement:** per Zvi, they say recent AI advances do not present an immediate and widespread threat to current cryptography ([Zvi](https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography)).
- **Follow-up:** the industry post-quantum statement urging migration to NIST standards as soon as possible ([Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 27 | 235k | 45.9k | 34.9k | 200k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 73.7k | 16.8k | 0 | 73.7k |
| **Sonnet 5.5**<br><small>writing</small> | 16 | 32 | 188 | 722k | 67.3k |
| **Total** | **45** | **309k** | **62.8k** | **757k** | **341k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
