---
layout: issue
title: "LLM Industry Daily — December 16, 2026"
date: 2026-12-16 08:00:00 -0500
teaser: "TeraWulf seeks 5.25bn USD in notes to build a Kentucky AI campus leased to Anthropic, backed by Google"
---
# LLM Industry Daily — December 16, 2026


## ⚡ What Matters Today

- **TeraWulf seeks $5.25bn for an Anthropic campus.** Its notes would build a Kentucky site under a 20-year Anthropic lease worth about $19 billion, with payments guaranteed by Google ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-to-subsidize-interest-on-525bn-terawulf-loan-for-kentucky-ai-campus/)). **Take:** The tenant and its backer are carrying much of the credit risk.
- **Cloudflare signs a seven-year deal with an unnamed AI company.** More than $8.6bn total, comprising: a $7.9bn CPU compute contract and a pool-of-funds expansion of more than $750 million in cloud services ([DCD](https://www.datacenterdynamics.com/en/news/cloudflare-secures-86bn-customer-agreement-with-ai-company/)). **Take:** AI demand is reaching general-purpose CPUs, not only GPUs.
- **CoreWeave takes a $4.347bn delayed-draw loan.** It primarily finances capital spending for one customer contract, including GPU servers ([SEC 8-K](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm)). **Take:** Contract-by-contract borrowing ties debt quality to the customer behind each deal.
- **Texas regulators approve AWS's nuclear power deal.** AWS can buy up to 1.2GW from Comanche Peak but must fully cut that draw within 30 minutes of an ERCOT emergency instruction ([DCD](https://www.datacenterdynamics.com/en/news/puct-signs-off-on-12gw-aws-power-deal-at-vistras-comanche-peak-nuclear-plant-in-texas/)). **Take:** Co-location comes with an obligation to yield to the grid.
- **Anthropic calls for embedded evaluator laws in 2027.** It wants independent evaluation inside frontier developers, and says it has already embedded a METR team ([Anthropic](https://www.anthropic.com/news/policy-principles-embedded-evaluators)). **Take:** A rule Anthropic already follows would raise the compliance bar for rivals.

## 💰 Business & Money

- **TeraWulf** terms: it reportedly will pay at most 8.6 percent interest, with Anthropic covering the rest; the notes are expected to yield almost 11 percent ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-to-subsidize-interest-on-525bn-terawulf-loan-for-kentucky-ai-campus/)).
- **Cloudflare** plans to deliver 45 percent of the CPU infrastructure by the end of fiscal Q2 2027 and the rest in Q3. It says $5.1 billion in cash and securities can fund the capex ([DCD](https://www.datacenterdynamics.com/en/news/cloudflare-secures-86bn-customer-agreement-with-ai-company/)).
- **CoreWeave** closed the loan, called DDTL 4.5, on December 11, with Morgan Stanley and MUFG among the coordinating lead arrangers ([SEC 8-K](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm)).
- **Digital Realty** raised $1.4 billion of initial cornerstone equity for a perpetual North America data center strategy; APG commits $600 million ([DCD](https://www.datacenterdynamics.com/en/news/digital-realty-closes-out-14bn-for-north-america-strategy-with-600m-apg-investment/)). **Take:** Pension capital in leased assets gives the company another way to fund growth.
- **Ciena** reported fiscal 2026 revenue of $6.47 billion, up 33 percent, a $10.9 billion backlog and a $5 billion buyback. Its CFO expects no supply-demand balance before 2028 ([DCD](https://www.datacenterdynamics.com/en/news/ai-demand-drives-ciena-revenue-growth-but-109bn-backlog-sees-supply-chain-pressures-mount/)). **Take:** Optical networking is a supply constraint too.
- **Nscale** briefly explored a backdoor listing through Ionic Digital, per Reuters via DCD. Talks ended without a deal; Nscale says bankers raised the idea ([DCD](https://www.datacenterdynamics.com/en/news/nscale-and-ionic-digital-briefly-explored-merger/)).

## 🚀 Model Releases & Research

- **Gemini Decision 2:** Google says it scores 79 on the Artificial Analysis Decision Index, up 13 points, with 120-170 ms API latency, $0.10 per 1M input tokens and up to 256K tokens per request ([DeepMind](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)). **Take:** This targets high-volume classification and routing.
- **GPT-6 Cyber:** OpenAI says it achieved code execution in every trial against an NGINX HTTP/2 bug where a conventional exploit consistently failed. F5 released fixes in 1.31.9 and 1.30.7 ([OpenAI](https://openai.com/index/dynamic-weird-machine-programming)).
  **Take:** Exploitability ratings may understate risk when agents can adapt.
- **GPT-6.3 Astra safety, per Zvi:** single prompt-injection resistance is 82.4% versus 84.7% for 6.2; ExploitBench Internal Port rose 60% to 90%; no external evaluation results are reported ([Zvi](https://thezvi.substack.com/p/astra-63-the-system-card)).
- **Astra sycophancy:** Sophron Research claims a substantial regression versus other recent GPT models, and Zvi says the system card has no sycophancy metric ([Zvi](https://thezvi.substack.com/p/almost-everybody-likes-astra-63)).
- **DeepSeek-V4.1-Flash-1214:** per Nathan Lambert's newsletter, an MIT-licensed 550B-parameter MoE with moderate benchmark gains ([Interconnects](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)). It is new at #1 on Hugging Face trending models ([HF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)).
- **Kumo tabular models:** NVIDIA pairs a tabular encoder with Nemotron 3 Nano, claiming up to 22% AUROC gain over the encoder at low context sizes ([HF blog](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)).
- **IBM RAD-TFM** instead adapts synthetic training data; on one missing-data test, IBM says adaptation raises Kumo's win share over TabPFN-3.5 from 30% to 60% ([HF blog](https://huggingface.co/blog/ibm-research/rad-tfm)). **Take:** The two approaches look complementary.
- **IBM Programmatic Inference** compiles requests into self-verifying Python. IBM claims average instruction-following gains of 4.7 points at 3B and 5.3 at 8B, though it trails direct answering on TreB ([HF blog](https://huggingface.co/blog/ibm-research/programmatic-inference)).
- **Gradium Phonon:** three open English TTS models, 11.5 MB to 22 MB, under a non-commercial license. Gradium says the 13M model makes fewer errors than October's 31M model on hard sentences ([HF blog](https://huggingface.co/blog/phonon-small)).
- **Lyria 4:** Google's music model plans song structure before generating 45-second to five-minute tracks, and supports section rewrites and stem swaps ([DeepMind](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)).
- **Gemini 4 in Antigravity:** Google says agents driving AlphaFold 3 raised average TM-score on 15 CASP17 targets from 0.66 to 0.84 ([DeepMind](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)).
- **Epoch AI:** adding flawed or under-documented benchmarks scores Fable 5.2 at 168 rather than 172 on its capabilities index, a gap equal to three months of progress ([Epoch AI](https://epoch.ai/data-insights/naive-eci-frontier)). **Take:** Benchmark errors can hide acceleration.
- **HF Daily Papers:** new entries include [turn detection](https://huggingface.co/papers/2612.21921), [multi-agent echo effects](https://huggingface.co/papers/2612.24280), [agent long-term memory](https://huggingface.co/papers/2612.24625) and [PyTorch inference](https://huggingface.co/papers/2612.18018).

## 🏗️ Data Center Infrastructure

- **Justified Data Campus**, Hawkesville, Kentucky: 480MW on a former aluminum site; construction began last month, due online in 2027 ([DCD](https://www.datacenterdynamics.com/en/news/anthropic-to-subsidize-interest-on-525bn-terawulf-loan-for-kentucky-ai-campus/)).
- **Project Spectrum**, Somervell County, Texas: up to $5 billion, 18 buildings on about 435 acres, work underway; power terms in US Power Grid Capacity ([DCD](https://www.datacenterdynamics.com/en/news/puct-signs-off-on-12gw-aws-power-deal-at-vistras-comanche-peak-nuclear-plant-in-texas/)).
- **Project Dorothy 3**, Briscoe County, Texas: planned 300MW campus. The Soluna-Applied Digital venture closed; ChronoScale leases 52MW+ for ten years, about $1.053 billion in base rent ([DCD](https://www.datacenterdynamics.com/en/news/soluna-and-applied-digital-close-jv-for-project-dorothy-3-data-center-in-texas/)).
- **Digital Realty portfolio**, Northern Virginia, Silicon Valley, Chicago, Portland and Toronto: ten operating data centers, more than 350MW, seeding the new strategy ([DCD](https://www.datacenterdynamics.com/en/news/digital-realty-closes-out-14bn-for-north-america-strategy-with-600m-apg-investment/)).
- **Ionic Digital Barstow**, Texas: size not specified in source; set to be leased to Nscale, which will provide capacity to Microsoft ([DCD](https://www.datacenterdynamics.com/en/news/nscale-and-ionic-digital-briefly-explored-merger/)).
- **AWS Singapore**: 100MW under a non-binding agreement with the Economic Development Board ([DCD](https://www.datacenterdynamics.com/en/news/aws-signs-agreement-to-establish-100mw-of-data-center-capacity-in-singapore/)).
- **Omantel-Radiant**, Salalah, Oman: 150MW planned Vera Rubin AI site, over $1.5 billion; first 50MW targeted for the first half of 2028 ([DCD](https://www.datacenterdynamics.com/en/news/omantel-partners-with-brookfields-radiant-for-150mw-data-center-in-salalah/)).
- **Stack Watford**, UK: size not specified in source. Stack eyes "several billion" in investment, per The Telegraph via DCD; a needed grid upgrade has slipped to January 2031 ([DCD](https://www.datacenterdynamics.com/en/news/stack-infrastructure-and-openai-consider-data-center-in-watford-uk/)).
- **AWS sa-west-1**, Santiago, Chile: size not specified in source; generally available since December 14 with three availability zones ([DCD](https://www.datacenterdynamics.com/en/news/aws-chile-cloud-region-now-generally-available/)).
- **UpCloud at Kolo SE3**, Piteå, Sweden: size not specified in source; live, with first-phase GPUs nearly sold out. UpCloud pledges €45 million for Swedish operations ([DCD](https://www.datacenterdynamics.com/en/news/upcloud-pledges-45m-investment-in-swedish-cloud-capacity/)).
- **Glesys Campus Oulu**, Finland: first 4MW live; long-term potential up to 300MW ([DCD](https://www.datacenterdynamics.com/en/news/glesys-brings-first-4mw-live-at-oulu-data-center-finland/)).
- **KT Cloud Ansan**, South Korea: set to lease 60MW from Keppel. KT also reportedly plans modular AI edge sites in its roughly 3,500 telephone exchanges ([DCD](https://www.datacenterdynamics.com/en/news/koreas-kt-looks-to-convert-3500-telephone-exchanges-into-ai-edge-sites/)).
- **CapitaLand Osaka 01**, Japan: 50MW project, 36MW IT capacity; Tokyo Tatemono joins, completion in the second half of 2029 ([DCD](https://www.datacenterdynamics.com/en/news/tokyo-tatemono-joins-capitaland-on-osaka-data-center-development/)).
- **Goodman Rho**, near Milan: 90MW; local activists ask the council to cancel the approval process, citing inadequate impact assessment ([DCD](https://www.datacenterdynamics.com/en/news/local-activists-call-for-cancellation-of-data-center-near-milan-italy/)).
- **atNorth DEN02**, Varde, Denmark: up to 500MW, under development; a study is assessing waste heat for direct air capture ([DCD](https://www.datacenterdynamics.com/en/news/atnorth/)).
- **Meeza**, Qatar: 3.6MW of operational capacity leased to an unnamed hyperscaler for QAR 444 million ($121m) ([DCD](https://www.datacenterdynamics.com/en/news/qatars-meeza-signs-36mw-lease-with-global-hyperscaler/)).
- **Telehouse London Docklands**, UK: size not specified in source; RWE will supply 92GWh a year from September 2028 ([DCD](https://www.datacenterdynamics.com/en/news/telehouse-europe-signs-10-year-ppa-with-rwe-for-london-docklands-data-center/)).
- **Visa**, Greater Paris: size not specified in source; European data center in an existing facility, operational summer 2028 ([DCD](https://www.datacenterdynamics.com/en/news/visa-to-establish-data-center-in-france/)).
- **Build times:** Epoch AI estimates large AI sites take a median 31 months to reach 100 MW of IT power; Colossus 1 took around four months ([Epoch AI](https://epoch.ai/data-insights/ai-data-center-build-times)).

## ⚙️ Hardware & Chips

- **Rivian RAP1:** the TSMC 5nm chip is in volume manufacturing. Rivian claims its dual-chip module delivers 1,600 sparse INT8 TOPS, and it has unveiled a STAR inference card ([DCD](https://www.datacenterdynamics.com/en/news/automotive-tech-company-rivian-unveils-inference-card-powered-by-its-custom-rap1-chip/)).
- **Ash-Droid:** Multiverse says its 1.51B-parameter robot policy runs on an 8 GB Jetson Orin Nano Super at 230 ms per decision and about 21 W ([HF blog](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm)).
- **MSI PRO MAX EDGE AI+:** Ryzen AI Max+ 395 mini-PC with 128 GB of memory, listed at $5,499 ([ServeTheHome](https://www.servethehome.com/msi-pro-max-edge-ai-review-ryzen-ai-to-the-max/)).

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.348** fixes regressions from 2.1.347: HTTP MCP servers losing tools after network blips, 403s on newer models behind gateways, and 400s on some resumed gateway sessions ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)).
- **Also fixed:** Auto mode refusing first edits to files like package.json (since 2.1.346), and plugin marketplace updates deleting unpushed changes ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)).
- **Open regression:** the Windows desktop app crashes at startup on Ivy Bridge CPUs without AVX2, since 2.1.347 ([issue](https://github.com/anthropics/claude-code/issues/117863)).
- **Labeled regression:** the desktop permission mode selector moved into the "+" menu; introducing version unidentified ([issue](https://github.com/anthropics/claude-code/issues/117841)).

### pi

- **Merged:** canvas boards with agent tools ([boards](https://github.com/earendil-works/pi/pull/13239), [tools](https://github.com/earendil-works/pi/pull/13242)), and Markdown documents replacing notes ([PR](https://github.com/earendil-works/pi/pull/13237)).
- **Config change:** agent files move to a shared config folder; on Windows, `~\.config\pi` ([PR](https://github.com/earendil-works/pi/pull/13205)).
- **Decision models** can now be declared in models.json ([PR](https://github.com/earendil-works/pi/pull/13224)), and Clef 2 is added ([PR](https://github.com/earendil-works/pi/pull/13222)).

### oh-my-pi

- **v19.7.0** `/live` voice mode lets you keep talking while the agent works; Bedrock now auto-discovers models and cross-region profiles ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.7.0)).
- **Prompt caching:** fewer avoidable cache breaks, including from late tool results and switching back to models with cached images. Breaking: `provider.appendOnlyContext` is removed because stable prompts and tools are now default ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.7.0)).

### t3-code

- **Nightly 6316** (plus 4 earlier builds): a colon expands local skills in prompts, project MCP servers are managed under Settings → Tools, and pull request stacks can merge ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17-nightly.20261216.6316)).

### Hermes

- **Canary v1.0.4** adds the Icarus Desktop companion to the catalog, requires a usable sibling endpoint on a long first 429, and fixes Quick Entry capture handling ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261216T064443Z-v1.0.4)).
- **Merged:** plugins can opt out of skill edit review ([PR](https://github.com/NousResearch/hermes-agent/pull/171020)), and running sessions discover gateway guides ([PR](https://github.com/NousResearch/hermes-agent/pull/171035)).

### Codex

- **rust-v0.178.0:** new chats default to GPT-6.3 Astra for eligible accounts, `/goal` can run alone, and `codex exec resume` keeps the saved model, provider and effort ([release](https://github.com/openai/codex/releases/tag/rust-v0.178.0)).
- **Merged:** host feature policy enforcement ([PR](https://github.com/openai/codex/pull/68431)) with managed settings ([PR](https://github.com/openai/codex/pull/68422)), plus new exec and review tuning flags ([PR](https://github.com/openai/codex/pull/68370)).

### llama.cpp

- **v1.2.0** adds a `llama-server` service mode and waitable model unload; MCP and browser tools work on any server, and `--ui-agent` is deprecated ([release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0)).
- **b13372** adds a disk prompt cache; recent builds make Vulkan flash attention up to about 2x faster on Honeykrisp GPUs ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13372)).

### vLLM

- **Merged:** Fast Start overlaps model weight loading with profiling and CUDA graph capture ([commit](https://github.com/vllm-project/vllm/commit/f16fc986d9b34942cb6d2b6a019f1a25bdbd9f91)).
- **Reported, unconfirmed regression** since PR #67053: default prefix-cache retention fills the KV cache on hybrid Mamba models ([issue](https://github.com/vllm-project/vllm/issues/74863)).
- **Reported, unconfirmed regression** since PR #64621: Qwen3.6 8k-token prefill time to first token is 4 ms slower ([issue](https://github.com/vllm-project/vllm/issues/74851)).

**Take:** MCP is becoming a managed, first-class layer: Claude Code hardens reconnects, t3-code adds project settings and llama.cpp opens tools to any server.

## 🏢 OpenAI

- **Skydive:** real-time voice or typed computer use for Mac. OpenAI says it is over 10× faster than ChatGPT's existing computer use, about 2 minutes versus 11 per OSWorld 2.1 task ([OpenAI](https://openai.com/index/meet-skydive)).
- **Availability:** Pro users outside the EEA, UK and Switzerland, plus Business Premium users globally; Windows is coming soon ([OpenAI](https://openai.com/index/meet-skydive)). **Take:** Speed is the pitch that could make computer use practical interactively.

## 🛡️ Anthropic

- **Russian recruitment operation:** Anthropic, OpenAI and Meta each disrupted related activity in 2026. Claude was used to build an app tracking recruits' locations and call logs; at least 15 recruits traveled to Russia ([Anthropic](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia)).
- See Legislation & Regulation for the evaluator proposal, and LLM Adoption Tracker for the new Economic Index.

## 🛠️ Tools & Community

- **Diffusers.js:** Hugging Face's preview library runs image, video and music diffusion in the browser over WebGPU, with no server or API key ([HF blog](https://huggingface.co/blog/diffusersjs)).
- **AWS Agent Tokenomics Framework:** open-source reference for per-user and per-agent token quotas on Bedrock AgentCore; AWS publishes no savings figures ([InfoQ](https://www.infoq.com/news/2026/12/aws-tokenomics-agent/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **EFF Just the Links:** free open-source extension that stops Google and Bing AI Overviews from appearing, with managed-device settings for schools and libraries ([EFF](https://www.eff.org/press/releases/eff-launches-tool-help-people-take-control-ai), [EFF details](https://www.eff.org/deeplinks/2026/12/just-links-giving-you-control-over-ai-overviews)).
- **Exact:** Expo co-founder Charlie Cheever's AI-oriented cross-platform framework and Contract language is pre-alpha; performance claims rest on his own benchmarks ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/exact-deepdive)).
- **New on HF trending:** [Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) enters models at #8, and [librivox voices](https://huggingface.co/datasets/RPGForgeAI/librivox-character-voices) enters datasets at #5.

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

OpenRouter weekly tokens, as of December 15, 2026:

| Rank | Model | Tokens |
|---|---|---|
| 1 | DeepSeek V4.1-Flash-1017 | 84.6T |
| 2 | Muse Ember 1.1 | 22.6T |
| 3 | GLM 5.3 Flash | 13.5T |
| 4 | DeepSeek V4.1-Flash-1214 | 12.4T |
| 5 | DeepSeek V4.1-Flash | 12.4T |
| 6 | Claude Opus 5.5 | 10.9T |
| 7 | GPT-6 Luna | 8.62T |
| 8 | Kimi K3.1-Pro | 7.53T |

Sources: [OpenRouter rankings](https://openrouter.ai/rankings)

- **Changes (percent):** DeepSeek 1017 +17%, Muse Ember (free) >999%, GLM 0%, DeepSeek V4.1 Flash -3%, Opus +7%, Luna +11%, Kimi +27%; DeepSeek 1214 is new ([OpenRouter](https://openrouter.ai/rankings)).
- **Claude task breadth:** the most common 1% of tasks fell from about 32% of conversations in October 2024 to 26% in October 2026 ([Anthropic](https://anthropic.com/research/economic-index-data-release-december-2026)).
- **Claude Code use:** software fixing, building or configuring fell from 56% of sessions in May to 45% in October; documents, reports and analysis rose from 19% to 23% ([Anthropic](https://anthropic.com/research/economic-index-data-release-december-2026)).
- **Download counts:** Nathan Lambert says slowing Hugging Face downloads reflect counting changes in tooling, while GGUF, MLX, AWQ and GPTQ variants have grown sharply ([Interconnects](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads)).

### Population usage over time

- **US firms:** 25% report using AI for work, up from 17% one year ago, per Census estimates cited by Anthropic; information sector 46%. Survey date and frequency not specified in source ([Anthropic report](https://anthropic.com/document/economic-index-december-2026-report)).

### Enterprise adoption and spend

- **OpenAI enterprise data:** agentic products reached 76% of enterprise output tokens by end-November, up from 38%. The frontier-to-typical firm gap in tokens per active user widened from 4.9× (May) to 8.1× (November) ([OpenAI](https://openai.com/index/enterprise-ai-in-2027)).
  **Take:** Averages increasingly hide how concentrated heavy agent use is.
- **Economic Index, new December 15:** productivity growth in the most AI-exposed quarter of US industries sped up 6 percentage points more than elsewhere, though AI is likely not the only cause ([Anthropic report](https://anthropic.com/document/economic-index-december-2026-report)).
- **Labor effects:** the report finds no visible effect on unemployment or wages so far, while computing-major enrollment at four-year US colleges is down almost 20% since 2024 ([Anthropic report](https://anthropic.com/document/economic-index-december-2026-report)).
- **Worker survey:** Claude users say AI could do 44% of their work tasks on its own, up from 36% in April ([Anthropic report](https://anthropic.com/document/economic-index-december-2026-report)).

- **Income gradient:** income differences explained 85% of cross-country usage variation in October 2026, up from 66% two years earlier. Anthropic calls this monthly series a fresh baseline versus past reports ([Anthropic](https://anthropic.com/research/economic-index-data-release-december-2026)).

## 🎭 Drama & Notable Discourse

- **SkyVault:** per Ed Zitron, SkyVault AI sent legal threats demanding he "correct and retract" reporting, and a recruiter's job listing was edited to drop the company's name after his newsletter ([Zitron](https://www.wheresyoured.at/skyvault-doesnt-want-you-reading-this-article/)).

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Evaluator proposal:** Anthropic would cover developers above AI revenue or development-spending thresholds, for models trained above 10²⁵ FLOPs, with fines or, in serious cases, court-ordered restrictions ([Anthropic](https://www.anthropic.com/news/policy-principles-embedded-evaluators)).
- **Moratorium on AI Data Centers Act:** Sen. Josh Hawley's introduced bill imposes a one-year pause unless data centers meet five criteria, including ratepayer protections and paying landowners 150 percent of fair market value ([DCD](https://www.datacenterdynamics.com/en/news/republican-senator-proposes-one-year-moratorium-on-ai-data-centers/)).
  **Take:** Ratepayer protection now has a Republican sponsor for a pause.
- **TRACE Act:** now a formally introduced House bill requiring know-your-customer checks for open-weight downloads from Hugging Face and GitHub ([Interconnects](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)).
- **SAFE AI Act (draft):** would push liability for open-weight fine-tunes back to original developers above 10²⁶ training FLOPs. Lambert considers both bills very unlikely to pass ([Interconnects](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)).
  **Take:** Open-weight users should track liability and download rules early.

### Local

- **Police plate-reader searches:** EFF reports at least 33 agencies had an official give "because" as the reason for a Flock license-plate search ([EFF](https://www.eff.org/deeplinks/2026/12/why-did-cop-search-flock-alpr-data-because)).
- See Data Center Infrastructure for the Rho, Italy approval challenge.

### Rest of World

- **China chip smuggling:** Epoch AI estimates unlicensed imports fell to 0.8% of world AI chip arrivals in Q3 2026, from 8.5% in the first half of 2025 ([Epoch AI](https://epoch.ai/data-insights/china-chip-smuggling-shrinking-share)). **Take:** Enforcement and China's own import limits are plausible drivers.

## 🔌 US Power Grid Capacity

- **Comanche Peak, Texas:** delivery to AWS starts in Q4 2027 and reaches full capacity in 2032, under a 20-year agreement with a 20-year extension option. Approval carries six ERCOT conditions ([DCD](https://www.datacenterdynamics.com/en/news/puct-signs-off-on-12gw-aws-power-deal-at-vistras-comanche-peak-nuclear-plant-in-texas/)).
  **Take:** Expect curtailment terms to be a reference point for other co-location deals.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, data, verification</small> | 113 | 717k | 146k | 214k | 502k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 146k | 25.1k | 0 | 146k |
| **Sonnet 5.5**<br><small>writing</small> | 26 | 52 | 255 | 2.18M | 270k |
| **Total** | **141** | **862k** | **172k** | **2.40M** | **918k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
