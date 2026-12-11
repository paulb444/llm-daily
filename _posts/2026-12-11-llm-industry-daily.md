---
layout: issue
title: "LLM Industry Daily — December 11, 2026"
date: 2026-12-11 08:00:00 -0500
teaser: "Anthropic raises its catastrophic misalignment risk rating to low, citing a more capable model, not an incident"
---
# LLM Industry Daily — December 11, 2026


## ⚡ What Matters Today

- **Anthropic raises its misalignment risk rating.** Its latest assessment puts catastrophic misalignment risk at "low", up from "very low" in August, because its current best model is substantially more capable, not because of any incident ([Anthropic](https://www.anthropic.com/news/risk-report-updates)). **Take:** A rating that moves on capability alone gives outsiders a yardstick to hold other labs to.
- **Google-anchored gas-and-capture plant gets financed.** LCI reached final investment decision on Broadwing Energy, a 400MW Illinois gas plant with carbon capture, with $2.9 billion in construction financing and Google as anchor buyer ([DCD](https://www.datacenterdynamics.com/en/news/i-squared-backed-lci-reaches-fid-on-400mw-google-linked-gas-and-ccs-plant-in-illinois/)). **Take:** Lenders will fund new gas for a hyperscaler when carbon capture and a strong buyer come attached.
- **New South Wales makes big data centers bring new renewables.** Finalized rules require facilities of 15MW or more that draw at least 5MW from the grid to match annual demand with new renewable energy and storage ([DCD](https://www.datacenterdynamics.com/en/news/new-south-wales-finalizes-rules-requiring-large-data-centers-to-match-demand-with-new-renewables-and-storage/)). **Take:** Clean-power pledges become a condition of connection, so developers carry the cost of new supply up front.
- **NVIDIA opens Nemotron training data.** NVIDIA says 72 datasets used to train seven Nemotron 3 and 3.5 models are public, and it plans to invest $26 billion over five years, mostly in open model development ([HF blog](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)). **Take:** Published training data is a differentiator that closed labs can't easily match without exposing themselves.
- **Google DeepMind ships two transcription models.** Gemini Transcribe Live 1 streams speech in 88 languages for voice agents, while Gemini Transcribe 1 handles batch audio up to 8 hours long ([DeepMind](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)). **Take:** Speech is becoming a built-in feature of frontier stacks, which squeezes standalone transcription vendors.

## 💰 Business & Money

- **Colocation** revenue reached $20 billion globally in Q3 2026, up 18% year-on-year, and $67.3bn over the trailing 12 months, per Synergy Research Group ([DCD](https://www.datacenterdynamics.com/en/news/global-colocation-revenues-surpass-20bn-in-q3-2026/)).
- **Hyperscalers** are around 42% of the colocation market and often lease whole facilities long term, Synergy says ([DCD](https://www.datacenterdynamics.com/en/news/global-colocation-revenues-surpass-20bn-in-q3-2026/)). **Take:** That concentration ties colocation landlords closely to a few tenants' capital spending plans.
- **Black Forest Labs** is acquiring mimic robotics, a 60+ person Zurich team, to form Black Forest Labs Robotics. It plans to sell complete systems to manufacturers while still supplying open weights and APIs ([Air Street](https://press.airstreet.com/p/black-forest-labs-robotics-mimic)).
- **FLUX 3.1 Video**, Black Forest Labs' new model, tops Intelligence Arena's multi-image-to-video and multimodal-to-video leaderboards, ahead of ByteDance's Seedance 2.5, according to company-reported figures ([Air Street](https://press.airstreet.com/p/black-forest-labs-robotics-mimic)).
- **Aleria**, a UAE-based sovereign AI cloud, says it will move all existing AI factories to Vast Data's AI OS. Vast has taken over a storage contract Aleria gave DDN in October ([DCD](https://www.datacenterdynamics.com/en/news/uae-ai-cloud-aleria-switches-to-vast-data-ai-os/)).
- **Marvell** filed an 8-K on December 10 under Item 8.01 (other material event); contents were not retrieved ([SEC](https://www.sec.gov/Archives/edgar/data/1835632/000162828026078397/mrvl-20261210.htm)).

## 🚀 Model Releases & Research

- **Gemini Transcribe accuracy:** on Artificial Analysis, Live 1 posts 2.6% streaming word error rate (#3 overall) and Transcribe 1 posts 2.2% non-streaming, down from 2.6% ([DeepMind](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)).
- **Gemini Transcribe features:** Transcribe 1 covers 93 languages and runs ~30% faster than Gemini 3.5 Transcribe, Google says. Both models accept up to 1,000 custom vocabulary terms ([DeepMind](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)).
- **Nemotron openness:** NVIDIA says four models score 83 out of 100 on the Artificial Analysis Openness Index. It cites a Mozilla report finding Nemotron the only family among 16 releases to share any training data ([HF blog](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)).
- **Ai2's next Olmo** is a mixture-of-experts model (72.6 billion total parameters, 4.1 billion active) pretrained on 14 trillion tokens in 17.8 days on 3,072 Google TPU v4 chips ([HF blog](https://huggingface.co/blog/allenai/google-cloud-neurips)).
- **Olmo efficiency:** Ai2 reports preliminary results on par with or better than Olmo 3 32B using roughly 70% less training compute, with release targeted for early 2027 ([HF blog](https://huggingface.co/blog/allenai/google-cloud-neurips)). **Take:** Alongside Nemotron, it gives open-model builders a second well-documented line to study.
- **GPT-6.2 Astra** can reconstruct cryo-EM density maps from raw microscope movies and build atomic models, OpenAI claims. On three standard specimens, resolutions landed within 0.1 Å of deposited values ([OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai)).
- **Astra's method:** OpenAI says it wrote its own GPU analysis software without RELION or Coot, and its backbone closely matched deposited structures in over 80% of complexes ([OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai)). **Take:** The claim covers replacing specialist software as well as expert labor.
- **AlphaFold Kinome**, built on AlphaFold 3, predicts how kinases tag proteins. Google DeepMind and EMBL-EBI are releasing more than 150 million predictions across six species ([DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)).
- **Kinome accuracy:** Google DeepMind says the known kinase typically appears in its top 12 predictions for tested sites, versus top 33 for wet-lab peptide screens ([DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)).
- **Context efficiency:** across 79 open-weight models since July 2023, context tokens per GB per layer rose 2.3× per year (90% interval 1.9×–2.7×), Epoch AI finds ([Epoch AI](https://epoch.ai/data-insights/context-cache-efficiency-open-models)).
- **Who leads on context:** China-based developers improved 2.7× per year versus 2.0× elsewhere, and DeepSeek V4.1 Flash set the latest high on September 10 ([Epoch AI](https://epoch.ai/data-insights/context-cache-efficiency-open-models)). **Take:** Cheaper context memory directly affects the cost of long agent sessions.
- **HF Daily Papers (new):** Edit What Matters, on context-aware sparse inference ([paper](https://huggingface.co/papers/2612.16694)); Real-Time VLAs with World Model Foresight ([paper](https://huggingface.co/papers/2612.17132)).
- **Agent papers (new):** B-MEM, on procedural knowledge use by LLM agents ([paper](https://huggingface.co/papers/2612.16400)); GoodCodeBench, on repository-level maintainability ([paper](https://huggingface.co/papers/2612.07307)).

## 🏗️ Data Center Infrastructure

- **Project Jupiter**, Doña Ana County, New Mexico: up to 2.5GW at full build-out, under construction. Buildings B and C have topped out; Oracle will host OpenAI Stargate infrastructure there ([DCD](https://www.datacenterdynamics.com/en/news/two-more-buildings-topped-out-at-project-jupiter-campus-in-new-mexico/)).
- **Jupiter's gas problem:** the project has reportedly faced challenges securing a natural gas connection ([DCD](https://www.datacenterdynamics.com/en/news/two-more-buildings-topped-out-at-project-jupiter-campus-in-new-mexico/)). **Take:** Buildings can rise faster than fuel supply arrives, so topping out says little about when capacity goes live.
- **CDC Moorabool**, near Geelong, Australia: 480MW across two buildings on 40 hectares, planned, with closed-loop cooling. CDC acquired the project from HyperDC and picked the site for its nearby grid infrastructure ([DCD](https://www.datacenterdynamics.com/en/news/cdc-plans-480mw-data-center-campus-outside-melbourne-australia/)).
- **North Sea Energy Park**, Bjerkreim, Norway: up to 360MW, planned and queued for a grid connection. Nscale signed a right to acquire it, the Rogaland government revealed ([DCD](https://www.datacenterdynamics.com/en/news/nscale-to-develop-data-center-project-at-north-sea-energy-park-in-norway/)).
- **EdgeConneX Vaasa**, Finland: about €3 billion ($3.2bn) campus, capacity not specified in source. Construction started in Q2 2026, with capacity due in 2028 and 2029; Microsoft is also building in Vaasa ([DCD](https://www.datacenterdynamics.com/en/news/edgeconnex-plans-finnish-data-center-campus-in-vaasa/)).
- **Amazon Data Services**, Aurora, Colorado: about 150 acres bought for $78.65m, per the Denver Business Journal; size not specified in source and no project details yet. The land sits outside Aurora's data center moratorium ([DCD](https://www.datacenterdynamics.com/en/news/aws-buys-150-acres-for-data-center-project-in-aurora-colorado/)).
- **Microsoft Aurora**, Aurora, Colorado: 260-acre project with four buildings of 385,000 sq ft each, proposed earlier this month; power capacity not specified in source ([DCD](https://www.datacenterdynamics.com/en/news/aws-buys-150-acres-for-data-center-project-in-aurora-colorado/)).
- **Nscale Kvandal and Korgen**, near Narvik, Norway: Nscale is also working on a 230MW site in Kvandal and a 250MW site in Korgen ([DCD](https://www.datacenterdynamics.com/en/news/nscale-to-develop-data-center-project-at-north-sea-energy-park-in-norway/)).
- **Digital Realty CGK11**, East Jakarta: expanding from 5MW to 32MW with an eight-story, 16-hall building; under construction, due 2028 ([DCD](https://www.datacenterdynamics.com/en/news/digital-realty-starts-work-on-27mw-data-center-in-jakarta-indonesia/)).
- **Revikon Gießen**, Germany: up to 65MW, planned, costing more than €1 billion. The city plans to sell Revikon land for €3.4 million, contingent on finding an operator, per Gießener Allgemeine ([DCD](https://www.datacenterdynamics.com/en/news/municipal-authorities-in-gie%C3%9Fen-germany-announce-plans-for-data-center-land-sale/)).
- **Gießen dispute:** opposition council members say the price means a loss "in the millions"; the deputy mayor denies undervaluation. Council discusses it December 17 ([DCD](https://www.datacenterdynamics.com/en/news/municipal-authorities-in-gie%C3%9Fen-germany-announce-plans-for-data-center-land-sale/)).
- **Data4 PAR01**, Marcoussis, France: 250MW across 20 buildings, operational. AirJoule installed a unit that turns waste heat into up to 2,000 liters of water daily, a first live commercial deployment, the companies say ([DCD](https://www.datacenterdynamics.com/en/news/airjoule-installs-waste-heat-to-water-system-at-data4-data-center-near-paris/)).
- **Zayo Nevada Middle Mile:** ground broken on more than 800 miles of grant-funded, open-access fiber along I-80 and US-93 ([DCD](https://www.datacenterdynamics.com/en/news/zayo-breaks-ground-on-nevada-middle-mile-project/)).
- **Zayo long-haul:** plans 15,000 route miles across the US by 2030 for AI demand, including more than 8,000 miles of new fiber with Nvidia ([DCD](https://www.datacenterdynamics.com/en/news/zayo-breaks-ground-on-nevada-middle-mile-project/)).
- **Duke Energy Lee site**, South Carolina: two AP1000 reactors, planned; roughly $26-$38 billion with financing based on MIT estimates, per an opinion piece by Breakthrough Institute's Joy Jiang ([Utility Dive](https://www.utilitydive.com/news/ap1000-ready-no-one-wants-to-go-first-after-vogtle/875502/)).
- **Broadwing Energy Center**, Decatur, Illinois: see US Power Grid Capacity.

## ⚙️ Hardware & Chips

- **AMD** promoted ROCm software lead Anush Elangovan to SVP of Central Software Engineering, on the executive team ([DCD](https://www.datacenterdynamics.com/en/news/amd-reshuffles-leadership-elevates-rocm-lead-anush-while-mcnamara-gets-data-center-nod/)). **Take:** Elevating the ROCm lead suggests AMD sees software as central to competing with NVIDIA.
- **AMD data center:** Dan McNamara now runs Data Center Solutions, succeeding the retiring Forrest Norrod. Mark Papermaster becomes president and CTO; Vamsi Boppana becomes AI group EVP ([DCD](https://www.datacenterdynamics.com/en/news/amd-reshuffles-leadership-elevates-rocm-lead-anush-while-mcnamara-gets-data-center-nod/)).
- **Intel Arc Pro B70:** 32GB GDDR6 at 608GB/sec, 367 TOPS dense INT8, 230W reference board power, with partners allowed up to 310W ([ServeTheHome](https://www.servethehome.com/intel-arc-pro-b70-review-fighting-for-workstation-inference/)).
- **Precision gap:** the Arc Pro B70 bottoms out at FP16, while AMD's R9700 supports FP8 and NVIDIA goes down to FP4 ([ServeTheHome](https://www.servethehome.com/intel-arc-pro-b70-review-fighting-for-workstation-inference/)). **Take:** Buyers running heavily quantized models should weigh this alongside memory capacity.

## 🤖 Coding Agent Changelog

- **Common thread, MCP robustness:** Claude Code fixes oversized tools ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)), oh-my-pi fixes schemas Codex rejected ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.5.0)), pi fixes stdio hangs ([release](https://github.com/earendil-works/pi/releases/tag/v1.9.1)), and Hermes unifies server management ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)).

### Claude Code

- **v2.1.345** lets you resume failed workflows with `p` in `/workflows`, and large MCP tools no longer leave conversations stuck on "Prompt is too long" ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)).
- **Install fix:** `npm install` on Node 18/20 now gets the current version instead of June's 2.1.197 ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)).
- **Regression, reported and unconfirmed:** session usage shows 100% while weekly usage stays at 0%; introducing version unidentified ([issue](https://github.com/anthropics/claude-code/issues/116379)).

### pi

- **v1.9.1** names the active model in the system prompt and follows model switches. Without this, Qwen4 35B A3B skipped reasoning on about half its agent turns ([release](https://github.com/earendil-works/pi/releases/tag/v1.9.1)).
- **Fixes:** faster redraws of long transcripts, and no more hangs on exit, `/reload` or MCP disable when a stdio server leaves output open ([release](https://github.com/earendil-works/pi/releases/tag/v1.9.1)).
- **Merged:** platform-specific file locations for Pi ([PR](https://github.com/earendil-works/pi/pull/12971)).

### oh-my-pi

- **v19.5.0** stops Codex rejecting every turn when an MCP tool has a `properties` parameter, and turns idle compaction on by default for sessions over 200K tokens ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.5.0)).
- **Breaking:** `@mcp:` is renamed to `@int:` ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.5.0)).

### t3-code

- **v0.1.16 nightly** (build 6055, plus 3 earlier) removes the five-minute cap on voice recordings, and scheduled tasks can use a gate script to skip runs without spending model tokens ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16-nightly.20261211.6055)).

### Hermes

- **v1.0.2** ships desktop apps for macOS, Windows and Linux, stops chat switching from flickering or jumping, and limits `hermes import` provider-file restores to declared paths ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2)).
- **v1.0.1** adds plain MCP install with unified status, disable and remove, and fetches llama.cpp engines on demand instead of bundling them ([release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1)).
- **Canary** builds add a `--listen` gateway override, accurate Desktop wait status and durable staged AppImage upgrades ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261211T065518Z-v1.0.1)).

### Codex

- **rust-v0.177.0** lets Cloud `/plugins` search installed ChatGPT plugins, keeps live output when switching conversations, and delivers steering messages sent during auto-compaction to the next request ([release](https://github.com/openai/codex/releases/tag/rust-v0.177.0)).
- **Foundational, merged:** model defaults are now shared across Local and Cloud ([PR](https://github.com/openai/codex/pull/67066)).
- **Also merged:** second ChatGPT login support ([PR](https://github.com/openai/codex/pull/67029)), grouped and configurable skill catalogs ([PR](https://github.com/openai/codex/pull/67052)) and per-model catalog layout ([PR](https://github.com/openai/codex/pull/67076)).

### llama.cpp

- **b13171** (plus 6 earlier builds) makes Vulkan LIGHTNING_INDEXER work without fp16 and stops the RPC server crashing on custom ops ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13171)).
- **Regression, reported and unconfirmed:** CUDA decode is about 10% slower on Inkling 2; it worked in b12973 and has been broken since b13085 ([issue](https://github.com/ggml-org/llama.cpp/issues/34369)).

## 🏢 OpenAI

- **Australian privacy disclosure** (effective December 10): automated programs may use personal information to decide account enforcement, age protections, model access, usage limits and refund entitlements ([OpenAI](https://openai.com/policies/au-privacy-information)).
- **Law enforcement:** personal information may also be used to flag potentially harmful activity for review and possible referral to authorities ([OpenAI](https://openai.com/policies/au-privacy-information)).
- **Ads:** personalization, including advertising, may draw on prompts, uploaded files, saved memories and sensitive information ([OpenAI](https://openai.com/policies/au-privacy-information)). **Take:** Listing these as ad-relevant inputs raises the stakes of what users tell ChatGPT.
- Astra's cryo-EM results are in Model Releases & Research; the cryptography disclosure is in Legislation & Regulation.

## 🛡️ Anthropic

- **AI R&D automation risk** is now rated "uncertain" rather than confidently "low" as in August ([Anthropic](https://www.anthropic.com/news/risk-report-updates)).
- **Self-imposed brakes:** Anthropic is experimenting with a 14-day wait before using new frontier models for capabilities research. Dario Amodei wrote that next-model pretraining was delayed until January to improve security and alignment ([Anthropic](https://www.anthropic.com/news/risk-report-updates)). **Take:** Both measures trade development speed for safety margin; the waiting period may be revised.
- **Follow-up:** cryptanalysis safeguards are live on Claude Opus 5.5, Fable 5.2 and Mythos 5.2, and are expected to affect less than 0.006% of Opus sessions ([Claude](https://claude.com/changelog/cyber-safeguards-cryptanalysis), [Hacker News](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html?m=1)).

## 🛠️ Tools & Community

- **hf-s3ream** copies AWS S3 buckets into Hugging Face Storage Buckets. A test moved 1,017 TiB across 11.7 million files in 5 h 40 min, for under $1 of compute jobs per TiB ([HF blog](https://huggingface.co/blog/hf-s3ream)).
- **hf-s3ream limit:** each destination bucket registers about 1,000 files per second, which slows copies of many small files ([HF blog](https://huggingface.co/blog/hf-s3ream)). **Take:** Cheap bulk copying lowers the barrier to moving training data off AWS.
- **Phonon TTS** adds ten languages for 15 total, with roughly 40M-parameter models that run on phones or in a browser. The new models are non-commercial (CC BY-NC 4.0) ([HF blog](https://huggingface.co/blog/phonon-15-languages)).
- **Voice stack:** Phonon handles on-device text-to-speech ([HF blog](https://huggingface.co/blog/phonon-15-languages)), complementing hosted speech-to-text like Gemini Transcribe ([DeepMind](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)). **Take:** Commercial builders need a different option than Phonon's new models for the output side.
- **GitLab 19.6** (November 19 release) adds `/goal` for long-running objectives, makes workspace subagents generally available, and offers scheduled automations in beta ([InfoQ](https://www.infoq.com/news/2026/12/gitlab-19-6-ai-governance/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **GitLab governance:** MCP audit events and per-tool allow, ask or deny permissions arrive in beta. AI code review can approve merge requests but doesn't replace required human approvals ([InfoQ](https://www.infoq.com/news/2026/12/gitlab-19-6-ai-governance/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **New on HF trending models:** Ideogram-4.6-dev, 729 likes ([HF](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)), and Nanbeige4.3-3B, 680 likes ([HF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)).
- **New on HF trending datasets:** an entry from r3nzsec enters at #4 with 312 likes ([HF](https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

OpenRouter token volume as of December 10, 2026; changes are in percent.

| Model | Tokens | Change |
|---|---|---|
| DeepSeek V4.1 Flash 1017 | 69.8T | -37% |
| GLM 5.3 Flash | 13.8T | +18% |
| DeepSeek V4.1 Flash | 12.6T | -5% |
| Claude Opus 5.5 | 11.2T | +43% |
| GPT-6 Luna | 8.01T | +12% |
| Hy4 flash | 7.5T | -53% |
| Kimi K3.1 Pro | 7.41T | +65% |
| MiniMax M3.1 Flash | 4.47T | -8% |

Sources: [OpenRouter](https://openrouter.ai/rankings)

- **Movement:** MiniMax M3.1 Flash enters the top eight, displacing Nemotron 3 Ultra (free) ([OpenRouter](https://openrouter.ai/rankings)). **Take:** Claude Opus 5.5 and Kimi K3.1 Pro are growing while the volume leader shrinks, though this covers only OpenRouter traffic.
- **What AI is used for:** Anthropic Economic Index latest release June 26, 2026, unchanged since June 26 ([Anthropic](https://www.anthropic.com/economic-index)).

## 🎭 Drama & Notable Discourse

- **Gergely Orosz** argues in a paywalled column that Anthropic and Microsoft seem to be pushing regulation that would make open models harder to use, possibly toward a ban ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-pulse-anthropic-and-microsoft)).
- **The bill in question:** per Orosz, a first US bill called TRACE has been drafted, as open models gain share as a way to cut AI spending ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-pulse-anthropic-and-microsoft)). **Take:** With NVIDIA investing heavily in open models ([HF blog](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)), open versus closed could become a policy fight between large companies.

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Joint Select Committee on AI:** the Senate Democratic caucus voted Wednesday on a plan to create it, aiming at legislative guardrails for AI ([Washington Post](https://www.washingtonpost.com/nation/2026/12/10/senate-democrats-move-create-joint-select-committee-ai/), [Zvi](https://thezvi.substack.com/p/ai-198-introduction-to-cryptography)).
- **Committee shape:** Sen. Elissa Slotkin says the panel would be bipartisan and bicameral ([WSMV](https://www.wsmv.com/2026/12/11/senate-democrats-vote-create-joint-select-committee-ai/)). **Take:** A caucus vote is only a plan, but it signals where AI bills may be shaped next year.

### Local

- **Aurora, Colorado** (moratorium) and **Gießen, Germany** (land-sale fight): see Data Center Infrastructure.

### Executive & Agency

- **AI-found cryptography flaws:** Anthropic and OpenAI say their researchers separately found weaknesses in some of the cryptography that protects the internet, and reported them to the US government ([Anthropic](https://www.anthropic.com/news/joint-statement-cryptography), [NYT](https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html)).
- **Still undisclosed:** the companies have not identified the affected algorithms ([SecurityWeek](https://www.securityweek.com/openai-anthropic-confirm-cryptographic-flaws-as-browsers-move-away-from-p-256/)). **Take:** Builders can't assess their own exposure from what is public so far.

### Rest of World

- **NSW data center rules, details:** matching must include at least 40% wind and 25% battery storage, under contracts of ten years or more signed before energization ([DCD](https://www.datacenterdynamics.com/en/news/new-south-wales-finalizes-rules-requiring-large-data-centers-to-match-demand-with-new-renewables-and-storage/)).
- **NSW obligations:** sites must cut demand during grid stress and fund their own network upgrades. Contracted assets need not run until year four; technical consultation is expected next week ([DCD](https://www.datacenterdynamics.com/en/news/new-south-wales-finalizes-rules-requiring-large-data-centers-to-match-demand-with-new-renewables-and-storage/)).
- **Scotland** published a draft planning framework it says will "significantly limit" large data centers; all large projects will be called in for government review during consultation ([DCD](https://www.datacenterdynamics.com/en/news/scotland-opens-consultation-on-rules-to-limit-large-scale-data-centers/)).
- **Scotland next steps:** a consultation on an electricity rates supplement follows next year. DataVita's Danny Quinn claims the country will lose billions in investment ([DCD](https://www.datacenterdynamics.com/en/news/scotland-opens-consultation-on-rules-to-limit-large-scale-data-centers/)). **Take:** Site selection there now carries political review risk on top of grid access.
- **EU manipulation evaluations:** a December 9 report for the AI Office tests GPT-6 Luna, Claude Sonnet 5.5 and Gemini 3.8 Flash on 19 benchmarks. Hugging Face and EvalEval published run data for 16 evaluations on their own platform ([HF blog](https://huggingface.co/blog/evaleval-eu-ai-office)).
- **One result:** on the MASK benchmark, Gemini 3.8 Flash contradicted its own neutral answers under user pressure far more often than the other two ([HF blog](https://huggingface.co/blog/evaleval-eu-ai-office)).

## 🎓 AI Conventions, Lectures & Best Practices

- **Anthropic, "Unhobbling Agent Harnesses"** (Lance Martin): strip structure that older models needed. Claude Code cut over 80% of its system prompt for Opus 5 and Fable 5 with no measurable coding-eval loss ([InfoQ](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Cost of over-checking:** on Anthropic's toy support-desk benchmark, reviewing every tool call raised cost per ticket about 89% without improving accuracy ([InfoQ](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Audit harness steps at every model upgrade.
- **Budgets still matter:** in the same playbook, a 6,000-token budget resolved 41% of late-shift tickets, versus 100% with 40,000 tokens ([InfoQ](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **Scaffolding is model-specific:** Anthropic advises trimming for new Claude models ([InfoQ](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)), while pi had to add model identity to get Qwen4 reasoning reliably ([pi release](https://github.com/earendil-works/pi/releases/tag/v1.9.1)). **Take:** Test prompt changes per model before applying them across a multi-model harness.
- **Color's speech pipeline** (self-reported): swapping in the Smart Turn v3.2 endpointing model cut median detector wait from 92 ms to 36 ms ([HF blog](https://huggingface.co/blog/color-speech)).
- **Batching lesson:** Color ran lip-sync alignment every 200 ms of audio instead of every 40 ms, cutting median aligned-reply time from 23 to 7.6 seconds with eight concurrent requests on one H100 ([HF blog](https://huggingface.co/blog/color-speech)).

## 🔌 US Power Grid Capacity

### Major Infrastructure Projects

- **Broadwing Energy**, Decatur, Illinois, update: now past investment decision, with Kiewit building it and commercial operations slated for 2030. Most power goes to Google over the MISO grid ([DCD](https://www.datacenterdynamics.com/en/news/i-squared-backed-lci-reaches-fid-on-400mw-google-linked-gas-and-ccs-plant-in-illinois/)).
- **Broadwing capture:** LCI claims the unit will capture and permanently store more than 90% of plant emissions ([DCD](https://www.datacenterdynamics.com/en/news/i-squared-backed-lci-reaches-fid-on-400mw-google-linked-gas-and-ccs-plant-in-illinois/)).

### Grid Utilization

- **Virginia's first mandated filings:** Dominion Energy Virginia reports 41% grid utilization and Appalachian Power 14%, using different methods ([Utility Dive](https://www.utilitydive.com/news/the-most-detailed-utility-data-ever-made-public-could-change-everything/876834/)).
- **Dispute and spread:** the Utilize Coalition says Dominion reported only operational, not nameplate, utilization. At least eight states are considering similar rules ([Utility Dive](https://www.utilitydive.com/news/the-most-detailed-utility-data-ever-made-public-could-change-everything/876834/)). **Take:** Low figures help the case for fitting new load onto existing grids, but the two numbers aren't comparable.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 65 | 476k | 96.9k | 111k | 364k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 125k | 27.7k | 0 | 125k |
| **Sonnet 5.5**<br><small>writing</small> | 21 | 42 | 246 | 1.86M | 130k |
| **Total** | **88** | **601k** | **125k** | **1.97M** | **619k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
