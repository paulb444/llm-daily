---
layout: issue
title: "LLM Industry Daily — December 18, 2026"
date: 2026-12-18 08:00:00 -0500
teaser: "Anthropic reportedly pauses wider internal Model 7 deployment and delays next frontier training"
---
# LLM Industry Daily — December 18, 2026


## ⚡ What Matters Today

- **Anthropic reportedly pauses wider internal Model 7 deployment and delays next frontier training.** Gadgets Now reports a raised misalignment risk rating too ([Gadgets Now](https://gadgetsnow.indiatimes.com/artificial-intelligence-news/dario-amodeis-one-word-60-minutes-answer-and-anthropics-model-7-risk-update/articleshow/136721340.cms)). Anthropic says its controls might not detect a clandestine Model 7 copy if it used full capabilities, with no such attempt observed ([Cointribune](https://www.cointribune.com/en/ai-anthropic-warns-of-security-risks-of-model-7/)).

  **Take:** A delayed training run moves Anthropic's roadmap, and possibly compute plans, not just internal tooling.
- **Pentagon seeks an additional $50bn for AI compute.** The Washington Post, citing current and former US officials, reports it would mainly fund combat and intelligence uses, via DCD; NSA and Pentagon declined comment ([DCD](https://www.datacenterdynamics.com/en/news/us-pentagon-seeks-50bn-additional-budget-for-compute-report/)). **Take:** Defense demand would compete with commercial buyers for scarce builds; a former official says construction capacity is mostly tapped.
- **Mistral secures €229m ($245.09m) in state-backed debt for Les Ulis compute.** Lenders include Bpifrance and BNP Paribas, with the French state backing via Bpifrance Assurance Export; Mistral targets 200MW across Europe by end of 2027 ([DCD](https://www.datacenterdynamics.com/en/news/mistral-ai-secures-229m-in-state-backed-debt-funding/)). **Take:** A state guarantee lowers capital costs for a European lab and offers other governments a template.
- **Meta disputes Wired's report on its 2026 capacity target.** Wired reported a risk of missing by 847MW, shrinking to around 300MW per a source; Meta's Andy Stone says '26 capacity is met, and Dave Brown said "vast majority" ([DCD](https://www.datacenterdynamics.com/en/news/meta-denies-reports-it-is-behind-data-center-target-claims-to-have-achieved-annual-2026-goal/)). **Take:** The two Meta statements differ in wording, leaving room for a gap.
- **Stanford HAI survey: 83% of US chatbot users call their use positive.** Of 1,853 users surveyed in November 2026, 79% report saving time, 44% saving money, 7% negative ([Stanford HAI](https://hai.stanford.edu/news/most-americans-who-use-ai-chatbots-say-theyre-benefiting)). **Take:** Self-reported benefit from current users says nothing on non-users; the 74% reporting both good and bad effects is the more policy-relevant finding.

## 💰 Business & Money

- **ABB** will invest $200m total, comprising: $110m for the Frosinone, Italy circuit-breaker center and about $90m across factories in seven other countries; separate from a $200m medium-voltage program announced in May ([DCD](https://www.datacenterdynamics.com/en/news/abb-to-invest-200m-to-bolster-european-production-capacity-of-critical-power-infrastructure-including-new-infinitus-dc-portfolio/)). **Take:** Electrical-gear suppliers are adding capacity betting data center demand outlasts a short cycle.
- **Sangrix** (formerly Bit Origin) signed $36.3m of securities purchase agreements at $1.264 per share, funding its move from crypto mining to AI infrastructure ([DCD](https://www.datacenterdynamics.com/en/news/sangrix-enters-into-363m-in-securities-purchase-agreements-to-fund-ai-pivot/)).
- **Colovore** gets up to $600m in staged preferred equity funding from Morgan Stanley Infrastructure Partners ([DCD](https://www.datacenterdynamics.com/en/news/morgan-stanley-to-invest-up-to-600m-in-ai-data-center-developer-colovore/)); see Data Center Infrastructure.

## 🚀 Model Releases & Research

- **SmolSwarm-9B:** Hugging Face reports four agents reach 76.0% on AoPS Bench using about 75,600 tokens per problem, versus 74.6% for sixteen base-model agents using about 360,000 ([HF blog](https://huggingface.co/blog/smolswarm)). **Take:** Training on team play matters: Solo-SFT raised solo accuracy to 54.2% from 50.5% but cut Team@4 from 69.8% to 60.6%.
- **Epoch AI:** GPT-6.3 Astra wins about 17% of Slay the Spire 2 Dread Mode runs, versus 35% for the top human it found and a 6.1% human sample average ([Epoch AI](https://epoch.ai/data-insights/slay-the-spire-2-dread-mode)).
- **IBM Granite Switch 4.1.2:** per IBM, the Decision adapter's 30B LoRA scores 67.6 on the Jev Decision Index, up from 53.8; adapters also ship as an MCP server for clarification, answerability, hallucination detection and citation ([HF blog](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2)).
- **Ai2 Molmo 3** pointing and segmentation heads were ported to vLLM; prefix caching, pipeline parallelism, speculative decoding and beam search are unsupported ([HF blog](https://huggingface.co/blog/allenai/molmo3-vllm)). **Take:** Granite Switch uses vLLM's new /v1/systemone endpoint without custom code while Molmo 3 needed hacks; vLLM absorbs some model-specific outputs but not others.
- **NVIDIA Nemotron 3.5 Transcribe:** per NVIDIA, an Arabic instruction cuts SADA word error rate to 45.27% from 56.55% with an English instruction; the runs used different hardware ([HF blog](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)).
- **Hugging Face Third-Party AI Evaluator Rolodex:** of 72 organizations, 31 have documented pre-release or embedded access, but only one of 16 child and consumer safety specialists does ([HF blog](https://huggingface.co/blog/mapping-evaluation-ecosystem)).
- **HF Daily Papers:** AASIST4, a speech deepfake detection study, has 233 upvotes ([HF paper](https://huggingface.co/papers/2612.23279)); Ageval is a framework for evaluating long-running agents, 5 upvotes ([HF paper](https://huggingface.co/papers/2612.28044)).

## 🏗️ Data Center Infrastructure

- **Amazon Canton**, Mississippi: 1GW at full buildout. Amazon says a CDM Smith plant will let it cool with 100 percent reclaimed wastewater, saving an average of 83 million gallons of potable water a year, within a $154 million regional water and sewer investment; completion fall 2027 ([DCD](https://www.datacenterdynamics.com/en/news/amazon-to-deploy-reclaimed-wastewater-cooling-system-at-up-to-1gw-mississippi-data-center-campus/)). **Take:** Reclaimed-water cooling answers a common local objection early.
- **Hyundai Saemangeum**, South Korea: data center capacity not specified in source; estimated cost 10 trillion won ($7.39bn), up from 5.8 trillion won; construction starts March 2027, completion 2029. A 200MW first solar phase is planned ([DCD](https://www.datacenterdynamics.com/en/news/hyundai-advances-plans-for-739bn-ai-data-center-and-200mw-solar-plant-in-saemangeum-south-korea/)). **Take:** A carmaker building training capacity for Physical AI suggests self-built compute is spreading beyond tech firms.
- **Colovore**, Reno, Chicago, Austin and Dallas-Fort Worth: size not specified in source; Morgan Stanley Infrastructure Partners commits up to $600m in staged preferred equity ([DCD](https://www.datacenterdynamics.com/en/news/morgan-stanley-to-invest-up-to-600m-in-ai-data-center-developer-colovore/)).
- **Humagrid AI**, Oman: three data centers at 300MW initial capacity each, per CEO Mattias Kaneteg's post; location and financing not disclosed. A November announcement cited 10MW per site ([DCD](https://www.datacenterdynamics.com/en/news/swedish-firm-signs-deal-to-build-three-300mw-data-centers-in-oman/)).
- **Poseidon DC**, Stockton, California: Nautilus sells the floating barge for $25 million total, comprising: $10 million cash at closing and $15 million seller-provided secured debt. Capacity is 6.5MW, possibly about 12MW in the first half of 2027 if a new contract is energized ([DCD](https://www.datacenterdynamics.com/en/news/nautilus-sells-floating-barge-data-center-in-california/)).
- **Project Bravo**, Eagan, Minnesota: Cologix wins approval for 10MW critical load and 6MW IT; exempt from Eagan's moratorium as under 20MW and more than 500 ft from homes ([DCD](https://www.datacenterdynamics.com/en/news/cologix-gains-approval-for-data-center-outside-minneapolis-minnesota/)).
- **Anax Power and GRC**, US and Canada: at least three 2MW immersion-cooled modular sites at gas pipeline stations in 2027-2028; the companies claim no water use. Locations not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/anax-power-and-grc-partner-to-deploy-modular-data-centers-powered-by-gas-pipeline-pressure/)).
- **Mistral Les Ulis**, south of Paris: capacity not specified in source; see What Matters Today. Also: Meta capacity dispute (What Matters Today) and Pentagon classified data centers (What Matters Today).

## ⚙️ Hardware & Chips

- **Eaton NeoCore:** 2MW, 15kV-class solid state transformer launches commercially, supporting loads up to 1,500VDC including 800VDC; Eaton says it is the first SST certified to the sixth edition of UL 2877 ([DCD](https://www.datacenterdynamics.com/en/news/eaton-launches-neocore-medium-voltage-solid-state-transformer-system/)). **Take:** Shipping SSTs move 800VDC rack designs from roadmap toward procurement.
- **SpaceX:** Reuters, citing two people briefed, reported a Broadcom co-designed AI chip fabricated by TSMC for mid-2028, via DCD; Musk says it is "not true" ([DCD](https://www.datacenterdynamics.com/en/news/elon-musk-denies-claims-that-spacex-is-co-designing-in-house-ai-chip-with-broadcom/)).
- **Micron** filed an 8-K under Item 2.02 (results of operations); figures not specified in source ([SEC](https://www.sec.gov/Archives/edgar/data/723125/000072312526000042/mu-20261217.htm)).

## 🤖 Coding Agent Changelog

### Claude Code
- **v2.1.352:** npm updates no longer replace a working install with a broken one when a download is cut off; headless and SDK sessions keep earlier conversation on resume; adds `/code-review --stack` for stacked branches ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)).
- **Reported, unconfirmed regression:** since 2.1.349, skills load from sibling repos in settings.local.json with no access-only option ([issue](https://github.com/anthropics/claude-code/issues/118452)).
- **Labeled regressions, version not stated, unconfirmed:** xhigh effort returns different numbers across sessions ([issue](https://github.com/anthropics/claude-code/issues/118463)); artifact download button missing in Projects ([issue](https://github.com/anthropics/claude-code/issues/118439)); artifact popup width capped ([issue](https://github.com/anthropics/claude-code/issues/118438)).

### pi
- **Merged:** Windows commands now run through the pi-env daemon ([PR](https://github.com/earendil-works/pi/pull/13301)); pi-roam Home first-run rework ([PR](https://github.com/earendil-works/pi/pull/13283)) and returning Home layout ([PR](https://github.com/earendil-works/pi/pull/13289)).

### oh-my-pi
- **v19.8.2:** quoted tool-call or edit syntax in files no longer executes; DeepSeek special tokens stripped on all hosts. Breaking: the stripping flag is removed ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.2)).
- **v19.8.1:** omp pass default is now DeepSeek V4.1 Flash with 1M context, up from 128K; xAI models quarantine bad tools instead of failing with HTTP 400; refresh-token-less OAuth logins no longer crash ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.1)).
- **v19.8.0:** new `stencil` provider with model discovery; WAV/MP3 audio attachments; Chrome for Testing tracks current Chrome Stable ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.0)).

### t3-code
- **Nightly 6418** (plus 5 earlier builds): GitHub accounts per owner or repository, Cohere Transcribe 2 local dictation, and a beta broadcast mode masking sensitive text during screen sharing ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17-nightly.20261218.6418)).

### Hermes
- **v1.0.7:** toggleable ghost-text next-prompt suggestions, faster chat opening and session switching, and an Inkling 2 Mini local-runtime option for 16 GB GPUs ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7)).
- **Canary v1.0.6:** Gateway /restart survives Windows Store updates; the TUI keeps unflushed sends after compaction ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6)).

### Codex
- **rust-v0.179.0:** Ctrl+X then o hides both TUI sidebars; command retries outside the sandbox need fresh approval; HTTP connections are reused across model requests ([release](https://github.com/openai/codex/releases/tag/rust-v0.179.0)).
- **Merged:** cloud conversation forks ([PR](https://github.com/openai/codex/pull/69107)); history and notes tools ([PR](https://github.com/openai/codex/pull/69018)) with hosted support ([PR](https://github.com/openai/codex/pull/69032)).

### llama.cpp
- **b13435** (plus 7 earlier builds): adds `--moe-cache-fit` to pick MoE cache arguments, plus Aion Instruct model support ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13435)).
- **Reported, unconfirmed regressions:** ROCm release build fails linking libggml-hip.so since PR #33180 ([issue](https://github.com/ggml-org/llama.cpp/issues/35080)); Vulkan coopmat1 flash attention gives wrong results on partial KV tiles since PR #33800 ([issue](https://github.com/ggml-org/llama.cpp/issues/35067)).

### vLLM
- **Merged:** Rust frontend logprob reporting ([commit](https://github.com/vllm-project/vllm/commit/420467313d5d66b4f5fc8695ae63439c5c95d9c5)) and Responses output_text logprobs ([commit](https://github.com/vllm-project/vllm/commit/6038f08e0638d82c2cacae8eea5c5bf228dce829)).

Compare: oh-my-pi's block on executing quoted tool-call syntax and Codex's fresh approval for out-of-sandbox retries both tighten what an agent may run unprompted. Hermes's Inkling 2 Mini runtime and t3-code's local dictation both push work onto the user's own hardware.

## 🏢 OpenAI

- **Global post-election report:** OpenAI says election interference attempts led to nearly 10,000 account bans, and a Democracy Works partnership answered 20M+ voter process questions. It also says it disrupted the Iran-origin "Bogus Bylines" operation in October ([OpenAI](https://openai.com/index/global-post-election-report)).

## 🛡️ Anthropic

- **Model 7 deployment pause:** see What Matters Today.

## 🛠️ Tools & Community

- **HF trending, new entries:** model mistralai/NemoChonk-Nano-95B-A7B-Preview enters at #3 ([HF](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)); Qwen4-35B-A3B GGUF variants from unsloth and AtomicChat enter at #7 ([HF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)) and #6 ([HF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)); dataset r3nzsec/air-ds-2026-001-artex-mizan-chain enters at #4 ([HF](https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter rankings** (as of Dec 17, 2026; changes in percent): DeepSeek V4.1 Flash 1017 is #1 at 75T tokens, +7%; DeepSeek V4.1 Flash 1214 is new at #2 with 63.6T; Muse Ember 1.1 (free) #3 at 19.8T, +365%; Claude Opus 5.5 #6 at 9.67T, -13%; GPT-6 Luna #7 at 8.69T, +8% ([OpenRouter](https://openrouter.ai/rankings)).
- **OpenRouter drop-out:** Kimi K3.1 Pro left the top 8 ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release December 15, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).
- **Stanford HAI:** 83% of 1,853 surveyed chatbot users (November 2026) call their use positive; see What Matters Today.

## ⚖️ Legislation & Regulation

### Executive & Agency
- **Google FTC settlement,** US: per EFF, Google will let schools choose search without AI features, and the FTC said Google "deceptively and unfairly" integrated Gemini into search without an off switch. EFF urges an off switch for all users; settlement terms come via EFF's advocacy post ([EFF](https://www.eff.org/deeplinks/2026/12/google-dont-stop-schools-give-everyone-choice-over-ai-search)). **Take:** Product-level opt-outs for AI search features are becoming a settlement remedy builders should plan for.

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Hang Xu** argues AI design tools go broad and complex first, so designers will decide which generated features to remove rather than what to build ([Simon Willison](https://simonwillison.net/2026/Dec/18/hang-xu/)). Opinion.
- **Gilad Edelman** argues AI-written literary submissions beat writers who work without AI, and that publishers' credibility, once undermined, may not be easily regained ([Simon Willison](https://simonwillison.net/2026/Dec/18/gilad-edelman/)). Opinion, from a quoted excerpt.

## 🎓 AI Conventions, Lectures & Best Practices

- **Hamel Husain and Antaripa Saha:** public benchmarks should not replace product evals. They cite Anthropic's Eugene Yan reporting at NeurIPS 2026 that stating Terminal-Bench 4's unstated requirements raised one model from 63% to 89%, and Epoch's review marking SWE-bench Verified, ARC-AGI-3 and Humanity's Last Exam as Flawed ([Husain blog](https://hamel.dev/blog/posts/benchmarks/)). **Take:** A vendor's headline benchmark score is weaker evidence than a team's own private eval set.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 64 | 452k | 80.3k | 106k | 346k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 105k | 27.1k | 0 | 105k |
| **Sonnet 5.5**<br><small>writing</small> | 19 | 38 | 176 | 1.33M | 102k |
| **Total** | **85** | **557k** | **108k** | **1.43M** | **553k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
