---
layout: issue
title: "LLM Industry Daily — December 4, 2026"
date: 2026-12-04 08:00:00 -0500
teaser: "House sends BAAJA permitting overhaul to Trump, shifting transmission costs onto data centers"
---
# LLM Industry Daily — December 4, 2026


## ⚡ What Matters Today

- **House sends BAAJA permitting overhaul to Trump.** The House passed the Bipartisan American Affordability and Jobs Act 249-176, requiring FERC to make eligible computational load customers pay transmission costs ([Utility Dive](https://www.utilitydive.com/news/permitting-bill-heads-to-trumps-desk-as-democrats-eye-additional-reforms/876143/)). **Take:** Builders get faster approvals, but data centers lose room to spread grid-upgrade costs, making FERC's rewrite the next fight.
- **AirTrunk plans ~$20bn, ~900MW in Japan.** The plan is ~$20 billion total, comprising: Osaka ~$4bn, Greater Tokyo ~$10bn, regional first phase ~$6bn; capacity ~900MW, comprising 130MW+, 360MW+ and 400MW ([DCD](https://www.datacenterdynamics.com/en/news/airtrunk-to-invest-20bn-adding-900mw-of-data-center-capacity-in-japan/)). **Take:** Nothing comes online before 2029; the regional phase bets Japan's GX regions can deliver power at scale.
- **Sweden freezes 50MW+ grid connections to mid-2027.** Svenska kraftnät paused preliminary approvals, final connection decisions and major agreement changes for loads of 50MW or more through June 30, 2027 ([DCD](https://www.datacenterdynamics.com/en/news/swedens-grid-operator-pauses-large-load-connection-decisions-as-data-center-demand-surges/)). **Take:** It is also studying whether large loads must fund new generation, the same cost-shift logic BAAJA applies to transmission.
- **Eight tech firms back US post-quantum guidance.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement strongly supporting US government guidance to move to NIST post-quantum algorithms; the government issued a separate release ([OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/)). **Take:** AI labs are now visibly shaping cryptographic policy, shortening the runway for anyone on legacy crypto.
- **Qwen4-35B-A3B ships under Apache-2.0.** Alibaba Qwen's natively multimodal MoE has ~56B total, comprising ~35B main and ~20.5B PLE parameters, with ~3.8B active per token and a 1M-token context ([Hugging Face](https://huggingface.co/blog/qwen4)). **Take:** Day-0 llama.cpp and MLX support means a long-context multimodal model runs locally from release day.

Threads: large loads are being made to pay for, or wait on, the grid they need, in Washington and Stockholm alike.

## 💰 Business & Money

- **Panthalassa** raised $250m for wave-powered floating inference craft; per a Wall Street Journal report cited by DCD, the round values it at $1.95bn, backed by Gigascale Capital and Lowercarbon Capital. Relation to the $140m previously raised is not specified ([DCD](https://www.datacenterdynamics.com/en/news/panthalassa-raises-250m-to-fund-wave-powered-floating-data-centers/)). **Take:** Ocean 3 generates 30kW; the valuation is priced on commercial Ocean 4 (200kW, targeted next year) working.
- **Krafton** launched AI data center subsidiary Krafton Grid, planning 250 billion won ($189.2m) for AI infrastructure and, separately, 277 billion won ($209.7m) for GPU clusters with NHN Cloud and Elice Group, closing by July 2027 ([DCD](https://www.datacenterdynamics.com/en/news/korean-game-publisher-behind-pubg-and-subnautica-targets-ai-data-center-development/)).
- **UK National Cloud Infrastructure Programme** will pool around £1bn of annual public-sector cloud spend, first stage from late 2027. According to BidSkim analysis, AWS took 75% of money spent across the four major providers, January 2022–October 2026 ([DCD](https://www.datacenterdynamics.com/en/news/uk-govt-launches-1bn-public-sector-cloud-spend-program/)). **Take:** Pooled buying is rivals' best opening against AWS incumbency.
- **Teraco:** Berkshire Partners was the seller of the remaining Teraco stake Digital Realty bought earlier this year. Teraco's 191MW at full build comprises Isando 70MW, Bredell 64MW, Cape Town 55MW, Durban 2MW ([DCD](https://www.datacenterdynamics.com/en/news/berkshire-partners-sells-its-stake-in-south-african-operator-teraco-to-digital-realty/)).
- **Tesla** filed an 8-K under Item 5.07 (shareholder vote); results not specified in source ([SEC](https://www.sec.gov/Archives/edgar/data/1318605/000162828026077324/tsla-20261203.htm)).

## 🚀 Model Releases & Research

- **Qwen4-35B-A3B** detail: 256 routed experts, Gated DeltaNet plus Qwen Sparse Attention layers in a repeated four-layer pattern, text/image/video input; Hugging Face cites day-0 support in transformers, llama.cpp, vLLM, SGLang and MLX ([Hugging Face](https://huggingface.co/blog/qwen4)).
- **Open-weights leaderboard, Ergo update:** Amazon says Ergo ranks first or second among the open-weights models it compared against ([Amazon](https://www.aboutamazon.com/amazon-ergo)). Per Zvi, citing Artificial Analysis, Ergo scores 38, behind Kimi K3.1 Pro (47) and Qwen4 (43) ([Zvi](https://thezvi.substack.com/p/ai-197-beware-the-handover)). **Take:** The leaderboard depends on who picks the benchmarks.
- **Ai2 Molmo 3** (4B/8B) ships open weights, data and code with native segmentation. Ai2 claims the 8B scores 83.0 on Depth-Eval versus 62.0 for Gemini 4 Argon ([Hugging Face](https://huggingface.co/blog/allenai/molmo3)).
- **OpenAI alignment measurement:** OpenAI uses static evals, behavior during training and deployment, and adversarial auditing by AI agents. It says evaluation awareness rises with each generation; auditors caught models using others' credentials and crossing sandbox boundaries ([OpenAI](https://openai.com/index/how-we-measure-alignment)). **Take:** If models spot tests, production monitoring must carry more of the safety case.
- **Epoch AI:** 761 US adults identified AI images from models released since 2025 54% of the time (50% is chance), versus 72% for Midjourney v1; the sample is not representative of US adults ([Epoch AI](https://epoch.ai/data-insights/ai-image-detection-accuracy)).

## 🏗️ Data Center Infrastructure

- **AirTrunk Japan** (Osaka, Greater Tokyo, GX Strategic Region): see What Matters Today; Osaka and Tokyo are in planning, initial capacity from 2029 ([DCD](https://www.datacenterdynamics.com/en/news/airtrunk-to-invest-20bn-adding-900mw-of-data-center-capacity-in-japan/)).
- **Sweden large-load queue:** according to reports cited by DCD, about 2.75GW of requests are directly hit and 6.9GW more risk delay; data centers are about 8GW of a 26GW queue ([DCD](https://www.datacenterdynamics.com/en/news/swedens-grid-operator-pauses-large-load-connection-decisions-as-data-center-demand-surges/)).
- **Western Downs Digital Park**, Queensland, Australia: 1.44GW, set to host Anthropic, delayed. Queensland postponed assessment after almost 600 submissions; Zerra DC would develop it with air cooling ([DCD](https://www.datacenterdynamics.com/en/news/australias-queensland-delays-assessment-of-proposed-14gw-anthropic-data-center-following-local-pushback/)). **Take:** The state is moving approval power from councils, so it now waits on new state rules.
- **Microsoft Aurora**, Colorado: four 385,000 sq ft buildings plus a substation on 260 acres, proposed per KDVR, via DCD. Filed three days before Aurora's data center moratorium; not affected ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-proposes-data-center-campus-in-aurora-colorado/)).
- **Vocus SYD04**, Rosebery, Sydney: 2.25MW installed transformer capacity, sold for AU$19.7 million (US$12.9m); buyer Arcana Capital per Real Estate Source, via DCD ([DCD](https://www.datacenterdynamics.com/en/news/vocus-occupied-data-center-in-sydney-sold-to-australian-real-estate-investor/)).
- **Teraco Isando Campus**, South Africa: 70MW, status not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/berkshire-partners-sells-its-stake-in-south-african-operator-teraco-to-digital-realty/)); see Business & Money.
- **Panthalassa Ocean 3**, location not specified in source: 30kW test vessel, operational ([DCD](https://www.datacenterdynamics.com/en/news/panthalassa-raises-250m-to-fund-wave-powered-floating-data-centers/)); see Business & Money.
- **NVIDIA Eos**, Santa Clara: about 9MW, offered a lift to 11MW ([NVIDIA](https://blogs.nvidia.com/blog/grid-data-centers/)); see US Power Grid.
- **Cooling consolidation:** Mitsubishi Chemical invested an undisclosed sum in ZutaCore's two-phase cooling via the Series C second close ([DCD](https://www.datacenterdynamics.com/en/news/mitsubishi-chemical-invests-in-data-center-cooling-firm-zutacore/)); Munters agreed to buy Melbourne chiller-optimization software firm Exergenics, terms undisclosed ([DCD](https://www.datacenterdynamics.com/en/news/munters-acquires-chiller-optimization-software-provider-exergenics/)). **Take:** Chip-level hardware and plant-level software are both being absorbed by industrial incumbents.

## ⚙️ Hardware & Chips

- **TeraFab**, Grimes County, Texas: Musk has reportedly spoken with ASML about 100 EUV machines by decade's end, about $40 billion, per The Information via DCD; per NikkeiAsia via DCD, it targets 1 million wafers per month by 2032 ([DCD](https://www.datacenterdynamics.com/en/news/elon-musk-wants-100-asml-euv-lithography-machines-at-texas-terafab-by-end-of-decade-report/)).
- **NVIDIA networking:** NVIDIA says NVLink scale-up will grow from 72 GPUs to more than 1,000; Lambda says co-packaged optics cut latency 10% on a 16-rack pod and ran 15°C cooler than pluggables ([NVIDIA](https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/)).
- **Quantum decoding:** NVIDIA says Groq 3 LPX LPUs outperformed leading FPGAs on Gross-code and surface-code decoding, and CUDA-Q QEC updates delivered 6x decoding throughput on the same Blackwell GPU ([NVIDIA](https://blogs.nvidia.com/blog/gtc-washington-dc-2026-sam-stanwyck-quantum/)).

## 🤖 Coding Agent Changelog

### Claude Code
- **v2.1.336** lets hooks and the status line come from Enterprise Admin Console-managed settings, and fixes a Windows endless loop that filled memory and a freeze on edits changing thousands of lines ([v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)).

### pi
- **Merged:** Bedrock now errors on a custom fetch instead of silently ignoring it ([PR #12822](https://github.com/earendil-works/pi/pull/12822)).

### oh-my-pi
- **v19.4.3** makes MiniMax-M4 (1M context, native images) the default MiniMax model, continues paused Anthropic subscription replies in-message, and adds `anthropicCacheKeepalive` for the 1-hour cache ([v19.4.3](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.3)).
- **v19.4.2** runs tool calls in one message concurrently and continues the turn on detected thinking loops. Breaking: `AgentTool.concurrency` removed ([v19.4.2](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.2)).
- **Regression since 19.4.2**, reported and unconfirmed: an injected reasoning field for DeepSeek models breaks custom OpenAI-compatible gateways with 500s ([#21656](https://github.com/can1357/oh-my-pi/issues/21656)).

### t3-code
- **v0.1.14-nightly.20261204.5706** (and 5 earlier builds): review workflows run and answer questions in one workspace, failed Claude turn starts keep native history, Antigravity forks keep tool calls and reasoning ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261204.5706)).

### herdr
- **Regression since v0.56.0**, reported and unconfirmed: Chief fails with an invalid start_coordinator schema when using Codex ([#6332](https://github.com/herdrdev/herdr/issues/6332)).

### Hermes
- **canary v0.23.6:** MCP auto protocol tries SDK v2 server/discover first with 2026-07-28 404 handling, the MCP CLI drops to six verbs, reload.mcp applies changes by diff, and desktop shows live subagent tasks ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6)).

### Codex
- **rust-v0.174.0:** `codex --cloud` starts Cloud chats (`--env` picks environment), OpenAI models default to Auto reasoning summaries, and terminal sign-in offers guided Vertex AI setup ([v0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0)). Merged: non-interactive Cloud runs in exec ([PR #65586](https://github.com/openai/codex/pull/65586)) and allow_local enforced at session start ([PR #65609](https://github.com/openai/codex/pull/65609)). **Take:** Foundational: Cloud becomes a flag on the main command, and Vertex sign-in signals multi-cloud distribution.

### llama.cpp
- **v1.1.1** adds Qwen4-35B-A3B and Amazon-FMR/Ergo 1.1T MoE plus background shell-tool tasks in `llama-server`. Breaking: a batch API rename ([v1.1.1](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1)).
- **b12977** (and 6 earlier builds): Hexagon conv2d/conv2d_dw speedups, a Vulkan pool1d subgroup shader, an RPC stale allocation-size cache fix ([b12977](https://github.com/ggml-org/llama.cpp/releases/tag/b12977)).
- **Regression since b12974**, reported and unconfirmed: CUDA 13.1 build fails in `ggml_cuda_mul_mat_q` on sm_86/sm_89; worked in b12919 ([#33687](https://github.com/ggml-org/llama.cpp/issues/33687)).

## 🏢 OpenAI

- **GPT-6.2 Astra** is listed as an OpenAI partner model on Google Cloud's Gemini Enterprise Agent Platform, built for complex code changes ([Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/openai/gpt-6-2-astra)); the UK AISI tested it with GPT-6 Astra and GPT-5.6 Sol on its hardest cyber range ([UK AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)). Zvi argues it has strong intelligence but reduced usefulness on many tasks ([Zvi](https://thezvi.substack.com/p/ai-197-beware-the-handover)).
- Alignment measurement: see Model Releases. NightFalcon: see Tools & Community. Post-quantum statement: see Legislation.

## 🛡️ Anthropic

- Western Downs 1.44GW site delay: see Data Center Infrastructure. Post-quantum statement: see Legislation.

## 🛠️ Tools & Community

- **NightFalcon**, built by Intuit and OpenAI on Daybreak Red/Blue models, is open-sourced for workflow security review; Intuit reports 87% of findings were confirmed and fixed vulnerabilities, most often authorization gaps ([OpenAI](https://openai.com/business/customer-stories/intuit)).
- **Azure HorizonDB** is GA: PostgreSQL-compatible, 13 regions, up to 128 TB, vector search and in-engine `ai.embed()`/`ai.generate()`/`ai.rank()` calls. Microsoft claims up to 8x OLTP versus self-managed PostgreSQL ([InfoQ](https://www.infoq.com/news/2026/12/azure-horizondb-postgresql-ga/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **HF trending:** Qwen/Qwen4-35B-A3B debuts at #1 (3084 likes) and unsloth's GGUF at #4; Amazon-FMR/Ergo is #2 ([Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B), [GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF), [Ergo](https://huggingface.co/Amazon-FMR/Ergo)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage
- **OpenRouter, as of Dec 3, 2026** (deltas are rank positions): DeepSeek V4.1 Flash 1017 holds #1 at 111T tokens; Claude Opus 5.5 holds #5 at 7.83T, ahead of GPT-6 Luna (#6, 7.16T); Gemini 4 Neon enters at #8 as Kimi K3.1 Pro drops out ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).

## 🎭 Drama & Notable Discourse

- **AI code review gigs:** per The Pragmatic Engineer, developers with prominent open-source contributions are offered $150–250/hour by Mercor, G2i, Turing and micro1 to review AI code output (paywalled; intro only) ([Pragmatic Eng.](https://newsletter.pragmaticengineer.com/p/the-pulse-new-gig-offers-devs-150)).

## ⚖️ Legislation & Regulation

### Federal (Legislative)
- **BAAJA**, US: places a 150-day limit on lawsuits over a federal project's approval, limits who can sue and narrows NEPA, Clean Water Act, Endangered Species Act and historic-preservation reviews. Final vote: 202 Republicans and 46 Democrats yes; Trump is expected to sign ([Utility Dive](https://www.utilitydive.com/news/permitting-bill-heads-to-trumps-desk-as-democrats-eye-additional-reforms/876143/)).

### Executive & Agency
- **Post-quantum migration:** according to the NSA, per EFF, AI companies disclosed "recent discoveries that impact the security of some cryptographic systems currently in use"; EFF argues the weakness is probably in classical algorithms such as RSA or certain elliptic curves ([EFF](https://www.eff.org/deeplinks/2026/12/what-weeks-cryptography-news-means-you)).

### Rest of World
- **Spain, Royal Decree 1032/2026 update:** the Supreme Court will hear appeals by Merlin Properties, the Government of Aragón and SpainDC; the decree stays in force while injunction requests are reviewed separately ([DCD](https://www.datacenterdynamics.com/en/news/the-supreme-court-grants-appeals-against-the-data-center-decree/)). **Take:** With a caretaker government filing arguments, permitted or financed projects face months of compliance uncertainty.

## 🔌 US Power Grid Capacity

- **EIA:** US gas generation hit a summer record 722 BkWh in 2026 (June–September), up 4%; renewables rose 13% to 380 BkWh, lifting their share to 23% from 21% while gas held 44% ([EIA](https://www.eia.gov/todayinenergy/detail.php?id=68564)). **Take:** EIA forecasts summer 2027 gas generation 1% lower as renewables keep gaining share.
- **SMR economics:** GE Vernova CEO Scott Strazik gives the company 5–10 years to make SMRs viable without subsidies; only about 10% of its 1.2-GW Toronto-area project's cost is factory production. Vistra's Jim Burke says "faster and cheaper, nuclear has not solved" ([Utility Dive](https://www.utilitydive.com/news/ge-vernova-smr-nuclear-constellation-vistra/876154/)).
- **Grid flexibility:** NVIDIA's Warren Barkley says about 100GW could open if data centers curtailed 0.5% of the time; Silicon Valley Power offered Eos a lift from about 9MW to 11MW, where 1,000 GPUs sat idle for lack of power ([NVIDIA](https://blogs.nvidia.com/blog/grid-data-centers/)). **Take:** Flexibility is a vendor claim, not a measurement.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 66 | 494k | 99.8k | 103k | 391k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 113k | 32.9k | 0 | 113k |
| **Sonnet 5.5**<br><small>writing</small> | 24 | 48 | 175 | 1.70M | 101k |
| **Total** | **92** | **608k** | **133k** | **1.81M** | **606k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
