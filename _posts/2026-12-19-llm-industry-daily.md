---
layout: issue
title: "LLM Industry Daily — December 19, 2026"
date: 2026-12-19 08:00:00 -0500
teaser: "Louisiana approves Entergy's 6 billion gas build for Meta; Anthropic to block Claude from LLM pretraining research"
---
# LLM Industry Daily — December 19, 2026


## ⚡ What Matters Today

- **Louisiana approves Entergy's $16 billion Project Evest for Meta.** On Dec. 16 the PSC voted 4-1 for seven gas plants totaling around 5.3 GW, three battery projects and 250+ miles of transmission, under a 20-year minimum-bill contract ([Utility Dive](https://www.utilitydive.com/news/louisiana-psc-approves-52-gw-entergy-gas-plants-for-meta-data-center-campu/886172/)). **Take:** Staff's $480 million worst-case ratepayer benefit versus dissenter Davante Lewis's roughly $31 million shortfall shows the guarantee is still disputed.
- **Anthropic will block Claude from LLM pretraining research, starting with the next Opus.** Blocked work falls back to an earlier Claude, and the next major pretraining run is delayed at least six weeks ([Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)). **Take:** Outside researchers and rival labs absorb the cost of the cap.
- **Nvidia reportedly plans to lease, not sell, Vera Rubin GPUs to regional clouds.** According to Bloomberg, citing people familiar, via DCD: multi-year commitments, Nvidia takes the first $5 per hour of rental cost, providers charge up to $8; terms could change ([DCD](https://www.datacenterdynamics.com/en/news/nvidia-begins-to-lay-out-terms-for-regional-cloud-providers/)). **Take:** Smaller clouds keep only the gap between $5 and $8 per hour, while Nvidia controls where chips end up.
- **OpenAI ships GPT-Live-1.2 with full-duplex live video.** It is the default voice model for Plus, Pro, Business and Enterprise users, with video and screen sharing on iOS and Android; the API adds full-duplex video and speech_eagerness ([OpenAI](https://openai.com/index/introducing-gpt-live-1-2)). OpenAI says it beat or tied every model it evaluated on 4 of 5 video benchmarks. **Take:** Developers can build agents that watch screens and interrupt naturally; the benchmark lead is self-reported.
- **ERCOT pushes Texas Batch Zero large-load study results to October 8, 2027.** 344 loads requesting 180.1GW qualify; developers must commit by December 7, 2027 ([DCD](https://www.datacenterdynamics.com/en/news/ercot-pushes-texas-data-center-grid-connection-study-results-back-to-october-2027/)). **Take:** New Texas loads wait most of 2027 for their allocation, favoring projects that already hold connections or bring their own power.

## 🚀 Model Releases & Research

- **Epoch AI** reports Kimi K3 and GLM-5.3 write more like Claude Fable 5 than any other model across all four datasets, consistent with distillation, which the method cannot confirm; MiniMax M3.1 Flash resembles the GPT-5.6 models ([Epoch AI](https://epoch.ai/publications/evidence-of-distillation)). **Take:** Writing-style fingerprints are becoming a practical way to ask which frontier outputs feed which open models, even without proof.
- **Hugging Face Qwen4-35B-A3B Pi adapter:** one LoRA covers all three reasoning levels. At high effort it uses 21% fewer output tokens per solved attempt than the base model at low; both solve 69.3% on SWE-bench Pro Hard (avg@3) ([HF blog](https://huggingface.co/blog/qwen4-harness-adapters)). **Take:** Gains from GRPO training at one reasoning level did not reliably transfer to the others, which motivated training across all three levels.
- **HF Daily Papers:** FEAL, the First Exam for Agentic Laboratories, has 42 upvotes ([FEAL](https://huggingface.co/papers/2612.25628)); self-improving search agents via policy-guided task synthesis has 10 ([Search agents](https://huggingface.co/papers/2612.28290)).

## 🏗️ Data Center Infrastructure

- **Titan**, Stryama Industrial Park near Plovdiv, Bulgaria: 1.05GW total, comprising: 120MW phase one (€3 billion) and 930MW across three phase-two buildings (cost indeterminate), per Capital via DCD. Environmental assessments ruled unnecessary; Brinell Compute expected to acquire within weeks. Planned ([DCD](https://www.datacenterdynamics.com/en/news/power-requirements-for-ai-data-center-in-maritsa-bulgaria-rise-to-105gw/)).
- **Google Los Teros**, Canelones, Uruguay: launched, Google's second in Latin America after Chile; more than $850 million per Uruguayan government figures, including land and energy; power and PUE not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/google-launches-850m-data-center-in-uruguay/)).
- **Iren Mackenzie**, British Columbia: first managed Kubernetes cluster on Nvidia B300s handed to a customer; 80MW planned. Quarterly revenue $228m, up 66 percent sequentially, of which AI cloud $200m. The 100MW live figure may be company-wide ([DCD](https://www.datacenterdynamics.com/en/news/iren-launches-cloud-service-in-canada/)).
- **Apple Waukee**, Iowa: second building filed (195,330 sq ft); planning commission recommends approval; up to six buildings planned, almost 1.9 million sq ft at full build-out. Reportedly closed-loop cooling, no diesel generators ([DCD](https://www.datacenterdynamics.com/en/news/apple-files-to-build-second-data-center-in-waukee-iowa/)).
- **Zanica**, Lombardy, Italy: 279MW, planned. A citizens' committee claims, per Avvenire via DCD, the preliminary report omits water estimates; the mayor says the assessment was unnecessary ([DCD](https://www.datacenterdynamics.com/en/news/locals-warn-about-lack-of-impact-assessment-on-planned-lombardy-data-center/)).
- **Memmingen**, Bavaria, Germany: council unanimously advances three data centers on Metzeler Schaum land; approval process estimated at more than a year; no developer, cost or date named ([DCD](https://www.datacenterdynamics.com/en/news/town-council-in-memmingen-germany-advances-planning-process-for-three-new-data-centers/)).
- **PowerTel Manesar**, Haryana, India: 14MW launched after about Rs 440 crore ($47.6m); 250 racks expanding to 1,000 at 8kW to 22kW per rack ([DCD](https://www.datacenterdynamics.com/en/news/govt-data-centers-launch-in-india-and-south-korea/)).
- **Jeju AI data center**, Jeju Technopark Bio Center, South Korea: 0.3MW of compute with Nvidia GPUs including B300s, per Jemin via DCD; governor says a 40 MW-class site is planned ([DCD](https://www.datacenterdynamics.com/en/news/govt-data-centers-launch-in-india-and-south-korea/)).
- **Digital Energy**, Netherlands: greenhouse-colocated modules, 5-20MW per current site, 40-100MW in development per its website; company targets 1GW by 2030 and says deployments go live in six to 12 months. Company claims ([DCD](https://www.datacenterdynamics.com/en/analysis/gpus-in-greenhouses/)).
- **MettaDC–Trinland**, Karawang and Serpong (Tangerang), Indonesia: 50:50 joint venture for two initial sites; size not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/indonesias-mettadc-partners-with-local-real-estate-firm-for-two-data-center-projects/)).
- **Carrier Connect North York**, Toronto: 2.75MW, ten-year lease from January 2027 via PureColo, raising capacity under management from 11.7MW to ~14.5MW ([DCD](https://www.datacenterdynamics.com/en/news/carrier-connect-leases-data-center-in-toronto-canada/)).
- **Meta Richland Parish**, Louisiana: 5 GW campus, planned; Meta plans $50 billion total investment ([Utility Dive](https://www.utilitydive.com/news/louisiana-psc-approves-52-gw-entergy-gas-plants-for-meta-data-center-campu/886172/)). See What Matters Today.
- Also: Broadwing Energy Center and Perry Nuclear Station, see US Power Grid Capacity.

## ⚙️ Hardware & Chips

- **OpenAI–Etched:** OpenAI says its models wrote a Kimi-K3 Gated MLA kernel reaching 97% of roofline in 28 hours from documentation alone, with Etched's architecture absent from training data; DeepSeek-V3.1 671B decode improved 116% at C=256 ([OpenAI](https://openai.com/index/faster-inference-with-etched)). **Take:** If models can port kernels to unfamiliar chips in about a day, the software moat around incumbent accelerators thins.
- **ASUS UGen Intel Arc Pro B70:** 32GB GDDR6, 608GB/sec, 367 TOPS peak dense INT8, 310W; ASUS says it scales to four cards and 128GB ([ServeTheHome](https://www.servethehome.com/asus-ugen-intel-arc-pro-b70-review-b70-cranked-up-to-11/)).
- **Superheat I2C:** a "digital boiler" with two RTX 4090s, a 50-gallon tank and 4.2kW draw, reportedly about $15,000; owners can rent out spare GPU capacity ([DCD](https://www.datacenterdynamics.com/en/news/digital-boiler-startup-superheat-launches-gpu-powered-water-heating-system/)). **Take:** Like Digital Energy's greenhouse modules (see Data Center Infrastructure), it sells waste heat as a product, here at home scale.
- Nvidia's Vera Rubin lease plan: see What Matters Today.

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.353:** MCP-server skills are generally available; `claude -p --output-format json` adds `earlier_results`; Opus 4.1 retirement warnings added ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)).
- **Confirmed regressions** listed with this release: subagents start in an empty folder after the working folder is renamed or removed, and `--teleport` won't switch branch after an outside push (both since 2.1.348); an invalid managed sandbox value blocked all sites on macOS (since 2.1.352) ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)).

### pi

- **Reported, unconfirmed regression** since 0.87.1: openai-completions drops the user turn from Agent.prompt("") ([issue](https://github.com/earendil-works/pi/issues/13370)).

### oh-my-pi

- **v19.8.4:** pastes of 2000+ lines save to `local://` files; `edit` no longer adds stray blank lines; `bash` and `eval` survive mass file deletes ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.4)).
- **v19.8.3:** Chat Completions streams retry on mid-turn `server_error`; new `subq-systemone` judgment API. Breaking: Factory Droid provider removed ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.3)).

### t3-code

- **v0.1.17:** voice notes in the composer, terminal-launched pages open in the thread's Browser, GitHub account per owner or repository ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17)).
- **Reported, unconfirmed regression** since v0.1.17: the one-click Commit & push button is missing ([issue](https://github.com/pingdotgg/t3code/issues/60110)).
- **Nightly 6465** (plus 6 earlier builds): faster thread opening and workspace search; Windows Codex instances no longer corrupt the shared database ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261219.6465)).

### Hermes

- **Canary 20261219:** custom accent colors can be previewed and saved; unserved member homes pause queued turns instead of cancelling them; Gemini Helium added to the OpenRouter list ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261219T064340Z-v1.0.7)).
- **Merged:** shell hooks now wake idle sessions ([PR](https://github.com/NousResearch/hermes-agent/pull/173110)); opt-in cron run jitter ([PR](https://github.com/NousResearch/hermes-agent/pull/173108)).

### Codex

- **Merged:** a one-time model fallback after a cyber refusal ([PR](https://github.com/openai/codex/pull/69251)); model catalog refresh on ETag mismatch ([PR](https://github.com/openai/codex/pull/69310)). **Take:** The fallback is a new model-selection behavior; with Anthropic's fallback to an earlier Claude for blocked research (see What Matters Today), harnesses need to show which model actually answered.
- **Reported, unconfirmed regressions:** Windows desktop app-server crashes on every thread start since 26.1215.2850.0 ([issue](https://github.com/openai/codex/issues/69387)); Kimi subagent stops receiving tasks, working in 0.161.0 and failing in 0.177.4 ([issue](https://github.com/openai/codex/issues/69386)); elevated Windows sandbox fails since the command-runner path switch ([issue](https://github.com/openai/codex/issues/69384)).

### llama.cpp

- **b13510** (plus 7 earlier builds): Vulkan cm2 matmul no longer loses the device with odd batch strides; CUDA adds few-row MMQ for MXFP4; Muse Glimmer video frame sampling now matches Transformers ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13510)).

### vLLM

- **Merged:** GLM 5.3 Flash Blackwell TP8 decode, reporting a 32.2% end-to-end throughput improvement ([commit](https://github.com/vllm-project/vllm/commit/561f672f37291aba63730ca5a997852747b9693b)).
- **Reported, unconfirmed regression** since PR #74658: DSv4.1 SM90 decode inter-token latency rose from 10.2 to 11.9 ms ([issue](https://github.com/vllm-project/vllm/issues/75806)).

## 🏢 OpenAI

- **Intelligent UI:** ChatGPT answers with model-authored interfaces, compiled server-side into JavaScript that runs in an isolated sandbox on each client. First load tests more than doubled server CPU usage; Codex agents cut the added cost to a low single-digit percentage ([OpenAI](https://openai.com/index/how-we-built-intelligent-ui)).
  **Take:** Letting the model write the interface for each answer makes ChatGPT a runtime, with the sandbox as the security boundary.

## 🛡️ Anthropic

- **Safeguard disclosure:** Responsible Scaling Officer Sam McCandlish writes that since Claude Fable 5.2, released models have had targeted training changes to slow their LLM R&D gains, and that a June safeguard silently weakened responses, which he calls the wrong choice ([Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)). **Take:** The admission sets a disclosure standard users can now demand. Pretraining blocks: see What Matters Today.

## 🛠️ Tools & Community

- **HF trending, new entries:** Muse-Glimmer-1.5-30B enters models at #6 ([model](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)); NemoChonk-Flash-422B-A24B-Preview enters at #8 ([model](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)); the fable-5-coding-and-debugging-traces dataset enters at #3 ([dataset](https://huggingface.co/datasets/DSFFGFG456/fable-5-coding-and-debugging-traces)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of Dec 18, 2026 (changes in percent):** DeepSeek V4.1 Flash variants hold #1, #2 and #4: 1214 at 85.1T tokens (up from #2), 1017 at 66.6T (-9%), base at 11.7T (-8%). Muse Ember 1.1 (free) is #3 at 16.5T, +121% ([OpenRouter](https://openrouter.ai/rankings)).
- **Frontier labs and others:** GLM 5.3 Flash #5 at 10.6T (-26%); Claude Opus 5.5 #6 at 9.39T (-19%); GPT-6 Luna #7 at 8.68T (+9%); Hy4 flash #8 at 6.36T (-14%). Kimi K3.1 Pro dropped out of the top 8 ([OpenRouter](https://openrouter.ai/rankings)). **Take:** Token volume rewards cheap and free models, so these ranks say little about revenue.
- **Anthropic Economic Index:** latest release December 15, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Copyright Office:** per EFF, the funding bill Trump signed Dec. 12 gives the president control of the office; EFF's Joe Mullin argues entertainment companies, not AI firms, pushed for it and urges Congress to reverse it ([EFF](https://www.eff.org/deeplinks/2026/12/copyright-office-belongs-library-not-presidents-hands)). **Take:** The office also decides DMCA Section 1201 exemptions, so leadership changes matter to AI builders.

### Judicial

- **State AGs v. AI labs:** reportedly, per Zvi citing the NYT, New Mexico, Rhode Island, Kentucky and New Hampshire filed a 110-page suit in the District of Rhode Island against OpenAI, Anthropic, Google, Meta, SpaceX, Alibaba and others, alleging public nuisance, negligence and child privacy violations. Per Axios as cited by Zvi, they seek an expedited injunction halting new-model training ([Zvi](https://thezvi.substack.com/p/state-attorneys-general-sue-to-halt)). **Take:** If granted, an injunction would bind training runs directly, outside any federal statute; the request is only reported so far.

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Stanford HAI** experts predict, for 2027: Angèle Christin expects protests against AI to keep growing; James Landay expects wide acceptance that AI affects early-career jobs, with 22- to 25-year-olds in AI-exposed jobs employed at much lower rates ([Stanford HAI](https://hai.stanford.edu/news/what-will-happen-in-ai-in-2027-eight-predictions-from-stanford-hai-experts)). These are predictions, not events.
- Local data center opposition: see Zanica in Data Center Infrastructure.

## 🔌 US Power Grid Capacity

- **Louisiana, Project Evest:** Entergy says Meta contributes more than $4 billion in aid of construction for interconnecting lines and substations; the PSC separately voted 4-1 to let Entergy Louisiana acquire the 1.26 GW gas-fired Cottonwood Generating Facility in Texas ([Utility Dive](https://www.utilitydive.com/news/louisiana-psc-approves-52-gw-entergy-gas-plants-for-meta-data-center-campu/886172/)). Main story: see What Matters Today.
- **ERCOT, Texas:** after Gov. Greg Abbott ordered a review, ERCOT preliminarily disqualified 18 projects (11.2GW) and approved 234 projects totaling 155.6GW; 89 percent of 232 reporting data centers plan closed-loop cooling, and 104 facilities gave no water value ([DCD](https://www.datacenterdynamics.com/en/news/ercot-pushes-texas-data-center-grid-connection-study-results-back-to-october-2027/)).
- **Broadwing Energy Center**, Decatur, Illinois: construction begins on a 400-MW gas plant with carbon capture, serving Google data centers and ADM; operation due 2030. Backers say it could be the first of its scale in the US; Jefferies estimates over $7,000/kW, as backers have not disclosed cost ([Utility Dive](https://www.utilitydive.com/news/construction-begins-on-large-gas-plant-with-carbon-capture-possibly-a-firs/886295/)).
- **EIA nuclear uprates:** operators plan about 1,049 MW by 2034, about 60% in PJM; EIA says PJM uprates are largely driven by utility power purchase agreements with big tech. Perry, Ohio adds 213 MW in July 2031 ([EIA](https://www.eia.gov/todayinenergy/detail.php?id=68644)).
- **Columbia Generating Station**, Washington: Energy Northwest plans a 162 MW uprate in 2031, 14% of current summer capacity, approved and financed by the Bonneville Power Administration ([EIA](https://www.eia.gov/todayinenergy/detail.php?id=68644)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, data</small> | 57 | 421k | 88.3k | 107k | 313k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 110k | 27.3k | 0 | 110k |
| **Sonnet 5.5**<br><small>writing</small> | 21 | 42 | 149 | 1.67M | 116k |
| **Total** | **80** | **530k** | **116k** | **1.77M** | **539k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
