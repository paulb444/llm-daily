---
layout: issue
title: "LLM Industry Daily — December 17, 2026"
date: 2026-12-17 08:00:00 -0500
teaser: "Anthropic signs 15-year lease for Macquarie's 55MW Sydney data center, worth over AU$3 billion"
---
# LLM Industry Daily — December 17, 2026


## ⚡ What Matters Today

- **Anthropic signs a 15-year sole-tenant lease for a Sydney data center.** Per Reuters via DCD, Anthropic will be sole tenant of Macquarie's 55MW IC3 SuperWest under a lease worth more than AU$3 billion (US$1.9bn), with a renewal option ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-signs-15-year-lease-for-macaquire-data-center-in-sydney-australia/)). **Take:** Anthropic is locking in long-dated, dedicated capacity outside the US, while its Nscale site depends on partners' financing ([DCD](https://www.datacenterdynamics.com/en/news/nscale-in-talks-with-google-for-possible-equity-investment-report/)).
- **Google DeepMind launches Gemini Titanium, a gated cyber model.** Approved partners get it via the new Fairwind Beacon tier at $6 per million input and $30 per million output tokens. DeepMind states 92.2% pass@1 on SEC-bench Pro and 5x more verified vulnerabilities than rivals in Chrome tests ([DeepMind](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)). **Take:** Cyber capability is becoming a priced, access-controlled product line; the contest is for enterprise security workflows, not benchmarks.
- **Epoch AI finds no plateau in paying for harder math.** Epoch AI reports about $4.5 million at API prices spent on GPT-6 Astra and GPT-6.2 Astra across 68 FrontierMath Erdős problems; solved share grows linearly in log budget. One $300 GPT-6.2 Astra attempt solved 12%, more than GPT-6 Astra at $9,600 by any method ([Epoch AI](https://epoch.ai/publications/inference-scaling-research-mathematics)). **Take:** Hard-problem results are partly a budget decision, yet a newer model beat far larger spend on its predecessor.
- **NBER: teacher-facing AI raises K-12 test scores.** Working Paper 36146 (Campos, Chyn, Lee, Singleton) finds district adoption raises math and English achievement, by 0.066 standard deviations after two years and 0.136 in middle schools; licenses cost a few dollars per student ([NBER](https://www.nber.org/system/files/working_papers/w36146/w36146.pdf), [MIT Blueprint Labs](https://blueprintlabs.mit.edu/research/the-effects-of-teacher-facing-generative-ai-national-k-12-evidence/)). **Take:** National evidence for AI that assists teachers gives districts a cost-benefit case, though this is an unrefereed working paper with observational estimates.
- **Google ships Gemini Live Duplex 1 for full-duplex voice and video.** Google reports it debuts #1 on the Artificial Analysis Speech-to-Speech Index and leads Full-Duplex-Bench v1.5 at 88.4%; Gemini Live 1 lifted Tau-Bench 3.0 Voice completion to 88.0% from 79.2% ([DeepMind](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)). **Take:** A 95% cached-input discount and 2000+ voices target real-time voice-agent builders, but Duplex 1 is primarily optimized for English.

## 💰 Business & Money

- **Nscale** update: Google reportedly discussed an equity investment in exchange for Nscale buying Google's TPUs, per Reuters via DCD citing a person familiar. Its IPO is delayed to next year, and the West Virginia project is paused pending funding ([DCD](https://www.datacenterdynamics.com/en/news/nscale-in-talks-with-google-for-possible-equity-investment-report/)). **Take:** Google using equity to win TPU buyers among neoclouds is a direct challenge to Nvidia's grip on that customer base.
- **Perimeter Compute** raised a $41 million seed led by Prelude Ventures to deploy inference hubs in US commercial office buildings, using excess power and underused floor space ([DCD](https://www.datacenterdynamics.com/en/news/edge-ai-provider-perimeter-compute-raises-41m-in-initial-seed-funding/)). **Take:** Perimeter (office power) and Highland's NextEdge (bus-depot power, [Utility Dive](https://www.utilitydive.com/news/highland-electric-fleets-adding-edge-compute-to-school-bus-yards/886071/)) make the same bet: put inference where grid capacity is already paid for.

## 🚀 Model Releases & Research

- **Epoch AI** also reports a 32-agent swarm with GPT-6.2 Astra solved 25% of the problems, matching a single agent working three weeks on the same budget ([Epoch AI](https://epoch.ai/publications/inference-scaling-research-mathematics)).
- **Kessler and Taubinsky**, per the NBER working paper abstract: AI forecasts on over 1,500 Amazon A/B tests improve prediction accuracy as much as a 38 percent larger sample. Not yet reported by major outlets ([NBER](https://www.nber.org/papers/w36129#fromrss)).
- **Fan and Restrepo**, per the NBER working paper abstract: automating core job tasks commoditizes a job, while automating peripheral tasks makes it winner-take-all. Not yet reported by major outlets ([NBER](https://www.nber.org/papers/w36136#fromrss)).
- **HF Daily Papers:** Lorikeet, a unified model for panoramic photography, perception and editing (11 upvotes), and PLAMI, robot agents for long-horizon manipulation (6 upvotes) ([Lorikeet](https://huggingface.co/papers/2612.26249), [PLAMI](https://huggingface.co/papers/2612.19034)).

## 🏗️ Data Center Infrastructure

- **IC3 SuperWest**, Sydney, Australia: 55MW, under construction. Macquarie's build cost was expected at about AU$1.1bn, and it secured AU$950m (US$608m) in debt; the source does not explain how these relate to the lease value ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-signs-15-year-lease-for-macaquire-data-center-in-sydney-australia/)).
- **Nscale West Virginia**, West Virginia: capacity not specified in source; paused until funding is secured, set to be leased to Anthropic ([DCD](https://www.datacenterdynamics.com/en/news/nscale-in-talks-with-google-for-possible-equity-investment-report/)).
- **Colt DCS London 4**, Hayes, London, UK: 31MW of IT capacity reached Ready for Service, a year after the original Q3 2025 target, and is fully let ([DCD](https://www.datacenterdynamics.com/en/news/colt-dcs-data-center-in-london-reaches-ready-for-service/)).
- **Project Clydesdale**, west of Owasso, Tulsa County, Oklahoma: 506-acre campus set for Google; first building topped out, capacity not specified in source. Beale dropped its Coweta project ([DCD](https://www.datacenterdynamics.com/en/news/beale-infrastructure-tops-out-data-center-outside-tulsa-oklahoma/)).
- **MPDC1**, Bronzeville, Chicago: planned 45MW of utility capacity for liquid-cooled GPUs; ground could break in 2027. Chicago's moratorium: see Legislation ([DCD](https://www.datacenterdynamics.com/en/news/plans-filed-for-45mw-data-center-in-chicago-illinois/)).
- **DataOne campus**, Vineland, New Jersey: 300MW, status unknown; 62 gas generators ran in June 2026, to be replaced by permanent fuel cells. Lawsuits: see Legislation ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-data-centers-in-new-jersey-and-france-face-lawsuits/)).
- **Microsoft Mulhouse**, France: planned; Alsace Nature states it would use 1,533 gigawatt-hours a year with 111 diesel generators on site ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-data-centers-in-new-jersey-and-france-face-lawsuits/)).
- **Calcore NRD#1**, Normandy, France: planned 22MW from Q4 2027. **GRD#1**, Gironde: 15MW from Q1 2028. Calcore states an 800MW Europe target, and separately lists 500MW across four French sites and 350MW in Finland; the source's figures do not reconcile ([DCD](https://www.datacenterdynamics.com/en/news/european-data-center-startup-calcore-secures-31m-in-pre-seed-funding/)).
- **Bridge–Itochu**, Japan: non-binding MoU; Bridge aims for "several hundred megawatts" over five to ten years, sites not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/bridge-dc-signs-mou-with-itochu-to-develop-data-centers-in-japan/)).
- **Highland NextEdge**, Massachusetts and Texas: school bus depot compute nodes; Massachusetts pilot running since May, Texas site energizes in January. CEO Duncan McIntyre says a typical depot can support 500 kW to 4 MW without stressing local grids ([Utility Dive](https://www.utilitydive.com/news/highland-electric-fleets-adding-edge-compute-to-school-bus-yards/886071/)).
- **Featherless and Roman AI**: new AI clouds, per company descriptions. Featherless (launched December 4) rents AMD MI325X GPUs; Roman AI (December 10, Florida) runs decode on SambaNova SN40L, with SN50 joining May 2027. Sites not specified ([DCD](https://www.datacenterdynamics.com/en/news/ai-clouds-roman-ai-and-featherless-launch/)).
- Also: Kameyama Plant No. 2 (see Hardware & Chips); Camus–PPL FlexConnect (see US Power Grid Capacity).

## ⚙️ Hardware & Chips

- **Renesas** will buy Sharp's Kameyama Plant No. 2 in Mie Prefecture, Japan, for 85 billion yen ($525 million) to make power semiconductors on 300mm wafers; transfer is scheduled for April 9, 2027 ([DCD](https://www.datacenterdynamics.com/en/news/renesas-signs-525m-agreement-to-acquire-japanese-chip-fab-from-sharp/)).
- **Azure Boost** now ships on every new VM series, with up to 400 Gbps networking; around 50 percent of Azure's fleet is enabled ([DCD](https://www.datacenterdynamics.com/en/news/azure-boost-hardware-now-available-on-every-new-microsoft-vm-series/)).
- **Samsung–KDDI** five-year AI-RAN deal: Samsung's XDU100 baseband on Intel Xeon 6 starts commercial deployment next year; Samsung claims 50 percent higher uplink and 30 percent higher downlink throughput in the initial phase ([DCD](https://www.datacenterdynamics.com/en/news/samsung-to-support-kddis-ai-ran-adoption-across-japan/)).

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.349** adds opt-in MCP server event subscriptions (beta), a built-in Claude Platform API-docs plugin, and `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the web-search model ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)).
- **Reported, unconfirmed regressions, version not stated:** renamed sessions break cross-session messaging ([issue](https://github.com/anthropics/claude-code/issues/118135)); Desktop browser cannot click, type or run JavaScript on claude.ai ([issue](https://github.com/anthropics/claude-code/issues/118134)); Windows paste fails ([issue](https://github.com/anthropics/claude-code/issues/118158)).

### pi

- **Merged:** live board view, canvas undo, Home onboarding, and Windows terminals via ConPTY ([board](https://github.com/earendil-works/pi/pull/13249), [undo](https://github.com/earendil-works/pi/pull/13254), [onboarding](https://github.com/earendil-works/pi/pull/13274), [ConPTY](https://github.com/earendil-works/pi/pull/13225), [follow-ups](https://github.com/earendil-works/pi/pull/13261)).

### oh-my-pi

- **v19.7.1** adds `/reload keep`, which reloads sources without invalidating the prompt cache; breaking: it replaces `/reload-plugins`. Also fixes Z.ai Coding Plan sign-in and adds `xiaomi-tts` ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.7.1)).

### t3-code

- **Nightly 6373** (plus 7 earlier builds): Git pushes can be cancelled, worktree subagents start in projects with over eight repos, and Codex threads run under restrictive org policies ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17-nightly.20261217.6373)).

### Hermes

- **v1.0.5** adds named SSH machines as agent devices and a `hermes machines` command ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.5)).
- **v1.0.6** keeps mobile push working in Cloud relay mode, reports Desktop crash recovery, and shrinks oversized images before sending ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6)).
- **Canary:** GPT-6.3 Astra Persistent reasoning is limited to its own routes; plugins can call Nous Portal ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261217T064500Z-v1.0.6)).
- **Compare:** Hermes's SSH machines, t3-code's worktree subagents and GitHub's Agent Host Protocol (Tools & Community) all decouple agent sessions from one client or machine; AHP alone is offered as an open standard.

### Codex

- **Merged:** persistent Guardian v3 shadow reviews and a shared Guardian thread, opt-in image blob storage, and a forced login method for app-server ([reviews](https://github.com/openai/codex/pull/68695), [thread](https://github.com/openai/codex/pull/68692), [images](https://github.com/openai/codex/pull/68704), [login](https://github.com/openai/codex/pull/68696)).

### llama.cpp

- **b13417** (plus 7 earlier builds): quantize gains degrade-one delta-KL allocation with `--target-size`, CPU decode no longer wakes the whole threadpool for skipped nodes, and Metal drops unneeded barriers ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13417)).
- **Reported, unconfirmed regressions since PR #34202:** slower generation with MTP plus tensor split, and a general performance drop ([issue](https://github.com/ggml-org/llama.cpp/issues/34943), [issue](https://github.com/ggml-org/llama.cpp/issues/35004)).

### vLLM

- **Merged:** trainer-managed pause and `stage_weights` APIs ([commit](https://github.com/vllm-project/vllm/commit/a3e3e9e93a81e8e18d46b53f48e5da5a584fffc5)).

## 🏢 OpenAI

- **Brex** is testing OpenAI's Daybreak for application security reviews, per an OpenAI customer story; no measured results are given ([OpenAI](https://openai.com/business/customer-stories/brex-daybreak-security-reviews)).

## 🛡️ Anthropic

- **Model Hardware Standard (MHS):** Anthropic, Arm and HHMI Janelia Research Campus are extending the research-preview standard, which lets agents control devices through one interface within per-device safety limits. They are preparing to open-source it, and AWS is adding support to Strands Agents ([Anthropic](https://www.anthropic.com/news/model-hardware-standard-arm)). **Take:** With Infineon, NXP and Universal Robots involved, MHS could become the MCP-style layer for physical devices.
- See Business & Money and Data Center Infrastructure for the Sydney lease and Nscale West Virginia site.

## 🛠️ Tools & Community

- **Hugging Face tokenizers v1.0.0** is up to 50× faster than 0.23 with the same ids in 99.99% of encodes, per Hugging Face, and adds WebAssembly bindings ([HF blog](https://huggingface.co/blog/tokenizers-v1-release)).
- **GitHub Agent Host Protocol** is an open protocol for carrying agent sessions across editors, devices and cloud, with libraries in Rust, TypeScript, Kotlin, Swift, .NET and Go ([InfoQ](https://www.infoq.com/news/2026/12/github-agent-host-protocol/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **New on HF trending:** model Swift-Qwen4-35B-A3B enters at #8, and dataset commoncrawl/atlantic-cc-v1.0 enters at #5 ([model](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B), [dataset](https://huggingface.co/datasets/commoncrawl/atlantic-cc-v1.0)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter rankings** (as of Dec 16, 2026; changes in percent): DeepSeek V4.1 Flash 1214 enters at #1 with 34.9T tokens. DeepSeek V4.1 Flash 1017 is #2 at 79.5T tokens (11%); Muse Ember 1.1 (free) #3 at 22.4T (>999%); GLM 5.3 Flash #5 at 12.2T (15%); Claude Opus 5.5 #6 at 10.3T (5%); GPT-6 Luna #7 at 8.76T (11%) ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release December 15, 2026; unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

### Enterprise adoption and spend

- Teacher-facing AI evidence in schools: see What Matters Today.

## ⚖️ Legislation & Regulation

### State

- **Georgia PSC**, Georgia: approved a stipulated agreement with Georgia Power making its largest customers, such as data centers, pay more of the fuel costs they cause; effective Jan. 1, with base rates frozen through at least 2028 ([Utility Dive](https://www.utilitydive.com/news/georgia-psc-orders-large-load-customers-to-cover-additional-fuel-costs/886040/)). **Take:** Fuel-cost allocation is a quieter ratepayer-protection lever than moratoriums and lets the state keep courting data centers.

### Local

- **Chicago**, Illinois: a 12-month data center moratorium proposed in September is yet to be finalized; see MPDC1 in Data Center Infrastructure ([DCD](https://www.datacenterdynamics.com/en/news/plans-filed-for-45mw-data-center-in-chicago-illinois/)).

### Judicial

- **Vineland, New Jersey:** residents filed a class action on December 2 against Nebius, Microsoft and DataOne over generator noise, seeking compensation and noise reductions ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-data-centers-in-new-jersey-and-france-face-lawsuits/)). **Take:** Gas generators used as bridge power now draw litigation, not just permit fights.
- **Mulhouse, France:** Alsace Nature and the Confédération Paysanne farmers' union filed two legal challenges in a Nancy court against Microsoft's planned data center ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-data-centers-in-new-jersey-and-france-face-lawsuits/)).

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **EFF** argues OpenAI's and Anthropic's new safeguards against helping develop cryptographic attacks are a mistake and urges both to change course; per EFF, the labs announced the safeguards jointly. The piece is opinion ([EFF](https://www.eff.org/deeplinks/2026/12/cryptography-research-ban-openai-and-anthropic-doesnt-make-us-safer)).
- **Hugging Face's first policy memo** argues open and closed models carry comparable security risks and recommends funding for open-model safety research and agent-trace transparency mandates; this is company advocacy, not regulation ([HF blog](https://huggingface.co/blog/huggingface/hugging-face-memo-series-security)). **Take:** EFF and Hugging Face both argue that restricting access does not reduce risk, while DeepMind's gated Titanium shows labs moving the other way ([DeepMind](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)).

## 🎓 AI Conventions, Lectures & Best Practices

- **Lan Chu (Rabobank)**, InfoQ talk on production RAG: switching from traditional OCR to agentic document understanding raised her retrieval accuracy from 72% to 90%, and section-based chunking reached 93%. She advises starting with simple chunking ([InfoQ](https://www.infoq.com/presentations/production-rag-retrieval-architecture-evals/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).

## 🔌 US Power Grid Capacity

- **Camus Energy–PPL:** Camus will deploy FlexConnect across PPL's footprint of more than three million customers in Pennsylvania, Kentucky, Virginia and Rhode Island; PPL reported a 35GW advanced-stage data center pipeline in November. Capacity not specified in source; deal scope not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/grid-management-firm-camus-energy-expands-partnership-with-pennsylvania-utility-ppl/)).
- **Highland NextEdge** and Georgia fuel-cost allocation: see Data Center Infrastructure and Legislation.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 92 | 580k | 98.0k | 179k | 401k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 106k | 24.9k | 0 | 106k |
| **Sonnet 5.5**<br><small>writing</small> | 12 | 24 | 120 | 705k | 101k |
| **Total** | **106** | **686k** | **123k** | **884k** | **608k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
