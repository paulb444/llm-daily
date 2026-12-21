---
layout: issue
title: "LLM Industry Daily — December 21, 2026"
date: 2026-12-21 08:00:00 -0500
teaser: "Amazon, Vistra and X-energy plan 960MW of SMRs at Beaver Valley; Amazon takes the existing plant's output"
---
# LLM Industry Daily — December 21, 2026


## ⚡ What Matters Today

- **Amazon, Vistra and X-energy plan 12 Xe-100 SMRs totaling 960MW at Beaver Valley, Pennsylvania.** No completion timeline was given; Amazon separately signed a 20-year PPA for almost 1.9GW, the existing plant's entire capacity ([DCD](https://www.datacenterdynamics.com/en/news/amazon-partners-with-vistra-and-x-energy-on-960mw-smr-project-at-beaver-valley-nuclear-plant-in-pennsylvania/)). **Take:** Firm power today is the 1.9GW PPA; the SMRs' PPA is expected only after feasibility studies, so new nuclear reads as a later hedge.
- **Nscale's paused Monarch campus in West Virginia reportedly suffered a partial building collapse, per the FT (via DCD).** An Nscale insider told the FT the site was unoccupied and weather was the cause; Nscale declined to comment ([DCD](https://www.datacenterdynamics.com/en/news/nscales-paused-monarch-compute-campus-suffered-partial-building-collapse-report/)). **Take:** Financing is the binding constraint: work paused unfunded, with a resume expected after a Q1 2027 close. A physical setback gives lenders one more question.
- **GitHub launches Copilot Fusion, multi-model orchestration with Standard, High and Max effort levels.** According to Artificial Analysis, Fusion Max costs 67% less per task than Claude Code on Claude Opus 5.5 Max, using about half the tokens in under half the time ([InfoQ](https://www.infoq.com/news/2026/12/copilot-fusion-orchestration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** If the figures hold, competition shifts from model price to routing, effort control and caching. User reports are mixed so far.

## 💰 Business & Money

- **Epochal** signed a four-year Crusoe Cloud agreement for Nvidia HGX B300 systems with InfiniBand, running training, inference data generation and storage end-to-end on Crusoe. An H200 cluster was delivered within 12 days of contracting in July 2026 ([DCD](https://www.datacenterdynamics.com/en/news/predictive-intelligence-company-epochal-taps-crusoe-cloud-for-compute-capacity/)).

## 🚀 Model Releases & Research

- **HF Daily Papers:** "Can Video Generation Models Really Learn to Reason?" has 46 upvotes ([HF](https://huggingface.co/papers/2612.19990)). "CoTWatch: Activation Oracles as Chain-of-Thought Monitors" has 5 ([HF](https://huggingface.co/papers/2612.30946)), as does "Can Weight-Space Programming Replace GRPO for LLM Post-Training?" ([HF](https://huggingface.co/papers/2612.25872)).

## 🏗️ Data Center Infrastructure

- **Monarch Compute Campus**, West Virginia: up to 8GW eventually, 2GW targeted by first half of 2028; delayed. See What Matters Today.
- **Beaver Valley SMR project**, Shippingport, Pennsylvania: 960MW, planned. See What Matters Today.
- **LitAI AI factory (Telecentras data center)**, Vilnius, Lithuania: €130M ($139m) funding agreement signed. Almost €65M ($69.4m) is from the state budget, the rest from the EU including EuroHPC JU and Horizon Europe; operations start in 2028; size not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/lithuania-to-build-130-million-ai-supercomputer/)).
- **Granite Albertslund**, near Copenhagen, Denmark: first AI container launched; module details and size not shared. Granite is testing Axelera AI inference hardware and has a €1.5M ($1.6m) EIFO growth loan ([DCD](https://www.datacenterdynamics.com/en/news/granite-deploys-containerized-data-center-in-copenhagen-denmark/)).
- **Polar DC DRA01**, Norway (sponsored content): Polar DC says the 12MW hydro-powered site is live for Crusoe Cloud with a design PUE of 1.15, and that Crusoe signed another 40MW contract for an additional site ([DCD](https://www.datacenterdynamics.com/en/marketwatch/operational-excellence-starts-with-the-right-people/)).
- **Aggreko UPS rental fleet**, North America: units of 10, 20, 40, 75, 80 and 500kW. Aggreko says the 500kW units run in parallel for N+1; unit count and battery runtimes not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/aggreko-launches-ups-rental-fleet-for-north-american-data-center-customers/)).

## 🤖 Coding Agent Changelog

- **Compare:** Copilot Fusion (see What Matters Today) sells cross-model orchestration as the cost lever ([InfoQ](https://www.infoq.com/news/2026/12/copilot-fusion-orchestration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). The open harnesses below (pi, Hermes, t3-code) compete on multi-provider plumbing and workflow features instead.

### Claude Code

- **Follow-up, v2.1.353:** an invalid managed `sandbox` value no longer blocks all sites on macOS, `find -prune -delete` is refused instead of deleting files, and `/rewind` no longer overwrites files edited only by an earlier conversation ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)).
  - Confirmed regression since 2.1.347: Remote Control sessions can't be named; `/rename` skips the Windows/Android apps ([issue](https://github.com/anthropics/claude-code/issues/119234)).

### pi

- **pi-roam** now has Windows and ARM64 runtimes (merged) ([PR](https://github.com/earendil-works/pi/pull/13423)).
  - Reported, unconfirmed regression since 1.10.0: narrowing the `compat.supportsDeveloperRole` default changed prompt shape for self-hosted OpenAI-compatible servers ([issue](https://github.com/earendil-works/pi/issues/13432)).

### t3-code

- **Nightly 20261221.6574** (plus 7 earlier builds): desktop notifications for machine join requests, Forgejo draft PRs, and OpenCode usage-limit retry and reset visibility ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261221.6574)).

### Hermes

- **Canary 20261221** (plus 3 earlier builds): approval cards show the real recipient and sandbox reach; computer-use works in ordinary chats without a launch flag; /billing balance is withheld in shared chats ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261221T065238Z-v1.0.8)).

### llama.cpp

- **b13568** (plus 7 earlier builds): adds Quark (QuarkForCausalLM) support; MoE cache warmup is now on by default (LLAMA_MOE_CACHE_WARMUP=0 disables it); fixes CUDA crashes on older drivers ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13568)).

### vLLM

- **Encoder CUDA graph support** merged for Eagle2.5-VL ([commit](https://github.com/vllm-project/vllm/commit/b9f8d1d50868326c663dcd5e964f2f932f63b424)) and Qwen2-Audio ([commit](https://github.com/vllm-project/vllm/commit/9331e90a16faedf78f2ef09ecb5f0170625a3fec)).
- **Multi-peer NIXL KV copy engine** merged ([commit](https://github.com/vllm-project/vllm/commit/16331e0802cbee4657a331f1084935b18d8d3f20)).

## 🛠️ Tools & Community

- **HF trending models, new entries:** apple/FLiTo at #6 with 682 likes ([HF](https://huggingface.co/apple/FLiTo)); nvidia/Nemotron-Labs-Cascade-3-30B-A3B at #7 with 590 likes ([HF](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)); LoyalAI/loyal-6gb at #8 with 674 likes and 302373 downloads ([HF](https://huggingface.co/LoyalAI/loyal-6gb)). Pulled Dec 21, 2026; as-of not stated.

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of Dec 20, 2026 (token counts; no deltas given):** DeepSeek V4.1 Flash 1214 #1 at 110T; Flash 1017 #2 at 50.7T; Flash #3 at 11.6T; Muse Ember 1.1 (free) #4 at 9.55T; GLM 5.3 Flash #5 at 9.17T. All ranks unchanged ([OpenRouter](https://openrouter.ai/rankings)).
- **Frontier labs on OpenRouter:** Claude Opus 5.5 #6 at 8.91T; GPT-6 Luna #7 at 8.42T; Hy4 flash #8 at 6.34T; ranks unchanged ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release December 15, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

### Population usage over time

- **Pew:** 49% of US adults ever use AI chatbots, up from 33% in 2024; 24% use them daily. Survey of 5,119 adults, Feb 17–23, 2026, published June 17, 2026; not new this week ([Pew](https://www.pewresearch.org/internet/2026/06/17/americans-and-ai-2026-chatbots-smart-devices-and-views-on-impact/)).
- **Pew, same survey:** 44% ever use ChatGPT (34% prior wave); 42% use chatbots to search; 38% of employed adults use them at work; 25% for fun or entertainment ([Pew](https://www.pewresearch.org/internet/2026/06/17/americans-and-ai-2026-chatbots-smart-devices-and-views-on-impact/)).
- **Gallup Workforce survey:** 12% of employed adults use AI daily in their job; more than 22,000 surveyed in the fall, year not specified ([Sentinel Colorado](https://sentinelcolorado.com/uncategorized/how-americans-are-using-ai-at-work-according-to-a-new-gallup-poll/)).
- **Census BTOS:** 37% of firms with 250+ employees use AI in operations; data collected in May, year not specified; prior wave not specified in source ([Census Bureau](https://www.linkedin.com/posts/us-census-bureau_artificialintelligence-ai-btos-activity-7402413895023284224-ZBcy)).

### Installed Hardware Base

- Installed accelerator counts by chip family: not specified in sources this week.

## 🔌 US Power Grid Capacity

- **Beaver Valley:** Amazon and X-energy aim to add more than 5GW of new US nuclear capacity by 2039, per AWS VP Kerry Person; see What Matters Today ([DCD](https://www.datacenterdynamics.com/en/news/amazon-partners-with-vistra-and-x-energy-on-960mw-smr-project-at-beaver-valley-nuclear-plant-in-pennsylvania/)).

### Regional Capacity & Timeline

| Region | Peak/capacity | Headroom |
|---|---|---|
| PJM | 146,244 MW UCAP | Constrained |
| ERCOT | not specified | Constrained |
| MISO | not specified | not specified |
| CAISO | not specified | not specified |
| NYISO | not specified | Tightening |
| Southeast | not specified | not specified |

Sources: [Renewable Energy World](https://www.renewableenergyworld.com/power-grid/latest-pjm-power-capacity-auction-clears-maximum-price-in-all-zones/), [Public Power Current](https://www.publicpower.org/periodical/article/ercot-board-advances-batch-study-approach-large-loads), [NYISO](https://www.nyiso.com/documents/d/guest/2026-power-trends). No data for SPP, ISO-NE, Northwest or Southwest.

- **PJM (dated):** the 2026/2027 auction of July 22, 2025 cleared all zones at the $329.17/MW-day cap. It procured 146,244 MW UCAP total, comprising 134,311 MW (UCAP and demand response) and 11,933 MW (Fixed Resource Requirement) ([Renewable Energy World](https://www.renewableenergyworld.com/power-grid/latest-pjm-power-capacity-auction-clears-maximum-price-in-all-zones/)).
- **PJM queue:** 2,025 projects, more than 209 GW, as of July 21, 2025; in-service dates not specified ([Renewable Energy World](https://www.renewableenergyworld.com/power-grid/latest-pjm-power-capacity-auction-clears-maximum-price-in-all-zones/)). ChargedUp says the latest auction fell 6,831 MW short; date not specified ([ChargedUp](https://www.chargeduppro.com/p/pjm-capacity-gap-widens-data-center-load)).
- **ERCOT:** documents cite a growing large-load backlog and prolonged interconnection timelines; capacity not specified in source ([Public Power Current](https://www.publicpower.org/periodical/article/ercot-board-advances-batch-study-approach-large-loads)).
- **MISO:** large-load (data center, crypto, AI) modeling and ride-through rules under BPM-033, effective Dec 4, 2026 ([Ask the Grid](https://askthegrid.com/wire/cases/miso/legal_bpm)).
- **CAISO:** as of January 2026, the California Energy Commission forecasts ISO-grid data center load rising 1.8 GW by 2030 and 4.9 GW by 2040 ([CAISO](https://www.caiso.com/generation-transmission/load/large-loads)).
- **NYISO:** the 2026 Reliability Needs Assessment (Nov 17, 2026) counts about 2,700 MW of existing and proposed large loads, with 53 large-load projects in the queue as of September 2026 ([NYISO](https://www.nyiso.com/documents/20142/2248793/2026RNA-Report-Final.pdf)). Reliability margins are tightening as large loads grow; date not specified ([NYISO](https://www.nyiso.com/documents/d/guest/2026-power-trends)).
- **Southeast:** Southern has signed 7 GW of large-load contracts and eyes 50 GW more. It expects 8% annual systemwide sales growth and 12% at Georgia Power through 2029; date not specified ([Energy Central](https://www.energycentral.com/energy-biz/post/news-southern-inks-7-gw-of-large-load-contracts-eyes-50-gw-more-y5dH9dK0JFs4aOk)).
- **Planned generation and transmission timelines:** not specified in the weekly sources for any region.

**Changes vs last week:**

- New: PJM 2026/2027 capacity price $329.17/MW-day (dated July 22, 2025) ([Renewable Energy World](https://www.renewableenergyworld.com/power-grid/latest-pjm-power-capacity-auction-clears-maximum-price-in-all-zones/)).
- New: CAISO data center load forecast, 1.8 GW by 2030 (as of January 2026) ([CAISO](https://www.caiso.com/generation-transmission/load/large-loads)).
- New: NYISO 53 large-load queue projects (September 2026) and about 2,700 MW of large loads (Nov 17, 2026) ([NYISO](https://www.nyiso.com/documents/20142/2248793/2026RNA-Report-Final.pdf)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, data, weekly data</small> | 25 | 284k | 69.3k | 27.2k | 257k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 72.4k | 18.4k | 0 | 72.4k |
| **Sonnet 5.5**<br><small>writing</small> | 16 | 32 | 136 | 899k | 87.9k |
| **Total** | **43** | **356k** | **87.8k** | **927k** | **417k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
