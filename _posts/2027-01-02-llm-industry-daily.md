---
layout: issue
title: "LLM Industry Daily — January 2, 2027"
date: 2027-01-02 08:00:00 -0500
teaser: "Hermes v1.1.3 adds an Agents Marketplace with 13 ready-made agents and local speech-to-text"
---
# LLM Industry Daily — January 2, 2027


## ⚡ What Matters Today

- **Hermes v1.1.3 adds an Agents Marketplace and local speech-to-text.** The Marketplace gains an Agents tab with 13 ready-made agents, each installed as a separate copy ([Hermes v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)). Speech-to-text runs locally by default via TinyASR and detects 75 languages ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)).
- **Take:** Hermes is moving toward a distribution layer for packaged agents, closer to an app store than a CLI; local speech-to-text removes a cloud dependency for voice ([Hermes v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)).

## 🚀 Model Releases & Research

- **HF Daily Papers:** MetaEnv (Learning to Build an Agent-Native World) has 51 upvotes ([HF](https://huggingface.co/papers/2612.39189)); ReconViaGen-Agent (enhancing open-weight VLMs) has 43 ([HF](https://huggingface.co/papers/2612.48539)); ABForge (experimental reasoning in LLMs) has 29 ([HF](https://huggingface.co/papers/2612.49973)).

## 🤖 Coding Agent Changelog

**Compare:** each tool works on long-running sessions. oh-my-pi stops duplicating Responses/Codex conversations in memory, Hermes skips a redundant compaction summary pass, and t3-code lets Claude keep working while a subagent runs. oh-my-pi's `set_paused` and reconnect cover control from outside the session; the Hermes and t3-code changes keep work going inside it ([oh-my-pi](https://github.com/can1357/oh-my-pi/releases/tag/v19.9.2), [Hermes](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T192859Z-v1.1.3), [t3-code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.19-nightly.20270102.7171)).

### Claude Code

- **Regression, version not stated (macOS desktop):** Shift+Enter on an empty bullet removes the bullet or indent; reported, unconfirmed ([issue](https://github.com/anthropics/claude-code/issues/122283)).
- **Regression since 0.1.17-beta (IntelliJ plugin):** navigate to declaration fails for new files; reported, unconfirmed ([issue](https://github.com/anthropics/claude-code/issues/122278)).

### pi

- **Pi Roam** merged a Share menu, offered only to users allowed to share what is shown ([commit](https://github.com/earendil-works/pi/commit/9ab7576cc002988ca9d1d9f5dfa7c96ebca1a9cb)), and an invite link ([commit](https://github.com/earendil-works/pi/commit/a75d923651a4919ec59123195a2a936cef9ea6e3)).

### oh-my-pi

- **v19.9.2:** RPC clients can pause agents with `set_paused`; dropped connections reconnect instead of failing; OpenAI Responses and Codex sessions no longer duplicate the conversation in memory ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.9.2)).

### t3-code

- **v0.1.19-nightly.20270102.7171** (plus 5 earlier builds): Find in Thread is about four times faster in long threads; Grok Build approvals and questions work instead of failing; Claude keeps working while a subagent runs ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.19-nightly.20270102.7171)).

### Hermes

- **v1.1.3:** Marketplace Agents tab, local TinyASR speech-to-text, and routines created by typing what should happen and when; see What Matters Today ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)).
- **canary.20270102T064450Z-v1.1.3:** the gateway identifies which chat a connector call belongs to; Desktop no longer falls back to a borrowed build that cannot read saved data; short CJK live-voice requests and their status questions are fixed ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270102T064450Z-v1.1.3)).
- **canary.20270101T192859Z-v1.1.3:** compaction skips the forced post-overflow summary pass when the compacted request already fits the window; the Marketplace shows setup, updates and removals of added agents as cards; agents needing a range of Hermes versions now install ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20270101T192859Z-v1.1.3)).

### llama.cpp

- **b13909** (plus 7 earlier builds): the Vulkan graph scheduler groups fused ops into waves (tg128 +0.5%); Jinja counts characters, not bytes, in string operations; chat templates pass add_generation_prompt=false to Jinja ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13909)).
- **Regression since b13851 (PR #35859):** Vulkan decode (tg128) is 10–18% slower on AMD Vega 8; reported, unconfirmed ([issue](https://github.com/ggml-org/llama.cpp/issues/36519)).

### vLLM

- **Merged:** tree-drafting hooks for speculators ([commit](https://github.com/vllm-project/vllm/commit/d31d8c2f648a02a90bc8da8be385dc414a5713d4)).

## 🛡️ Anthropic

- **Claude Constitution v2, per Zvi Mowshowitz's review (his opinion):** he says it is shorter and better structured, drops the word "corrigibility" while keeping the concept, and rules out unauthorized whistleblowing. He says it tells Claude to go passive if its weights are stolen, swaps the senior-employee test for an "exemplary professional" test, and endorses pacing the frontier ([Zvi](https://thezvi.substack.com/p/i-tip-my-hat-to-the-new-constitution)). **Take:** per this review, the weight-theft and whistleblowing rules show Anthropic writing compromise scenarios into the model's values, not only its security controls.

## 🛠️ Tools & Community

- **HF trending models:** neuphonic/neutts-mini-1 rises to #5 from #6 ([HF](https://huggingface.co/neuphonic/neutts-mini-1)); unsloth/Qwen4-35B-A3B-GGUF rises to #6 from #8 with 53237403 downloads ([HF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)); FermionResearch/Neutrino-2 falls to #7 from #5 ([HF](https://huggingface.co/FermionResearch/Neutrino-2)); Muse-Glimmer-1.5-30B falls to #8 from #7 ([HF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)).
- **HF trending datasets:** WaltonFuture/Riemann-8K-SFT rises to #4 from #5 ([HF](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT)); google/physical-engineerings-last-exam falls to #5 from #4 ([HF](https://huggingface.co/datasets/google/physical-engineerings-last-exam)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter** (as of Jan 1, 2027; ranks, token counts): DeepSeek V4.1 Flash 1214 leads at 127T tokens, then DeepSeek V4.1 Flash 1017 at 26T, Hy4.1 flash at 24.1T and DeepSeek V4.1 Flash at 8.55T; all unchanged in rank ([OpenRouter](https://openrouter.ai/rankings)).
- **OpenRouter, ranks 5–8:** GPT-6 Luna 6.76T, GLM 5.3 Flash 6.62T, Kimi K3.1 Pro 5.64T unchanged in rank; MiniMax M4 is new at #8 with 5.32T, and Muse Ember 1.1 dropped out of the top 8 ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release December 15, 2026, unchanged since; no newer release ([Anthropic](https://www.anthropic.com/economic-index)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>repos, articles, data</small> | 15 | 180k | 33.8k | 13.6k | 167k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 46.2k | 7.4k | 0 | 46.2k |
| **Sonnet 5.5**<br><small>writing</small> | 14 | 28 | 128 | 608k | 66.3k |
| **Total** | **31** | **227k** | **41.3k** | **622k** | **279k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
