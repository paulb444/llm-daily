---
layout: issue
title: "LLM Industry Daily — December 7, 2026"
date: 2026-12-07 08:00:00 -0500
teaser: "Senators of both parties grill Nvidia CEO Jensen Huang over China chip diversion"
---
# LLM Industry Daily — December 7, 2026


## ⚡ What Matters Today

- **Senators of both parties grill Nvidia's Jensen Huang.** Sen. Warren told him: "You seem to have lied about it to the public, to the federal government, and to your investors" ([Senate Banking](https://www.banking.senate.gov/newsroom/minority/warren-questioning-of-nvidia-ceo-jensen-huang), [CBS](https://www.cbsnews.com/live-updates/jensen-huang-nvidia-testimony-senate-banking-china-ai-chips/)).
  **Take:** Export-enforcement risk around Nvidia's China exposure now has bipartisan backing and is unlikely to end with one hearing.

- **UK pre-buys domestic AI chips.** The government will purchase £146.8 million ($191m) of semiconductors from Fractile, Lumai and Olix ([DCD](https://www.datacenterdynamics.com/en/news/uk-govt-to-purchase-1468m-worth-of-chips-from-fractile-lumai-and-olix-for-ai-supercomputer/)).
  **Take:** The state is acting as anchor customer before most of this silicon is deployed, which helps the startups and adds delivery risk to the buyer.

- **AWS takes Claude and OpenAI models on-premises.** AWS AI Factories bring both through Amazon Bedrock into customers' own data centers, targeting strict security and data-sovereignty requirements ([InfoQ](https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
  **Take:** AWS is positioning itself as the distribution layer for rival labs, so regulated buyers need not trade frontier models for data control.

- **Meta's El Paso gas plant gets a builder and JV terms.** Enchanted Rock, selected by Meta, will build it, and in a Meta–BlackRock joint venture BlackRock owns 80% and Meta 20% ([DCD](https://www.datacenterdynamics.com/en/news/texas-puc-approves-366mw-natural-gas-facility-for-up-to-1gw-meta-data-center-in-el-paso-texas/)).
  **Take:** Outside capital for the venture plus dedicated gas is a template for building ahead of the grid.

- **Amazon contracts 434MW of Indian renewables.** 434MW total, comprising: 234MW of wind (Vijayapura) and 200MW from a wind-solar hybrid (Tumakuru), both with Sunsure in Karnataka ([DCD](https://www.datacenterdynamics.com/en/news/amazon-inks-434mw-ppa-with-sunsure-energy-in-india/)).
  **Take:** Delivery dates in 2027 and 2028 show power being locked in well before it can be used.

Thread: sovereignty is shaping procurement, with Britain backing domestic chips while AWS moves frontier models inside customers' walls.

## 💰 Business & Money

- **Sunsure timeline:** commercial operation is expected by September 2027 for the Vijayapura wind project and June 2028 for the Tumakuru hybrid; Sunsure has 2.5GW of renewable assets under construction ([DCD](https://www.datacenterdynamics.com/en/news/amazon-inks-434mw-ppa-with-sunsure-energy-in-india/)).
- **Tesla** filed an 8-K dated Dec. 7 under Item 8.01 (other material event); contents not specified in source ([SEC](https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm)).

## 🚀 Model Releases & Research

- **LLMs as households:** Coppola and Schaab's NBER working paper 36089 replaces the rational-expectations decision rule in a two-asset life-cycle model with a pre-trained LLM's forward pass ([NBER](https://www.nber.org/papers/w36089#fromrss)).
- **Their claim:** frontier models reproduce consumption puzzles the rational benchmark misses, including large spending out of windfalls, with no parameters or prompts fit to spending responses ([NBER](https://www.nber.org/papers/w36089#fromrss)).
  **Take:** If it holds, the choice of model becomes a hidden economic assumption in any policy counterfactual built this way.
- **Asynchronous Agentic Poisoning** (HF Daily Papers, 6 upvotes): a malicious model provider plants markers that agent memory later feeds back as a trigger; authors report harmful rate rising from below 5% to around 90% ([HF Papers](https://huggingface.co/papers/2612.06851)).
  **Take:** Fresh-context safety evals would miss this; self-updating agents need testing after their memory has accumulated.
- **VLM to robot action** (HF Daily Papers, 19 upvotes): higher vision-language benchmark scores can correspond to higher closed-loop success when those models back vision-language-action policies ([HF Papers](https://huggingface.co/papers/2612.05699)).

## 🏗️ Data Center Infrastructure

- **Atlántico hyperscale project**, Barranquilla, Colombia: $600 million plan, IT capacity not finalized, announced; no operator or construction schedule yet ([DCD](https://www.datacenterdynamics.com/en/news/600m-data-center-could-be-built-in-barranquilla-colombia/)).
- **Barranquilla feasibility:** the US Trade and Development Agency is granting $1 million for studies, including a potential fiber network; Atlántico hosts six of Colombia's 10 submarine cables ([DCD](https://www.datacenterdynamics.com/en/news/600m-data-center-could-be-built-in-barranquilla-colombia/)).
- **Meta El Paso**, Northeast El Paso, Texas: up to 1GW, under construction; see US Power Grid Capacity.
- **UK AI supercomputer**, Edinburgh: size not specified in source, planned; see Hardware & Chips.
- **Cooling and water** (sponsored, vendor-authored): a Nautilus executive cites Lawrence Berkeley National Laboratory's estimate of roughly 17 billion gallons of direct US data center cooling water in 2023 ([DCD](https://www.datacenterdynamics.com/en/marketwatch/why-cooling-design-now-shapes-how-communities-see-data-centers/)).

## ⚙️ Hardware & Chips

- **UK Advanced Market Commitment:** the chips go into the £750m ($975m) Edinburgh AI supercomputer once available; DCD calls the early-purchase agreement first-of-its-kind ([DCD](https://www.datacenterdynamics.com/en/news/uk-govt-to-purchase-1468m-worth-of-chips-from-fractile-lumai-and-olix-for-ai-supercomputer/)).
- **Readiness:** of the three suppliers, only Lumai has begun early deployments, with its first-generation Iris Nova optical server ([DCD](https://www.datacenterdynamics.com/en/news/uk-govt-to-purchase-1468m-worth-of-chips-from-fractile-lumai-and-olix-for-ai-supercomputer/)).
- **AWS P7-VeraRubin UltraServers** link 72 NVIDIA Rubin GPUs in one NVLink domain; AWS says they deliver 2.3 times the GPU compute of P6e-GB300 UltraServers ([InfoQ](https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).

## 🤖 Coding Agent Changelog

### pi

- **Codemode tool naming** (merged): `api()` now finds namespaced tools such as `notes__list` rather than `notes_list` ([commit](https://github.com/earendil-works/pi/commit/4b2431df362dd26ce0d2968de5af197bcf43915c), [docs](https://github.com/earendil-works/pi/commit/e296be6ff9ee88f3485a00e63dacde93718a91a0)).
- **Temperature support** is now enforced across APIs (merged) ([commit](https://github.com/earendil-works/pi/commit/1174d0a0469da799fae5ebb24bd175bdb35acb37)).

### oh-my-pi

- **v19.4.8:** background job completion notices survive a stop, Antigravity CLI reclaims idle processes to prevent runaway memory, and sessions keep their API key until a limit or auth failure ([v19.4.8](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.8)).
- **v19.4.7:** OpenAI remote compaction uses the prompt cache again and LiteLLM-proxied Claude gets prompt caching ([v19.4.7](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.7)).
- **v19.4.7 behavior change:** Exa web search now defaults to lite mode instead of billed summaries; `exa.searchMode: full` restores them ([v19.4.7](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.7)).
- **v19.4.6:** keyring prompts no longer lock `agent.db`, Windows paths stop triggering false "Secret detected" dialogs, and failed Anthropic remote compaction moves on after one failure ([v19.4.6](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.6)).

### t3-code

- **v0.1.15 nightly** (build 5864, plus 5 earlier): Muse Auto mode no longer falls back to Supervised, thread images drag into Finder, and Azure DevOps projects can be added by full repository URL ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15-nightly.20261207.5864)).

### Codex

- **Foundational, merged:** tools are now deferred until discovered ([PR 65952](https://github.com/openai/codex/pull/65952), [PR 66151](https://github.com/openai/codex/pull/66151), [PR 65970](https://github.com/openai/codex/pull/65970)).
  **Take:** If you build on Codex tooling, check any assumption that every tool is visible at the start of a session.
- **Subagent model lookups** now happen on demand ([PR 66068](https://github.com/openai/codex/pull/66068), [PR 66163](https://github.com/openai/codex/pull/66163), [PR 66170](https://github.com/openai/codex/pull/66170)).
- **Permissions and settings:** permission requests moved to a namespace, and users can edit proposed settings ([PR 66134](https://github.com/openai/codex/pull/66134), [PR 66127](https://github.com/openai/codex/pull/66127)).

### llama.cpp

- **b13045** (plus 7 earlier builds): the server adds named tool support for Anthropic, fixes empty-string parameters for Qwen3-coder, and pins host experts with the `-lm auto` MoE cache ([b13045](https://github.com/ggml-org/llama.cpp/releases/tag/b13045)).
- **Regression, reported and unconfirmed:** Qwen4-35B-A3B dense-table OCR fell from 53–56/60 to 12–28/60 since commit 8f50b1db9 ([issue](https://github.com/ggml-org/llama.cpp/issues/33969)).

## 🛠️ Tools & Community

- **AWS Context** (now GA) gives agents a shared view of an organization across AWS analytics services and third-party data providers ([InfoQ](https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Two guardrail layers:** AWS Greenlight (preview) turns business and regulatory rules into enforced agent constraints via automated reasoning ([InfoQ](https://www.infoq.com/news/2026/12/aws-reinvent-2026-highlights/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)); Amplify's agent skill instead instructs agents to ask before production deploys or deletions ([InfoQ](https://www.infoq.com/news/2026/12/aws-amplify-relaunch-postgres/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
  **Take:** An instruction is advice to the model; use enforced constraints for anything that must not happen.
- **AWS Amplify relaunch:** hosting, managed PostgreSQL, authentication and a Data API on one monthly plan, GA in nine regions; existing apps run unchanged ([InfoQ](https://www.infoq.com/news/2026/12/aws-amplify-relaunch-postgres/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Amplify pricing:** Basic free, Pro $20 a month, Pro Plus $45; a DEV post by Damien Gallagher says resources pause at usage limits instead of billing extra by default ([InfoQ](https://www.infoq.com/news/2026/12/aws-amplify-relaunch-postgres/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **New on HF trending:** an ISTA-DASLab Qwen4-35B-A3B GGUF quant enters at #6 with 721 likes and 0 downloads ([HF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)).
- **Also new:** google/cellgemma-e4b at #7 with 680 likes ([HF](https://huggingface.co/google/cellgemma-e4b)) and Qwen's own FP8 build of Qwen4-35B-A3B at #8 with 613 likes ([HF](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of Dec 6, 2026** (token volume, ranks unchanged): DeepSeek V4.1 Flash 1017 85.9T, DeepSeek V4.1 Flash 13.3T, GLM 5.3 Flash 12T, Hy4 flash 10.7T ([OpenRouter](https://openrouter.ai/rankings)).
- **Ranks 5–8:** Claude Opus 5.5 9.21T, GPT-6 Luna 7.42T, Kimi K3.1 Pro 4.78T, MiniMax M3.1 Flash 4.76T ([OpenRouter](https://openrouter.ai/rankings)).
- **What workers use AI for** (Gallup, Q2 2026, US employee AI users): writing and editing 51%, search or research 49%, general problem-solving 39%, coding assistance 16%, automation 16% ([Gallup](https://www.gallup.com/workplace/712736/organizational-adoption-jumps-six-points.aspx)).
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).

**Frontier-lab customer switching**

- **Token-spend share, Ramp businesses**, week ending Nov. 15, 2026: Anthropic 58.7% (49.3% week ending Nov. 1); OpenAI 37.2% (46.1%) ([Ramp](https://ramp.com/data/ai-index)).
  **Take:** A swing this large over two weeks needs to persist before it counts as a trend.
- **Switching:** a record 8% of firms changed AI model providers in September 2026 (three-month average); direction of flows not specified in source ([Ramp](https://ramp.com/data/businesses-are-changing-ai-model-providers-more-often)).

**Population usage over time**

- **Gallup, US employees, August 2026:** 53% use AI at least a few times a year, 32% a few times a week or more, 16% daily ([Gallup indicator](https://www.gallup.com/699797/indicator-artificial-intelligence.aspx)).
- **Prior Gallup wave, Q2 2026:** 52% used AI in their role, 30% a few times a week or more, 15% daily ([Gallup](https://www.gallup.com/workplace/712736/organizational-adoption-jumps-six-points.aspx)).
- **Census BTOS, US firms:** 19.8% used AI in the past two weeks as of May 3, 2026, within a 17%–20% range since December 2025 ([Census](https://www.census.gov/library/stories/2026/05/ai-use-businesses.html)).
- **Pew, US adults,** Feb. 17–23, 2026: 49% use AI chatbots (34% in 2024) and 24% use them daily ([Pew](https://www.pewresearch.org/internet/2026/06/17/americans-and-ai-2026-chatbots-smart-devices-and-views-on-impact/)).

**Enterprise adoption and spend**

- **Ramp, US businesses, October 2026:** 56.8% adopted AI overall; Anthropic 44.8%, OpenAI 40.6% ([Ramp](https://ramp.com/data/ai-index)).
- **Organizational integration:** 47% of US employees said in Q2 2026 their employer has integrated AI tools, up from 41% the prior quarter ([Gallup](https://www.gallup.com/workplace/712736/organizational-adoption-jumps-six-points.aspx)).

### Installed Hardware Base

- **Units by chip family** (H100/H200/GH200, B200/B300, GB200/GB300, AMD MI-series, TPU, Trainium, Inferentia): deployed, installing and announced counts not specified in source this week.

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Senate Banking inquiry into Nvidia, Dec. 3:** Chairman Tim Scott pledged to find out "how this happened, when this happened, and who knew what and when they knew it" and demanded records be preserved ([PBS](https://www.pbs.org/newshour/politics/3-takeaways-from-nvidia-ceo-jensen-huangs-senate-testimony), [transcript](https://www.techpolicy.press/transcript-of-nvidia-ceo-jensen-huangs-testimony-before-the-senate-banking-committee/)).
- **Smuggling:** Huang said he now believes computers with Nvidia chips are being smuggled, and said the supply chain is very complicated ([PBS](https://www.pbs.org/newshour/politics/3-takeaways-from-nvidia-ceo-jensen-huangs-senate-testimony)).
- **Cross-party distrust:** Republican Sen. Pete Ricketts told Huang "I don't believe a single word that you say" ([PBS](https://www.pbs.org/newshour/politics/3-takeaways-from-nvidia-ceo-jensen-huangs-senate-testimony)). Per Zvi, citing WSJ reporting, nearly every committee Republican said they did not trust his answers ([Zvi](https://thezvi.substack.com/p/congress-roasts-jensen-huang)).
- **Next:** some lawmakers want Nvidia board members and Commerce Secretary Howard Lutnick subpoenaed; Lutnick is set to appear Dec. 17 ([PBS](https://www.pbs.org/newshour/politics/3-takeaways-from-nvidia-ceo-jensen-huangs-senate-testimony)).
  **Take:** Anyone buying or reselling Nvidia systems should expect closer end-customer scrutiny while this runs.

### Executive & Agency

- **White House:** President Trump posted that the federal investigation into Nvidia "should be strong, tough, and concise" ([PBS](https://www.pbs.org/newshour/politics/3-takeaways-from-nvidia-ceo-jensen-huangs-senate-testimony)).
- **Leadership:** Trump pushed Nvidia's board to reinstate Huang after he resigned ([PBS](https://www.pbs.org/newshour/politics/3-takeaways-from-nvidia-ceo-jensen-huangs-senate-testimony)). Per Zvi, Trump also said "a pardon for Huang is always an option" ([Zvi](https://thezvi.substack.com/p/congress-roasts-jensen-huang)).

## 🔌 US Power Grid Capacity

**Constrained regions**

- **PJM auction opens Dec. 9:** consumer advocates from five states asked FERC to postpone it and strip data center load from the forecast; PJM opposes a delay ([Energy Choice Matters](https://www.energychoicematters.com/news/consumer-advocates-file-ferc-complaint-to-delay-2029-2030-pjm-capacity-auction-s)).
- **Status:** FERC had not yet ruled, per Latitude Media ([Latitude](https://www.latitudemedia.com/news/pjms-most-awkward-capacity-auction-yet/)). The market monitor and seven states had also urged delay ([Utility Dive](https://www.utilitydive.com/news/ratepayer-advocates-pjm-market-monitor-capacity-auction/875165/)).
- **Cost stakes:** PJM's market monitor says the 2029/2030 auction will likely clear at the maximum price, adding $5 to $10 billion of data center costs ([Market monitor](https://www.monitoringanalytics.com/reports/PJM_State_of_the_Market/2026/2026q3-som-pjm-sec1.pdf)).
  **Take:** This auction is where forecast data center demand turns into ratepayer bills, including demand that may never be built.

**Major infrastructure projects**

- **McCloud gas plant**, El Paso, Texas (366MW, approved): Enchanted Rock's build on a 31-acre plot beside Meta's campus is expected to take ten months; reports suggest 813 gas generators ([DCD](https://www.datacenterdynamics.com/en/news/texas-puc-approves-366mw-natural-gas-facility-for-up-to-1gw-meta-data-center-in-el-paso-texas/)).
- **Cost and coverage:** local reports say Meta pays construction and operating costs until grid connection, expected within five years; the campus needs more than 1GW at full buildout ([DCD](https://www.datacenterdynamics.com/en/news/texas-puc-approves-366mw-natural-gas-facility-for-up-to-1gw-meta-data-center-in-el-paso-texas/)).
- **JV contributions:** BlackRock provides $4.9bn in cash; Meta provides $2.3bn in land and construction-in-progress ([DCD](https://www.datacenterdynamics.com/en/news/texas-puc-approves-366mw-natural-gas-facility-for-up-to-1gw-meta-data-center-in-el-paso-texas/)).

### Regional Capacity & Timeline

| Region | Peak/capacity | Headroom |
|---|---|---|
| PJM | 138,318 MW procured | 6,831 MW short |
| ERCOT | Not specified | Not specified |
| MISO | Not specified | Not specified |
| SPP | Not specified | Not specified |
| CAISO | 46,844 MW | Not specified |
| NYISO | Not specified | Deficit 2033 |
| ISO-NE | Not specified | Not specified |
| Southeast non-ISO | Not specified | Not specified |
| Northwest | Not specified | Not specified |
| Southwest | Not specified | Not specified |

Sources: [PJM](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20260714-pjm-capacity-auction-procures-138318-mw-of-generation-resources.pdf), [CAISO](https://www.caiso.com/generation-transmission/resource-adequacy/2026-summer-loads-and-resources-assessment), [NYISO](https://www.nyiso.com/-/press-release-nyiso-report-identifies-first-ever-statewide-resource-deficiency)

- **PJM:** the July 14, 2026 auction for 2028/2029 fell short of the reliability requirement, with a 14.7% reserve margin ([PJM](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20260714-pjm-capacity-auction-procures-138318-mw-of-generation-resources.pdf)).
- **ERCOT:** large-load queue of 466 GW in June 2026, 90.2% data centers ([ERCOTQueue](https://www.ercotqueue.com/charts/large-load)). The Batch Zero report is due December 10 ([Modo Energy](https://modoenergy.com/research/en/us-data-center-moratorium-midterms)).
- **NYISO** (Nov. 18, 2026): statewide deficiency starts at approximately 225 MW in 2033 and exceeds 1,850 MW by 2036 ([NYISO](https://www.nyiso.com/-/press-release-nyiso-report-identifies-first-ever-statewide-resource-deficiency)).
- **NYISO large loads:** approximately 2,700 MW total, comprising: 1,700 MW data centers and 1,000 MW manufacturing ([NYISO](https://www.nyiso.com/-/press-release-nyiso-report-identifies-first-ever-statewide-resource-deficiency)).
- **CAISO:** 50%-probability peak forecast of 46,844 MW in 2026, rising to 52,940 MW by 2030 ([CAISO](https://www.caiso.com/generation-transmission/resource-adequacy/2026-summer-loads-and-resources-assessment)).
- **Southeast:** Georgia Power's large-load pipeline was 73,100 MW, with 12,400 MW committed, as of March 2026 ([Georgia PSC](https://services.psc.ga.gov/api/v1/External/Public/Get/Document/DownloadFile/226607/107887)).
- **Southwest:** April–August 2026 hydro output was 19% below a year earlier; Arizona planned 3.2 GW of battery storage for 2026 ([EIA](https://www.eia.gov/todayinenergy/detail.php?id=67205)).
- **Baseload and transmission:** new baseload dates and transmission project capacities by region are not specified in source this week.

**Changes vs last week**

- **ERCOT queue:** ~410 GW (March 26, 2026) to 466 GW (June 2026) in the tracked data ([ERCOTQueue](https://www.ercotqueue.com/charts/large-load)).
- **Newly tracked:** NYISO's first statewide deficiency finding ([NYISO](https://www.nyiso.com/-/press-release-nyiso-report-identifies-first-ever-statewide-resource-deficiency)) and the push to delay PJM's auction ([Utility Dive](https://www.utilitydive.com/news/ratepayer-advocates-pjm-market-monitor-capacity-auction/875165/)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data, weekly data</small> | 60 | 453k | 67.3k | 93.9k | 359k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 85.9k | 24.7k | 0 | 85.9k |
| **Sonnet 5.5**<br><small>writing</small> | 21 | 42 | 298 | 1.60M | 129k |
| **Total** | **83** | **539k** | **92.3k** | **1.69M** | **574k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
