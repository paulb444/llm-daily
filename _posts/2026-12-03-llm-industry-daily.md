---
layout: issue
title: "LLM Industry Daily — December 3, 2026"
date: 2026-12-03 08:00:00 -0500
teaser: "Anthropic delays its next pretraining run at least six weeks and adds a 14-day self-improvement wait"
---
# LLM Industry Daily — December 3, 2026


## ⚡ What Matters Today

- **Anthropic delays its next pretraining run at least six weeks.** Amodei's essay moves it from November to January to improve security and alignment, "not due to a specific security incident or concern," per AP ([Amodei essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), [POLITICO](https://www.politico.eu/article/anthropic-delays-release-of-its-next-models-by-at-least-6-weeks/), [Reuters](https://www.reuters.com/business/anthropic-adopt-waiting-period-before-using-frontier-ai-improve-future-ai-models-2026-11-30/), [CNBC](https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html), [AP via PBS](https://www.pbs.org/newshour/nation/anthropic-delays-the-training-of-its-latest-ai-model-over-safety-concerns)). **Take:** giving up lead time makes pacing a real cost, not rhetoric.
- **Vistra JV plans 486MW of bridge power for an unnamed frontier AI lab.** Vistra, Diamondback and Helix will invest up to $2.3 billion in modular gas and batteries near Midland, Texas; the lab signed a 15-year PPA ([DCD](https://www.datacenterdynamics.com/en/news/vistra-diamondback-and-helix-form-jv-to-develop-486mw-bridge-to-grid-power-solution-for-texas-data-center-campus/)). **Take:** on-site gas arrives well before the early-2029 grid hookup.
- **AWS brings Claude on-prem via AI Factories, with Managed Agents for Bedrock.** Claude inference will run on-prem via Amazon Bedrock in AWS AI Factories, with Akbank among users ([DCD](https://www.datacenterdynamics.com/en/news/aws-and-anthropic-team-up-to-bring-claude-to-aws-on-prem-ai-offering/)). **Take:** this removes the data-residency objection for regulated buyers.
- **NVIDIA unveils Kyber Galaxy, an orbital Vera Rubin NVL72 designed with SpaceX.** NVIDIA targets one-third the mass and volume of the terrestrial NVL72 and up to 3.6 exaflops of NVFP4 inference per satellite ([ServeTheHome](https://www.servethehome.com/nvidia-kyber-galaxy-is-bringing-vera-rubin-nvl72-to-space/)). **Take:** orbital compute now has a named product; radiating rack-scale heat remains the open problem.
- **OpenAI rolls dots out globally on Plus, Pro and Business, default-on in Enterprise.** OpenAI says Enterprise teams use dots at no additional charge through January 13, 2027, with billing from January 14 ([OpenAI](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)). **Take:** default-on plus a free window builds habits before billing starts.

## 💰 Business & Money

- **Meta** is close to a five-year lease of about 375MW of Google TPU capacity from Crux AI, Bloomberg reported, via DCD; a similar Google Cloud deal is in the works, both thought worth tens of billions ([DCD](https://www.datacenterdynamics.com/en/news/meta-negotiating-deal-with-blackstone-backed-neocloud-crux-ai-to-lease-375mw-of-tpu-capacity-report/)). **Take:** TPUs would compete outside Google Cloud itself.
- **Crux AI**, backed by $5 billion from Blackstone, plans 500MW online in 2027, scaling to 2GW; Bloomberg reported it is asking banks to raise its $22bn loan to $29bn on higher-than-expected demand ([DCD](https://www.datacenterdynamics.com/en/news/meta-negotiating-deal-with-blackstone-backed-neocloud-crux-ai-to-lease-375mw-of-tpu-capacity-report/)).
- **OpenAI and Salesforce** expand: OpenAI says the Salesforce plugin for ChatGPT (beta) adds Marketing Cloud and Revenue Cloud workflows; Salesforce gives all developers and knowledge workers ChatGPT Enterprise and Codex; Slack Voice runs on GPT-Live ([OpenAI](https://openai.com/index/expanding-our-salesforce-partnership)). **Take:** Salesforce is both channel and customer.
- **Exus** received an undisclosed additional equity investment from Partners Group for Exus Digital, after a €200 million ($216m) Santander/Société Générale round; Exus Digital claims a 5GW pipeline in Poland, Portugal, Germany and Italy ([DCD](https://www.datacenterdynamics.com/en/news/exus-secures-additional-equity-investment-from-partners-group-to-support-digital-infrastructure-arm/)).
- **Salesforce** filed an 8-K on December 2, 2026 under Item 2.02, results of operations; figures not specified in source ([SEC](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000258/crm-20261202.htm)).

## 🚀 Model Releases & Research

- **Ai2 MolmoWeb 2** ships open visual web agents from 4B to 27B with weights and data. Ai2 says the 27B completes 46.0% of Odysseys tasks versus Claude Opus 4.6's reported 44.5%, and RL lifted Online-Mind2Web from 64.8% to 75.3% ([Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)). **Take:** released training data narrows the web-agent moat.
- **Tether AI Research VisionPsy2** (Apache 2.0): the company claims the 850M averages 69.30 across 26 benchmarks and answers in under 4 seconds in 1.2 GB on a Galaxy S26+; the 490M is pruned from Qwen3.5-0.8B ([Hugging Face](https://huggingface.co/blog/qvac/visionpsy2-blog)).
- **Voice Code Bench vs EVA-Multilingual:** both show headline metrics hiding failures. On HF's new Voice Code Bench, Whisper large-v3 and Parakeet TDT 0.6B v3 both land near 10% WER but score 87.31% versus 78.81% Entity Match ([Hugging Face](https://huggingface.co/blog/voice-code-bench)).
- **ServiceNow EVA-Multilingual** (9 languages, 213 scenarios): ServiceNow says average EVA-A pass@1 is 17 points below English; Cartesia Managed Agents passes 86% in English but 7% in every language ([Hugging Face](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)). **Take:** voice agents need per-language evals before global rollout.
- **PRISM Q4 2026** ran 2,100 runs across seven test-automation systems: Kane CLI 0.8.17 led the combined index at 0.767; all six AI systems beat the Playwright baseline's 0.641 on reliability, and intent alignment was every system's lowest score ([InfoQ](https://www.infoq.com/articles/scoring-ai-test-automation/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Profluent** post-trains protein models on one round of lab feedback; per Air Street, an investor in Profluent, its preprint reports best designs beat dupilumab on seven of seven lab measures ([Air Street](https://press.airstreet.com/p/the-post-training-era-of-biology)).
- **Qwen lineage:** MolmoWebMix 2 is built on Qwen3.5, VisionPsy2-490M is pruned from Qwen3.5-0.8B, and Voice Code Bench uses Qwen3.8-27B as its judge ([Ai2](https://huggingface.co/blog/allenai/molmoweb2), [Tether](https://huggingface.co/blog/qvac/visionpsy2-blog), [HF](https://huggingface.co/blog/voice-code-bench)).
- **HF Daily Papers:** PrevisWorld (28 upvotes) benchmarks agentic video creation ([paper](https://huggingface.co/papers/2612.02018)); WeGen2 (22 upvotes) on pixel-space multimodal creation ([paper](https://huggingface.co/papers/2612.01618)); GameSWE (4 upvotes) evaluates coding agents in live game runtimes ([paper](https://huggingface.co/papers/2611.39516)).

## 🏗️ Data Center Infrastructure

- **Freebird**, Milam County, Texas: 1.2GW Stargate site; OpenAI is in talks with SB Energy to deploy around 300MW of its Jalapeño accelerator there, according to The Information, via DCD. Lenders reportedly discuss billions at high-teens rates; status not announced ([DCD](https://www.datacenterdynamics.com/en/news/openai-in-talks-with-sb-energy-for-300mw-jalape%C3%B1o-chip-deployment-at-freebird-data-center-in-texas-report/)).
- **Freebird filing:** an April 2026 Texas filing put first-phase cost at $470 million with four data halls; Phase I completion was expected October 15 ([DCD](https://www.datacenterdynamics.com/en/news/openai-in-talks-with-sb-energy-for-300mw-jalape%C3%B1o-chip-deployment-at-freebird-data-center-in-texas-report/)). **Take:** high-teens borrowing, if accurate, shows the price of financing custom-silicon capacity.
- **Prime FRA01**, Hofheim-Marxheim, Frankfurt-Rhine-Main, Germany: 20MW IT, air and liquid cooling, ground broken, operations Q1 2028; JV with Süwag Energie (90/10) ([DCD](https://www.datacenterdynamics.com/en/news/prime-dc-breaks-ground-on-20mw-data-center-outside-frankfurt/)).
- **Serpro Brasília**, Brazil: 12MW, under construction. President Wilton Mota told Folha, via DCD, Serpro plans R$3 billion (US$536.7m) for Brasília and São Paulo sites by 2028, and about 60 percent of its processing runs outside Brazil ([DCD](https://www.datacenterdynamics.com/en/news/serpro-will-invest-3-billion-in-two-new-data-centers-by-2028/)).
- **Serpro budget:** Law No. 15,544/2026 allocated R$34.9 million (US$6.24m) to Serpro's investment budget; whether it sits inside the R$3 billion is not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/serpro-will-invest-3-billion-in-two-new-data-centers-by-2028/)).
- **Exoscale ES-MAD-1**, Alcalá de Henares, Madrid, Spain: new cloud region in Adam's 2MW facility, operational, with On-demand Inference over OpenAI-compatible APIs ([DCD](https://www.datacenterdynamics.com/en/news/exoscale-opens-cloud-region-in-spain-with-1-ms-latency-in-partnership-with-adam/)).
- **Ecoblox Kerestinec**, Croatia: Ecoblox and Rimac installed a modular demo unit integrating power, storage, cooling and IT; size not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/ecoblox-and-rimac-install-modular-data-center-demonstration-unit-at-rimacs-campus-in-croatia/)).
- **UK connection queue:** data centers make up 73GW of the 125GW seeking connection, per DCD. National Grid unveiled a £12 billion ($15.5bn) plan for April 2028 to March 2033; SP Energy Networks separately submitted a £10.4bn ($12.57bn) RIIO-ED3 proposal ([DCD](https://www.datacenterdynamics.com/en/news/national-grid-and-sp-energy-submit-multi-billion-dollar-grid-plans-as-data-centers-swamp-uk-connection-queue/)).
- **Bryant Ranch**, near Midland, Texas: see What Matters Today and US Power Grid Capacity. Crux AI and Exus Digital: see Business & Money. Groq: see Hardware & Chips.

## ⚙️ Hardware & Chips

- **Kyber Galaxy design:** 72 Rubin GPUs and 36 Vera CPUs over an NVLink midplane with 18 compute blades and nine NVLink switch blades; NVIDIA says liquid loops reject heat to radiators and the system runs on solar ([ServeTheHome](https://www.servethehome.com/nvidia-kyber-galaxy-is-bringing-vera-rubin-nvl72-to-space/)).
- **Groq** names Sachin Gupta, ex-VP and GM of Google Cloud's Infrastructure and Solutions Group, as CEO. Groq states about 54MW live across 13 data centers and plans Nvidia Vera Rubin and LPX systems in 2027 ([DCD](https://www.datacenterdynamics.com/en/news/former-google-cloud-networking-lead-named-groq-ceo-amid-post-nvidia-rebuilding/)). **Take:** planning Nvidia racks alongside LPUs marks a shift from its standalone-chip story.
- **Groq probe:** the DOJ and FTC are probing its $20 billion non-exclusive Nvidia licensing deal over alleged acqui-hire practices ([DCD](https://www.datacenterdynamics.com/en/news/former-google-cloud-networking-lead-named-groq-ceo-amid-post-nvidia-rebuilding/)).

## 🤖 Coding Agent Changelog

MCP is the common thread: Claude Code exposes remote servers as claude.ai connectors, pi adopts the stateless protocol, t3-code wires MCP into Antigravity threads, and Codex scopes approvals per conversation ([Claude Code](https://github.com/anthropics/claude-code/releases/tag/v2.1.335), [pi](https://github.com/earendil-works/pi/releases/tag/v1.8.0), [t3-code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261203.5651), [Codex](https://github.com/openai/codex/pull/65348)).

### Claude Code
- **v2.1.335** adds `claude mcp add --web` to register remote MCP servers as claude.ai connectors (paid plans), Tab completion for `/model` and `/effort`, and clickable file paths that open beside chat ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)).
- **Regression**, reported and unconfirmed, since 2.1.334: prompt cache misses after compaction (cache_read 0); worked through 2.1.330 ([issue](https://github.com/anthropics/claude-code/issues/113724)).
- **Regression**, reported and unconfirmed, introducing version unidentified: desktop new sessions default to Sonnet 5 instead of the selected Sonnet 5.5 ([issue](https://github.com/anthropics/claude-code/issues/113735)).

### pi
- **v1.8.0** supports the MCP 2026-07-28 stateless protocol, and `pi.appendUsage()` records subagent usage. Breaking: Windows Git Bash commands now use `SHELL_COMMAND_ENV_VAR` instead of `args` ([release](https://github.com/earendil-works/pi/releases/tag/v1.8.0)).
- **Regression**, reported and unconfirmed, since 1.5.0: deepseek-v4.1-flash thinking loops; worked in 1.4.0 ([issue](https://github.com/earendil-works/pi/issues/12794)).

### t3-code
- **v0.1.14-nightly.20261203.5651** (and 4 earlier builds): Antigravity threads use configured MCP servers from the first turn, ClinePass models are selectable when starting threads, and the desktop app shows available updates ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261203.5651)).

### Codex
- **No release. Foundational, merged:** the `--config` flag is deprecated ([PR](https://github.com/openai/codex/pull/65357)).
- **Merged:** MCP tool approvals are now conversation-scoped ([PR](https://github.com/openai/codex/pull/65348)), and the shared background server supports `--oss` ([PR](https://github.com/openai/codex/pull/65406)).

### llama.cpp
- **b12948** (and 7 earlier builds): Vulkan Flash Attention adds KV-row support; OpenVINO 2026.5 handles Qwen3.5 and Gemma4 image inputs; Amazon Ergo support now ships in a release; fixes the Gemma 4 26B-A4B OpenVINO load failure since #28898 ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b12948)).
- **Regression**, reported and unconfirmed, since #31617: HIP prompt processing about 19% slower on gfx1151 ([issue](https://github.com/ggml-org/llama.cpp/issues/33603)).

### vLLM
- **No release. Merged:** sharded RDT on the load plan ([commit](https://github.com/vllm-project/vllm/commit/558eff0c17d9d4c72ba74526b16fc010ef0fd412)), and transfer params on `/v1/messages` ([commit](https://github.com/vllm-project/vllm/commit/e820dec6c263fa7671c461d9eec72e632fc1238a)).

## 🏢 OpenAI

- **dots and Wallet:** OpenAI says dots now covers all ChatGPT Business seat types, and ChatGPT Wallet, built with American Express, Chase, Mastercard and Visa, reaches US Plus and Pro users ([OpenAI](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)). **Take:** with the [Salesforce plugin](https://openai.com/index/expanding-our-salesforce-partnership), dots becomes a surface for agents in business systems and payments.
- Salesforce partnership: see Business & Money. Frontier-demand study: see LLM Adoption Tracker. Jalapeño at Freebird: see Data Center Infrastructure.

## 🛡️ Anthropic

- **14-day wait:** Anthropic will wait 14 days before using a new frontier model to help build its successors; Unite.AI calls it an experiment, and Amodei says it is not a commitment ([Reuters](https://www.reuters.com/business/anthropic-adopt-waiting-period-before-using-frontier-ai-improve-future-ai-models-2026-11-30/), [Unite.AI](https://www.unite.ai/anthropic-to-test-14-day-wait-before-new-models-help-improve-future-ai/), [Zvi](https://thezvi.substack.com/p/on-darios-second-pacing-the-frontier)). **Take:** it targets the lever the essay wants in law.
- **Policy proposals:** per Zvi's reading of Amodei's essay, Amodei proposes five principles for AI legislation and a 60+ day delay before a frontier-pushing model improves future models; Anthropic also paused general release of new frontier models pending better misuse classifiers ([Amodei essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), [Zvi](https://thezvi.substack.com/p/on-darios-second-pacing-the-frontier)).
- AWS AI Factories and Claude Managed Agents: see What Matters Today.

## 🛠️ Tools & Community

- **AWS Context** is generally available, free for eligible AWS database services; agents query its business-term graph over MCP tools, including Claude Code and Kiro. BBVA reports a default-risk agent rose from 54% to 89% correct in early testing (vendor) ([InfoQ](https://www.infoq.com/news/2026/12/aws-context-ga/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Datasette** attacks the browsing layer from two directions: the new Charts plugin suggests charts from data shape ([Willison](https://simonwillison.net/2026/Dec/2/datasette-charts/)), while 1.0a47 adds draggable desktop columns saved to localStorage and configurable label templates ([Willison](https://simonwillison.net/2026/Dec/2/datasette/)).
- **HF trending models:** Lightricks LTX-2.5 is new at #7 with 13831 likes, and ISTA-DASLab's Inkling-2-Mini GGUF quant is new at #6; Amazon Ergo stays #1 ([LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5), [Inkling quant](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF), [Ergo](https://huggingface.co/Amazon-FMR/Ergo)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage
- **OpenRouter, as of Dec 2, 2026** (deltas are rank positions): Claude Opus 5.5 rose to #5 at 7.31T tokens, swapping with GPT-6 Luna (#6, 7.19T); Kimi K3.1 Pro is new at #8 with 4.49T; DeepSeek V4.1 Flash 1017 stays #1 at 110T ([OpenRouter](https://openrouter.ai/rankings)).
- **OpenAI Economic Research:** weekly frontier-model requests per active business user rose 3.5x between April 20 and November 22, versus 1.4x for all requests; GDPval-gain/usage-growth correlation across 19 departments was 0.34 ([OpenAI](https://openai.com/index/the-demand-for-frontier-intelligence)). **Take:** reasoning demand outpaces volume, favoring per-token revenue.
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).

**Enterprise adoption and spend**
- **Ramp update:** per the host's takeaways from the interview, CTO Rahul Sengottuvelu merges 100-300 PRs a month, many from Inspect automations; OpenAI and Anthropic flex tiers match standard performance around half the time; Ramp has stopped fine-tuning except rare high-volume cases ([Pragmatic Eng.](https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai)).

## 🎭 Drama & Notable Discourse

- **Matthew Prince**, Cloudflare CEO, says Cloudflare was briefed on something he calls a big deal but cannot yet detail: "Do not ignore this. Do not underestimate it." He urges moving to post-quantum ("post-AI") encryption, commenting on an eight-company joint statement ([Willison](https://simonwillison.net/2026/Dec/3/matthew-prince/)).
- **Sam Altman and Greg Brockman** reportedly wrote that they would rather never build superintelligence than surrender humanity's control over its future, per Zvi ([Zvi](https://thezvi.substack.com/p/on-darios-second-pacing-the-frontier)).

## ⚖️ Legislation & Regulation

### Rest of World
- **NATO Restricted accreditation:** Google Cloud is cleared for NATO Restricted workloads, including Vertex AI, after AWS (September 2026) and Microsoft (November 2026). NCIA's GM expects some €2.7 billion ($2.92bn) of NATO technology spending in 18 to 24 months ([DCD](https://www.datacenterdynamics.com/en/news/google-cloud-cleared-for-nato-restricted-workloads/)). **Take:** clearances no longer differentiate the big three.

## 🔌 US Power Grid Capacity

- **Bryant Ranch JV**, near Midland, Texas: phase one targets Q4 2027. Vistra develops and operates the power; Diamondback provides 2,000 acres, gas and recycled water; Helix provides infrastructure and capital. An early-2029 grid connection would secure a further 800MW, subject to ERCOT approval ([DCD](https://www.datacenterdynamics.com/en/news/vistra-diamondback-and-helix-form-jv-to-develop-486mw-bridge-to-grid-power-solution-for-texas-data-center-campus/)).
- **Vistra's Texas gas pattern:** its second Texas gas deal this year, after a September 20-year PPA with New Era Energy & Digital for at least 207MW in Ector County; the JV also signed an expansion framework across Diamondback's 30,000-acre ranch ([DCD](https://www.datacenterdynamics.com/en/news/vistra-diamondback-and-helix-form-jv-to-develop-486mw-bridge-to-grid-power-solution-for-texas-data-center-campus/)). **Take:** gas producers are turning land and fuel into data center equity.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 63 | 443k | 79.4k | 111k | 331k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 109k | 30.1k | 0 | 109k |
| **Sonnet 5.5**<br><small>writing</small> | 15 | 30 | 109 | 1.05M | 118k |
| **Total** | **80** | **551k** | **110k** | **1.16M** | **557k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
