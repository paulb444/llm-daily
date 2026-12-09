---
layout: issue
title: "LLM Industry Daily — December 9, 2026"
date: 2026-12-09 08:00:00 -0500
teaser: "Nvidia files late 10-Q notice and discloses material weaknesses; Samsung to buy Modexus for 4.5bn"
---
# LLM Industry Daily — December 9, 2026


## ⚡ What Matters Today

- **Nvidia files a late-filing notice and discloses material weaknesses.** Nvidia said it cannot file its 10-Q for the quarter ended October 25, 2026 on time ([SEC filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm)), and disclosed material weaknesses in internal control over financial reporting ([CFO Dive](https://www.cfodive.com/news/nvidia-discloses-material-weaknesses-delays-10-q-Jensen-Huang/876614/)). Semafor, citing anonymous sources, says finance expects to finish Wednesday while some directors want more time ([Semafor](https://www.semafor.com/article/12/07/2026/nvidia-races-to-meet-earnings-report-deadline-as-directors-mull-further-delay)). **Take:** scrutiny has moved from Nvidia's statements to its control over its own numbers; a slip past Wednesday removes the reference point investors use to size AI spending.
- **Samsung to pay $14.5 billion for cooling vendor Modexus, formerly Modine.** DCD calls it the largest deal ever in cooling and Samsung's biggest overseas acquisition; closing is expected mid-2027, subject to shareholder approval, with both boards recommending ([DCD](https://www.datacenterdynamics.com/en/news/samsung-to-pay-record-breaking-145bn-for-cooling-vendor-modexus/)). **Take:** a chip and memory supplier would also own part of the thermal layer of AI data centers, letting it bundle more of each build.
- **Amazon releases Ergo, a 1.1T-parameter open-weight agentic model.** Only 55B parameters are active per token, with a 1M-token context window; weights are on Hugging Face under a bespoke free license, and Bedrock serves it via cross-region inference only ([InfoQ](https://www.infoq.com/news/2026/12/amazon-ergo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** the weights run anywhere, but the price case is made on Trainium3, so the model doubles as a funnel for AWS silicon.
- **California introduces AB 1 and SB 27; AB 1 would embed state evaluators inside frontier labs.** Both bills were introduced December 7; AB 1 would place state-assigned safety evaluators at large frontier developers with access to company systems ([StateScoop](https://statescoop.com/california-lawmakers-propose-sweeping-new-safeguards-for-advanced-ai-systems/), [CA AG](https://oag.ca.gov/news/press-releases/attorney-general-bonta-sponsors-ai-bills-urgently-needed-respond-evolving-risks)). **Take:** this moves California from labs publishing their own safety frameworks to the state reviewing practices from inside; WSJ names OpenAI and Anthropic among those that would host auditors ([WSJ](https://www.wsj.com/tech/ai/california-assure-act-ai-safety-law-3725ee23)).
- **EU designates Microsoft and Amazon cloud services as DMA gatekeepers.** On December 8 the Commission concluded its investigations; both companies have six months to comply, AWS says it will appeal, and Microsoft says ignoring Google Cloud and Gemini risks distorting competition ([DCD](https://www.datacenterdynamics.com/en/news/eu-antitrust-investigation-concludes-microsoft-and-amazon-are-gatekeepers/)). **Take:** obligations target the two clouds hosting much enterprise AI, while Google being spared gives Microsoft its framing for the appeal fight.

## 💰 Business & Money

- **Nvidia (update to the Dec 7 hearing story):** Sen. Warren said she would talk to Banking Committee colleagues about a DOJ referral of Jensen Huang; both outlets note no referral has been filed and committee support is unclear ([TechCrunch](https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/), [The Hill](https://thehill.com/homenews/senate/6258348-elizabeth-warren-jensen-huang-doj-referral/)).
- **Nvidia audit committee:** per Crypto Briefing, the Audit Committee concluded December 3 that earlier control assessments, including PwC's, should no longer be relied upon ([Crypto Briefing](https://cryptobriefing.com/pwc-reportedly-weighs-resigning-nvidia-auditor/)). The notice was filed Friday, December 4, about 45 minutes after the close, per The TechBag Journal ([TechBag](https://www.thetechbag.com/blog/nvidia-files-late-material-weaknesses-auditor-opinion)).
- **Samsung–Modexus supply ties:** DCD says GitHub data appears to show multibillion-dollar supply deals between Modexus and Google and AWS; customers are not officially disclosed. Modexus is NYSE-listed; Samsung bought German air-cooling firm FläktGroup last year ([DCD](https://www.datacenterdynamics.com/en/news/samsung-to-pay-record-breaking-145bn-for-cooling-vendor-modexus/)). **Take:** hyperscaler cooling contracts would run through Samsung after closing.
- **SEC 8-K, Item 5.02 (officer/director changes):** Meta, event December 3 ([SEC](https://www.sec.gov/Archives/edgar/data/1326801/000162828026077948/meta-20261203.htm)); AMD, event December 2 ([SEC](https://www.sec.gov/Archives/edgar/data/2488/000000248826000223/amd-20261202.htm)); Constellation Energy, event December 9 ([SEC](https://www.sec.gov/Archives/edgar/data/1868275/000186827526000125/ceg-20261209.htm)). Names and reasons not specified in source.

## 🚀 Model Releases & Research

- **Amazon Ergo** (see What Matters Today): Amazon reports it beats other US open-weight models on seven coding benchmarks and all open-weight models on four, and claims it is "50% faster than Kimi K3.1 Pro, at about 10% lower cost" on Trainium3 ([InfoQ](https://www.infoq.com/news/2026/12/amazon-ergo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Amazon is challenging Kimi directly for open-weight agentic coding, on its own hardware.
- **Google DeepMind Nano Banana 3:** per Google, it edits an isolated object while leaving the scene untouched, splits images into layers, and outputs SVG with live editable text; native 1K and 2K output ([DeepMind](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)). **Take:** layers and SVG target designer pipelines (Adobe and Figma are launch surfaces), not just chat images.
- **Gemini Decisions API vs OpenAI's:** one request takes up to 1,000 yes/no, choice and rubric questions; according to Google, median latency is 150–250 ms; $0.10 per million input tokens, no output charge. No context caching or Batch API ([InfoQ](https://www.infoq.com/news/2026/12/gemini-decisions-api/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** it follows OpenAI's October Decisions API on GPT-6 Luna, which lacks direct audio, video and PDF input; Google leads on multimodal input but lacks caching and Batch API.
- **Ai2 SPECTER3:** four embedding models from 270M to 4B parameters for papers and patents, reading up to 32,000 tokens versus 512 for SPECTER2; Ai2 reports 82.4% Recall@100 across 48 test sets versus 67.1% for SPECTER2 ([HF blog](https://huggingface.co/blog/allenai/specter3)).
- **Follow-up, CellGemma:** weights are Apache 2.0, and virtual screens helped prioritize compounds later tested in thyroid cancer cell lines, a cell-line proof of concept rather than a clinical result ([InfoQ](https://www.infoq.com/news/2026/12/cellgemma-google-deepmind/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **HF Daily Papers (new):** VLX-Decide, a multimodal-agent model, 6 upvotes ([paper](https://huggingface.co/papers/2612.11416)); AutoResearch Arena, a benchmark for auto-research agents, 2 upvotes ([paper](https://huggingface.co/papers/2612.10395)).

## 🏗️ Data Center Infrastructure

- **Adriatic DC1**, Bari, Puglia, Italy: 1GW campus; first-phase grid connection scaled from 200MW to 500MW and secured with Terna. Construction planned Q3 2027, subject to permits and anchor customers. About €2 billion ($2.16bn) is for the full multi-phase campus; capital not committed ([DCD](https://www.datacenterdynamics.com/en/news/plans-progress-for-1gw-ai-data-center-campus-in-southern-italy/)).
- **Viettel An Khanh (Hanoi) and Hoang Hoa Tham (Ho Chi Minh City):** 60MW combined across both sites, cabinets up to 60kW, operational. GreenNode leases 2MW for Nvidia B300 clusters from 2027; Viettel targets 20 data centers and 350MW by 2030 ([DCD](https://www.datacenterdynamics.com/en/news/viettel-launches-two-data-centers-in-vietnam-signs-mou-for-sovereign-ai-deployment/)).
- **Datagrid Makarewa**, Southland, New Zealand: 300MW planned campus. Transpower will build a 360MVA substation supplying 350MW, construction early 2027, completion 2028. Mercury and Meridian each invest $30 million and sign 140MW option agreements. Campus designed to reach 280MW by 2028 ([DCD](https://www.datacenterdynamics.com/en/news/datagrid-signs-deal-with-transpower-to-build-substation-for-planned-300mw-data-center-campus-in-southland-new-zealand/)).
- **Scala Tambore Campus**, São Paulo, Brazil: Cerebras deploys 32.5MW, its first in Brazil; the facility is not named. Cerebras has some 700MW secured for end-2027, 75 percent outside the US ([DCD](https://www.datacenterdynamics.com/en/news/scala-data-centers-to-host-cerebras-infrastructure-in-brazil/)).
- **Digital Realty Neuss campus**, Neuss, Germany: 65 acres bought from Speira for an undisclosed sum; up to 264MW across three buildings. First phase starts early 2029, with capacity in 2031 ([DCD](https://www.datacenterdynamics.com/en/news/digital-realty-acquires-65-acre-site-in-neuss-germany-for-up-to-264mw-data-center/)).
- **Bon Wier Innovation Park**, Newton County, Texas: up to $12.5 billion per Fox reporting, scope unclear. Reports cite more than 1.8GW of generation, possibly 3.3GW, unconfirmed; early 2027 targeted for initial power ([DCD](https://www.datacenterdynamics.com/en/news/clean-holding-company-plots-up-to-125bn-data-center-and-gas-power-plant-in-newton-county-texas/)).
- **TerraFlow AI Infrastructure Center of Excellence**, site undisclosed: Dell, Nvidia, WWT and DG Matrix pilot a 250MWh vanadium flow battery, per the companies ([DCD](https://www.datacenterdynamics.com/en/news/terraflow-energy-partners-with-dell-nvidia-wwt-and-dg-matrix-to-pilot-flow-battery-power-and-modular-data-center-infrastructure-for-ai/)).
- **Vertiv Al Hamra**, RAKEZ, UAE: second UAE plant for PowerBar busbars; Vertiv says it adds 120 percent regional capacity ([DCD](https://www.datacenterdynamics.com/en/news/vertiv-opens-uae-facility-to-manufacture-powerbar-busbar-systems-for-ai-data-center-sector/)).
- **Iran threat to Gulf sites:** Mohsen Rezaei told CNN Iran would target AI data centers if the US restarts the war; DCD reports Iran has already hit Oracle's Dubai Internet City building and three Amazon data centers in the UAE and Bahrain ([DCD](https://www.datacenterdynamics.com/en/news/iran-threatens-to-attack-us-data-centers-in-region-if-war-restarts/)). **Take:** Gulf AI capacity now carries explicit military risk, while Vertiv expands there.
- **Space Florida–Lonestar StarVault pilot**, Cecil Spaceport, Jacksonville: orbital storage of encryption keys aboard Sidus Space's LizzieSat; contract value undisclosed ([DCD](https://www.datacenterdynamics.com/en/news/florida-contracts-lonestar-for-taxpayer-funded-orbital-data-storage-pilot/)).
- **AWS Mississippi**, capacity not specified in source: Veolia's executive writes it is helping AWS develop a reclaimed-water cooling system (opinion piece) ([DCD](https://www.datacenterdynamics.com/en/opinions/the-ai-buildout-needs-water-and-it-cant-wait/)).
- **ZutaCore Z₂O** (sponsored, no site named): ZutaCore's chief product officer claims PUE 1.03 and around 75 deployments ([DCD](https://www.datacenterdynamics.com/en/marketwatch/why-a-two-phase-cooling-approach-could-change-everything/)).
- **Samsung–Modexus:** see Business & Money.

## ⚙️ Hardware & Chips

- **Marvell active electrical cables:** Marvell says its 1.6T cable on 30 AWG reaches up to 6m with a linear equalizer versus about 4m without; the equalizer uses about 2W, versus about 15W for each end's DSP module ([ServeTheHome](https://www.servethehome.com/marvell-is-now-selling-its-own-active-electrical-cables/)).
- **Beacon Photonics:** $20 million seed led by Playground Global with DCVC; integrates rare-earth gain into silicon photonics for AI and quantum ([DCD](https://www.datacenterdynamics.com/en/news/beacon-photonics-emerges-from-stealth-with-20m-raise-for-scalable-laser-technology/)).

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.340** adds a `lockedEffortLevel` managed setting so admins can lock effort level, and fixes plugins being turned off by an update, a 2.1.339 regression ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)).
- **Breaking:** accept-edits mode now asks before every `mv`; headless, background and scheduled runs need an allow rule such as `Bash(mv *)` ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)).
- **Regression, reported and unconfirmed:** Windows session start segfaults with Astrill VPN; worked in 2.1.332, broken since 2.1.340 ([issue](https://github.com/anthropics/claude-code/issues/115791)).
- **Regression, reported and unconfirmed:** Hangul syllables sometimes entered twice in xterm.js/WebView2 terminals on Windows; introducing version not stated ([issue](https://github.com/anthropics/claude-code/issues/115772)).

### pi

- **Merged:** model ranking and labels ([PR](https://github.com/earendil-works/pi/pull/12926)).

### oh-my-pi

- **v19.4.9 follow-up:** `python` bash commands start in milliseconds, and extensions can start background jobs and subagents with `ctx.startAsyncJob()` and `ctx.startAgent()` ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.4.9)).

### t3-code

- **v0.1.16 nightly** (build 5967, plus 5 earlier) adds a Subagents panel to watch and inspect running subagents, pop-out threads (beta) in their own desktop windows, and a custom desktop frontend ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16-nightly.20261209.5967)).
- **v0.1.15 follow-up:** client connections no longer start Xwayland on Linux, and fixed-time scheduled tasks no longer skip their slot ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15)).

### Hermes

- **canary.20261209:** context compression aborts when all summary routes fail with HTTP 5xx, `stt.openai.base_url` is honored with an environment API key, and the background compaction trigger is forwarded through the Codex app-server ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261209T065445Z-v1.0.0)).

### Codex

- **rust-v0.175.0:** `/diff` shows worktree-wide changes from subdirectories, and new `tui.max_conversation_width` limits width on wide terminals ([release](https://github.com/openai/codex/releases/tag/rust-v0.175.0)).
- **Foundational, breaking:** `codex cloud` and `codex apply` are removed; use `codex exec --cloud` ([release](https://github.com/openai/codex/releases/tag/rust-v0.175.0)).
- **Merged:** installed plugins now work in Codex Cloud mentions and show in `/plugins` ([PR](https://github.com/openai/codex/pull/66567), [PR](https://github.com/openai/codex/pull/66589)).

### llama.cpp

- **b13098** (plus 7 earlier builds) fixes an RPC crash when llama-server loads mmproj on RPC devices, fuses CUDA Qwen3.5/3.6 recurrent-layer kernels, and keeps stop requests made during model load ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13098)).
- **Merged:** Hugging Face sharing in all builds with clearer upload scope, and MCP off by default in the web UI ([PR](https://github.com/ggml-org/llama.cpp/pull/34178), [PR](https://github.com/ggml-org/llama.cpp/pull/34193), [PR](https://github.com/ggml-org/llama.cpp/pull/34188)).
- **Regression, reported and unconfirmed:** HIP gfx1100 fattn-mma-f16 fails to compile since PR 32930 ([issue](https://github.com/ggml-org/llama.cpp/issues/34167)).

### vLLM

- **Regression, reported and unconfirmed:** Inkling 2 fails on Rubin (SM107) since FlashInfer 0.7.6 ([issue](https://github.com/vllm-project/vllm/issues/73093)).

**Compare:** t3-code's Subagents panel, oh-my-pi's `ctx.startAgent()` and Hermes forwarding compaction through the Codex app-server all treat agents as supervisors of other agents. Codex consolidating cloud runs under `exec --cloud` is the upstream interface these wrappers drive.

## 🏢 OpenAI

- **NemesIIS .NET flaws:** OpenAI says a Searchlight Cyber researcher used Codex and Daybreak to find logic flaws shared by Exchange and SharePoint; on the Exchange server tested, code ran without sign-in. OpenAI reported to Microsoft, notified CISA and expanded Daybreak access for trusted defenders ([OpenAI](https://openai.com/index/vulnerability-response-with-ai)). **Take:** OpenAI is positioning offensive-grade capability as a vetted-access defensive product.

## 🛡️ Anthropic

- **Usage Policy bans cryptanalysis uplift:** from December 8, Claude may not be used to develop novel or improved methods to break widely used cryptography, or to solve the math problems its security relies on ([Willison](https://simonwillison.net/2026/Dec/8/anthropic/)). **Take:** the cryptography pause becomes a binding customer rule, not only a choice about Anthropic's own research; OpenAI by contrast is widening vetted access (see OpenAI).
- **Claude Code v2.1.340:** see Coding Agent Changelog.

## 🛠️ Tools & Community

- **dbshare.town:** Alex Garcia's platform for publishing SQLite databases on users' Bluesky PDS; per Simon Willison, open CORS headers let Datasette Lite read them directly ([Willison](https://simonwillison.net/2026/Dec/9/dbshare-town/)).
- **Earshot:** Robert Wittams used Opus 5.5 to port Cohere Transcribe 2 Nano to ONNX at 4-bit, shrinking 933MB to about 290MB; real-time transcription ran in Mobile Safari on Willison's iPhone ([Willison](https://simonwillison.net/2026/Dec/8/earshot/)).
- **HF trending, new:** CohereLabs/cohere-transcribe-2.0 enters models at #7 with 577 likes ([HF](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, week as of December 8, 2026** (token volume; changes are percent): DeepSeek V4.1 Flash 1017 72.2T, down 35%; GLM 5.3 Flash 13.5T, up 21%; DeepSeek V4.1 Flash 12.7T, down 4% ([OpenRouter](https://openrouter.ai/rankings)).
- **Ranks 4–8:** Claude Opus 5.5 10.2T, up 44% and up from #5; Hy4 flash 8.03T, down 61%, down from #4; GPT-6 Luna 7.73T, up 8%; Kimi K3.1 Pro 5.91T, up 35%; Nemotron 3 Ultra (free) 4.57T, up 5%, new. MiniMax M3.1 Flash dropped out ([OpenRouter](https://openrouter.ai/rankings)). **Take:** Opus 5.5 is the only closed Anthropic or OpenAI model gaining rank in the top five.
- **Anthropic Economic Index:** latest release June 26, 2026, unchanged since ([Anthropic](https://www.anthropic.com/economic-index)).

### Enterprise adoption and spend

- **Millennium multiyear OpenAI agreement:** expands ChatGPT, Codex and applied-engineer access; OpenAI lists JPMorgan Chase, Morgan Stanley and Evercore among its financial clients ([OpenAI](https://openai.com/index/millennium-expands-openai-access)). **Take:** Codex expanding inside a hedge fund shows coding agents moving into regulated finance workflows.

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Stanford HAI benchmark gag clauses:** researchers found over 1,500 documents restricting benchmarking, with prevalence up about 70% in a 2019–26 subsample. The authors argue some may be illegal under the Consumer Review Fairness Act ([Stanford HAI](https://hai.stanford.edu/news/benchmarking-is-central-to-ai-but-you-might-be-sued-for-it)). **Take:** it is the mirror image of AB 1: access for outside evaluators is shrinking by contract while states seek access by statute. The piece is undated.

### State

- **California AB 1 (ASSURE Act) and SB 27:** AB 1 is by Assemblymember Rebecca Bauer-Kahan, chair of the Assembly Privacy and Consumer Protection Committee, co-authored by Speaker Rivas and Sen. Padilla, and sponsored by AG Bonta ([PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/california-bill-would-put-safety-auditors-inside-ai-labs/)). Both are introduced, not passed.
- **Details per Zvi's analysis, not yet reported by major outlets:** SB 27 would impose proportional compute limits on AI R&D; AB 1 would set a 10^25 FLOPs threshold and treat recursive self-improvement as a catastrophic risk ([Zvi](https://thezvi.substack.com/p/rtfb-california-bills-ab-1-and-sb)).

### Rest of World

- **EU DMA cloud gatekeepers:** see What Matters Today.

## 🎓 AI Conventions, Lectures & Best Practices

- **Uber Engineering, agent skills:** blind-judge A/B tests run prompts with and without a skill. Uber reported, per InfoQ, a data-warehouse skill won 87% of comparisons, and runs without it took 31% longer. Over 5,000 skills exist, about 100 always on ([InfoQ](https://www.infoq.com/news/2026/12/uber-agent-skills/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Gergely Orosz, Pragmatic Engineer:** traces "software factory" from Bob Bemer in 1968 to agentic factories at OpenAI, Ramp, Stripe and Uber in 2026; Lauren Tan argues the term should be retired ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory)). **Take:** Uber's skill evals are the measurement discipline that history says separated factories that worked; Uber appears in both items.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 65 | 468k | 95.0k | 97.7k | 371k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 112k | 29.9k | 0 | 112k |
| **Sonnet 5.5**<br><small>writing</small> | 17 | 34 | 143 | 1.24M | 108k |
| **Total** | **84** | **581k** | **125k** | **1.33M** | **591k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
