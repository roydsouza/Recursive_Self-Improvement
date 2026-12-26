---
title: "Candidate Models"
type: tracker
updated: 2026-12-25
---

[[index|Recursive Self-Improvement]] › [[State of Play]] › Candidate Models

![[Candidate Models Banner.svg]]

# 🤖 Candidate Models

> [!info] Verification note
> Snapshot of selected models with public coding, reasoning, or tool-use evidence; the lab column indicates the publisher, not independent validation. It is not an exhaustive live ranking.

> [!abstract] What this page tracks
> The systems most likely to drive self-improvement first: frontier models with the strongest autonomous research and coding ability, and the evidence for each.

| Model | Lab | Why it's a candidate | Key evidence (benchmarks, dated) | Last checked |
|---|---|---|---|---|
| **GPT-6.2 Astra, GPT-6.3 Astra, GPT-Ada** | OpenAI | Rated **High for AI Self-Improvement** by OpenAI, roughly an extra strong research engineer per researcher. 6.2 Astra was the first externally released model at High | 6.2 Astra High (2026-11-17, [OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol)); 6.3 Astra High, not Critical (2026-12-11, [system card](https://deploymentsafety.openai.com/gpt-6-3-astra)); 🟠 GPT-Ada High, not Critical, partner-only via Voyager (2026-12-21, [addendum](https://deploymentsafety.openai.com/gpt-ada)). GPT-6 Cyber stayed below High (2026-11-05, [card](https://deploymentsafety.openai.com/gpt-6-cyber)). Company-reported | 2026-12-25 |
| **Model 7** (internal); Claude Opus 5.6 and Sonnet 5.6; Fable and Mythos 5.2 | Anthropic | Model 7 crosses Anthropic's RSP threshold for **"Automated R&D in key domains"** (not full automation) | Capability-index slope up about 2.17× (95% CI 1.74–2.67×) (2026-12-10, [risk update PDF](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf)). Fable/Mythos 5.2 were trained with some AI-research capabilities limited (2026-11-09, [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-2)). Opus 5.6 held back to strengthen safeguards that cover a narrow AI-research slice (2026-12-21, [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)); no model-specific AI-R&D threshold in the fetched releases. Company-reported | 2026-12-25 |
| **Gemini 4 Carbon, Hydrogen, Neon; Gemini Helium** | Google DeepMind | Frontier releases under Google's Frontier Safety Framework | Hydrogen, Neon and Helium carry forward Argon's AI-R&D acceleration and automation CCLs as **not reached** (2026-11 and 2026-12-18, [Helium card](https://deepmind.google/models/model-cards/gemini-helium), [Hydrogen](https://deepmind.google/models/model-cards/gemini-4-hydrogen), [Neon](https://deepmind.google/models/model-cards/gemini-4-neon)); Carbon's result is in a separate report not yet read. Company-reported | 2026-12-25 |
| GPT-5 series | OpenAI | Agentic coding and tool use; OpenAI reports internal use in software/research workflows | GPT-5: 74.9% on SWE-bench Verified at release; OpenAI later recommends SWE-bench Pro due to Verified contamination ([GPT-5 for developers](https://openai.com/index/introducing-gpt-5-for-developers/), [benchmark note](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)) | 2026-10-31 |
| Claude Opus series | Anthropic | Coding, agentic search, and long-running tool use (vendor-described) | Opus 4.5 system card reports 80.6% SWE-bench Verified and 51.6% SWE-bench Pro, averaged over five trials ([system card](https://www-cdn.anthropic.com/bf10f64990cfda0ba858290be7b8cc6317685f47.pdf)) | 2026-10-31 |
| Gemini family | Google DeepMind | AlphaEvolve uses Gemini Flash and Gemini Pro as an LLM ensemble for algorithm discovery | AlphaEvolve announcement and reported results, 2025-05-14 ([DeepMind](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)) | 2026-10-31 |
| Grok 4 | xAI | xAI reports reasoning, native tool use, and real-time search; no “AI scientist” performance claim verified | Company launch announcement, 2025-07-09 ([xAI](https://x.ai/news/grok-4)) | 2026-10-31 |
| DeepSeek-R1 | DeepSeek | Open-weight reasoning model; release report describes math, code, and reasoning capabilities | [Release and technical report links](https://api-docs.deepseek.com/news/news250120/) (company-reported benchmarks) | 2026-10-31 |
| Kimi K2 | Moonshot AI | Open-weight model explicitly trained for agentic intelligence | Company technical report; benchmark values are self-reported ([arXiv:2507.20534](https://arxiv.org/abs/2507.20534)) | 2026-10-31 |
| GLM-4.6 | Z.ai / Zhipu AI | Company describes stronger reasoning, coding, and tool-using agents than GLM-4.5 | [GLM-4.6 release](https://z.ai/blog/glm-4.6), company-reported benchmarks | 2026-10-31 |
| Qwen3 | Alibaba / Qwen | Multiple model sizes released with open weights; Qwen reports competitive math and coding evaluations | [Qwen3 release](https://qwenlm.github.io/blog/qwen3/) | 2026-10-31 |

*Verification passes by Minerva (2026-10-31; 2026-12-25 for the three new rows at the top). The ratings are each lab's own classification: METR's independent comparison of 2026-11-20 ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update)) runs only to Claude Opus 5.5 and GPT-6 Astra, so no later model here has an independent post-release assessment. The older rows are the 2025 baseline. Treat provider benchmarks as self-reported and compare only results with compatible task sets, harnesses, and model settings.*

**Also watch (the frameworks):** [OpenEvolve](https://github.com/codelion/openevolve) (community implementation of evolutionary coding ideas), [ShinkaEvolve](https://github.com/SakanaAI/shinkaevolve) and [AI Scientist v1/v2](https://github.com/SakanaAI/AI-Scientist-v2) (Sakana AI), [Agent Laboratory](https://arxiv.org/abs/2501.04227), [MLGym](https://arxiv.org/abs/2502.14499), and the open [ChemCrow code](https://github.com/ur-whitelab/chemcrow-public) / [Coscientist paper](https://doi.org/10.1038/s41586-023-06792-0). The **first open-source closed loop** on one of these beating its own baseline on a public benchmark is the citizen-science RSI signal; and any lab system card claiming its own research was materially accelerated by its own model is the canonical RSI confirmation.
