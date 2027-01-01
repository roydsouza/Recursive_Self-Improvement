---
title: "Citizen Scientists"
type: tracker
updated: 2027-01-01
---

[[index|Recursive Self-Improvement]] › [[State of Play]] › Citizen Scientists

![[Citizen Scientists Banner.svg]]

# 🧑‍🔬 Citizen Scientists

> [!info] Verification note
> This page lists public projects and the evidence they offer. Inclusion is not endorsement, and “open” describes the code or paper linked in each row.

> [!abstract] What this page tracks
> Hobbyists, independent researchers and small teams doing interesting self-improvement work in the open: our peers, and the people to learn from.

| Who | What they built or found | Where (link) | Why it's interesting | Found |
|---|---|---|---|---|
| RUA-Arena authors | Embodied practice, freeze and transfer tests in simulation: 7 harnesses, 3 base models, 4 robots, 8 scenes, "4,410 evaluation episodes drawn from 539 verified instances" | [arXiv:2612.37516](https://arxiv.org/abs/2612.37516), [GitHub](https://github.com/xwzhang221/RUA-Arena) | Tests whether practice transfers under a declared protocol; simulation, not discovery in the physical world | 2026-12-22 |
| RSI-Index authors (Novix-Infra) | A versioned index of "104 long-horizon tasks from 13 benchmarks": 728 runs across 7 models; authors' aggregate leaders Claude Opus 5.5 (60.89) and Sonnet 5.5 (60.75) | [arXiv:2612.23623](https://arxiv.org/abs/2612.23623) | One score across very different research tasks; single benchmarks can differ by 30–50 points, so it doesn't replace per-task evidence | 2026-12-15 |
| RSI-Compass (hypervolve-ai) | Evaluates six frontier research systems under three self-evolution paradigms; outer-loop self-improvement let a mid-tier agent rival stronger static systems | [arXiv:2612.18769](https://arxiv.org/abs/2612.18769), [GitHub](https://github.com/hypervolve-ai/rsi-compass) | Reports the failures too: "naive evolution is brittle", with negative transfer as target models scale up | 2026-12-11 |
| RSI meta-analysis (Garrido-Merchán) | Synthesis of 55 studies and 720 outcome series: multi-round loops gain 0.35 in log-odds (95% CI 0.24–0.45) | [arXiv:2612.14864](https://arxiv.org/abs/2612.14864) | The counterweight to success stories: where three rounds are reported the increments shrink and "the mean trajectory shows no acceleration"; few studies have compute-matched controls | 2026-12-09 |
| RSI-Env authors | An open-ended environment for agents improving themselves; with no benchmark feedback, the recursive "Self" line reports GPQA Diamond 65.2% → 73.2% and AIME 2026 53.3% → 56.7% | [arXiv:2611.01736](https://arxiv.org/abs/2611.01736) | Author-reported; no code link on the arXiv record, and the paper notes gains are hard to keep across capabilities | 2026-11-01 |
| FlashRSI (RUC-NLPIR) | A unified framework for RSI research: 16 methods across 33 benchmarks, with released evolution records | [GitHub](https://github.com/RUC-NLPIR/FlashRSI) | A useful warning: one method gains 9.21 points on SearchQA but loses 8 points on far transfer. Rising source scores can hide regressions | 2026-11-10 |
| RSIComposer (FreedomIntelligence) | Open framework with 18 built-in methods; the editable target can be prompts, programs, harnesses, weights or the RSI policy itself | [GitHub](https://github.com/FreedomIntelligence/RSIComposer) | Infrastructure, not a result: no headline controlled result in the README | 2026-11 |
| S-Code (sai-foundation) | Coding agent that stores verified repairs as reusable "Experiences" while weights and code stay fixed: +10.6 and +12.0 points success, 22–23% fewer model calls | [arXiv:2612.07455](https://arxiv.org/abs/2612.07455); [GitHub](https://github.com/sai-foundation/s-code) | Adjacent rather than strict RSI (memory reuse, not a self-improving optimizer); gains were smaller on adapted subsets | 2026-12-04 |
| ErrorBook-RSI authors | "Error books" to control collateral regressions in recursive self-improvement: +3.6 points on IMO-GradingBench (8 wins, 2 ties, 0 losses) | [arXiv:2612.16674](https://arxiv.org/abs/2612.16674) | Tackles the regression problem directly; preprint only, and its linked repository returned 404 | 2026-12-10 |
| OpenRSI (FrontisAI) | RSI-Rewardbench: 576 pairs from real agent runs across 31 benchmarks, testing whether a model can predict which experiment will do better | [GitHub](https://github.com/FrontisAI/OpenRSI) | A meta-evaluation dataset for judging research ideas, not evidence of self-improvement itself | 2026-12-14 |
| OpenEvolve community | Open-source evolutionary coding implementation; repository describes it as an AlphaEvolve-inspired system | [GitHub](https://github.com/codelion/openevolve) | A public implementation to inspect and test; its existence alone is not evidence of RSI or benchmark superiority. | 2026-10-31 |
| Sakana AI | AI Scientist v1/v2 and ShinkaEvolve provide open research-automation/evolution code; requirements vary by model and compute | [AI Scientist v1](https://github.com/SakanaAI/AI-Scientist), [v2](https://github.com/SakanaAI/AI-Scientist-v2), [ShinkaEvolve](https://github.com/SakanaAI/shinkaevolve) | v2 produced a paper with above-threshold reviewer scores in an ICLR workshop experiment, then withdrew it before publication; not an accepted published paper ([Sakana account](https://sakana.ai/ai-scientist-first-publication/)). | 2026-10-31 |
| Agent Laboratory authors | Agent Laboratory is an LLM-agent framework spanning literature review, experiments, and report writing, with human feedback stages | [arXiv:2501.04227](https://arxiv.org/abs/2501.04227); [GitHub](https://github.com/SamuelSchmidgall/AgentLaboratory) | An inspectable research pipeline; the paper reports human evaluations and notes human feedback improves outputs. | 2026-10-31 |
| Coscientist / ChemCrow research teams | Coscientist planned and executed chemistry experiments with robotic equipment; ChemCrow combines an LLM with chemistry tools and released code | [Coscientist, Nature 2023](https://doi.org/10.1038/s41586-023-06792-0); [ChemCrow, Nature Machine Intelligence](https://www.nature.com/articles/s42256-024-00832-8); [code](https://github.com/ur-whitelab/chemcrow-public) | Early examples of tool-using systems connected to physical or computational chemistry; experiments were bounded and supervised. | 2026-10-31 |
| ARC Prize community | Runs public reasoning competitions, including ARC-AGI-2 | [2026 competition](https://arcprize.org/competitions/2026/arc-agi-2), [leaderboard](https://arcprize.org/leaderboard) | A public generalization benchmark, not a direct measure of autonomous R&D. | 2026-10-31 |
| Independent projects (selection) | No specific project-level evidence was cited for the broad “hobbyist long tail” claim, so this row is removed pending concrete examples and reproducible results. | — | Track named projects with public artifacts and measured outcomes. | 2026-10-31 |

*Verification passes by Minerva (2026-10-31; 2026-12-25 for six Nov–Dec rows; 2027-01-01 monthly pass for the four December rows at the top, each read at its arXiv record or repository). Listing a public preprint doesn't mean its authors are unaffiliated hobbyists; all four results are author-reported and unreproduced. The new rows are bounded benchmark results, repository releases or preprints: none is independently reproduced, and none shows a system improving itself without limit. A project being runnable or open-source is not by itself evidence of autonomous discovery or self-improvement.*

*Watch for: the first **independent** (not a lab) closed loop beating a lab's own baseline; the first citizen-science **discovery** — a lab-validated result from a public agent; the first open training run whose model's own research was materially accelerated by its predecessor.*
