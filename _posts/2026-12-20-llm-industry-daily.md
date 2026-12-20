---
layout: issue
title: "LLM Industry Daily — December 20, 2026"
date: 2026-12-20 08:00:00 -0500
teaser: "OpenAI says agent traffic pushed merge success below 90%, forcing a ten-week source-control rebuild"
---
# LLM Industry Daily — December 20, 2026


## ⚡ What Matters Today

- **OpenAI says agent traffic forced a source-control rebuild.** Per Jason Zhou's QCon AI New York talk, as reported by InfoQ, OpenAI needed about six years to reach its first million pull requests and about six months for its second. Merge success fell below 90%, so a small team rebuilt source control in ten weeks ([InfoQ](https://www.infoq.com/news/2026/12/openai-software-factory/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
  - **Take:** When agents write most code, the limits move to merge, review and infrastructure built for human pace, so teams adopting coding agents should expect to rework version control and CI, not just buy seats.

## 🚀 Model Releases & Research

- **HF Daily Papers:** Benchmarking Embodied Fluid Intelligence has 9 upvotes ([HF](https://huggingface.co/papers/2612.29393)); A^2-JEPA, on learning action dynamics in JEPA world models, has 7 upvotes ([HF](https://huggingface.co/papers/2612.28528)).

## 🏗️ Data Center Infrastructure

- **Design-for-future-hardware opinion**, general (no site named): consultant Spiros Liolis writes AI training environments are pushing densities beyond 100–150kW per rack, while data centers operate 20-30 years. He argues each Basis of Design should document a power and cooling margin for at least one future compute generation ([DCD](https://www.datacenterdynamics.com/en/opinions/back-to-the-future-are-we-designing-data-centers-for-tomorrow-or-yesterday/)).

## 🤖 Coding Agent Changelog

### pi

- **pi-roam Cmd+K command menu** merged: adds new project, delete session, inbox and thinking-level commands ([PR 13393](https://github.com/earendil-works/pi/pull/13393)).
- **pi-roam guided tour** merged: it shows for 48 hours from first use, and arrow keys step through it ([PR 13392](https://github.com/earendil-works/pi/pull/13392)).

### oh-my-pi

- **v19.8.6:** `/live` calls end after 10 minutes idle (set with `live.idleStopMinutes`); Stencil Cloud accepts up to 90 images instead of 5; relay HTTP/2 stream errors auto-retry ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.6)).
- **Subagent effort cap** merged behind a setting ([PR 23614](https://github.com/can1357/oh-my-pi/pull/23614)).

### t3-code

- **Nightly 20261220.6517** (plus 5 earlier builds): server updates now finish long database migrations instead of rolling back after 30 minutes ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261220.6517)).

### Hermes

- **v1.0.8:** projects can be shared across agents; scheduled jobs can opt into staggered starts; webhooks can queue distinct events per run; CLI streaming, session search and resuming compressed chats are faster ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)).
- **Canary 20261220:** unchanged voice progress lines now back off instead of repeating every 20 s ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261220T080916Z-v1.0.8)).
- **Take:** Hermes (faster resume of compressed chats) and Codex (model-driven deferred context) are converging on the same fix for long agent sessions: load less history up front.

### Codex

- **Model-driven deferred context** merged, with eager context keys and app-server agent message fields ([PR 69530](https://github.com/openai/codex/pull/69530), [PR 69573](https://github.com/openai/codex/pull/69573), [PR 69534](https://github.com/openai/codex/pull/69534)). **Take:** deferred context changes how the model gets its working context, a foundational shift worth watching.
- **Reported, unconfirmed regression:** plan mode switched from blocking to async questions between 0.175.0 and 0.177.1 ([issue](https://github.com/openai/codex/issues/69593)).

### llama.cpp

- **b13547** (plus 7 earlier builds): Adreno 850 coopmat flash attention and MoE GEMM speedups (pp2048 +49.5%); Metal TQ1_0 ternary matmul; sm_50 CUDA rms_norm launch fix ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13547)).

### vLLM

- **Hybrid Mamba preemption offload** merged ([commit](https://github.com/vllm-project/vllm/commit/84e0442960179128f871a082c2b11187e61144fe)).

## 🏢 OpenAI

- **RSI and agent oversight**, per Zvi, citing OpenAI's Head of Alignment Kai Chen: OpenAI is not pursuing full recursive self-improvement, and the team named RSI is being renamed Research Intelligence ([Zvi](https://thezvi.substack.com/p/trying-to-avoid-rsi-and-misalignment)).
  - OpenAI reports, per Zvi, Codex research design decisions rose 16x from April to November, against an 8x rise in traffic ([Zvi](https://thezvi.substack.com/p/trying-to-avoid-rsi-and-misalignment)).
  - Researchers identified their agent's most important decisions 51 percent of the time, against a 33 percent random baseline ([Zvi](https://thezvi.substack.com/p/trying-to-avoid-rsi-and-misalignment)).
  - They objected to about 6 percent of all agent decisions, with a median objection time of 1.5 hours ([Zvi](https://thezvi.substack.com/p/trying-to-avoid-rsi-and-misalignment)).
  - **Take:** Agent decisions are growing faster than traffic while humans pick out the key ones only modestly better than chance; the rename does not change that oversight gap.

## 🛡️ Anthropic

- **Pretraining-research block:** see Drama & Notable Discourse.

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of Dec 19, 2026 (token counts, no percent deltas given):** DeepSeek V4.1 Flash 1214 is #1 at 98.3T tokens (new at the top); 1017 is #2 at 58.1T; Muse Ember 1.1 (free) #3 at 13T; DeepSeek V4.1 Flash #4 at 11.6T ([OpenRouter](https://openrouter.ai/rankings)).
- **Rest of the top 8:** GLM 5.3 Flash #5 at 9.99T; Claude Opus 5.5 #6 at 9.14T; GPT-6 Luna #7 at 8.61T; Hy4 flash #8 at 6.37T. Kimi K3.1 Pro dropped out of the top 8 ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release December 15, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

## 🎭 Drama & Notable Discourse

- **Anthropic's research safeguards, update:** Nathan Lambert's critical column on the policy. Per Anthropic's post, as quoted by Lambert, blocks cover pretraining data, tokenizers, model architectures, optimizers and scaling at all model sizes, and may later extend to RL work ([Interconnects](https://www.interconnects.ai/p/anthropics-guardrails-against-open)).
  - Per the same quoted post, Anthropic's internal research models have no such limits ([Interconnects](https://www.interconnects.ai/p/anthropics-guardrails-against-open)).
  - **Take:** publicly released Claude is barred from this research while internal models are not, so outside labs and open researchers bear the cost.

## 🎓 AI Conventions, Lectures & Best Practices

- **OpenAI software-factory talk at QCon:** see What Matters Today.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>repos, articles, data</small> | 17 | 198k | 27.8k | 12.7k | 185k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 63.9k | 11.5k | 0 | 63.9k |
| **Sonnet 5.5**<br><small>writing</small> | 12 | 24 | 127 | 509k | 69.6k |
| **Total** | **31** | **261k** | **39.4k** | **522k** | **318k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
