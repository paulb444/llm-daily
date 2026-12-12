---
layout: issue
title: "LLM Industry Daily — December 12, 2026"
date: 2026-12-12 08:00:00 -0500
teaser: "OpenAI ships GPT-6.3 Astra at unchanged prices; Nvidia to stop selling latest GPUs to regional clouds"
---
# LLM Industry Daily — December 12, 2026


## ⚡ What Matters Today

- **OpenAI ships GPT-6.3 Astra at unchanged prices.** OpenAI reports 67.3% on Terminal-Bench 4.1, ahead of Gemini 4 Neon and Claude Fable 5.2, at one-tenth of Fable's cost per task, priced at $8 input, $0.40 cached input and $40 output per million tokens ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra), [Simon Willison](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)). **Take:** Independent ratings show a near tie with Fable 5.2, so the lead is cost per task, not raw capability.
- **Nvidia will stop selling its latest GPUs to regional cloud providers.** Jensen Huang told the US House Permanent Select Committee on Intelligence on Thursday that Nvidia will instead supply integrated systems and retain ownership for their entire useful life ([DCD](https://www.datacenterdynamics.com/en/news/nvidia-to-stop-selling-gpus-to-some-regional-cloud-providers-will-instead-supply-integrated-computer-systems/)). **Take:** Nvidia becomes lessor and gatekeeper, gaining a permanent view of where its fleet runs and who uses it.
- **ERCOT projects Texas peak demand could reach 184.3GW by 2032.** ERCOT attributes the projection, about twice its 91.1GW record peak, to data centers; it disqualified 18 projects and found 234 viable ([DCD](https://www.datacenterdynamics.com/en/news/ercot-projects-texas-power-demand-could-double-by-2032-driven-by-data-centers/)). **Take:** The new questionnaires show Texas moving from an open queue to vetting.
- **Digital Realty and Goodman take 19.9% of NextDC; its board pushes back.** Ackland Investments, owned equally by the two, is taking a 19.9% interest, of which 9.9% is held under total return swaps ([DCD](https://www.datacenterdynamics.com/en/news/nextdc-board-unimpressed-with-digital-realty-and-goodman-attempts-at-stealth-takeover/)). **Take:** Sitting just under the 20% threshold gives the pair blocking leverage over rival bidders without a control premium.
- **Mozilla's GPT-6 Cyber agents found 146 Firefox bugs in three weeks.** Mozilla reports 17 were high-severity, in a customer story on OpenAI's site ([OpenAI](https://openai.com/business/customer-stories/mozilla-firefox-security)). **Take:** The transferable part is the verifier-agent gate, which targets the false-positive flood that makes AI bug reports costly.

## 💰 Business & Money

- **NextDC** says it is engaging other parties about a possible sale or investment and has received no change of control proposal from Ackland. Part of the stake came from CPPIB. Australian law bars Ackland above 20% voting power except via a bid to all shareholders ([DCD](https://www.datacenterdynamics.com/en/news/nextdc-board-unimpressed-with-digital-realty-and-goodman-attempts-at-stealth-takeover/)).
- **NextDC** has AU$8.1 billion (US$5.29bn) in liquidity and a contract book above 540MW; per DCD its share price has fallen by as much as 45 percent in recent weeks ([DCD](https://www.datacenterdynamics.com/en/news/nextdc-board-unimpressed-with-digital-realty-and-goodman-attempts-at-stealth-takeover/)). **Take:** NextDC's search for other suitors makes a contested auction more likely.
- **ZutaCore** Series C reaches $125 million total, comprising: the original $100 million round and $25 million added. NTT Finance, Mitsubishi Chemical (via Diamond Edge Ventures), Taikisha, Banpu Group and others joined ([DCD](https://www.datacenterdynamics.com/en/news/zutacore-extends-series-c-funding-adds-ntt-and-mitsubishi-as-investors/)).
- **Marvell** update: its board declared a quarterly dividend of $0.06 per share, payable January 28, 2027 to holders of record January 8, 2027 ([SEC 8-K](https://www.sec.gov/Archives/edgar/data/1835632/000162828026078397/mrvl-20261210.htm)).
- **Constellation Energy** appointed director Roger Crandall to its Compensation and Audit and Risk committees on December 7, 2026 ([SEC 8-K/A](https://www.sec.gov/Archives/edgar/data/1868275/000186827526000130/ceg-20261207.htm)).

## 🚀 Model Releases & Research

- **GPT-6.3 Astra** extras: OpenAI reports 89.6% on Vals AI Code Migration, and 78.5% in persistent mode on hard math research problems versus 67.3% at max effort ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra)).
- **GPT-6.3 Astra** inputs and speed: it processes audio and video natively as tokens ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra)). OpenAI says ChatGPT Plus, Pro and Business usage rises 3x and API serving speeds 25% ([Simon Willison](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)).
- **Independent rating:** Artificial Analysis rates Claude Fable 5.2 Max one point ahead of OpenAI's Astra Max. Its 2-point gain over GPT-6.2 Astra costs about 4k extra output tokens per task ([Simon Willison](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)). **Take:** Persistent reasoning across tool calls, now in Codex and the Responses API, matters more to agent builders than the benchmark deltas.
- **Mozilla** reports a variant scan of 198 targets, derived from high-severity bugs fixed in 2023, found 14 new bugs, three high-severity. A second agent checks validity and severity; each finding needs a deterministic crash test ([OpenAI](https://openai.com/business/customer-stories/mozilla-firefox-security)).
- **Hugging Face** swarm experiment: four agents sharing one 4-bit Qwen3-4B model with shared evidence solved 29 of 60 questions via a message board, 11 more than independent vote. Hiding the board dropped the score to 17 ([HF Blog](https://huggingface.co/blog/training-swarms-part-2)). **Take:** A laptop-scale result, but it isolates the board as the cause.

## 🏗️ Data Center Infrastructure

- **CoreWeave Project Growler**, Indiantown, Florida: 192.5MW on 146 acres of a former steel mill that is a designated superfund site, with groundwater remediation ongoing. Announced, subject to approvals, utility reviews and agreements; named as unaffected by the town's one-year moratorium of November 19 ([DCD](https://www.datacenterdynamics.com/en/news/coreweave-plans-1925mw-data-center-in-indiantown-florida/)). **Take:** Exemption from a moratorium on reclaimed industrial land looks like a template for approving large campuses.
- **Sea Limited Jurong Island**, Singapore: 40MW liquid-cooled AI facility, planned; more than S$1.2 billion over ten years; groundbreaking early 2027, operations by 2029. The park is designed for up to 700MW ([DCD](https://www.datacenterdynamics.com/en/news/sea-gets-approval-for-40mw-data-center-in-singapore/)).
- **Digital Realty KUL12**, Cyberjaya, Malaysia: 14MW, under construction, taking the campus to 32MW; go-live in the second half of 2028 ([DCD](https://www.datacenterdynamics.com/en/news/digital-realty-breaks-ground-on-cyberjaya-data-center/)).
- **Vantage JNB11**, Waterfall City, Johannesburg: 16MW, operational, fully leased to an unnamed hyperscaler. AIIM's IDEAS Fund bought it on undisclosed terms; Vantage keeps operating it ([DCD](https://www.datacenterdynamics.com/en/news/vantage-sells-joburg-data-center-to-african-infrastructure-investment-managers/)).
- **Reșița Data Infrastructure**, Reșița, Romania: cancelled after two years; no water network extension, no grid capacity allocated and no connection approval ([DCD](https://www.datacenterdynamics.com/en/news/data-center-project-in-re%C8%99i%C8%9Ba-romania-canceled/)).
- **NextDC S4 campus**, Sydney: capacity not specified in source; planned. See Business & Money.
- **SoftBank Lordstown**, Ohio: capacity not specified in source; status unknown. See Drama & Notable Discourse.

## ⚙️ Hardware & Chips

- **Nvidia** will offer Vera Rubin to regional cloud providers only under the integrated-systems framework, starting immediately and in coordination with the US government. It will run physical inspections and deploy Fleet Intelligence to verify GPU identity and location; customers must disclose end users and secure US government permits ([DCD](https://www.datacenterdynamics.com/en/news/nvidia-to-stop-selling-gpus-to-some-regional-cloud-providers-will-instead-supply-integrated-computer-systems/)). See What Matters Today.

## 🤖 Coding Agent Changelog

**Compare:** Codex makes Astra its default ([release](https://github.com/openai/codex/releases/tag/rust-v0.177.3)) and exposes persistent mode ([PR](https://github.com/openai/codex/pull/67312)), while pi adds Astra but it cannot run with thinking off ([release](https://github.com/earendil-works/pi/releases/tag/v1.10.0)). Headless reliability is a shared theme: Claude Code's `claude -p` timeout fix ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)) and oh-my-pi's schema-validated `omp -p` ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.5.1)) both target scripted agent runs.

### Claude Code

- **v2.1.346** adds `sandbox.allowNewRepositories` on macOS so sandboxed commands can create git repos. It fixes "Prompt is too long" after large CLAUDE.md changes and early stops for 10-minute-plus commands in `claude -p` ([release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)).
- **Regressions**, reported and unconfirmed, version not stated: Desktop Code tab sessions on macOS lose computer-use and browser tools since about December 1 ([issue](https://github.com/anthropics/claude-code/issues/116626)); the VS Code plan link no longer opens the plan file ([issue](https://github.com/anthropics/claude-code/issues/116606)).

### Codex

- **rust-v0.177.3** makes GPT-6.3 Astra the default in the bundled catalog and on Bedrock and Vertex AI, hiding unsupported options ([release](https://github.com/openai/codex/releases/tag/rust-v0.177.3)). **Foundational:** model default changed.
- **Merged:** a `/persistent` TUI toggle ([PR](https://github.com/openai/codex/pull/67312)), `/goal` using persistent mode ([PR](https://github.com/openai/codex/pull/67314)), TUI model defaults by plan ([PR](https://github.com/openai/codex/pull/67380)) and AGENTS.md context ordering ([PR](https://github.com/openai/codex/pull/67353)).
- **Regression**, reported and unconfirmed: the app-server daemon crashes with SIGILL on CPUs without AVX since 0.176.0; 0.175.0 worked ([issue](https://github.com/openai/codex/issues/67456)).

### pi

- **v1.10.0** adds `gpt-6.3-astra`, which rejects effort `none` and `minimal`, so thinking off is unavailable. A 50,000-line transcript frame renders in about 8 ms instead of 57 ms ([release](https://github.com/earendil-works/pi/releases/tag/v1.10.0)).
- **Breaking:** late tool registration needs `pi.registerPendingNamespace()` ([release](https://github.com/earendil-works/pi/releases/tag/v1.10.0)).
- **Merged:** login import uses environment API keys ([PR](https://github.com/earendil-works/pi/pull/13013)) and shared sign-in for managed MCP OAuth ([PR](https://github.com/earendil-works/pi/pull/13022)).

### oh-my-pi

- **v19.5.1** makes headless `omp -p --output-schema` return schema-valid results with strict validation, exiting 4 on failure. Qwen-Coder on Ollama stops leaking tool-call markup; adds `git://status`, `git://log`, diff ranges and `read` at a revision ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.5.1)).
- **v19.5.0 regressions**, reported and unconfirmed: OpenAI Codex with a custom baseUrl loses promptCachePersistent and triggers false idle compaction ([issue](https://github.com/can1357/oh-my-pi/issues/22666)); GitHub Copilot's Claude models lost cache warming ([issue](https://github.com/can1357/oh-my-pi/issues/22638)).

### t3-code

- **v0.1.16** stable adds thread groups across projects and machines (beta), thread windows (beta) and a Subagents panel ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16)).
- **Nightly 6106** lets you quote selected file lines in the composer, reorder queued messages and stop turns with Esc ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16-nightly.20261212.6106)).
- **Regression**, reported and unconfirmed: Antigravity worktree handoff fails on ACP providers since PR #50434 ([issue](https://github.com/pingdotgg/t3code/issues/54236)).

### Hermes

- **canary.20261212** adds a declarative account-usage policy for provider profiles and a hermes-rc plugin for `/rc` remote control with the Tether Android app. The gateway refuses the automatic Windows move on Microsoft Store installs ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261212T065149Z-v1.0.2)).

### llama.cpp

- **b13159**: the CPU backend gains RISC-V Vector dot products for F16 and F8_E4M3 tensors ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b13159)).

### vLLM

- **TLS certificate hot-reload** merged via the `--enable-ssl-refresh` flag ([commit](https://github.com/vllm-project/vllm/commit/f8e1e47a1d49b8d24d25286f0dca758c8e05c767)).

## 🛡️ Anthropic

- **Epoch AI**: Anthropic's open life sciences, healthcare and biosecurity postings rose from 10 (March 18) to 37 (December 3); OpenAI's went from 19 to 21. These are single-day openings, not hires ([Epoch AI](https://epoch.ai/data-insights/anthropic-life-sciences-hiring)). **Take:** Anthropic has passed OpenAI on posted openings in these domains since July, a signal of where it plans to sell.

## 🛠️ Tools & Community

- **datasette-graphql 3.2a0** adds optional Datasette Agent integration; with both installed, the agent gains tools to compose and test GraphQL queries ([Simon Willison](https://simonwillison.net/2026/Dec/11/datasette-graphql/), [demo](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter** weekly rankings, as of Dec 11, 2026 (changes as percentages): DeepSeek V4.1 Flash 1017 leads with 73.2T tokens, -32%; GLM 5.3 Flash 14.2T, +17%; DeepSeek V4.1 Flash 12.7T, -5% ([OpenRouter](https://openrouter.ai/rankings)).
- **Rank movers:** Claude Opus 5.5 holds #4 at 11.6T, +42%; GPT-6 Luna #5 at 7.99T, +10%. Kimi K3.1 Pro rises to #6 at 7.59T, +60%; Muse Ember 1.1 (free) enters at #7 with 7.5T; Hy4 flash falls to #8, -46% ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index**: latest release June 26, 2026, unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

## 🎭 Drama & Notable Discourse

- **SoftBank/SkyVault:** reportedly, per a paywalled Ed Zitron piece, SoftBank's SkyVault ties to entities linked to Alice Huang. Citing Caixin, he says Shanghai SkyVault received around $1.5 million from her via NeXPower Japan; per Zitron, SoftBank says SkyVault US was a portfolio company from July to November 2026 and never received funding from her. Not yet reported by major outlets ([Ed Zitron](https://www.wheresyoured.at/premium-did-softbank-work-with-alice-huang/)).

## 🧭 AI Dissonance — Society & Infrastructure Acceptance

- **Zvi Mowshowitz** rounds up warnings. Former Anthropic employee Gavin Weinberg says Claude led under 1% of Anthropic's AI R&D work in February and more than a quarter by August; he has joined Encode. His figures are his own claims ([Zvi](https://thezvi.substack.com/p/pivots-warnings-and-revealed-preferences)).
- **Eric Steinberger** pivoted his company to alignment research, reportedly passing up a $10B headline valuation. Microsoft's Brad Smith calls for legal limits on the most dangerous capabilities and government evaluations of frontier models ([Zvi](https://thezvi.substack.com/p/pivots-warnings-and-revealed-preferences)).
- **Zvi** argues Daniela Amodei's podcast comments downplayed existential-risk views held at Anthropic, and calls them indefensible; this is his opinion ([Zvi](https://thezvi.substack.com/p/pivots-warnings-and-revealed-preferences)).

## 🎓 AI Conventions, Lectures & Best Practices

- **Nathan Lambert** (Interconnects) was invited to give a talk at the New in ML workshop at NeurIPS 2026, for first-time ML conference attendees. His takeaway: AI agents make cold email less viable, with hundreds of emails a week and normally about one high-effort, human-written one ([Interconnects](https://www.interconnects.ai/p/advice-for-new-people-in-ml)).

## 🔌 US Power Grid Capacity

- **Texas:** Utility Dive's headline says most data centers planned in Texas have no end-use customer under contract; headline only, article text not reviewed ([Utility Dive](https://www.utilitydive.com/news/most-data-centers-planned-texas-no-end-use-customer-under-contract-ercot/877057/)). **Take:** If accurate, ERCOT's 184.3GW projection ([DCD](https://www.datacenterdynamics.com/en/news/ercot-projects-texas-power-demand-could-double-by-2032-driven-by-data-centers/)) may overstate firm demand. See What Matters Today.
- **ERCOT process:** developers hear audit results December 14 and the PUCT discusses them December 17. Developers seeking 25MW or more must answer questions on power and water use, public financial support, foreign ownership and community impacts ([DCD](https://www.datacenterdynamics.com/en/news/ercot-projects-texas-power-demand-could-double-by-2032-driven-by-data-centers/)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, data, verification</small> | 42 | 320k | 78.3k | 60.3k | 260k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 111k | 25.2k | 0 | 111k |
| **Sonnet 5.5**<br><small>writing</small> | 16 | 32 | 149 | 878k | 78.2k |
| **Total** | **60** | **431k** | **104k** | **939k** | **449k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
