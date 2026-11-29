---
layout: issue
title: "LLM Industry Daily — November 29, 2026"
date: 2026-11-29 08:00:00 -0500
teaser: "Lian plans a 500m dollar London IPO for its AI data center business, likely in H1 2027"
---
# LLM Industry Daily — November 29, 2026


## ⚡ What Matters Today

- **Lian plans a $500m London IPO.** Per Bloomberg, via DCD, co-founder Fiorenzo Manganiello said the AI data center developer chose the London Stock Exchange and likely lists in the first half of 2027 ([DCD](https://www.datacenterdynamics.com/en/news/ai-data-center-developer-lian-plans-500m-ipo-in-london-uk/)). **Take:** A US bank in talks and a London listing suggest Lian wants US investors without listing in New York.
- **Google adds four context-parallelism strategies to MaxText.** The open-source JAX framework now trains with context up to 14 million tokens on Cloud TPUs; Google reported 70% MFU up to 4 million tokens on TPU 5p ([InfoQ](https://www.infoq.com/news/2026/11/google-long-context-training/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Multi-million-token training becomes a configuration choice, which gives labs a reason to rent TPUs.
- **Pinecone open-sources pg_pinecone for Postgres.** The Apache 2.0 extension adds vector search to existing pgvector columns with no Pinecone account; performance figures are Pinecone's own benchmarks, not independently verified ([InfoQ](https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** A dedicated vector-database vendor is meeting Postgres users where they already are, conceding ground to "just use Postgres" setups.

Threads: European AI compute is financed through public equity (Lian, London) and a state coal-region transition fund (Leipzig) ([DCD](https://www.datacenterdynamics.com/en/news/ai-data-center-developer-lian-plans-500m-ipo-in-london-uk/), [DCD](https://www.datacenterdynamics.com/en/news/construction-begins-on-ai-data-center-for-leipzig-university-germany/)).

## 💰 Business & Money

- **Lian** IPO detail: BNP Paribas SA, Berenberg, Investec Plc and Societe Generale SA are arranging the offering. Manganiello said Lian is in talks to add a US bank and also considered the Amsterdam Stock Exchange ([DCD](https://www.datacenterdynamics.com/en/news/ai-data-center-developer-lian-plans-500m-ipo-in-london-uk/)). Headline figures in What Matters Today.

## 🏗️ Data Center Infrastructure

- **AI Data Centre Leipzig (KIRZL)**, Alte Messe, Leipzig, Saxony, Germany: construction begun for Leipzig University. Investment just under €53 million ($57.9m), mostly from a Saxony fund for lignite regions; 6,700 sqm over three stories; operational hoped by summer 2029 ([DCD](https://www.datacenterdynamics.com/en/news/construction-begins-on-ai-data-center-for-leipzig-university-germany/)).
- **KIRZL capacity:** earlier planning information suggested about 1.4MW IT capacity, expandable to 4.4MW; waste heat planned for district heating ([DCD](https://www.datacenterdynamics.com/en/news/construction-begins-on-ai-data-center-for-leipzig-university-germany/)). **Take:** Germany is spending coal-transition money on academic AI compute, tying digital infrastructure to lignite regions' economic transition.
- **Lian**: IPO of a data center developer; see Business & Money.

## 🤖 Coding Agent Changelog

### oh-my-pi

- **v19.3.0:** SQLite credentials can be encrypted via the OS vault, and compaction stops sending summary requests after cancellation or failure. Breaking: the OpenAI `promptCache.breakpoint` value `latest-stable-message` is renamed `message-boundaries` ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.3.0)).

### t3-code

- **v0.1.14-nightly.20261129.5438** (and 5 earlier builds): MCP credentials can come from environment variables, keeping keys out of settings.json; agents can add or switch project MCP servers and read and retry GitLab CI jobs ([release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261129.5438)).
- **Compare:** oh-my-pi and t3-code both move secrets out of plaintext config, by different routes: OS vault versus environment variables ([release](https://github.com/can1357/oh-my-pi/releases/tag/v19.3.0), [release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.14-nightly.20261129.5438)). **Take:** Credential hygiene is becoming a baseline expectation for agent harnesses.

### Hermes

- **canary.20261129T064533Z-v0.23.5:** adds a Linux AppImage feed planner, admission gate and R2 prune protection; wecom and weixin move to the official plugin catalog; `/platforms pause|resume` refuses local use and gives guidance ([release](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5)).

### llama.cpp

- **b12844** (and 7 earlier builds): Metal ADD fusion no longer aborts on nemotron_h, `--chunks` is honored with `llama-perplexity --kl-divergence`, and unicode tokenization is faster ([release](https://github.com/ggml-org/llama.cpp/releases/tag/b12844)).
- **Regression (reported, unconfirmed, since PR #31669):** SYCL llama-server hangs in warmup with `--spec-type draft-mtp` on 2x Arc Pro B60 ([issue](https://github.com/ggml-org/llama.cpp/issues/33282)).

### vLLM

- **No release;** merged MiniCPM5-15B-A2.5B model support ([commit](https://github.com/vllm-project/vllm/commit/77b42a28490136bfc7743b2f2a09764b60b2e26d)) and Octave KV cache on RDNA4 ([commit](https://github.com/vllm-project/vllm/commit/dbec96b35c83b97e240b2b3e6932e58b47e569f6)).

## 🏢 OpenAI

- **Embedded evaluator pilots,** reportedly, per Zvi Mowshowitz; not yet reported by major outlets. OpenAI signed agreements on November 16 with Apollo Research, Goodfire, METR and Transluce. Assessors get "some of the same internal resources" its researchers use, including model checkpoints, source code, training and evaluation data, and monitoring systems ([Zvi](https://thezvi.substack.com/p/openai-somewhat-embeds-good-evaluators)).
- **Evaluator terms:** Apollo is to publish two reports, with OpenAI able to request redactions. METR is to assess misaligned behavior in OpenAI's largest RL run to date ([Zvi](https://thezvi.substack.com/p/openai-somewhat-embeds-good-evaluators)).
- **Critique:** Former OpenAI safety researchers Mikita Balesni and Tomek Korbak say this falls short of the employee-level access Sam Altman promised in September, citing no Slack access and limits on which employees assessors can approach ([Zvi](https://thezvi.substack.com/p/openai-somewhat-embeds-good-evaluators)). **Take:** Redaction rights and limits on access to people are the real test of whether embedded evaluation is independent or curated.

## 🛠️ Tools & Community

- **MaxText** supports All-Gather, All-to-All (Ulysses), P2P (Ring Attention) and A2A + P2P (USP). Google reported P2P at 48.7% MFU on TPU 7 versus 37.1% on TPU 5p. MaxText 0.2.4 is on PyPi, DockerHub and GitHub ([InfoQ](https://www.infoq.com/news/2026/11/google-long-context-training/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** The TPU 5p to TPU 7 gap suggests long-context efficiency depends on newer interconnect generations.
- **pg_pinecone** uses an IVF index with RaBitQ quantization and filters during search. Pinecone's benchmarks claim 1.000 recall in 12.3 ms at 10% selectivity, versus at best 0.920 recall in 5.9 ms for HNSW ([InfoQ](https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)).
- **pg_pinecone index size:** Pinecone reports a 136 MB index for one million 768-dimensional vectors versus 2 GB for pgvector HNSW ([InfoQ](https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)). **Take:** Filtered-search accuracy and memory use are the pitch; both need independent benchmarks.
- **HF trending models:** Ternary-Bonsai-2.5-27B-GGUF rose to #3 from #4 with 776 likes; Sulphur-3 fell to #4 from #3 ([HF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF), [HF](https://huggingface.co/SulphurAI/Sulphur-3)).
- **HF trending datasets:** nvidia/USDCraft-10K is new at #5 with 278 likes ([HF](https://huggingface.co/datasets/nvidia/USDCraft-10K)).

## 📈 LLM Adoption Tracker (US & ROW)

### Model & Provider Usage

- **OpenRouter** (week as of Nov 28, 2026; deltas are rank positions): DeepSeek V4.1 Flash 1017 stays #1 at 90.6T tokens. MiniMax M3.1 Flash moved up to #7 from #8 at 4.76T tokens; Kimi K3.1 Pro fell to #8 at 4.69T ([OpenRouter](https://openrouter.ai/rankings)).
- **Anthropic Economic Index:** latest release June 26, 2026; unchanged since then ([Anthropic](https://www.anthropic.com/economic-index)).

## 📊 Report Generation Stats

| Model | Calls | Input | Output | Cache read | Cache write |
|:--|--:|--:|--:|--:|--:|
| **Haiku 5.5**<br><small>articles, repos, verification, data</small> | 24 | 209k | 37.3k | 28.0k | 181k |
| **Opus 5.5**<br><small>brief, review</small> | 2 | 83.1k | 11.3k | 0 | 83.0k |
| **Sonnet 5.5**<br><small>writing</small> | 14 | 28 | 195 | 546k | 59.8k |
| **Total** | **40** | **292k** | **48.8k** | **574k** | **324k** |
{: .stats}

Tokens: k = thousand, M = million. Input = uncached tokens. Writing totals exclude the final stats step.
