---
layout: issue
title: "LLM Industry Daily — December 1, 2026"
date: 2026-12-01 08:00:00 -0500
teaser: "OpenAI chief scientist proposes shared AI capability limits tied to perplexity and publishes internal pretraining numbers"
---
# LLM Industry Daily — December 1, 2026


## ⚡ What Matters Today

- **OpenAI proposes shared capability limits tied to perplexity.** Chief Scientist Jakub Pachocki proposes common limits, based on perplexity and other measurements, that developers would not cross until a concrete monitoring milestone is met; OpenAI is publishing its internal pretraining numbers and says it paused training of its most capable models in September ([OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future), [Latin Times](https://www.latintimes.com/openai-chief-scientist-shared-ai-perplexity-limits-601841), [Fast Company](https://fastcompanyme.com/technology/openai-published-its-ai-progress-meter-to-encourage-a-slowdown-it-wont-work/), [Daily Star](https://www.thedailystar.net/news/technology/news/openais-chief-scientist-urges-industry-wide-ai-limits-4331036)).
  **Take:** A published metric gives rivals and regulators a common yardstick but only works if other labs report on the same held-out set; nobody has committed to that yet.
- **TVA connects Colossus 2 in Memphis to its grid.** TVA said on X that the site is connected, with large-scale battery storage on site; Elon Musk says it "will provide almost a gigawatt of additional power" for the more than 1.2GW data center, and TVA did not confirm the figure ([DCD](https://www.datacenterdynamics.com/en/news/tennessee-valley-authority-connects-spacexsis-12gw-colossus-2-data-center-to-its-grid/)).
  **Take:** Until TVA states numbers, operational capacity rests on Musk's word, though grid supply could ease reliance on the gas turbines targeted in a February notice of intent to sue.
- **House bill would give FERC rate authority over 50MW+ loads.** Rep. Greg Landsman (Ohio) introduced the No Harm Data Centers Act, H.R. 8033: FERC would approve retail rates for utilities with peak demand above 50MW, and data centers would bear full transmission, distribution and generation costs, with civil penalties up to $10 million per day ([DCD](https://www.datacenterdynamics.com/en/news/us-representatives-introduce-bill-to-give-federal-regulators-data-center-rate-class-authority/)).
  **Take:** Introduced only, but it would cut into state commissions' power and makes cost allocation a federal issue.
- **Core Scientific closes $1.125bn bridge facility.** The delayed-draw credit agreement had an initial $925 million draw on November 23 (part of the facility, not additional money); proceeds can fund equipment, power deposits and real estate, and CEO Adam Sullivan says project bonds are still expected in early 2027 ([DCD](https://www.datacenterdynamics.com/en/news/core-scientific-closes-1-billion-credit-agreement/)).
  **Take:** Drawing most of the facility at once signals heavy near-term spending; refinancing depends on 2027 bond markets staying open to ex-miners.
- **Ai2 releases Olmicro, five fully open hybrid models.** Ai2 says Olmicro 2.7B averages 56.5 on OlmoBaseEval versus SmolLM3 3B's 56.7, on 5.27 trillion versus 11.2 trillion training tokens, using 80% Gated DeltaNet layers ([Hugging Face](https://huggingface.co/blog/allenai/olmicro)). **Take:** Reproducible open hybrids give researchers a long-context baseline for small devices; llama.cpp's gated delta net work this week ([b12887](https://github.com/ggml-org/llama.cpp/releases/tag/b12887)) shows runtimes following.

## 💰 Business & Money

- **Microchip** plans to spin out its Data Center Solutions unit as PMC Solutions Inc., led by CEO Brian McCarson, starting operations April 1, 2027, with an IPO in 12-18 months and 80 percent retained. It guides December-quarter net sales "down one percent, which would result in Quarter-over-Quarter growth of one percent" ([DCD](https://www.datacenterdynamics.com/en/news/microchip-technology-to-spin-out-data-center-unit-into-standalone-company-dubbed-pmcs/)).
  **Take:** A separate listing lets investors price data center silicon on AI demand rather than inside a diversified chipmaker.
- **Nuvacore**, founded in March 2026 by former Apple and Nuvia executives, raised more than $200 million in a Series A at a $2.2 billion valuation, led by Coatue with Arm. CEO Gerard Williams told TechCrunch, per DCD, it is "very early in the chip design phase" ([DCD](https://www.datacenterdynamics.com/en/news/ai-chip-startup-nuvacore-raises-200m-to-develop-energy-efficient-cpu/)).
- **NVIDIA** says it plans up to $500 billion of US advanced computing infrastructure with partners; components are not given, and the post mostly restates plans and job counts (vendor) ([NVIDIA](https://blogs.nvidia.com/blog/america-industrial-expansion-chip-production-jobs-local-suppliers/)).
- **Granite** received a €1.5 million ($1.6m) growth loan from Denmark's EIFO for sovereign AI infrastructure; Granite claims more than 750 independent nodes across 40 countries ([DCD](https://www.datacenterdynamics.com/en/news/granite-attracts-16-million-backing-from-danish-sovereign-investment-fund/)).
- Core Scientific: see What Matters Today.

## 🚀 Model Releases & Research

- **IBM** released Granite Docling V2 2B and 500M, Apache 2.0 document-conversion vision-language models. IBM says 2B has the highest accuracy across ten benchmarks, and 500M runs at 18.49 pages per second on one H100 ([Hugging Face](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)).
- **NVIDIA AutoFA** is an open-source failure-analysis toolkit. NVIDIA says it scored 0.91 versus 0.61 on BabyVision and that a GLM-5.3 coding agent deleted its own test on DeepSWE (vendor) ([Hugging Face](https://huggingface.co/blog/nvidia/autofa)).
- **NVIDIA CodonFM** is an open model via BioNeMo; NVIDIA says Ansa Biotechnologies' validated designs produced 2-4x as much protein as natural counterparts, and Danaher is developing a workflow in which Anthropic's Claude agent directs a Leica Microsystems microscope (vendor) ([NVIDIA](https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/)).
- **MAI-2 Base:** Mustafa Suleyman posted on X that it scores 0.819 log-perplexity on OpenAI's held-out set, near GPT-5.6 Sol base, per Zvi; not yet reported by major outlets ([Zvi](https://thezvi.substack.com/p/openai-shares-perplexity-as-measure)). **Take:** If the figure holds, it is the first cross-lab use of OpenAI's proposed yardstick.
- **WorldLeague**, a 60-task robot-simulation benchmark reportedly from the National University of Singapore: Claude Fable 5.2 21.67%, GPT-6.1-Sol 15%, GPT-6-Astra 13.33%, per Import AI 483; not yet reported by major outlets ([Import AI](https://importai.substack.com/p/import-ai-483-googles-self-healing)).
- **HF Daily Papers:** GuaVAE (21 upvotes) on guidance-aligned VAE training ([paper](https://huggingface.co/papers/2611.41506)); Harness^2 (9 upvotes) on VLM-built robotic harnesses ([paper](https://huggingface.co/papers/2611.41846)).
- Olmicro: see What Matters Today.

## 🏗️ Data Center Infrastructure

- **SpaceX Starbase data center**, Cameron County, Texas (update): up to 4.3GW of Bloom solid oxide fuel cells, per Bloomberg as reported by DCD; TCEQ air permit application filed November 13, and the county commission rejected its tax break ([DCD](https://www.datacenterdynamics.com/en/news/spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report/)). **Take:** Starbase is a test of fully off-grid AI power, with the TCEQ permit as the gating item.
- **OMX Lunda Stockholm**, Sweden: nLighten buys it from Verizon, terms not shared, entering its eighth country; capacity not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/nlighten-acquires-verizon-data-center-in-stockholm-sweden/)).
- **CyrusOne CHI5**, Lombard, Illinois: 5MW operating facility sold, buyer and terms undisclosed ([DCD](https://www.datacenterdynamics.com/en/news/cyrusone-sells-data-center-outside-chicago-illinois/)).
- **Latos Kingmoor Park**, near Carlisle, Cumbria, UK: £120 million ($156 million) initial spend, first phase targeted for 2028; IT capacity not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/latos-proposes-120m-ai-data-center-in-cumbria-uk/)).
- **Colosseum 2.0**: Northeastern University and NVIDIA plan an AI-native 6G testbed with GB300 NVL72 clusters; location and size not specified in source (vendor) ([NVIDIA](https://blogs.nvidia.com/blog/wireless-networks-physical-ai/)).
- **Power economics:** AFRY's Carlos Pérez Linkenheil says a standalone two-hour battery in Europe can earn €100,000 to €300,000 per MW a year (sponsored) ([DCD](https://www.datacenterdynamics.com/en/marketwatch/the-business-case-for-batteries/)).
- **Grid queue and sustainability:** Dell's Tim Loake cites Ofgem's 80GW of data center projects in Britain's 125GW demand queue, as of July 2026 (opinion) ([DCD](https://www.datacenterdynamics.com/en/opinions/from-servers-to-racks-how-agentic-ai-is-reshaping-data-centers/)). A June 2026 Currie & Brown survey says 48 percent of data center respondents raised sustainability investment (sponsored) ([DCD](https://www.datacenterdynamics.com/en/product-news/data-centers-turn-to-sustainability-to-unlock-faster-delivery/)). **Take:** Starbase's fuel cells, Memphis's grid-plus-batteries and AFRY's battery pitch are three routes to firm power.
- Colossus 2: see What Matters Today. Core Scientific, Granite, Microchip: see Business & Money. No Harm Data Centers Act: see Legislation & Regulation.

## ⚙️ Hardware & Chips

- **Groq 3 LPX:** NVIDIA says it delivers up to 5x higher accuracy and nearly 14x faster quantum error-correction decoding, cutting required physical qubits by more than 20% (vendor) ([NVIDIA](https://blogs.nvidia.com/blog/us-quantum-groq-3-lpx-error-correction/)).
- **UK Semiconductor Centre:** CEO Andy McLean says headcount will grow from seven to between 15 and 20; the £1.1 billion ($1.5bn) AI Hardware Plan includes £150 million ($204m) to buy novel chips from startups and British firms ([DCD](https://www.datacenterdynamics.com/en/analysis/cool-britannia-chatting-chips-with-uk-semiconductor-centre-ceo-andy-mclean/)).
- **GMKtec EVO-X5 Pro:** ServeTheHome reviews the first Gorgon Halo mini-PC, with Ryzen AI Max+ PRO 495, 192GB LPDDR5X and two 10Gbps Ethernet ports ([ServeTheHome](https://www.servethehome.com/gmktec-evo-x5-pro-review-192gb-amd-gorgon-halo-arrives-with-10gbe/)).

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.333** adds REVIEW.md support in `/code-review`, a way to stop one running workflow agent while others continue, and an env flag to avoid overlapping slow PowerShell parser retries ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)).
- **Regression:** an uncleaned Windows `%TEMP%\claude` scratchpad reportedly hangs logon about 20 minutes; introducing version not stated, unconfirmed ([issue](https://github.com/anthropics/claude-code/issues/113268)).

### oh-my-pi

- **v19.4.0** stops rebuilding the Anthropic prompt cache after pauses over 4.5 minutes, retries transient network errors during compaction, and fails insufficient-credit requests over to another account or model ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.0)).
- **Regressions**, reported and unconfirmed, since 19.4.0: Hangul text not following the caret in Ask "Other" ([issue](https://github.com/can1357/oh-my-pi/issues/21256)); stats dashboard missing the aiu_nano column ([issue](https://github.com/can1357/oh-my-pi/issues/21276)). Since the v19 TUI rebuild: Ask form explanations truncated ([issue](https://github.com/can1357/oh-my-pi/issues/21231)).

### t3-code

- **v0.1.14-nightly.20261201.5550** (and 4 earlier builds), an update to earlier thread-move work: MCP servers such as Gmail, Drive and Calendar via your own client credentials, thread moves that continue if you disconnect, and Preview captures attached to chat ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261201.5550)).

### Hermes

- **canary.20261201T024413Z-v0.23.5** (and 2 earlier builds) adds opt-in Matrix catch-up for messages sent during gateway downtime, stops plugin tools enabling core toolsets, and has Kanban re-read max_spawn live ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5)).

### llama.cpp

- **Gated delta net:** b12893 picks a 1-pass or 2-pass WebGPU replay by platform limit ([b12893](https://github.com/ggml-org/llama.cpp/releases/tag/b12893)); b12887 adds SYCL GDN replay and pinned-memory tensor reads ([b12887](https://github.com/ggml-org/llama.cpp/releases/tag/b12887)).
- **Vulkan:** b12897 uses split-K flash attention for large GQA batches ([b12897](https://github.com/ggml-org/llama.cpp/releases/tag/b12897)); b12868 speeds CONV_2D/3D, up to 2.7x on some layers on an RTX 5090 ([b12868](https://github.com/ggml-org/llama.cpp/releases/tag/b12868)); b12894 fixes large ROLL shifts ([b12894](https://github.com/ggml-org/llama.cpp/releases/tag/b12894)).
- **Models and backends:** b12898 adds Apertus v1.5 text support with chat template and tool-call parsing ([b12898](https://github.com/ggml-org/llama.cpp/releases/tag/b12898)); b12870 adds Hexagon FWHT-32 rotation, F8_E4M3 and rms_norm fusion ([b12870](https://github.com/ggml-org/llama.cpp/releases/tag/b12870)).
- **Take:** WebGPU ([b12893](https://github.com/ggml-org/llama.cpp/releases/tag/b12893)) and SYCL ([b12887](https://github.com/ggml-org/llama.cpp/releases/tag/b12887)) GDN work shows hybrid-architecture support spreading across backends.

### vLLM

- **No release.** A Rust frontend change merged: render accepts mm_payload metadata and generate accepts metadata-only multimodal features ([commit](https://github.com/vllm-project/vllm/commit/4ea24b5122c0a4b70e3f4ff5e9f970c6867fda27)).
- **Regression**, reported and unconfirmed, since v0.34.0: FP16 Qwen3.5/Qwen3.6 GDN models fail on CPU ([issue](https://github.com/vllm-project/vllm/issues/71030)). **Take:** vLLM and llama.cpp ([b12887](https://github.com/ggml-org/llama.cpp/releases/tag/b12887)) are converging on the same GDN hybrid family, with vLLM's CPU path lagging.

## 🛠️ Tools & Community

- **Hugging Face harness adapters:** Hugging Face says Qwen3.8-27B scores 39% on Terminal-Bench 2.1 under Pi at about 2.9K tokens per task, while a LoRA trained inside that harness reaches 55% at 1.5K tokens. Pi creator Mario Zechner says the remaining gap is auto-compaction ([InfoQ](https://www.infoq.com/news/2026/12/huggingface-harness-adapters/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Tuning a model to one agent harness is becoming its own optimization layer.
- **GeoNeMo** is NVIDIA's open toolkit for geospatial agents and satellite-data models; NVIDIA says Esri is co-engineering with it (vendor) ([NVIDIA](https://blogs.nvidia.com/blog/geonemo-open-toolkit/)).
- **HF trending models:** Baidu's Unlimited-SVG entered at #5 with 452 likes; Inkling-2-Mini remains #1 with 7028 likes ([Hugging Face](https://huggingface.co/baidu/Unlimited-SVG), [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of Nov 30, 2026:** DeepSeek V4.1 Flash 1017 leads with 107T tokens, unchanged; Hy4 flash is new at #2 with 24.5T; GLM 5.3 Flash is #4 with 11.6T; GPT-6 Luna #5 with 7.25T; Claude Opus 5.5 #6 with 6.75T ([OpenRouter](https://openrouter.ai/rankings)).
- **Hugging Face fall report:** according to OpenRouter as cited by Hugging Face, DeepSeek and GLM's latest releases together reach one fifth of requests ([Hugging Face](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)).
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).
- **Enterprise adoption:** DoorDash's Decoupled Search Grounding gateway cut search-provider costs from $7.90 to $0.11 per 1,000 retail queries at 93.90% accuracy versus 93.40% for native Google grounding, excluding inference costs ([InfoQ](https://www.infoq.com/news/2026/11/doordash-decoupled-search/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Platform activity:** Hugging Face says agent-tagged clients made about one in seven new Hub repositories in September, and Qwen3.8-27B passed 18,000 likes within three months (company metrics) ([Hugging Face](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)).

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **No Harm Data Centers Act (H.R. 8033)**, introduced by Rep. Greg Landsman: also directs the EPA to seek a National Academies assessment of data center environmental and public health effects; not passed ([DCD](https://www.datacenterdynamics.com/en/news/us-representatives-introduce-bill-to-give-federal-regulators-data-center-rate-class-authority/)). Details: see What Matters Today.

### State

- **Virginia SCC, Dominion-NextEra merger:** the companies accept 50 of 57 staff conditions but reject a majority-independent board, proposing five members with two independent versus staff's seven with four; the SCC decision is due Jan. 11 ([Utility Dive](https://www.utilitydive.com/news/dominion-nextera-make-final-pitch-merger-virginia-scc/875885/)). **Take:** The board fight decides how much local control Virginia keeps over the utility serving its data center load.

## 🔌 US Power Grid Capacity

- **Colossus 2, Memphis:** DCD says the new power is expected to support two additional buildings, lifting capacity to 1.7GW. Musk claims the Memphis-area cluster offers more than 1GW of IT capacity; how much is operational is unclear ([DCD](https://www.datacenterdynamics.com/en/news/tennessee-valley-authority-connects-spacexsis-12gw-colossus-2-data-center-to-its-grid/)).
- **Starbase, Texas:** up to 4.3GW of on-site fuel cells awaiting a TCEQ permit; see Data Center Infrastructure.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 70 | 490k | 99.2k | 115k | 375k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 107k | 27.3k | 0 | 107k |
| **Sonnet 5.5**<br><small>writing</small> | 24 | 48 | 171 | 1.62M | 101k |
| **Total** | **96** | **596k** | **127k** | **1.74M** | **583k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
