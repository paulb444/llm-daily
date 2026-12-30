---
layout: issue
title: "LLM Industry Daily — December 30, 2026"
date: 2026-12-30 08:00:00 -0500
teaser: "Alphabet 8-K: attacker copied Gemini 4 Hydrogen and Carbon code from a testing environment"
---
# LLM Industry Daily — December 30, 2026


## ⚡ What Matters Today

- **Alphabet discloses an intrusion into a Gemini testing environment.** On December 24 and 25, 2026, an attacker used an employee credential to obtain copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon; Google reports no model tampering, insider involvement, or access to customer, user or training data ([Alphabet 8-K](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)). Helen Toner calls the announcement frustratingly vague ([Simon Willison](https://simonwillison.net/2026/Dec/30/helen-toner/)). **Take:** The filing says "code", not weights, and that gap decides severity; Toner's "first known case" framing applies only if weights were taken.
- **Anthropic capacity at TeraWulf spans New York and Kentucky.** Per DCD, Fluidstack's Lake Mariner capacity serves Anthropic, and the planned Hawesville, Kentucky campus is set for a 20-year Anthropic lease set to generate some $19 billion in revenue ([DCD](https://www.datacenterdynamics.com/en/analysis/from-coal-and-bitcoins-to-sandwiches-and-ai/)). **Take:** Anthropic is securing compute through neocloud intermediaries on former coal, crypto and smelter sites.
- **Data-center proposals cost county officials at the ballot box.** An NBER paper by Choi and Hong finds members of counties entertaining data centers were 24–38 percentage points less likely to seek re-election or lost primary votes in 2026; boards facing voters adopted moratoria in 2026 eleven times as often as others ([NBER](https://www.nber.org/papers/w36180#fromrss)). **Take:** Siting risk is now an electoral cost, not just a permitting delay.
- **NBER paper estimates firms build almost three times the efficient stock of AI compute.** Benmelech, Crouzet and Eberly attribute it largely to a business-stealing incentive; each excess dollar wastes 61 cents in AI hardware versus 23 cents in fiber, and AI hardware depreciates about seven times faster ([NBER](https://www.nber.org/papers/w36195#fromrss)). **Take:** Fiber overbuild was eventually used after fire sales; fast-depreciating GPUs leave little salvage, so overbuilt compute is mostly lost value.
- **SK hynix starts early mass production of 8-high 32GB HBM4E.** SK hynix says it completed HBM4E development and began mass production with the 8-layer 32GB part, as customer demand concentrates on 8-layer stacks ([Chosun](https://biz.chosun.com/en/en-it/2026/12/27/AZZNS4L4BVB27KENPFZFWTZ3NA)). **Take:** Pulling production forward shows accelerator customers still want memory bandwidth now, awkwardly beside today's NBER overbuild estimate.

Threads: voter backlash, overbuild estimates and fast-tracked on-site gas all point to rising political cost for the buildout.

## 💰 Business & Money

- **AI compute overbuild:** see What Matters Today. Authors argue excess fiber was eventually put to use after fire sales, so excess investment is a poor proxy for welfare losses ([NBER](https://www.nber.org/papers/w36195#fromrss)).

## 🚀 Model Releases & Research

- **Opus 5.6 review update, per Zvi (opinion):** Opus 5.6 tends to create many overly strict rules users did not ask for. On Vending-Bench 3, Astra 6.3 leads at $73,596 versus $55,424 for Opus 5.6. Zvi estimates the classifier upper bound, excluding refusals, at 1.2% of typical use cases ([Zvi](https://thezvi.substack.com/p/claude-opus-56-is-capable-but-troubled)).
- **Artificial Analysis ranking, per Zvi:** he reports Opus 5.6 on top at $11.45 per task versus Astra's $8.06 and Sonnet's $7.89. Not yet reported by major outlets; blogs cite $11.54–$11.56 for Opus 5.6, so treat costs as unsettled ([Zvi](https://thezvi.substack.com/p/claude-opus-56-is-capable-but-troubled)).
- **Anthropic pitch:** not yet reported by major outlets; blog coverage cites Anthropic's launch table showing Opus 5.6 ahead of Opus 5.5 and Sonnet 5.6 at half Opus 5.5's list price ([Zvi](https://thezvi.substack.com/p/claude-opus-56-is-capable-but-troubled)).
- **Gans (NBER):** cheaper compute retires context-specific expert rules but not knowledge applicable in every context; a firm learns what dropping a rule gains only by dropping it ([NBER](https://www.nber.org/papers/w36172#fromrss)).
- **Dou, Goldstein, Li, Yang (NBER):** Q-learning AI traders herd, and without private signals they underperform even naive humans when supply volatility is high ([NBER](https://www.nber.org/papers/w36170#fromrss)). **Take:** Both papers model learned agents without hand-built structure; Gans finds learning beats rules as compute gets cheaper, while the trading paper finds learned traders inherit the sophistication of the humans they train against.
- **HF Daily Papers:** Cast on locality-aware co-location for multi-agent LLM serving, 8 upvotes ([HF](https://huggingface.co/papers/2612.46239)); Hidden in the Picture on agents communicating secretly through images, 6 upvotes ([HF](https://huggingface.co/papers/2612.46990)); Helpful to the User, Harmless to Others? live-service benchmark, 4 upvotes ([HF](https://huggingface.co/papers/2612.39754)).

## 🏗️ Data Center Infrastructure

- **TeraWulf Lake Mariner**, Barker, Niagara County, near Buffalo, New York: around 500MW now, targeting 750MW once power is allocated, potential 1GW; under construction ([DCD](https://www.datacenterdynamics.com/en/analysis/from-coal-and-bitcoins-to-sandwiches-and-ai/)).
- **Lake Mariner tenants:** Core42 leases some 70MW, with AMD M300 GPUs in CB-1 (20MW) and CB-2 (42MW). Fluidstack leases CB-3 (42MW), CB-4 (162MW) and CB-5 (168MW); no total given in source ([DCD](https://www.datacenterdynamics.com/en/analysis/from-coal-and-bitcoins-to-sandwiches-and-ai/)).
- **TeraWulf Justified Data campus**, Hawesville, Kentucky: up to 401MW of IT capacity, planned, on a 750-acre former aluminum site bought from Century Aluminum in February 2026 for $200 million ([DCD](https://www.datacenterdynamics.com/en/analysis/from-coal-and-bitcoins-to-sandwiches-and-ai/)).
- **TeraWulf Cayuga**, Lansing, New York: 183-acre long-term ground lease signed in 2025; capacity not specified in source ([DCD](https://www.datacenterdynamics.com/en/analysis/from-coal-and-bitcoins-to-sandwiches-and-ai/)).
- **Cybastion planned African data centers:** non-binding MoU with Endeavor Energy for dedicated power. Endeavor has about 450MW operational, 700MW under development and a 1.5GW pipeline; site and size not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/cybastion-inks-mou-with-endeavor-energy-on-power-and-data-center-projects-in-africa/)).
- **Recycled Resources Bishop**, Kleberg County, Texas: see US Power Grid Capacity.

## ⚙️ Hardware & Chips

- **SK hynix HBM4E:** the 8-layer 32GB stack stacks eight individual DRAM chips; SK hynix supplied 12-layer 48GB samples to customers in June ([Chosun](https://biz.chosun.com/en/en-it/2026/12/27/AZZNS4L4BVB27KENPFZFWTZ3NA)). All figures are the company's own statements.

## 🤖 Coding Agent Changelog

### Claude Code

- **Regression, introducing version not stated:** the Windows desktop renderer crash-loops when opening Code sessions; reported, unconfirmed ([issue](https://github.com/anthropics/claude-code/issues/121525)).

### oh-my-pi

- **v19.9.0:** eval cells gain image, speech, audio, video and 3D workflows plus hosted jobs, and the `perl` builtin runs several times faster. Breaking: `generate_image` and `tts` are replaced by `media.*` calls ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.9.0)).
- **v19.8.16:** Claude on Stencil keeps the prompt cache across thinking-level changes and stops resending turns; Codex retries interrupted gateway streams; StepFun providers add Step 5 and DeepSeek V4.1 Flash ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.16)).
- **Regression since 19.8.16**, reported, unconfirmed: pasting on macOS segfaults omp ([issue](https://github.com/can1357/oh-my-pi/issues/25121)).

### t3-code

- **Nightly 20261230.7019** (plus 4 earlier builds): Office previews for PowerPoint, faster and lighter Antigravity threads on macOS and Linux, and file rewinds no longer overwrite newer edits ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.19-nightly.20261230.7019)).

### Hermes

- **Canary 20261230T064714Z** (plus 1 earlier build): ChatGPT-login Codex requests keep one WebSocket and send only new items, libolm adds a fail-closed fallback, and tables and prose break at `<br>` ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261230T064714Z-v1.1.2)).

### llama.cpp

- **b13815** (plus 7 earlier builds): MoE prefill is ~11% faster at 1024 tokens, OpenVINO NPU cache hits skip the compile lock, dflash reserve-buffer bloat is fixed, and prompt cache files are created mode 0600 ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13815)).

### vLLM

- **Merged:** EPLB for packed MXFP4 and NVFP4 ([commit](https://github.com/vllm-project/vllm/commit/f2d39f0a994bf1ea6c72fabd386669e59d0c519b)) and XPU DFlash2 Triton kernels ([commit](https://github.com/vllm-project/vllm/commit/62fa3d3dea555ba4269024536833221784372f0b)).
- **Take:** oh-my-pi's Codex stream retries and Hermes's single-WebSocket Codex requests both harden third-party harnesses riding ChatGPT/Codex sessions; llama.cpp's dflash fix and vLLM's XPU DFlash2 kernels push the same decoding path onto more hardware.

## 🛠️ Tools & Community

- **HF trending models:** TelegramMessenger/TinyASR enters at #1 with 2514 likes ([HF](https://huggingface.co/TelegramMessenger/TinyASR)); zai-org/GLM-5.4 rises to #2 from #5 ([HF](https://huggingface.co/zai-org/GLM-5.4)); Meta's Muse-Glimmer-1.5-30B falls to #4 from #1 ([HF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)); Qwen4-35B-A3B rises to #5 from #6 ([HF](https://huggingface.co/Qwen/Qwen4-35B-A3B)).
- **HF trending datasets:** nvidia/simready-assets enters at #2 with 3289 likes ([HF](https://huggingface.co/datasets/nvidia/simready-assets)); uchicagobooth/SWE-Decision enters at #5 ([HF](https://huggingface.co/datasets/uchicagobooth/SWE-Decision)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter** (as of Dec 29, 2026; token counts, movements are rank positions): DeepSeek V4.1 Flash 1214 leads at 121T tokens, then DeepSeek V4.1 Flash 1017 at 26.9T and Hy4.1 flash * (new) at 21.6T ([OpenRouter](https://openrouter.ai/rankings)).
- **OpenRouter, ranks 4–8:** DeepSeek V4.1 Flash 9.56T (down from #3), GPT-6 Luna 7.32T, GLM 5.3 Flash 6.5T, Muse Ember 1.1 5.93T, and Kimi K3.1 Pro 5.82T (new). Claude Opus 5.5 dropped out of the top eight (was #6) ([OpenRouter](https://openrouter.ai/rankings)).
- **What AI is used for, Anthropic-authored research:** an NBER paper by Anthropic employees using Anthropic-provided data analyzes 207,000 Claude and Claude Code research sessions plus a survey of 528 scientists. Usage skews to formal sciences and to data analysis and writing; the 20% of tasks AI performs best get two to four times the usage researchers' time predicts ([NBER](https://www.nber.org/papers/w36184#fromrss)). **Take:** Usage concentrates where models already excel; read it as Anthropic's own view of its own data.

## 🎭 Drama & Notable Discourse

- **Alphabet intrusion:** see What Matters Today. Helen Toner argues Google should say immediately whether weights were stolen ([Simon Willison](https://simonwillison.net/2026/Dec/30/helen-toner/)).
- **Claude Desktop "umber-finch" test:** Gary Marcus writes that the Windows test could collect mouse clicks, keystrokes and internet activity, and calls it spyware. He cites an X post by Addy Osmani saying it ran on some accounts to catch account farms and resellers, did not read chats, and was turned off ([Marcus on AI](https://garymarcus.substack.com/p/anthropic-has-lost-the-plot)). **Take:** The two accounts differ on characterization, not on the test's existence; the dispute is over what client-side monitoring is acceptable.

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Choi and Hong (NBER):** moratorium counties hold significant shares of proposed capacity and the best remaining sites, and stocks of developers building there underperform ([NBER](https://www.nber.org/papers/w36180#fromrss)). **Take:** Moratoria cluster where the best remaining sites are, so backlash constrains supply, not just timelines.

## 🎓 AI Conventions, Lectures & Best Practices

- **Simon Willison**, Datasette advent calendar retrospective: 25 videos totaling 2 hours 16 minutes, 20,164 views, median 647. He says Claude Opus 5.6 and GPT-6.3 Astra edited his last few videos, comparable to or slightly better than his own hand-editing ([Simon Willison](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/)).

## 🔌 US Power Grid Capacity

- **Recycled Resources Bishop**, Kleberg County, Texas (up to 129 gas turbines, planned): Public Citizen and FracTracker records show SpaceX paid the permit fees. TCEQ recommends approval but the permit is not formally approved; Rep. Greg Casar sent 14 questions seeking answers by January 4. Public Citizen argues consultation was shortened from 60 to 30 days, and environmental groups argue portable turbines could relocate without public consultation ([DCD](https://www.datacenterdynamics.com/en/news/texas-congressman-challenges-permitting-process-of-spacex-linked-gas-plant/)). **Take:** Relocatable on-site power could escape the siting scrutiny data centers now face.
- **Google DeepMind CANOS-PST and CANOS-Switch:** DeepMind claims they find transmission-bottleneck fixes up to 1,000 times faster than conventional optimization software, with CANOS-PST cutting total line overloads 31 percent in US simulations. Neither is deployed in live grid operations ([DCD](https://www.datacenterdynamics.com/en/news/google-deepmind-launches-two-ml-models-to-relieve-power-congestion-for-grid-operators/)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 77 | 487k | 84.5k | 120k | 367k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 77.6k | 21.0k | 0 | 77.6k |
| **Sonnet 5.5**<br><small>writing</small> | 14 | 28 | 129 | 794k | 89.5k |
| **Total** | **93** | **565k** | **106k** | **913k** | **534k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
