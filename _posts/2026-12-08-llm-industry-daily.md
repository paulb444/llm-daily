---
layout: issue
title: "LLM Industry Daily — December 8, 2026"
date: 2026-12-08 08:00:00 -0500
teaser: "Solidigm cancels its planned 45 billion dollar New York memory chip fab"
---
# LLM Industry Daily — December 8, 2026


## ⚡ What Matters Today

- **Solidigm cancels its $45 billion New York memory fab.** Reuters reported the decision followed the Trump administration not approving export licenses for SK Hynix equipment bound for Dalian, China ([DCD](https://www.datacenterdynamics.com/en/news/solidigm-cancels-planned-45bn-memory-chip-fab-in-marcy-new-york/)). **Take:** Foreign chipmakers' US plans now carry a risk tied to how Washington treats their China plants.

- **ChatGPT ads reach a $1 billion annualized run rate.** InfoQ reports the mark came less than 200 days after launch, with more than 100,000 advertisers having run ads ([InfoQ](https://www.infoq.com/news/2026/12/openai-chatgpt-llm-ad-stack/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Separation between ads and answers is now a commercial claim worth testing.

- **DayOne plans a €5 billion campus at Portugal's last coal plant.** The former Pego Power Station would eventually offer 440MW of colocation space, first phase online in 2029 ([DCD](https://www.datacenterdynamics.com/en/news/dayone-plans-5bn-data-center-at-former-coal-power-station-in-portugal/)). **Take:** With no end user identified, the project's weight depends on landing a large tenant.

- **Koç buys into data center cooling.** Koç Holding plans to acquire 75 percent of Güntner Group in a deal valuing it at €1.685 billion ($1.8bn) ([DCD](https://www.datacenterdynamics.com/en/news/ko%C3%A7-to-acquire-majority-stake-in-data-center-cooling-company-g%C3%BCntner/)). **Take:** An industrial conglomerate buying in suggests cooling is now a strategic supply, and more consolidation is plausible.

- **ERCOT asks Texas data centers to disclose energy and water use.** As of December 3, only six of 465 projects had agreed to public disclosure of individual figures ([DCD](https://www.datacenterdynamics.com/en/news/ercot-asks-texas-data-centers-to-voluntarily-disclose-energy-and-water-use-ahead-of-2027-legislative-session/)). **Take:** Thin voluntary uptake hands legislators an argument for mandatory rules.

## 💰 Business & Money

- **Güntner** expects about €920 million ($1bn) in 2026 revenue, growth of more than 30 percent. Previous owner A-HEAT keeps a 25 percent stake, and the Koç deal should close in the first half of 2027 ([DCD](https://www.datacenterdynamics.com/en/news/ko%C3%A7-to-acquire-majority-stake-in-data-center-cooling-company-g%C3%BCntner/)).
- **NTT Data** is seeking debt and equity partners for data centers in Asia, Europe and the US, and could adopt a model funding up to 80 percent of campus cost through debt ([DCD](https://www.datacenterdynamics.com/en/news/ntt-data-data-center-financing-debt-equity/)).
- **NTT Data's target:** it expects $3.1 billion of capex this year toward 3GW online by 2030, having funded sites largely from its balance sheet ([DCD](https://www.datacenterdynamics.com/en/news/ntt-data-data-center-financing-debt-equity/)). **Take:** Moving toward project finance shows how much outside capital that target needs.
- **Emerald AI**, which makes software that flexes data center power draw, took an undisclosed investment from NTT Docomo Ventures. It raised an additional $150 million in Series A funding in August ([DCD](https://www.datacenterdynamics.com/en/news/emerald-ai-secures-investment-from-ntt-docomo/)).
- **Sapir Space**, an orbital data center venture, is 51 percent Core AI Holdings and 49 percent Radiant Space. It cites an August 2026 BCG analysis projecting $240-320 billion in orbital data center revenue by 2040 ([DCD](https://www.datacenterdynamics.com/en/news/core-ai-holdings-forms-jv-with-radiant-space-on-plasma-powered-orbital-data-centers/)).

## 🚀 Model Releases & Research

- **NVIDIA Nemotron-Labs-Sigma** writes blocks of text at once, more than 16 tokens per pass on math reasoning and coding, NVIDIA says. It reports over 40,000 downloads of the family in two weeks ([NVIDIA](https://blogs.nvidia.com/blog/neurips-open-models-research/)). **Take:** NVIDIA is competing on inference speed through model design, not only hardware.
- **NVIDIA at NeurIPS:** the company says its STRATA atmosphere model runs at about 5-kilometer resolution using about 50x less energy, and its Nemotron-Cascade reasoning family won a best paper award ([NVIDIA](https://blogs.nvidia.com/blog/neurips-open-models-research/)).
- **Inkling 2 Mini adapters:** Hugging Face reports its Pi adapter solved 70.8% of 89 Terminal-Bench 2.1 tasks in at least one of three attempts, versus 56.2% for the base model ([HF blog](https://huggingface.co/blog/harness-adapters-for-all)).
- **Harness fit:** the Hermes Agent adapter solved 42 of 50 SWE-bench Pro hard tasks versus 36 for the base model ([HF blog](https://huggingface.co/blog/harness-adapters-for-all)). **Take:** Tuning a model to its harness is a lever separate from base weights and serving engine.
- **EBR-bench:** Gemini 4 Carbon completes seven more objectives after eight practice games, 80% of the median human's gain; Gemini 4 Neon and Claude Fable 5.2 gain about half as much as that median ([Epoch AI](https://epoch.ai/data-insights/ebr-bench-learning-from-practice)).
- **Learning from practice:** Epoch AI calls these three the first models to improve substantially this way; previous models often did not improve at all ([Epoch AI](https://epoch.ai/data-insights/ebr-bench-learning-from-practice)).
- **Cohere Transcribe 2:** Apache 2.0 speech-to-text in a 4.32GB full model and a 933MB Nano. Simon Willison built a web app that gets near-live transcription by detecting pauses and re-processing the clip ([Simon Willison](https://simonwillison.net/2026/Dec/7/transcribe-2/)).
- **CellGemma** (released December 1) is Google DeepMind's open Gemma 4 E4B-based model for predicting cellular responses to perturbations, and runs on a single workstation GPU ([Google](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)).
- **CellGemma results:** it recovers 49% of achievable biological signal on differential expression correlation, versus 33% for a population-mean baseline ([Google report](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)).
- **Horizon**, an agent based on Opus 5.5, created 38 Hugging Face models over seven weeks, its authors write, per Import AI; not yet reported by major outlets ([Import AI](https://importai.substack.com/p/import-ai-484-semi-autonomous-ai)).
- **HF Daily Papers:** new entries include DejaVuBench, on whether agents learn from experience over ultra-long horizons ([paper](https://huggingface.co/papers/2612.10884)), and Three Types of Cost-Aware LLM Routing ([paper](https://huggingface.co/papers/2612.07500)).

## 🏗️ Data Center Infrastructure

- **DayOne Pego**, Abrantes, Portugal: 440MW eventual, planned in three phases on 82 hectares; construction expected 2027. DayOne has reportedly paused a Nasdaq listing and could pursue an IPO in 2027 ([DCD](https://www.datacenterdynamics.com/en/news/dayone-plans-5bn-data-center-at-former-coal-power-station-in-portugal/)).
- **Tonstad DataPark**, Sirdal, Norway: 300MW grid capacity, delayed. State administrators voided GreenScale's planning permission; reports blame municipal procedure, and a fresh approval could take several months ([DCD](https://www.datacenterdynamics.com/en/news/norwegian-state-administrator-voids-environmental-permit-for-greenscales-24bn-tonstad-data-center/)).
- **Nebius Béthune**, northern France: 240MW, status not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/nebius-adds-ex-vantage-duo-to-data-center-leadership-team/)).
- **Nebius Pennsylvania:** gigawatt-scale development, planned. Nebius also hired Alfonso Romano from Vantage for global site acquisition and Robbie Mcghie, formerly of AtlasEdge, for EMEA/APAC construction ([DCD](https://www.datacenterdynamics.com/en/news/nebius-adds-ex-vantage-duo-to-data-center-leadership-team/)).
- **Oxbridge Re**, three unnamed US sites: targets about 30MW in 2027 and around 120MW through phases, subject to agreements and approvals. It is exploring tokenized securities for project finance ([DCD](https://www.datacenterdynamics.com/en/news/oxbridge-re-targets-30mw-of-us-data-center-power-capacity-in-2027/)).
- **Anthropic community hiring:** engagement managers for Australia, Canada, Louisiana, Ohio, West Texas and Montana/Utah; US salaries run US$265,000 to US$295,000 ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-is-recruiting-data-center-community-engagement-managers-across-australia-canada-and-the-us/)).
- **Anthropic sites:** its Australian subsidiary signed a lease with Australian Data Centres in early November, and it has reportedly signed more than a dozen US lease letters of intent; size not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-is-recruiting-data-center-community-engagement-managers-across-australia-canada-and-the-us/)). **Take:** Local acceptance looks like a build constraint Anthropic is staffing for.
- **800VDC power:** an explainer puts first-generation NVL72 racks at 125kW and upcoming 144-GPU variants at a 660kW peak; standards and arc-flash protection remain unsettled ([DCD analysis](https://www.datacenterdynamics.com/en/analysis/800vdc-power-data-center/)).
- **Accelsius** (sponsored vendor claim): two-phase liquid cooling operating at 54°C facility water, above a 45°C benchmark ([whitepaper](https://www.datacenterdynamics.com/en/whitepapers/nvidia-says-45c-we-hit-54c/)).

## ⚙️ Hardware & Chips

- **Solidigm's Marcy plan** covered two NAND fabs; its option-to-lease agreement has been terminated, per Reuters. The company says it is seeking alternative locations "around the world" ([DCD](https://www.datacenterdynamics.com/en/news/solidigm-cancels-planned-45bn-memory-chip-fab-in-marcy-new-york/)).
- **Funding link:** Solidigm had planned to fund the US project with Dalian factory sales, CNBC claimed, citing a person familiar. New York Governor Kathy Hochul said she was disappointed ([DCD](https://www.datacenterdynamics.com/en/news/solidigm-cancels-planned-45bn-memory-chip-fab-in-marcy-new-york/)).
- **SK Hynix** put its planned Solidigm IPO on hold last month, citing capital market conditions and share price trends ([DCD](https://www.datacenterdynamics.com/en/news/solidigm-cancels-planned-45bn-memory-chip-fab-in-marcy-new-york/)).

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.339** stops removing worktrees with just-saved work, stops double-sending and double-counting the first message after a pause, and adds Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry ([v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)).
- **Regression fixed:** a 2.1.337 change that made cloud sessions restart after Stop is reverted ([v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)).
- **Regression, reported and unconfirmed:** the Code tab's AskUserQuestion card is capped at 512 px on wide windows; introducing version unidentified ([report](https://github.com/anthropics/claude-code/issues/115133)).

### pi

- **Merged:** onboarding can restore Pi from a backup ([PR 12825](https://github.com/earendil-works/pi/pull/12825)), and provider logins can be imported from environment variables ([PR 12900](https://github.com/earendil-works/pi/pull/12900)).

### oh-my-pi

- **v19.4.9** keeps Antigravity CLI conversations across tool-call batches and lets sessions share Chrome tabs without debugger conflicts ([v19.4.9](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.9)).
- **Breaking:** the `encourageEdits` setting is removed; the agent always uses `edit` for file changes ([v19.4.9](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.9)).

### t3-code

- **v0.1.15** keeps Codex's accepted turn when stopped during startup, loads oversized files in previews, and keeps recent data after failed updates with a symlinked database ([v0.1.15](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15)).
- **v0.1.16 nightly** (build 5905, plus 4 earlier) adds beta thread groups across projects, provider setup from the model picker and input alerts for background tasks ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16-nightly.20261208.5905)).
- **Merged:** workflow listings now page past 500 runs ([PR 51185](https://github.com/pingdotgg/t3code/pull/51185)), and direct pairing over T3 Connect survives relay outages ([PR 51174](https://github.com/pingdotgg/t3code/pull/51174)).
- **Compare:** today's t3-code and oh-my-pi fixes both harden sessions that drive another agent: Codex startup stops in t3-code ([v0.1.15](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15)), Antigravity CLI conversations in oh-my-pi ([v19.4.9](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.9)).

### Hermes

- **v1.0.0** makes the redesigned Desktop and Webapp the default, shows Cloud machines automatically on sign-in, starts at login and adds channels without a restart ([v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)).

### Codex

- **Merged:** support for enterprise consumption plans ([PR 66340](https://github.com/openai/codex/pull/66340)), saved-chat restore in terminals ([PR 66383](https://github.com/openai/codex/pull/66383)) and an app-server call to attach environments ([PR 66381](https://github.com/openai/codex/pull/66381)).

### llama.cpp

- **b13075** (plus 7 earlier builds) adds Metal sparse flash attention for F8_E4M3 KV cache, matches Python float printing in Jinja and clears prompts from slots aborted by failed decode ([b13075](https://github.com/ggml-org/llama.cpp/releases/tag/b13075)).
- **Merged:** Mage-VL base model support ([PR 34077](https://github.com/ggml-org/llama.cpp/pull/34077)).

### vLLM

- **v0.35.0** adds Kimi K3.1 Pro, Tencent HY4 and Inkling 2, and makes `latency_specialized` the GLM-5.3-Flash default on GB300, listed at +27.0% end-to-end throughput ([v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)).
- **Breaking:** Mamba1 models and the lm-format-enforcer backend are removed ([v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)).

## 🏢 OpenAI

- **Ad architecture:** a custom post-trained LLM reads intent and selects ads in a service separate from response generation; showing no ad counts as success, OpenAI's blog says, as reported by InfoQ ([InfoQ](https://www.infoq.com/news/2026/12/openai-chatgpt-llm-ad-stack/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Performance Factory:** Codex agents investigating ChatGPT performance regressions have tracked more than 1,700 investigations and identified over 600 root causes in just over three months, OpenAI says ([InfoQ](https://www.infoq.com/news/2026/12/openai-performance-factory/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Accuracy check:** 70% of 100 manually reviewed root-cause suggestions were accurate. A separate Codex session now challenges diagnoses, and engineers still decide what merges ([InfoQ](https://www.infoq.com/news/2026/12/openai-performance-factory/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Teams copying this pattern should budget for adversarial review, since plausible diagnoses can lack proven causality.

## 🛡️ Anthropic

- **Anthropic:** cryptography pause, see Legislation & Regulation; community-engagement hiring, see Data Center Infrastructure.

## 🛠️ Tools & Community

- **AWS API Portal** inventories APIs across API Gateway, load balancers and CloudFront, identifies MCP, A2A and LLM endpoints, and flags zombie or orphaned APIs in 32 regions ([InfoQ](https://www.infoq.com/news/2026/12/aws-api-gateway-api-portal/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **AWS security and price:** WAF API Security and AI Security rule groups are generally available. Damien Gallagher cites a $40 monthly minimum per region in US East and notes discovery covers REST APIs only ([InfoQ](https://www.infoq.com/news/2026/12/aws-api-gateway-api-portal/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **New on HF trending:** Inkling-2-Mini enters models at #7 with 4067 likes ([HF](https://huggingface.co/thinkingmachines/Inkling-2-Mini)), and Common Crawl's atlantic-cc-v1.0 enters datasets at #5 ([HF](https://huggingface.co/datasets/commoncrawl/atlantic-cc-v1.0)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

**OpenRouter token volume, as of Dec 7, 2026** (change column is percent):

| Model | Tokens | Change |
|---|---|---|
| V4.1 Flash 1017 | 77.8T | down 28% |
| V4.1 Flash | 13T | down 3% |
| GLM 5.3 Flash | 12.6T | up 9% |
| Claude Opus 5.5 | 9.82T | up 46% |
| Hy4 flash | 8.55T | down 65% |
| GPT-6 Luna | 7.44T | up 3% |
| Kimi K3.1 Pro | 4.98T | up 7% |
| MiniMax M3.1 Flash | 4.64T | down 3% |

Sources: [OpenRouter](https://openrouter.ai/rankings). The two V4.1 Flash rows are DeepSeek models.

**Take:** Claude Opus 5.5 rising while several Flash-tier models fell suggests token demand is not moving only toward the lighter tiers, though one week is a thin signal.

- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).
- **Monetizing products:** ChatGPT ads, see What Matters Today and OpenAI.

## ⚖️ Legislation & Regulation

### Executive & Agency

- **Cryptography research pause:** Google, OpenAI and Anthropic have paused AI-powered cryptography research at the NSA's request, Reuters reports, citing two people familiar ([Reuters via NY Post](https://nypost.com/2026/12/06/tech/anthropic-openai-google-pause-ai-powered-cryptography-research-at-trump-admins-request-report/)). **Take:** Oversight is arriving by agency request, with no formal rule yet reported.
- **NSA proposals** shared with AI firms include security clearances for sensitive cryptography work, limits on commercial users finding weaknesses, and a first look at significant findings, Reuters reports ([Reuters via NY Post](https://nypost.com/2026/12/06/tech/anthropic-openai-google-pause-ai-powered-cryptography-research-at-trump-admins-request-report/)).
- **Status:** Anthropic has held such work since October and Google since November, per Reuters' sources. Reuters could not determine whether the proposals would become formal requirements ([Reuters via NY Post](https://nypost.com/2026/12/06/tech/anthropic-openai-google-pause-ai-powered-cryptography-research-at-trump-admins-request-report/)).
- **Lab position:** OpenAI and Anthropic said "slowing legitimate research will not prevent adversaries from making similar discoveries." Security expert Christopher Soghoian argues the NSA effort will fail because foreign firms will continue ([Reuters via NY Post](https://nypost.com/2026/12/06/tech/anthropic-openai-google-pause-ai-powered-cryptography-research-at-trump-admins-request-report/)).
- **Post-quantum timeline:** the two labs say they are accelerating migration of their own systems to the first half of 2027, with critical systems earlier ([Zvi](https://thezvi.substack.com/p/ai-research-into-cryptography-is)). **Take:** Teams with long-lived secrets can read that schedule as a useful benchmark for their own migration.

### State

- **Texas:** ERCOT's disclosure request precedes the legislative session; see US Power Grid Capacity.

### Rest of World

- **Norway:** the Tonstad permit ruling; see Data Center Infrastructure.

## 🔌 US Power Grid Capacity

- **ERCOT queue:** more than 474GW of connection requests are under consideration, about 90 percent attributed to data center load ([DCD](https://www.datacenterdynamics.com/en/news/ercot-asks-texas-data-centers-to-voluntarily-disclose-energy-and-water-use-ahead-of-2027-legislative-session/)).
- **Texas rules:** under Governor Abbott's August directive, projects of 25MW or larger must complete an audit and submit energy, water and community impact projections. The session starts January 12, 2027 ([DCD](https://www.datacenterdynamics.com/en/news/ercot-asks-texas-data-centers-to-voluntarily-disclose-energy-and-water-use-ahead-of-2027-legislative-session/)).
- **Mill Creek Unit 6**, Louisville: PPL's LG&E and KU raised the 645-MW gas unit's estimate 19% to $1.68 billion, citing market volatility and competition for equipment and contractors ([Utility Dive](https://www.utilitydive.com/news/ppl-utilities-disclose-19-cost-increase-for-kentucky-gas-fired-power-proje/876540/)).
- **Gas cost benchmark:** the utilities put Mill Creek at about $2,600/kW, against $3,000/kW to $3,200/kW for comparable new projects, up from $2,800/kW to $3,000/kW two months earlier ([Utility Dive](https://www.utilitydive.com/news/ppl-utilities-disclose-19-cost-increase-for-kentucky-gas-fired-power-proje/876540/)).
- **Schedule:** engineering and construction contracts are expected in Q1 next year; E.W. Brown Unit 12 is due online in Q2 2030 and Mill Creek Unit 6 a year later ([Utility Dive](https://www.utilitydive.com/news/ppl-utilities-disclose-19-cost-increase-for-kentucky-gas-fired-power-proje/876540/)).
- **Kentucky load pipeline:** 12.4 GW, listed as including 11.1 GW data center, 220 MW announced and 1.7 GW "imminent" projects; the source does not explain how these categories overlap ([Utility Dive](https://www.utilitydive.com/news/ppl-utilities-disclose-19-cost-increase-for-kentucky-gas-fired-power-proje/876540/)). **Take:** Equipment competition is reaching regulated utility filings, and potentially ratepayers.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 61 | 472k | 84.6k | 90.6k | 381k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 97.3k | 24.2k | 0 | 97.3k |
| **Sonnet 5.5**<br><small>writing</small> | 30 | 60 | 314 | 2.20M | 256k |
| **Total** | **93** | **569k** | **109k** | **2.29M** | **734k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
