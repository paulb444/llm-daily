---
layout: issue
title: "LLM Industry Daily — December 5, 2026"
date: 2026-12-05 08:00:00 -0500
teaser: "Baseten raises 3bn Series G at 26bn and 30bn valuations"
---
# LLM Industry Daily — December 5, 2026


## ⚡ What Matters Today

- **Baseten raises $3bn Series G.** The inference platform raised $3 billion in two tranches, valued at $26bn and then $30bn, led by Sands Capital and Altimeter Capital ([DCD](https://www.datacenterdynamics.com/en/news/ai-workload-platform-baseten-secures-3bn-in-series-g-funding-round-following-recent-15bn-raise/)). **Take:** Investors are pricing inference, not training, as the durable revenue layer.
- **AWS says it builds capacity in 12 months, not 30.** AWS claims faster builds plus a further 750MW from existing data centers and servers ([DCD](https://www.datacenterdynamics.com/en/news/aws-reduces-data-center-development-timeline-to-12-months/), [DCD analysis](https://www.datacenterdynamics.com/en/analysis/aws-reinvent-2026-amazon-ai-cloud-data-center/)). **Take:** With build time shrinking, power and equipment supply become the binding constraint.
- **Texas approves islanded gas plant for Meta.** The Texas PUC on Dec. 3 authorized El Paso Electric's 366-MW, approximately $500 million McCloud plant to serve Meta's El Paso campus ([Utility Dive](https://www.utilitydive.com/news/texas-puc-approves-el-paso-electrics-500m-gas-plant-to-serve-meta-data-ce/876401/)). **Take:** Single-customer utility generation, run off-grid until transmission arrives, is becoming a regulatory template.
- **Fluidstack files for two buildings in Harlingen, Texas.** HRL 101 and HRL 102 are expected to cost $1.8 billion, at a campus planned for up to 1.5GW ([DCD](https://www.datacenterdynamics.com/en/news/fluidstack-files-for-two-data-center-buildings-in-cameron-county-texas/)). **Take:** A neocloud is filing its own gigawatt-scale buildings rather than only leasing capacity.
- **OpenAI drops seat fees for California government.** Per OpenAI, eligible California state and local agencies get ChatGPT Enterprise with no per-user platform fee and no minimum seats or spend ([OpenAI](https://openai.com/index/expanding-ai-access-california-government)). **Take:** Pay-as-you-go removes procurement friction for small agencies; no dollar value means uptake is unknowable for now.

## 💰 Business & Money

- **Baseten** follows a $1.5bn Series F six months earlier at $11bn and $13bn. Baseten says its annualized run rate tripled over the past year, net dollar retention is above 400 percent, and enterprise business grew six times quarter over quarter ([DCD](https://www.datacenterdynamics.com/en/news/ai-workload-platform-baseten-secures-3bn-in-series-g-funding-round-following-recent-15bn-raise/)). **Take:** The money buys compute footprint, adding another large bidder for scarce capacity.
- **Amazon Data Services** signed a 20-year PPA for a 114MWac solar-plus-storage project in Negeri Sembilan, Malaysia, with the Solarvest-Brookfield JV, starting end of 2029 with two five-year extension options; value and exact capacity not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/amazon-inks-20-year-malaysian-solar-and-storage-ppa-with-solarvest-and-brookfield/)).
- **Amazon** filed an 8-K under Item 8.01 (other material event), event date Dec 1; contents not specified in source ([SEC](https://www.sec.gov/Archives/edgar/data/1018724/000110465926134848/tm2631152d1_8k.htm)).

## 🚀 Model Releases & Research

- **Amazon Ergo** update: ServeTheHome ran the official MXFP4 checkpoint on an 8x NVIDIA GB10 cluster, decoding at 15.5-18.9 T/s and processing input at 890-1080 tokens/s; a 524,000-token test took around 9 minutes 50 seconds ([STH](https://www.servethehome.com/amazon-ergo-1-1t-moe-model-running-on-the-8x-nvidia-gb10-cluster/)).
- **Multiverse Computing Ash** compresses π0.5 into a robot VLA about 60% smaller. Multiverse claims Ash-Droid (1.51B) scores 30.8% on MolmoSpaces vs 20.5% for π0.5 DROID (3.62B), and runs at 230 ms per decision on an 8 GB Jetson Orin Nano Super ([HF Blog](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)).
- **Ergo vs Ash:** both probe what fits on small NVIDIA hardware from opposite ends. Patrick Kennedy says Ergo is not replacing Opus 5.5 ([STH](https://www.servethehome.com/amazon-ergo-1-1t-moe-model-running-on-the-8x-nvidia-gb10-cluster/)). **Take:** Self-hosting a 1.1T MoE is a privacy and control play; compressing 3.62B onto a Jetson is a deployability play.
- **TMin** (HF Daily Papers, 9 upvotes): efficient post-training of terminal agents to study reward hacking with academic compute ([HF Papers](https://huggingface.co/papers/2612.04874)).

## 🏗️ Data Center Infrastructure

- **AWS fleet:** about 50 percent of electrical and mechanical work now happens in factories; Prasad Kalyanaraman says AWS's end-2026 footprint will be double its end-2024 size ([DCD analysis](https://www.datacenterdynamics.com/en/analysis/aws-reinvent-2026-amazon-ai-cloud-data-center/)). AWS claims it brought online 20 data center rooms a week in 2026 ([DCD](https://www.datacenterdynamics.com/en/news/aws-reduces-data-center-development-timeline-to-12-months/)).
- **AWS capacity pace:** Andy Jassy has said on earnings calls that AWS brings online in excess of 1GW of capacity each quarter; AWS attributes its extra existing-site capacity to power routing optimization and more instances per server ([DCD analysis](https://www.datacenterdynamics.com/en/analysis/aws-reinvent-2026-amazon-ai-cloud-data-center/)). **Take:** Capacity squeezed from existing sites needs no new grid interconnection.
- **Fluidstack HRL 101/102**, Harlingen, Cameron County, Texas: 490,000 sq ft, work began October 2026, completion targeted end of November 2027. Fluidstack says the first phase carries some $4bn; whether the $1.8 billion sits inside it is unclear ([DCD](https://www.datacenterdynamics.com/en/news/fluidstack-files-for-two-data-center-buildings-in-cameron-county-texas/)).
- **Meta El Paso**, Northeast El Paso, Texas: see US Power Grid.
- **Drax Selby**, North Yorkshire, UK: per Bloomberg via DCD, CEO Will Gardiner said hyperscaler tenant talks began. Phase one up to 100MW from Q1 2028; 500MW over 2028-2031 ([DCD](https://www.datacenterdynamics.com/en/news/drax-in-discussions-with-hyperscalers-for-planned-data-center-at-26gw-selby-biomass-power-station-in-north-yorkshire-report/)).
- **Drax Selby financing:** Brookfield estimates more than £20 billion ($26.8bn) total, comprising an initial £2.5bn ($3.4bn) first phase and later phases not itemized. The UK government earlier rejected a 1.2GW AI Growth Zone bid for the site ([DCD](https://www.datacenterdynamics.com/en/news/drax-in-discussions-with-hyperscalers-for-planned-data-center-at-26gw-selby-biomass-power-station-in-north-yorkshire-report/)). **Take:** A "carbon negative" pitch at a plant Ember says emitted 14.1 million tonnes CO2e in 2025 invites accounting scrutiny.
- **Coravel ACS DFW 14 and 15 Hicks Field**, Fort Worth, Texas: two 137,960 sq ft buildings, $100 million, construction January 2027 to May 2029. Coravel says an unnamed hyperscaler took 140MW of IT load in Dallas-Fort Worth, with 100MW potential expansion ([DCD](https://www.datacenterdynamics.com/en/news/acsblackrock-data-center-firm-coravel-files-to-develop-two-more-buildings-at-campus-in-fort-worth-texas/)).
- **Adani Group Dholera**, Gujarat, India: per The Hindu Business Line via DCD, Gautam Adani confirmed a Microsoft partnership; size not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-and-adani-group-partner-on-data-center-in-dholera-india/)).
- **Google Rincon**, Georgia: per the Effingham Herald via DCD, Google bought an industrial property and is evaluating a potential campus; size not specified in source. OpenAI's planned $30 billion Project Camellia in Rincon faces a lawsuit accusing it of racketeering ([DCD](https://www.datacenterdynamics.com/en/news/google-acquires-property-for-data-center-project-in-rincon-georgia/)).
- **Amazon Data Services Malaysia**, Negeri Sembilan: two-building campus in development per construction records; size not specified in source (see Business & Money) ([DCD](https://www.datacenterdynamics.com/en/news/amazon-inks-20-year-malaysian-solar-and-storage-ppa-with-solarvest-and-brookfield/)).
- **Rack density reality check:** Uptime's 2026 survey puts average rack density, excluding a few ultra-dense facilities, still under 8kW, cited in a sponsored Starline piece ([DCD](https://www.datacenterdynamics.com/en/marketwatch/the-progression-of-power/)).

## ⚙️ Hardware & Chips

- **AWS Trainium4** is expected to ship in the second half of 2027 with ten times Trainium3's FP4 compute, per Matt Garman ([DCD analysis](https://www.datacenterdynamics.com/en/analysis/aws-reinvent-2026-amazon-ai-cloud-data-center/)).
- **AMD** named former Ampere co-CEO Jeff Wittich SVP and GM of its data center GPU business, reporting to Vamsi Boppana; Lisa Su cites expanding Instinct and Helios deployments ([DCD](https://www.datacenterdynamics.com/en/news/amd-appoints-amperes-jeff-wittich-to-lead-its-data-center-gpu-business/)). **Take:** An Arm server-CPU product leader on Instinct hints at a rack-scale system focus.
- **STMicroelectronics** is acquiring Portuguese photonics firm PICadvanced for optical AI connectivity; terms undisclosed, close expected by end of 2026 ([DCD](https://www.datacenterdynamics.com/en/news/stmicroelectronics-acquires-portuguese-photonics-company-picadvanced/)).

## 🤖 Coding Agent Changelog

### Claude Code
- **v2.1.337** adds `/plugin install` from a git address (`git@`, `https://` or `owner/repo`), usable immediately; launches no longer stop on old tool names or a bare `*`; Bedrock proxy messages after `/login` work for Enterprise Admin Console orgs ([v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)).
- **Regression (Claude Desktop, Windows MSIX):** stuck in Servicing after auto-update and won't launch after reboot; introducing version unidentified; reported, unconfirmed ([issue](https://github.com/anthropics/claude-code/issues/114182)).

### pi
- **Merged:** a shared p4 sign-in state machine and a macOS signIn capability ([commit](https://github.com/earendil-works/pi/commit/60bca5bf13a228ad37fea9d651c8b57438af372c), [commit](https://github.com/earendil-works/pi/commit/dea9e7f506091625bcf79174f40b5f71b9f273cc)).

### oh-my-pi
- **v19.4.4:** custom Anthropic baseUrl requests drop a diagnostics field strict gateways reject; `/login openai-codex` falls back to port 1457 when 1455 is busy; EPROTO and TLS handshake failures now retry ([v19.4.4](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.4)).

### t3-code
- **v0.1.14-nightly.20261205.5766** (plus 6 earlier builds): beta MCP server management imports servers into Settings with one sign-in for all agents; Codex sessions refresh ChatGPT credentials before expiry; Usage tab loads faster ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261205.5766)).

### Hermes
- **Regressions, reported and unconfirmed:** dashboard/serve chats now running in the gateway by default regressed since PR #164247 ([issue](https://github.com/NousResearch/hermes-agent/issues/164494)); `use_real_profile` on macOS signs users' Chrome out since PR #162221 ([issue](https://github.com/NousResearch/hermes-agent/issues/164532)).

### Codex
- **Foundational, merged:** a managed inference provider allowlist and gateway enrollment, pointing toward admin-controlled provider routing ([PR](https://github.com/openai/codex/pull/65776), [PR](https://github.com/openai/codex/pull/65810)).
- **Regression since 0.173.0:** MCP tool results over 8 MiB close the stdio transport for the rest of the session; reported, unconfirmed ([issue](https://github.com/openai/codex/issues/65857)).

### llama.cpp
- **b13007** (plus 6 earlier builds): CUDA few-row MMQ for F8_E4M3 weights, better Qwen4 MTP draft acceptance, Hexagon FlashAttention optimizations ([b13007](https://github.com/ggml-org/llama.cpp/releases/tag/b13007)).

### vLLM
- **Merged:** an in-process RL weight transfer backend, direct weight reload by default, and routed experts with decode context parallelism ([commit](https://github.com/vllm-project/vllm/commit/0905896b6656eb0669771b5ef999c44a6e74a77b), [commit](https://github.com/vllm-project/vllm/commit/8eb329d25d5c33af3a7438f5b367b77cba58f54f), [commit](https://github.com/vllm-project/vllm/commit/d02d1cd7856b927d843f856dda35bfe533914c08)).

**Across harnesses:** oh-my-pi and t3-code both hardened Codex/ChatGPT auth this cycle, while t3-code's shared MCP sign-in, Hermes's MCP-adjacent regressions and Codex's 8 MiB failure show MCP transport is the common failure surface ([v19.4.4](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.4), [nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261205.5766), [issue](https://github.com/NousResearch/hermes-agent/issues/164494), [issue](https://github.com/openai/codex/issues/65857)).

## 🏢 OpenAI

- **California government deal:** see LLM Adoption Tracker.
- **Project Camellia** lawsuit: see Data Center Infrastructure.

## 🛠️ Tools & Community

- **HF trending:** IBM's granite-docling-v2-2b is new at #8 (523 likes) ([HF](https://huggingface.co/ibm-granite/granite-docling-v2-2b)); Qwen/Qwen4-35B-A3B holds #1 (4777 likes) ([HF](https://huggingface.co/Qwen/Qwen4-35B-A3B)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage
- **OpenRouter, as of Dec 4, 2026** (deltas are rank positions): top seven unchanged, led by DeepSeek V4.1 Flash 1017 at 107T tokens; Claude Opus 5.5 holds #5 at 8.18T, ahead of GPT-6 Luna at 7.29T; Kimi K3.1 Pro re-enters at #8 with 4.76T ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).

**Enterprise adoption:** OpenAI's California government offer also includes a 50% usage discount, builds on OneGov 2.0, takes quotes via California's OpenAI listing, and holds a webinar December 10; no uptake figures disclosed ([OpenAI](https://openai.com/index/expanding-ai-access-california-government)).

**Monetizing products:** Baseten's tripled run rate (see Business & Money).

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Ed Zitron**, citing ChronoScale's 10-Q in a paywalled column, reports $41.4 million revenue, around $15.2 million cash, $2 billion in purchase obligations and $2.3 billion capex, partly subject to financing ([Where's Your Ed At](https://www.wheresyoured.at/premium-the-applied-digital-files/)).
- **ChronoScale's Odessa bet:** per Zitron, it pledged $390 million to an STN joint venture serving a "leading frontier AI lab" in Odessa, Texas ([Where's Your Ed At](https://www.wheresyoured.at/premium-the-applied-digital-files/)). **Take:** Obligations far above cash put the exposure on financing markets, not revenue.

## 🔌 US Power Grid Capacity

- **McCloud Generation Facility**, Northeast El Paso, Texas: 366 MW, gas-fired, approved Dec. 3, to serve Meta's $10 billion campus, which Meta says will eventually draw 1 GW at peak; runs islanded from 2027 for up to five years while transmission is built; a hold-harmless provision bars cost recovery from other ratepayers ([Utility Dive](https://www.utilitydive.com/news/texas-puc-approves-el-paso-electrics-500m-gas-plant-to-serve-meta-data-ce/876401/)).
- **Commissioner Hjaltman** said the legislature "probably need[s] to take a look at it" because the plant "might come back in rates" ([Utility Dive](https://www.utilitydive.com/news/texas-puc-approves-el-paso-electrics-500m-gas-plant-to-serve-meta-data-ce/876401/)). **Take:** The hold-harmless protection is not yet settled policy.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, data</small> | 44 | 337k | 64.8k | 67.9k | 269k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 94.2k | 21.9k | 0 | 94.2k |
| **Sonnet 5.5**<br><small>writing</small> | 24 | 48 | 178 | 1.44M | 87.3k |
| **Total** | **70** | **432k** | **86.9k** | **1.51M** | **451k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
