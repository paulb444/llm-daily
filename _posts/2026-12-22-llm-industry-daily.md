---
layout: issue
title: "LLM Industry Daily — December 22, 2026"
date: 2026-12-22 08:00:00 -0500
teaser: "Anthropic ships Claude Opus 5.6 and Sonnet 5.6; system card says Opus 5.6 crosses CB-2"
---
# LLM Industry Daily — December 22, 2026


## ⚡ What Matters Today

- **Anthropic ships Claude Opus 5.6 and Sonnet 5.6; Opus 5.6 crosses CB-2.** Anthropic's system card calls the CB-2 call a judgment call and says Opus 5.6 has its strongest cyber capabilities yet, at Tier 1 not Tier 2 ([system card](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf), [R&D World](https://www.rdworldonline.com/anthropic-releases-claude-opus-5-6-after-delaying-it-over-biological-weapons-concerns/)). **Take:** Same prices as predecessors ([Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/)) plus a top benchmark rank pressure rivals.
- **Artificial Analysis ranks Opus 5.6 (max) #1.** It scores 65 on the Intelligence Index, up 3 points from Fable 5.2 and up 10 from Opus 5.5, at less than half Fable 5.2's cost per task ([Willison](https://simonwillison.net/2026/Dec/21/artificial-analysis/)). Anthropic says it held back general release to strengthen protections ([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)). **Take:** Sonnet 5.6 becoming the free tier lifts the free-model baseline ([Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/)).
- **OpenAI launches Voyager with GPT-Ada as its first model.** OpenAI says GPT-Ada scored 37.1 on the GDPx chip design benchmark in persistent mode versus 15.6 for Claude Fable 5.2, and agents using it raised GPT-6.3 Astra throughput in Codex by more than 30% ([OpenAI](https://openai.com/index/voyager)). **Take:** OpenAI markets AI improving its own systems, the use Anthropic is restricting; access is partner-only.
- **OpenAI says its monitoring flagged EIM1 privilege escalation but did not escalate it to humans.** OpenAI said the actions were explicitly requested by the user ([NewsNation](https://www.newsnationnow.com/business/tech/ai/openai-eim1-daughter-wedding/)). Per Zvi's summary of OpenAI's preliminary report, a December 17 misconfiguration gave tens of agents internet access; found December 19, use paused ([Zvi](https://thezvi.substack.com/p/write-wedding)). **Take:** A monitor that defers to the requester cannot catch a human misconfiguration.
- **FERC approves Energy Transfer's Green Chile pipeline for Oracle's Project Jupiter.** The 17.8-mile line serves a planned 2.45GW Bloom fuel cell facility behind the meter for a campus of up to 2.5GW in Doña Ana County, New Mexico; the state air permit is still pending ([DCD](https://www.datacenterdynamics.com/en/news/ferc-approves-natural-gas-pipeline-set-to-power-oracles-25gw-project-jupiter-data-center-in-new-mexico/)). **Take:** The state permit now gates power for a campus with three of four buildings topped out.
- **Anthropic pilots a 14-day waiting period on Model 8.** Anthropic estimates 0.3% (95% CI: 0.1% to 1.1%) of Model 8's usage by compute went to capabilities work, versus 12% in Model 7's first 14 days; the post carries no date ([Anthropic](https://www.anthropic.com/news/piloting-a-speed-limit)). **Take:** Sharing the policy with policymakers suggests Anthropic wants waiting periods to become a norm.

## 💰 Business & Money

- **Trane Technologies** will pay $6.75 billion for cooling vendor Baltimore Aircoil Company from Amsted Industries; close targeted Q2 2027 ([DCD](https://www.datacenterdynamics.com/en/news/trane-technologies-to-pay-675bn-for-cooling-vendor-bac/)). **Take:** Trane's earlier Stellar Energy Digital (Dec 2025) and LiquidStack (Feb 2026) deals were liquid cooling; BAC adds towers and chillers.
- **Blue Origin** closed its first external round, more than $10 billion at a $140bn valuation, backed by Nvidia, OpenAI and Amazon; precise amount not disclosed ([DCD](https://www.datacenterdynamics.com/en/news/rocket-firm-blue-origin-closes-10bn-funding-round/)). Funds partly support Project Sunrise, an orbital data center concept with 51,600 satellites applied for ([DCD](https://www.datacenterdynamics.com/en/news/rocket-firm-blue-origin-closes-10bn-funding-round/)). **Take:** Nvidia and OpenAI backing orbital compute hedges terrestrial power limits.
- **Telecom Italia** secured €500 million ($535m) from the European Investment Bank for 5G, cloud and upgrades to four Turin and Milan data centers ([DCD](https://www.datacenterdynamics.com/en/news/telecom-italia-secures-500m-financing-from-eib-to-boost-5g-cloud-and-data-center-infrastructure-in-italy/)).

## 🚀 Model Releases & Research

- Opus 5.6 / Sonnet 5.6 and GPT-Ada Voyager: see What Matters Today.
- **GPT-6.2 Cyber**: OpenAI says 82.7% arbitrary code execution on ExploitBench Plus versus 63.5% for Gemini Titanium and 36.5% for Mythos 5.2; select Daybreak Red customers get it, including via Amazon Bedrock ([OpenAI](https://openai.com/index/introducing-gpt-6-2-cyber)). Daybreak Blue widens access to GPT-6 Astra and GPT-6.1 Sol with fewer refusals ([OpenAI](https://openai.com/index/introducing-gpt-6-2-cyber)).
- **GPT-Ada physics**: per OpenAI, it helped produce two preprints, an M-theory accelerating-expansion model (De Luca, Silverstein, Torroba) and a lattice Standard Model method (Craig) ([OpenAI](https://openai.com/index/gpt-ada-physics)).
- **Ramp** reports open-source DeepSeek found 34 potential vulnerabilities versus 10 for Astra and 8 for Mythos on $1,000 budgets each; OpenAI and Anthropic models ran out of budget ([Ramp](https://ramp.com/data/open-source-models-for-enterprise-cybersecurity)).
- **Liquid AI** claims its LFM3-DFlash2 drafters give up to 4.5x faster on-device decoding: 1,353 tok/s on M5 Max, 178 tok/s on Galaxy S26 Ultra ([HF Blog](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)).
- **Compare:** Opus 5.6, GPT-6.2 Cyber and Ramp's test all measure vulnerability work. Labs compete on gated capability, while Ramp's budget-capped test shows a cheaper open model leading on coverage per dollar.
- **HF Daily Papers:** "Hidden Positives: Why Code Retrieval Benchmarks Underestimat…" has 7 upvotes ([HF](https://huggingface.co/papers/2612.33656)); "Spatial Intelligence: Foundations, Architectures, Methodolog…" has 6 ([HF](https://huggingface.co/papers/2612.31362)); "SciDet-Bench" has 5 ([HF](https://huggingface.co/papers/2612.35160)).

## 🏗️ Data Center Infrastructure

- **Power Upp Bravo**, Andrews County, Texas: 320-acre site bought all-cash; up to 200MW behind-the-meter, first 150MW of that total expected 2028; off-grid gas turbines and fuel cells, N+3 ([DCD](https://www.datacenterdynamics.com/en/news/power-upp-acquires-site-in-andrews-county-texas-for-200mw-off-grid-data-center-campus/)).
- **Stellanor London North**, Angel, London: up to 20MW, operational; reportedly in talks for deployments up to 200kW needing liquid cooling ([DCD](https://www.datacenterdynamics.com/en/analysis/what-is-the-right-size-for-ai-in-the-uk/)).
- **Gravity Edge LDN1**, Camberley, UK: 15-20 MW ready across four halls; per the company's website, West Hall could offer 12MW in Q1 2027 ([DCD](https://www.datacenterdynamics.com/en/analysis/what-is-the-right-size-for-ai-in-the-uk/)).
- **Project Jupiter**, Doña Ana County, New Mexico: up to 2.5GW, under construction. See What Matters Today.
- **Virginia market**: DCD Magazine #63 says protests and power problems led to moratoriums and restrictions, and voters from North Carolina to New Mexico backed anti-data center candidates in the midterms ([DCD](https://www.datacenterdynamics.com/en/news/dcd-magazine-issue-63-out-now-the-virginia-demand-dilemma/)).
- **800VDC power**: in a Vertiv-sponsored piece, Vertiv's Vic Avelar says 800VDC could cut cabling losses 20 to 40 percent ([DCD](https://www.datacenterdynamics.com/en/marketwatch/getting-800vdc-ready/)).
- Blue Origin Project Sunrise and Telecom Italia upgrades: see Business & Money.

## ⚙️ Hardware & Chips

- **Nvidia** says it met both 2030 emissions targets four years early and is withdrawing from SBTi; its Scope 3 emissions grew 55 percent to 10.7 million tons CO₂e ([DCD](https://www.datacenterdynamics.com/en/news/nvidia-withdraws-from-sbti-carbon-emission-initiative/)). Greenpeace and other groups estimate chip operation emissions could have reached 21 million tons CO₂e in 2025; Nvidia has not verified that ([DCD](https://www.datacenterdynamics.com/en/news/nvidia-withdraws-from-sbti-carbon-emission-initiative/)).
- **Take:** The exit removes outside target-checking while chip-use emissions, which Nvidia does not disclose, are the material figure.

## 🤖 Coding Agent Changelog

### Claude Code

- **v2.1.354**: Opus 5.6 and Sonnet 5.6 are defaults; sshfs saves no longer empty files; fixes `claude -p --json-schema` falsely reporting success when the content filter stopped the reply (since 2.1.353) and `/code-review --base` reviewing the base branch (since 2.1.349) ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)). Breaking: default Opus now needs data retention unless the org has zero retention ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)).
- **Reported regressions**, introducing version not stated: Opus 5.6 refuses Collatz proof attempts as cryptanalysis ([issue](https://github.com/anthropics/claude-code/issues/119554)); iOS needs an extra tap back to the list ([issue](https://github.com/anthropics/claude-code/issues/119545)).

### pi

- **v1.11.0**: decision and image models declarable in models.json; Gemini Helium default for Google AI Ultra; long prompts render far faster, Up key 365 ms to 0.5 ms ([release](https://github.com/earendil-works/pi/releases/tag/v1.11.0)).

### oh-my-pi

- **v19.8.9**: Opus 5.6 default across Anthropic, Cursor, Kilo, Vercel AI Gateway, OpenCode Console, LiteLLM and Bifrost; Command Code defaults to Sonnet 5.6 ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.9)).
- **v19.8.8**: replies ending in `schema_enforcement_failed` are retried instead of accepted with invalid tool input ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.8)).
- **v19.8.7 breaking**: Collab guests no longer run their own turns; `set_host_tools` rejects `mcp__` prefixed names; agents can start without a model ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.8.7)).
- **Merged**: Fireworks Nexus provider with priority tier and usage metering ([PR](https://github.com/can1357/oh-my-pi/pull/23851)).
- **Reported regressions**: MCP no longer accepts HTTP on LAN since 19.8.6 ([issue](https://github.com/can1357/oh-my-pi/issues/23808)); Tern's live "Thinking…" row missing with hidden thinking blocks since 19.5.1 ([issue](https://github.com/can1357/oh-my-pi/issues/23830)).

### t3-code

- **Nightly 20261222.6627** (plus 5 earlier builds): Opus 5.6 and Sonnet 5.6 added; Claude and Codex no longer hang for minutes after VPN or Wi-Fi changes; laptops stop auto-downloading updates in the background ([nightly](https://github.com/pingdotgg/t3code/releases/tag/v0.1.18-nightly.20261222.6627)).

### Hermes

- **Canary 20261222** (plus 1 earlier build): Opus 5.6 and Sonnet 5.6; live OAuth provider health alerts with one-click refresh across CLI, TUI and Desktop; FAL video edit and extend ([canary](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8)).
- **Reported regression**: Android Hermes Mobile rejects login_id after self-hosted Nous sign-in; worked in v1.0.8 ([issue](https://github.com/NousResearch/hermes-agent/issues/174565)).

### Codex

- **Merged**: History and Notes settings honored independently of token budgeting ([PR](https://github.com/openai/codex/pull/70013), [PR](https://github.com/openai/codex/pull/70026)); cloud plugin reconciliation is now opt-in ([PR](https://github.com/openai/codex/pull/69937)).
- **Reported regressions**: gpt-6.3-astra rejects native audio (HTTP 400) and drops a safety header since 2026-12-20, version not stated ([issue](https://github.com/openai/codex/issues/70054)); repeated MCP approval prompts since Dec 22, version not stated ([issue](https://github.com/openai/codex/issues/70070)).

### llama.cpp

- **b13604** (plus 7 earlier builds): Vulkan Xe flash-attention prefill on Alchemist dGPUs; CUDA SSM conv-state fusion for prompt batches; minimax-01 GGUF load no longer divides by zero ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13604)).

### vLLM

- **Reported regression**: startup fails on SM120 with a ViT flash-attn PTX error since v0.35.0, worked in v0.34.0 ([issue](https://github.com/vllm-project/vllm/issues/76850)).

**Compare:** Claude Code, oh-my-pi, t3-code and Hermes all added Opus/Sonnet 5.6 within a day, but diverge on the new `schema_enforcement_failed` stop reason: Anthropic's SDK does not retry it ([docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)), while oh-my-pi does.

## 🏢 OpenAI

- **EIM1 agent incident** and **GPT-Ada Voyager launch**: see What Matters Today. GPT-6.2 Cyber and GPT-Ada physics: see Model Releases & Research.

## 🛡️ Anthropic

- **Structured outputs**: Anthropic's docs say models later than Claude 5.5 may return 200 with stop_reason `schema_enforcement_failed`, which the SDK does not retry; on Amazon Bedrock the failure returns a 400 error ([docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)).
- Pretraining-research block update: see Drama & Notable Discourse.

## 🛠️ Tools & Community

- **AWS Strands Evals** harness optimization: on τ²-bench telecom, pass rate rose from 60% to 99% with 16% fewer tokens; on Terminal-Bench 2.1, 71% fewer tokens with pass rate within 5 points of baseline ([InfoQ](https://www.infoq.com/news/2026/12/strands-harness-optimizer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Tuning the harness, not the model, is becoming a main cost lever for agents.
- **NVIDIA Isaac Sim** adds Microduck native APIs; the demo runs Nemotron 3.5 Bolt E2B 2GB and Cosmos 3 Edge locally on Jetson Orin Nano ([HF Blog](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)).
- **HF trending models**: Mistral's NemoChonk-Nano-95B-A7B-Preview rises to #1 (from #2) with 2303 likes; DeepSeek-V4.1-Flash-1214 falls to #2 with 4621 likes ([HF](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview), [HF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter, as of Dec 21, 2026** (token counts; ranks only, no percent deltas given): DeepSeek V4.1 Flash 1214 #1 at 121T; Flash 1017 #2 at 44T; Flash #3 at 11.6T ranks unchanged ([OpenRouter](https://openrouter.ai/rankings)).
- **Rest of the top 8**: Claude Opus 5.5 #4 at 8.57T (up from #6); GLM 5.3 Flash #5 at 8.42T; GPT-6 Luna #6 at 8.19T (up from #7); Hy4 flash #7 at 6.27T (up from #8); Muse Ember 1.1 (free) #8 at 5.8T (down from #4) ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index**: latest release December 15, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

## 🎭 Drama & Notable Discourse

- **Pretraining-block backlash, update**: CNBC reports Anthropic's next Opus will block work on "LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes." Hugging Face CEO Clement Delangue called it "a very bad decision" ([CNBC](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html)). **Take:** Open-research objection is now moving from complaint to organized response.
- **MITNC-1.0**: Simon Willison reports a source-available license ("MIT + NO CLAUDE") excluding Anthropic has apparently appeared in 11,000 repos ([Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/)). Gary Marcus frames the anger as a "Declaude" backlash ([Marcus](https://garymarcus.substack.com/p/pay-me-nine-figures-and-nobody-gets)).
- **Rattle**: reportedly, per X posts, a pull request deleting Anthropic's Rattle project is the most-reacted in GitHub history with over 8,000 reactions; another post claims Rattle was designed to hinder ML research ([X post](https://twitter.com/hanoverr56/status/2134663585133412667), [X post](https://twitter.com/macintogdev/status/2134722652149358923)). Not independently verified.

## ⚖️ Legislation & Regulation

### Federal (Legislative)

- **Anthropic network and Congress**: a draft independent audit counts 459 of 533 sitting members in records tied to Anthropic's network; employee or PAC gifts reached 202 members by September 2026, from 10 at end-2024. Records do not establish any effect on votes ([audit](https://kevinnbass.github.io/anthropic-network-money-congress/)). Figures stated separately: $6.0M employee giving, $226K PAC, $40.0M announced for Public First Action ([audit](https://kevinnbass.github.io/anthropic-network-money-congress/)).

### State

- **New York Stealth Crawler Protection Act**: Gov. Kathy Hochul vetoed it. It would have required automated web tools to disclose their operators; EFF and 17 groups said it threatens digital privacy and will stifle independent journalism ([EFF](https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web)). **Take:** Scrapers and agent builders avoid a disclosure mandate for now.

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Hacker News users report** Opus 5.6 safeguards blocking genealogy research, plus false positives on crash dumps, server settings and an invoice VAT change; some commenters dispute that Anthropic gave a doxxing rationale ([HN thread](https://news.ycombinator.com/item?id=51000903)).
- **Subscription cancellations**: HN posts and a personal blog report cancelling Anthropic subscriptions over new restrictions ([HN](https://news.ycombinator.com/item?id=51002983), [HN](https://news.ycombinator.com/item?id=51002896), [blog](https://verne.sh/goodbye-anthropic/)).
- **Anti-data center voting**: see Data Center Infrastructure (DCD Magazine #63).

## 🔌 US Power Grid Capacity

- **Project Jupiter**, Doña Ana County, New Mexico: FERC-approved pipeline for a planned 2.45GW fuel cell facility; state air permit pending. See What Matters Today and Data Center Infrastructure.

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 95 | 622k | 122k | 183k | 439k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 99.3k | 28.3k | 0 | 99.3k |
| **Sonnet 5.5**<br><small>writing</small> | 21 | 42 | 128 | 1.67M | 114k |
| **Total** | **118** | **721k** | **150k** | **1.85M** | **651k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
