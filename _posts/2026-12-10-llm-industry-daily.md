---
layout: issue
title: "LLM Industry Daily — December 10, 2026"
date: 2026-12-10 08:00:00 -0500
teaser: "Nscale pauses construction on Anthropic's West Virginia data center campus for lack of funding"
---
# LLM Industry Daily — December 10, 2026


## ⚡ What Matters Today

- **Nscale pauses Anthropic's West Virginia campus for lack of funding.** Nscale has paused construction at its Monarch campus and ended talks to acquire Anyscale ([DCD](https://www.datacenterdynamics.com/en/news/nscale-and-anyscale-end-acquisition-talks-construction-paused-at-anthropic-monarch-campus/)). **Take:** Having a frontier lab as the customer has not been enough to keep this build funded, which puts part of Anthropic's compute timeline on a developer's financing.
- **Meta says it is ending data center NDAs with governments.** Meta says it has moved in recent weeks to terminate active NDAs with state and local governments across its data center sites, per New York Times reporting ([DCD](https://www.datacenterdynamics.com/en/news/meta-vows-off-ndas-for-data-center-projects/)). **Take:** Secrecy is turning into a liability for data center builders; the practical test is whether previously covered deal terms now become public.
- **Anthropic publishes its pretraining loss curve.** On December 4 ([The Rundown](https://www.therundown.ai/news/anthropic-openai-ai-progress-data)), Anthropic released the data in response to a similar November 22 disclosure by OpenAI ([Fast Company](https://www.fastcompany.com/91654551/anthropic-reveals-a-closely-guarded-metric-in-the-push-to-slow-down-ai), [Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)). **Take:** Two labs sharing the same measure creates a possible basis for pacing rules tied to capability progress rather than compute alone.
- **OpenAI puts the median ChatGPT or Codex query at 0.33 Wh.** The average is 2.9 watt-hours, in the company's study of July 2026 queries ([OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)). **Take:** An average far above the median means heavy queries drive the load, so workload mix matters more than the typical chat.
- **Exa raises a $500M Series D for agent search.** Menlo Ventures says it is leading the round in Exa, a search engine built for AI agents ([Menlo](https://menlovc.com/perspective/search-is-different-in-the-ai-era-our-investment-in-exa/)). **Take:** Investors are treating search for agents as its own infrastructure layer, distinct from search for people.

Threads: labs are disclosing once-private metrics, data center builders face pressure on financing and secrecy, and web infrastructure is being rebuilt around agents.

## 💰 Business & Money

- **Nscale's Monarch campus**, planned at up to 8GW with a 2GW first phase, is in a managed ramp-down to a temporary pause. Nscale expects project financing to close in Q1 2027, after which construction resumes ([DCD](https://www.datacenterdynamics.com/en/news/nscale-and-anyscale-end-acquisition-talks-construction-paused-at-anthropic-monarch-campus/)).
- **Nscale funding:** it needs at least $30bn for the project, and an IPO now looks likely in March, per Bloomberg ([via DCD](https://www.datacenterdynamics.com/en/news/nscale-and-anyscale-end-acquisition-talks-construction-paused-at-anthropic-monarch-campus/)). The $1.65bn all-stock Anyscale purchase announced July 30 becomes a "strategic partnership" ([DCD](https://www.datacenterdynamics.com/en/news/nscale-and-anyscale-end-acquisition-talks-construction-paused-at-anthropic-monarch-campus/)).
- **Exa traction:** Menlo says Exa has grown over 10x in each of the last three years, recently passed $100M of ARR, and counts about half the Fortune 100 as customers ([Menlo](https://menlovc.com/perspective/search-is-different-in-the-ai-era-our-investment-in-exa/)).
- **Giga Energy** raised $465 million, with an equity round led by CIV, for factory-built AI data centers. It holds exclusive rights to 14 utility-approved powered sites and targets 7.4GW online by the end of 2030 ([DCD](https://www.datacenterdynamics.com/en/news/giga-energy-raises-465m-to-scale-manufacturing-of-factory-built-ai-data-center-portfolio/)). **Take:** Capital is still available for pre-powered, modular capacity even as a gigawatt-scale campus waits on financing.
- **Nvidia** filed a new 8-K on December 9 (event December 7) under Item 5.02, director or officer departure or appointment; contents were not retrieved ([SEC](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000100/nvda-20261207.htm)).
- **Broadcom** filed an 8-K on December 9 under Items 2.02 (results of operations) and 8.01 (other material event); contents were not retrieved ([SEC](https://www.sec.gov/Archives/edgar/data/1730168/000173016826000089/avgo-20261209.htm)).
- **CoreWeave** filed an 8-K under Item 8.01, event December 7 ([SEC](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000490/crwv-20261207.htm)). **Microsoft** filed one under Item 5.07, shareholder vote, event December 8 ([SEC](https://www.sec.gov/Archives/edgar/data/789019/000119312526492053/d189247d8k.htm)).

## 🚀 Model Releases & Research

- **TranscribePsy2** from Tether AI Research: a 0.6B speech model for 25 European languages and a 254M model for eight, under Apache 2.0 for research and educational purposes, with NeMo, TensorRT and GGUF builds ([HF blog](https://huggingface.co/blog/qvac/transcribepsy2)).
- **Against NVIDIA's Parakeet-TDT-0.6B-v3:** Tether states its 0.6B model is more accurate on every Open ASR Leaderboard test set, and runs 2.5 to 3.3 times faster with fast-gpu-asr than in NVIDIA NeMo on the same GPU ([HF blog](https://huggingface.co/blog/qvac/transcribepsy2)). **Take:** The speed figure compares runtimes, so test it on your own serving stack.
- **OpenAI's Astra agents on car design:** OpenAI says teams of agents using an internal model found a 2017 Mazda CX-5 design with an estimated 9.3% lower drag in OpenFOAM simulation ([OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra)).
- **Where Astra missed:** one nose panel cut local pressure deficit by 12.8%, but Mazda's STAR-CCM+ simulations showed total drag increased, OpenAI says ([OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra)). **Take:** Local wins that fail a whole-system check show why agent-proposed designs need independent simulation.
- **HF Daily Papers (new):** Code2LiveDeck, agentic generation of dynamic presentations ([paper](https://huggingface.co/papers/2612.11425)); MiniMax Code, harness engineering for agent efficiency ([paper](https://huggingface.co/papers/2612.13801)); MFlashKV, model and storage co-design for sparse attention serving ([paper](https://huggingface.co/papers/2612.09588)).

## 🏗️ Data Center Infrastructure

- **OpenAI water use:** onsite water per query is 0.002 milliliters at the median and 0.97 milliliters on average. Average electricity per query fell 27% and data center water 49% from March to July ([OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)).
- **What the study leaves out:** training, API traffic, construction and chip manufacturing. OpenAI puts training at approximately 2.43Wh per query for one recent flagship model ([DCD](https://www.datacenterdynamics.com/en/news/openai-average-chatgpt-query-consumes-29-watt-hours-of-electricity-and-091-milliliters-of-water/)). It covers about a quarter of inference capacity ([OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)).
- **OpenAI SB Energy Milam County**, Milam County, Texas: named in connection with the study; size and status not specified in source ([OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)).
- **UK grid queue:** 75.8GW total of data center connections across 373 projects, comprising: 58.3GW transmission and 17.5GW distribution. Only eight projects totaling 1.7GW have started construction, Ofgem data shows ([DCD](https://www.datacenterdynamics.com/en/news/ofgem-uk-data-center-queue-totals-758gw-with-only-17gw-under-construction/)).
- **UK timing:** 8.2GW is scheduled to connect by 2030, and transmission connection dates cluster most heavily in 2037, at 20.9GW ([DCD](https://www.datacenterdynamics.com/en/news/ofgem-uk-data-center-queue-totals-758gw-with-only-17gw-under-construction/)). **Take:** The queue is a poor proxy for capacity that will exist this decade.
- **Equinix ME1**, Melbourne: SCX.ai plans its second sovereign inference cluster here, size not specified in source, funded by its AU$40 million (US$26.27m) IPO. Its first, in Sydney's SY5, uses air-cooled SambaNova chips ([DCD](https://www.datacenterdynamics.com/en/news/scxai-to-deploy-sovereign-ai-compute-node-in-melbourne-australia/)).
- **Kansas City campus**, Missouri: 24MW, operational and leased to Lambda. Primary Digital Infrastructure sold it to Numerios.AI; a Primary affiliate keeps an interest ([DCD](https://www.datacenterdynamics.com/en/news/primary-digital-infrastructure-sells-lambda-leased-missouri-data-center-campus-to-new-ai-investment-firm-numeriosai/)).
- **OS-IX**, Oslo: 6,900 sqm of white space, operational. Norway's Tax Administration moves in from 2027 on a contract of up to 15 years, with Bulk one of two providers selected ([DCD](https://www.datacenterdynamics.com/en/news/bulk-infrastructure-selected-as-data-center-provider-for-norwegian-tax-administration/)).
- **Railway bare metal:** CEO Jake Cooper says server quotes rose 20-30% after order confirmation due to CPU shortages, and each server pays back in 2.5 months ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider)).
- **Railway's users:** Cooper says 70% are now AI agents, up from 5% in January ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider)). **Take:** If that mix spreads to other hosts, CPU demand from agents becomes a capacity problem alongside GPUs.
- **Monarch Compute Campus**, West Virginia: construction pausing; see Business & Money.
- **Project Clay**, Hunt County, Texas: size not specified in source, under construction. Giga Energy announced a customer last month, on a contract worth about $1 billion ([DCD](https://www.datacenterdynamics.com/en/news/giga-energy-raises-465m-to-scale-manufacturing-of-factory-built-ai-data-center-portfolio/)).
- **Meta campus**, northeastern Louisiana, and **Google data centers** in Decatur, Illinois and Laramie County, Wyoming: see US Power Grid Capacity.

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.341** adds a `customHeadersHelper` setting, a command that adds HTTP headers to model requests for gateways needing short-lived tokens ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)).
- **Fixes:** memory growing by a gigabyte or more during repeated large-file edits in one turn, and Vertex requests refused since 2.1.340 for credential files naming a custom token service ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)).
- **Regression, reported and unconfirmed:** colored emoji render monochrome in the terminal UI since v2.1.341 ([issue](https://github.com/anthropics/claude-code/issues/116096)).

### pi

- **v1.9.0** adds `/login google-ai-ultra` for Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite, a codemode `api()` lookup, and labeled, ranked llama.cpp models in `/model` ([release](https://github.com/earendil-works/pi/releases/tag/v1.9.0)).

### oh-my-pi

- **v19.4.11:** `omp update` installs only signed-manifest builds, and `omp --from-agy` imports Antigravity CLI sessions ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.11)).
- **Breaking:** project and `--config` `disabledExtensions` now add to the global list instead of replacing it ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.11)).
- **v19.4.10** matches pi with Google AI Ultra sign-in for Gemini on eligible plans, recovers Anthropic OAuth from HTTP 400 header rejections, and keeps GLM 4.7+ reasoning between turns ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.10)).
- **Merged after v19.4.11:** install scripts now verify release signatures ([PR](https://github.com/can1357/oh-my-pi/pull/22419)).
- **Regression, reported and unconfirmed:** the Nix build fails on missing e2b and connectrpc dependencies since commit c8f29b6 ([issue](https://github.com/can1357/oh-my-pi/issues/22368)).

### t3-code

- **v0.1.16 nightly** (build 6004, plus 4 earlier) attaches files up to 2 GiB locally or over Tailscale, loads GitHub Enterprise Server pull requests again, and speeds up the project picker and long threads ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16-nightly.20261210.6004)).

### Hermes

- **canary.20261210** (plus 2 earlier builds) lets Desktop pick a Stable, Canary or Main channel for Webapp and remote hosts, upgrades Stable bundles in place, and requires install consent before plugins activate ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261210T065530Z-v1.0.0)).

### Codex

- **Config convention change:** in rust-v0.175.0, `-c`/`--config` is deprecated and limited to legacy keys; use dedicated flags or `config.toml` for other settings ([release](https://github.com/openai/codex/releases/tag/rust-v0.175.0)).
- **Merged:** realtime voice handoff ([PR](https://github.com/openai/codex/pull/66762)), spend-limit reporting ([PR](https://github.com/openai/codex/pull/66783)) and spend warnings in the terminal UI ([PR](https://github.com/openai/codex/pull/66772)).
- **Also merged:** a versioned TUI rendering contract ([PR](https://github.com/openai/codex/pull/66773)) and custom MCP status lines on by default ([PR](https://github.com/openai/codex/pull/66774)).

### llama.cpp

- **b13145** (plus 7 earlier builds) optimizes deepseek41 prompt processing, adds DSpark model support, speeds Vulkan GCN prefill by up to 16% on RADV, and speeds Vulkan expert selection ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13145)).
- **Regression, reported and unconfirmed:** a CUDA compute buffer grew 64 MiB with q8_0 KV cache since #34030, causing out-of-memory errors on 6 GB cards ([issue](https://github.com/ggml-org/llama.cpp/issues/34308)).

### vLLM

- **Merged:** a Mooncake KV transfer backend interface ([commit](https://github.com/vllm-project/vllm/commit/c7de798964f54111d5b4075d39d1c19be4b7d471)) and pre-v11 Mistral tool support in the Rust frontend ([commit](https://github.com/vllm-project/vllm/commit/e6cb0014d5d6295c3cd09dc73208b024e8937d7e)).

## 🛡️ Anthropic

- **Training compute:** cofounder Sam McCandlish said most Claude models released this year, including ones that pushed the capability frontier, were trained with less than 1e26 FLOPs ([Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier), [NeoTeo](https://www.neoteo.com/en/claude-compute-threshold-what-anthropics-2026-claim-means)). **Take:** A regulatory threshold set at that level would miss frontier models.
- **Why now:** cofounder and chief science officer Jared Kaplan ([Fast Company](https://www.fastcompany.com/91654551/anthropic-reveals-a-closely-guarded-metric-in-the-push-to-slow-down-ai)) wrote that he is "responding in kind" to OpenAI and is eager to collaborate on shared measures for pacing ([Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)).
- **Elsewhere:** the Monarch pause is in Business & Money; Claude Code is in the Coding Agent Changelog.

## 🛠️ Tools & Community

- **Hugging Face Container Repos** host Docker and other OCI images at cr.hf.co on the Xet backend. An HF engineer reports an SGLang image pulling in 66.5 seconds, versus 121.2 seconds from Docker Hub ([InfoQ](https://www.infoq.com/news/2026/12/huggingface-container-repos/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Keeping serving images beside model weights makes the Hub a more complete deployment registry.
- **Cloudflare Search for Agents** (beta, all plans) serves `/.well-known/search` on a site's own domain, returning Markdown passages with relevance scores instead of generated answers ([InfoQ](https://www.infoq.com/news/2026/12/cloudflare-search-for-agents/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Exa offers agents one central search API ([Menlo](https://menlovc.com/perspective/search-is-different-in-the-ai-era-our-investment-in-exa/)); Cloudflare puts retrieval on each publisher's site. The two could complement or compete.
- **datasette-llama-server:** Simon Willison's plugin runs llama.cpp inside Datasette, letting local Qwen models explore data and build dashboards fully offline once installed ([walkthrough](https://simonwillison.net/2026/Dec/9/running-local-llms/), [plugin](https://simonwillison.net/2026/Dec/9/datasette-llama-server/), [Mac build](https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/)).
- **IBM's CUGA** agent harness adds scheduled, webhook and polling triggers, plus chat channels including Slack, Discord, Telegram and WhatsApp. IBM says a waiting agent makes no model calls ([HF blog](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up)).
- **recall-eval:** a 676-question benchmark for coding-agent memory tools. Its authors say BM25 top-30 retrieval misses the answer for 19% to 33% of questions ([HF blog](https://huggingface.co/blog/recall-eval)).
- **funes**, the authors' memory tool, now runs natively on Windows and adds Google Antigravity alongside Claude Code, Codex, pi and Hermes. It was tuned on recall-eval, so its scores there are not independent ([HF blog](https://huggingface.co/blog/recall-eval)).
- **New on HF trending:** MiniCPM5-15B-A2.5B enters models at #7 with 1200 likes, as pulled December 8 ([HF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of December 9** (token volume; changes in percent): DeepSeek V4.1 Flash 1017 71.7T, -35%; GLM 5.3 Flash 14.4T, +30%; DeepSeek V4.1 Flash 12.6T, -5%; Claude Opus 5.5 10.8T, +48% ([OpenRouter](https://openrouter.ai/rankings)).
- **Ranks 5–8:** GPT-6 Luna 7.87T, +9%, up from #6; Hy4 flash 7.66T, -59%, down from #5; Kimi K3.1 Pro 6.72T, +50%; Nemotron 3 Ultra (free) 4.47T, +3% ([OpenRouter](https://openrouter.ai/rankings)).
- **What AI is used for:** the Anthropic Economic Index's latest release is June 26, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

**Enterprise adoption and spend**

- **Ramp, November 2026, month over month:** OpenAI spend -6.2%, Anthropic +5.5%, all model providers +0.6%, with Thanksgiving dragging the total ([Ramp](https://ramp.com/data/ai-index-dec-2026)). **Take:** The two leaders moved in opposite directions, but one holiday-affected month does not establish a trend or show customers switching.
- **Frontier share grows with tenure:** frontier models are 25.2% of AI spend after a firm's first month spending $100 on AI, rising to 64% by month 21, per Ramp's Ara Kharazian ([Ramp](https://ramp.com/data/ai-index-dec-2026)).

**Profitable / monetizing products**

- **Exa:** ARR figure in Business & Money.

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Bipartisan American Affordability and Jobs Act**, signed: data center developers will cover the full cost of electricity infrastructure. The Data Center Coalition, an industry group, supported it ([DCD](https://www.datacenterdynamics.com/en/news/data-center-coalition-adds-community-conditions-for-membership/)).
- **Industry follow-through:** Coalition members must now disclose and address water use, forgo NDAs with local officials, limit noise, traffic and light, and fund new generation and grid upgrades themselves ([DCD](https://www.datacenterdynamics.com/en/news/data-center-coalition-adds-community-conditions-for-membership/)). **Take:** The grid-cost pledge overlaps with the new law; the water and NDA terms are where membership adds obligations to watch.

### State

- **Data center NDAs:** New Jersey and Virginia have passed a bill banning them, per DCD. Louisiana Governor Jeff Landry personally signed a secrecy agreement with a Meta subsidiary tied to a $50 billion campus, restricting disclosure of terms and pricing ([DCD](https://www.datacenterdynamics.com/en/news/meta-vows-off-ndas-for-data-center-projects/)).
- **Who else has sworn off NDAs:** Microsoft went first in March 2026, followed by AWS, Oracle, Google and OpenAI. The report does not say which Meta sites are covered ([DCD](https://www.datacenterdynamics.com/en/news/meta-vows-off-ndas-for-data-center-projects/)).
- **California SB 27, new analysis:** AI Futures Project authors including Eli Lifland warn its deployment lag and compute cap cover only models above 1e25 FLOP, so companies could sidestep them using smaller models for AI R&D ([AI Futures](https://blog.aifutures.org/p/analyzing-sb-27-keeping-human-control)).
- **SB 27 reactions:** Daniel Kokotajlo says it could slow AI R&D through a waiting period and compute cap, per Zvi Mowshowitz, who endorses both SB 27 and its companion AB 1 ([Zvi](https://thezvi.substack.com/p/exploring-perplexity-and-how-to-pace)). **Take:** The design question is whether a compute threshold can bind if useful research moves below it.

## 🎓 AI Conventions, Lectures & Best Practices

- **PayPal Engineering, MCP gateway** (via InfoQ): nearly 200 active servers, 3,318 tools and more than 3.6 million tool calls handled ([InfoQ](https://www.infoq.com/news/2026/12/paypal-mcp-gateway-tool/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **The pattern:** instead of loading thousands of tool schemas, agents get two meta-tools, `tool_search` and `execute_tool`. Access is checked at discovery and again before execution, and sensitive servers get manual review ([InfoQ](https://www.infoq.com/news/2026/12/paypal-mcp-gateway-tool/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Deferred tool discovery saves context, and the second access check keeps discovery from becoming authorization.

## 🔌 US Power Grid Capacity

**Major infrastructure projects**

- **Entergy gas for Meta**, Louisiana: seven combined-cycle plants totaling 5,278 MW, in service 2030 and 2031, applied for and awaiting regulators ([Utility Dive](https://www.utilitydive.com/news/carbon-capture-not-financially-viable-without-strict-regulation-stakeholde/876710/)).
- **Broadwing Energy**, Decatur, Illinois: proposed 452-MW gas cogeneration plant for a planned Google data center; the companies say it could capture 90% of greenhouse gas emissions ([Utility Dive](https://www.utilitydive.com/news/carbon-capture-not-financially-viable-without-strict-regulation-stakeholde/876710/)).
- **Google and AEP**, Laramie County, Wyoming: planned data center with CO2 from about 700 MW of Bloom Energy fuel cells piped to Tallgrass Energy sequestration, according to Carbon Herald ([via Utility Dive](https://www.utilitydive.com/news/carbon-capture-not-financially-viable-without-strict-regulation-stakeholde/876710/)).
- **Carbon capture economics:** the Carbon Capture Coalition's Jessie Stolark says rising costs have cut the value of tax credits by as much as 50% since 2022. The EPA said in September it was repealing power plant greenhouse gas rules ([Utility Dive](https://www.utilitydive.com/news/carbon-capture-not-financially-viable-without-strict-regulation-stakeholde/876710/)). **Take:** With weaker economics and rules being repealed, capture promised for data center gas plants deserves skepticism until financed.

**Utility consolidation**

- **NextEra–Dominion** ($66.8B merger): a South Carolina settlement commits $494 million to end the V.C. Summer nuclear surcharge early, plus $5 million in gas bill credits. A state order is expected by January 29 ([Utility Dive](https://www.utilitydive.com/news/nextera-dominion-merger-agreement-south-carolina/876809/)).
- **Opposition:** PJM's market monitor told FERC the merger should be rejected over NextEra's market power in PJM ([Utility Dive](https://www.utilitydive.com/news/nextera-dominion-merger-agreement-south-carolina/876809/)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 65 | 493k | 83.7k | 108k | 385k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 116k | 26.1k | 0 | 116k |
| **Sonnet 5.5**<br><small>writing</small> | 14 | 28 | 222 | 973k | 111k |
| **Total** | **81** | **610k** | **110k** | **1.08M** | **612k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
