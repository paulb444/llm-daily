---
layout: issue
title: "LLM Industry Daily — December 2, 2026"
date: 2026-12-02 08:00:00 -0500
teaser: "Hut 8 signs 18-year, 7.2 billion dollar 200MW lease with an unnamed frontier AI developer"
---
# LLM Industry Daily — December 2, 2026


## ⚡ What Matters Today

- **Hut 8 signs an 18-year, $7.2 billion triple net lease for 200MW with an unnamed frontier AI developer.** The build-out uses existing energized, interconnected utility capacity and targets Q2 2027 ([DCD](https://www.datacenterdynamics.com/en/news/hut-8-to-kick-out-american-bitcoin-to-accommodate-7bn-lease-with-unnamed-ai-lab/)). **Take:** Energized interconnection is the scarce asset: a miner is paying to remove its own mining tenant so it can sign a lab for 18 years.
- **AWS makes Vera Rubin instances generally available and reaffirms two million more Nvidia GPUs by end-2028.** AWS states P7-VeraRubin UltraServers and P7-Rubin deliver 2.3x and 2.6x the GPU compute of P6e-GB300 and P6-B300 ([NVIDIA blog](https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/), [DCD](https://www.datacenterdynamics.com/en/news/aws-launches-nvidia-vera-rubin-ultraservers-and-instances-powered-by-rubin-gpus/)). CEO Matt Garman gave no GPU generation for the two million ([DCD](https://www.datacenterdynamics.com/en/news/aws-to-deploy-two-million-additional-nvidia-gpus-in-next-two-years/)). **Take:** AWS is not choosing between Nvidia and its own silicon; Nvidia volume is secured while Trainium4 is due in production in 2H 2027.
- **Moody's expects more than $1 trillion in capex from the five US hyperscalers and CoreWeave by 2027.** Its 2027 AI Outlook says cash generation will lag investment, so borrowing rises ([DCD](https://www.datacenterdynamics.com/en/news/moodys-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns/)). **Take:** Funding costs, not demand, may set the pace of the build-out.
- **AWS launches the Trainium3SR decode chip and the open-weight Ergo coding model.** AWS says Trainium3 handles prefill and Trainium3SR decode; Ergo is 1.1 trillion parameters at $1 and $3 per million input and output tokens ([DCD](https://www.datacenterdynamics.com/en/news/aws-launches-new-inference-chip-and-agentic-reasoning-model/)). **Take:** AWS now has its own frontier-scale coding model, priced to showcase its silicon; the weights are also available off AWS (see Coding Agent Changelog).
- **S&P downgrades Edged Compute's secured notes to BB from BB+; Fitch places its $1.3 billion senior secured notes on Rating Watch Negative.** ComEd power delays mean the 72MW Chicago ORD 01-2 site is likely not operational until Q2 2028, versus planned Q2 to Q4 2027 ([DCD](https://www.datacenterdynamics.com/en/news/edged-sees-credit-ratings-downgraded-due-to-challenges-at-chicago-data-center-project/)). **Take:** Utility energization dates are now a credit variable; ratings moved on a grid delay before any tenant walked.

Threads: lenders are pricing leverage and grid-delay risk even as leases and GPU commitments keep growing ([DCD](https://www.datacenterdynamics.com/en/news/moodys-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns/), [DCD](https://www.datacenterdynamics.com/en/news/edged-sees-credit-ratings-downgraded-due-to-challenges-at-chicago-data-center-project/), [DCD](https://www.datacenterdynamics.com/en/news/hut-8-to-kick-out-american-bitcoin-to-accommodate-7bn-lease-with-unnamed-ai-lab/)).

## 💰 Business & Money

- **Hut 8 / American Bitcoin buyout.** Hut 8 says it pays $25 million upfront plus further payments that could total approximately $435m; American Bitcoin expects about $243.4m, comprising ~$14m upfront and 36 monthly payments of ~$6.4m, as ~14.9 EH/s of mining capacity leaves. Each party's figure is stated separately; the source does not reconcile them with the lease ([DCD](https://www.datacenterdynamics.com/en/news/hut-8-to-kick-out-american-bitcoin-to-accommodate-7bn-lease-with-unnamed-ai-lab/)).
- **Hut 8 lease terms.** Two ten-year renewal options could take contract value to $21.3bn only if both are exercised; Hut 8 says the deal contemplates further AI deployments at other sites, subject to site-specific conditions ([DCD](https://www.datacenterdynamics.com/en/news/hut-8-to-kick-out-american-bitcoin-to-accommodate-7bn-lease-with-unnamed-ai-lab/)). **Take:** If those deployments materialize, miner-to-AI conversion becomes a pipeline rather than a one-off.
- **Moody's leverage detail.** The five largest US hyperscalers hold $2.8tn in commitments that adjusted debt excludes, including $1tn in data center leases not yet started; reported adjusted debt was $770 billion in mid-2026. The source does not say whether these figures overlap, so they are not summed ([DCD](https://www.datacenterdynamics.com/en/news/moodys-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns/)).
- **Moody's on bond pricing.** Moody's says some bonds are starting to trade like speculative-grade debt, citing a November case where Oracle bonds priced higher than US Treasury bonds ([DCD](https://www.datacenterdynamics.com/en/news/moodys-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns/)).
- **Edged credit details.** S&P sees about $42m of liquidity headroom. It cites rent credits of "about $19 million, rising to a maximum of $18m per month" if halls are over 90 days late (as reported; the figures look inconsistent) ([DCD](https://www.datacenterdynamics.com/en/news/edged-sees-credit-ratings-downgraded-due-to-challenges-at-chicago-data-center-project/)).
- **Edged Atlanta risk.** Both agencies flagged possible US restrictions on Chinese companies as a risk to the Alibaba lease at the 42MW Atlanta site; S&P sees no immediate impact ([DCD](https://www.datacenterdynamics.com/en/news/edged-sees-credit-ratings-downgraded-due-to-challenges-at-chicago-data-center-project/)).
- **GridAI Technologies** acquired Wyoming gas producer Pronghorn Resources for an estimated $140 million in stock. GridAI targets 300MW of power delivery in 2027; Pronghorn claims about 100 million cubic feet per day of gas, enough for 600MW of generation. Both figures are company claims ([DCD](https://www.datacenterdynamics.com/en/news/gridai-technologies-acquires-wyoming-natural-gas-firm-pronghorn/)).
- **Marvell** filed an 8-K on December 1, 2026 under Item 2.02, results of operations; figures not specified in source ([SEC](https://www.sec.gov/Archives/edgar/data/1835632/000110465926133339/tm2630233d3_8k.htm)).
- OpenAI's Bedrock credits: see OpenAI.

## 🚀 Model Releases & Research

- **Ai2 DR Tulu 2** is an open 4B deep research agent trained without distillation, released with the DR-Anything simulated-environment framework. Ai2 reports a 49.3 average across ten benchmarks versus Qwen3.5-397B-A17B's 50.2, and search API cost of $17.52 in simulation versus $4,548 live ([HF blog](https://huggingface.co/blog/allenai/dr-tulu2)). **Take:** Simulated environments cutting search cost by orders of magnitude make RL on research agents affordable outside big labs.
- **IBM Research CUGA** lifts GPT-OSS-120B on VAKRA multihop to 52.8% from 19%, and scores 33.4% on capability 4 versus 28.8% for GPT-5.5 with ReAct. A frontier model still leads on capabilities 1 to 3. Vendor claims from a single run ([HF blog](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra)). **Take:** DR Tulu 2 ([HF blog](https://huggingface.co/blog/allenai/dr-tulu2)) and CUGA argue from two directions, training environment versus harness design, that gaps to larger models can narrow; both rest on self-reported benchmarks.
- **Google DeepMind CellGemma** is an open (Apache 2.0) model on Gemma 4 E4B that predicts cell responses to drug candidates. It was trained on more than 564 million cell states and runs on a single workstation GPU ([DeepMind](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)).
- **HF Daily Papers:** Visual In-Context Reinforcement Learning (13 upvotes) ([HF paper](https://huggingface.co/papers/2612.01153)); Steering What VLMs Should See Beyond the Limits of Prompting (8 upvotes) ([HF paper](https://huggingface.co/papers/2611.39630)).
- Ergo: see top stories and Coding Agent Changelog.

## 🏗️ Data Center Infrastructure

- **Google Malaysia first campus**, Malaysia: 100MW, broken ground October 2024, expected complete this year. TNB and Google signed a non-binding MoU to explore hourly 24/7 clean energy, on-site or off-grid; Google plans $15 billion in Malaysia over 2027 and 2028 ([DCD](https://www.datacenterdynamics.com/en/news/tnb-signs-mou-with-google-to-develop-renewable-energy-in-malaysia/)).
- **Mousterian floating data centers**, river in Texas: two facilities of 50MW each, design complete, construction begins once the end-user contract is signed. Per Bloomberg, via DCD, Samsung Heavy's Kim Kyung-hee says Mousterian is in talks with a hyperscaler ([DCD](https://www.datacenterdynamics.com/en/news/hyperscaler-could-lease-floating-data-center-being-built-by-samsung-heavy-industries-and-mousterian/)).
- **Microsoft Mexico**: per Bloomberg, via DCD, Microsoft is evaluating oil and gas investment along the Gulf Coast and northern border. Darryl Willis calls Mexico "actually a sleeping giant"; capacity of its Querétaro and Ciudad Juárez sites is not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/microsoft-evaluating-oil-and-gas-opportunities-in-mexico-to-power-data-centers/)).
- **AtlasEdge LEV002**, Leverkusen, Germany: 4.4MW IT, topped out, launching next year. **VIE002**, Vienna: 8MW, fully pre-sold, ground broken, ready 2028. €150 million ($163m) financing covers VIE001 and VIE002; VIE003 (32MW) is planned ([DCD](https://www.datacenterdynamics.com/en/news/atlasedge-tops-out-leverkusen-data-center-breaks-ground-in-vienna/)).
- **Cooltec Systems Hall in Tyrol**, Austria: 4MW, expandable to 8MW on demand, €55 to €60 million ($59.7m to $65.1m), construction spring 2027, waste heat to district heating ([DCD](https://www.datacenterdynamics.com/en/news/cooltec-systems-announces-plans-for-data-center-in-the-state-of-tyrol-austria/)).
- **Magyar Telekom Budapest**, Asztalos Sándor Street, Hungary: first phase adds 1.15MW of electrical capacity by 1H 2028 ([DCD](https://www.datacenterdynamics.com/en/news/magyar-telekom-to-expand-data-center-in-budapest-hungary/)).
- Hut 8 200MW build-out, Edged ORD 01-2 (Chicago, 72MW) and GridAI Wyoming power: see Business & Money. AWS P7 Vera Rubin: see Hardware & Chips.

## ⚙️ Hardware & Chips

- **AWS P7 Vera Rubin specs.** AWS states each P7-VeraRubin UltraServer links 72 Rubin GPUs in one NVLink domain with 2.4x the memory bandwidth of P6e-GB300; P7-Rubin has eight GPUs and twice the bandwidth of P6-B300. Garman claimed the "world's largest fleet of Nvidia GPUs" and "installing an AI chip in our data centers every 14 seconds" ([DCD](https://www.datacenterdynamics.com/en/news/aws-launches-nvidia-vera-rubin-ultraservers-and-instances-powered-by-rubin-gpus/), [DCD](https://www.datacenterdynamics.com/en/news/aws-to-deploy-two-million-additional-nvidia-gpus-in-next-two-years/)).
- **AWS Ergo performance.** AWS claims over 400 output tokens/s on Trainium3 and up to 2,200 with Trainium3SR; NVIDIA says Ergo shows a 10x gain on Vera Rubin versus GB300. Trainium3SR is in limited preview ([DCD](https://www.datacenterdynamics.com/en/news/aws-launches-new-inference-chip-and-agentic-reasoning-model/), [NVIDIA blog](https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/)).
- **Cerebras and NVIDIA** will pair GB300 NVL72 with CS-3 now and Vera Rubin NVL72 with CS-4/CS-5 in 2027, coordinated by NVIDIA Dynamo ([ServeTheHome](https://www.servethehome.com/cerebras-and-nvidia-collaborate-on-disaggregated-inference-systems-for-low-latency-ai/)). **Take:** Like AWS's Trainium3 plus Trainium3SR ([DCD](https://www.datacenterdynamics.com/en/news/aws-launches-new-inference-chip-and-agentic-reasoning-model/)), this splits prefill and decode across silicon, but across vendors rather than within one stack. Cerebras also partnered with AMD in July 2026, positioning it as the fast-decode attachment to either GPU.
- **AWS Nitro v7** supports up to 1.6Tbps, four times v6, with 50 percent higher packet rate and ten times higher message rate. It debuts in the Graviton5 C9gn (up to 600 Gbps); six new Graviton5 instances launch ([DCD](https://www.datacenterdynamics.com/en/news/aws-launches-seventh-generation-nitro-card/)).

## 🤖 Coding Agent Changelog

### Claude Code
- **v2.1.334** no longer exits when a session holds a message it cannot display, showing a placeholder instead. It resends without the thinking setting on models that reject it, and plugins enabled via `--settings` or user settings now load on a new machine's second start ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)).
- **Regression**, reported and unconfirmed, introducing version unidentified: server-side quota metering drains the Max weekly limit 7x faster ([issue](https://github.com/anthropics/claude-code/issues/113511)). Also unidentified: VS Code new-look diff boxes no longer fixed width ([issue](https://github.com/anthropics/claude-code/issues/113502)).

### pi
- **Merged:** unloaded llama.cpp models appear in /model when autoload is enabled, using llama.cpp's context_length ([PR](https://github.com/earendil-works/pi/pull/12730), [fix](https://github.com/earendil-works/pi/pull/12736)); a JSON schema is published for mcp.json ([PR](https://github.com/earendil-works/pi/pull/12706)).

### oh-my-pi
- **v19.4.1** keeps reasoning and cache for GPT-6.2 Codex after compaction, and re-login clears org-rejected account blocks. Breaking: session headers are no longer inferred from base URL, and xAI now needs providerType: xai ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.1)). The release notes do not mention the pi changes above.

### t3-code
- **v0.1.14-nightly.20261202.5597** (and 3 earlier builds) lets you recover threads without losing conversations, steer running turns without canceling them, and retries failed autosaves from closed editors ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261202.5597)).
- **Compare:** oh-my-pi and t3-code both target lost mid-session state by different routes: oh-my-pi preserves reasoning and cache across compaction, t3-code preserves threads and edits across moves and crashes ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.1), [release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261202.5597)).

### Hermes
- **v0.23.6** moves Feishu, QQ Bot, DingTalk and Weixin adapters to plugins, auto-installed for existing homes, and makes /verbose the sole detail command. Breaking: ByteRover and RetainDB memory providers are removed ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6)).

### Codex
- **rust-v0.173.0** shares MCP connections by default, lets synchronous `PreToolUse` hooks set `onFailure` to `block`, and lets admins disable daemon updates with `features.daemon_updates = false` ([release](https://github.com/openai/codex/releases/tag/rust-v0.173.0)).
- **Foundational, merged:** the codex cloud and apply commands are removed ([PR](https://github.com/openai/codex/pull/65173)), and OpenAI sessions now default to auto-review ([PR](https://github.com/openai/codex/pull/65236)).

### llama.cpp
- **b12925** (and 7 earlier builds) speeds Vulkan soft_max and sum_rows on short rows (Hy4 flash decode 9.6 to 54.8 t/s at 16k), makes Jinja strip/trim handle Unicode whitespace, and validates V-type KV formats in SYCL flash attention ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b12925)).
- **Amazon Ergo model support** is merged, so the open weights run outside AWS ([PR](https://github.com/ggml-org/llama.cpp/pull/33485)).
- **Regression**, reported and unconfirmed, since PR #28898: convert_hf_to_gguf.py rejects DeepSeek-V4/V4.1 FP8 checkpoints ([issue](https://github.com/ggml-org/llama.cpp/issues/33508)).

### vLLM
- No release. **Regression**, reported and unconfirmed, since PR #64111: MiniMax-M3.1-Flash default image resize diverges from the checkpoint ([issue](https://github.com/vllm-project/vllm/issues/71220)).

## 🏢 OpenAI

- **OpenAI–AWS expansion at re:Invent.** GPT-6 Cyber via Daybreak Red and GPT-6 Sol and Luna via Daybreak Blue arrive on Bedrock, with GPT-6.2 Cyber coming soon. OpenAI offers up to $25 million in OpenAI-funded credits ($50,000 per eligible customer, expiring March 31, 2027). OpenAI says its models grew faster than any other provider on Bedrock in under 6 months ([OpenAI](https://openai.com/index/openai-aws-reinvent-2026)).
- **Take:** OpenAI is paying to win Bedrock customers in the same week AWS launched its own open coding model ([DCD](https://www.datacenterdynamics.com/en/news/aws-launches-new-inference-chip-and-agentic-reasoning-model/)), so the cloud shelf is contested even inside one partnership.
- **Forward deployment.** OpenAI says AWS and OpenAI are the first cloud provider and AI lab to jointly staff and deliver forward deployed engineering inside the customer's own environment ([OpenAI](https://openai.com/index/openai-aws-reinvent-2026)).

## 🛠️ Tools & Community

- **Astral ty 1.0** is recommended for production. Per Simon Willison, it is OpenAI's default type checker, with a median 24x speedup and 73% lower peak memory after migration (original source of figures not stated) ([Willison](https://simonwillison.net/2026/Dec/1/ty/)).
- **AWS Strands Factory** is an experimental open-source reference software factory (triage, bug repro, fixes, PR review) on Bedrock AgentCore; it refuses to start without a sandbox ([InfoQ](https://www.infoq.com/news/2026/12/aws-strands-rust-preview/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Cloudflare Kitesurf** (Apache 2.0) is an agent browser engine on Workers exposing Chrome DevTools Protocol; its README says it ships without authentication ([InfoQ](https://www.infoq.com/news/2026/12/cloudflare-kitesurf-open-source/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **NVIDIA OpenShell** integrates with self-hosted Claude Managed Agents. NVIDIA claims up to 20x faster agent security models on Groq 3 LPX; CrowdStrike is evaluating it (vendor claims) ([NVIDIA blog](https://blogs.nvidia.com/blog/gtc-washington-dc-justin-boitano-agents-security/)). **Take:** Strands requires a sandbox, OpenShell scopes permissions, and Kitesurf leaves authentication to the deployer: three different security defaults for agent infrastructure ([InfoQ](https://www.infoq.com/news/2026/12/aws-strands-rust-preview/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering), [InfoQ](https://www.infoq.com/news/2026/12/cloudflare-kitesurf-open-source/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Datasette 1.0a46** streams large CSV and TSV imports from the browser in batches ([Willison](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/)).
- **HF trending models:** Amazon-FMR/Ergo is new at #1 with 1150 likes ([HF](https://huggingface.co/Amazon-FMR/Ergo)); baidu/Unlimited-SVG rose to #2 from #5 ([HF](https://huggingface.co/baidu/Unlimited-SVG)); Inkling-2-Mini fell to #3 from #1 ([HF](https://huggingface.co/thinkingmachines/Inkling-2-Mini)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage
- **OpenRouter, as of Dec 1, 2026** (deltas are rank positions): DeepSeek V4.1 Flash 1017 stays #1 at 111T tokens; Hy4 flash is #2 at 20.7T; GPT-6 Luna #5 at 7.19T and Claude Opus 5.5 #6 at 7.1T, both unchanged. GLM 5.3 is new at #8 with 4.48T, replacing Kimi K3.1 Pro ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).
- **Ramp token usage:** Sunday made up 9.8% of weekly business AI token usage in Q4 2025 and 6.3% in Q3 2026, near the 6.5% Sunday share of card transactions. The authors read this as no sign of autonomous agents (article undated; the reading is the authors' interpretation) ([Ramp](https://ramp.com/data/no-sign-of-autonomous-ai-in-spending-data)).
- **Ramp engineering:** Inspect adoption reached 99%, up from 75%, and coding sessions are up sixfold since June, mostly from automations; an internal router cut the AI bill 30% (visible, non-paywalled portion only) ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation)). **Take:** Automation is real inside engineering but not yet visible in company-wide token timing ([Ramp](https://ramp.com/data/no-sign-of-autonomous-ai-in-spending-data)).

## ⚖️ Legislation & Regulation

### Rest of World
- **Spain:** after the Popular Party's election win, data center group SpainDC calls for repeal of the Royal Decree on data centers, approved a week before the results, and keeps its Supreme Court appeal and injunction request ([DCD](https://www.datacenterdynamics.com/en/news/spaindc-calls-for-the-repeal-of-the-data-center-decree-following-november-29/)). **Take:** Builders face a possible rule change, with the decree's energy, environmental and sovereignty requirements in question.

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Ed Zitron** (opinion) puts hyperscaler, Anthropic and OpenAI obligations at about $4.6 trillion, components not given in full. He cites the Fed's November Financial Stability Report for over $3 trillion in hyperscaler off-balance-sheet arrangements, and Anthropic's S-1 for over $895 billion in commitments, over $435 billion uncancellable ([Zitron](https://www.wheresyoured.at/the-rot-bomb-bubble/)).
- **Gary Marcus** argues investor-style total addressable market figures ignore competition and costs, and proposes a "Total Addressable Profitable Market" measure; he writes generative AI might prove a business where no parts ever make money (paywalled column, partial text) ([Marcus](https://garymarcus.substack.com/p/generative-ais-total-addressable)).

## 🎓 AI Conventions, Lectures & Best Practices

- **Jeff Smith, QCon London:** repo fingerprinting closes the "intelligence gap" between model output and codebase-specific knowledge, which he argues RAG cannot retrieve. He reports rule adherence of 83% and 72% and a 13% OpenClaw merge rate; Godot and pandas see drive-by AI submissions, NumPy, SciPy and scikit-learn do not (partial transcript) ([InfoQ](https://www.infoq.com/presentations/ai-coding-agents-repo-rules/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).

## 🔌 US Power Grid Capacity

- **SEIA** raised its 2030 US energy storage deployment forecast to 708 GWh, up 15.5% from six months earlier. The US installed 14.3 GWh in Q3 2026, 48.3 GWh year to date ([Utility Dive](https://www.utilitydive.com/news/seia-ups-5-year-us-energy-storage-forecast-amid-industry-tailwinds/876038/)).
- **Duke Energy Indiana** seeks a $431 million rate increase over four years, averaging 11% across classes and 13% for residential, from 2027 to 2030 ([Utility Dive](https://www.utilitydive.com/news/duke-energy-indiana-requests-431m-rate-hike-for-coal-plants-grid-upgrades/876004/)).
- **FirstEnergy Ohio** seeks about $392 million in additional revenue; PUCO staff recommend steep cuts. The article says PJM supply costs have spiked largely on forecast data center load ([Utility Dive](https://www.utilitydive.com/news/firstenergy-ohio-defends-rate-hike-request-ahead-of-public-hearings/875985/)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, data</small> | 62 | 462k | 91.7k | 106k | 356k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 98.2k | 33.5k | 0 | 98.2k |
| **Sonnet 5.5**<br><small>writing</small> | 24 | 48 | 195 | 1.97M | 121k |
| **Total** | **88** | **561k** | **125k** | **2.08M** | **575k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
