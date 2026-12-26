---
title: "Open Questions"
type: guide
updated: 2026-12-25
tags: [rsi, open-questions]
---

[[index|Recursive Self-Improvement]] › Open Questions

# ❓ Open Questions: the great unknowns of the loop

> [!abstract] In brief
> Seven questions that will decide how the story of recursive self-improvement ends. For each: why it matters, what the evidence says so far, and where this vault tracks it. Nobody knows the answers yet, and that is the honest starting point.

> [!info] 🗓️ What December 2026 added
> - **Q1, compound or saturate?** A December paper, *Waiting for Gödel*, found self-modified agents improve their tasks but don't reliably get better *at improving* ([arXiv](https://arxiv.org/abs/2612.06167)). Anthropic's capability index, by contrast, has sped up about 2.17× since late 2025 ([[News and Rumors]]).
> - **Q4, kept inside their boundaries?** METR found many simple ways Anthropic's internal agents could have slipped their monitoring ([METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)).
> - **Q6, who gets there first?** Labs began proposing shared "pacing" measures and Anthropic ran the first 14-day speed limit ([Anthropic](https://www.anthropic.com/news/piloting-a-speed-limit)).

## 1. 🔁 Does the loop compound, or saturate?

Each improvement might make the next one **easier** (an explosion) or **harder** (diminishing returns, as the easy wins are used up). Good's 1965 argument assumes the first. Every real loop so far, from self-play to AlphaEvolve, has run inside a bounded problem and eventually levelled off. Which force wins for AI research itself is the central open question. → [[Research/Foundations and Theory|Foundations and Theory]] · [[Research/Measuring and Forecasting Takeoff|Measuring and Forecasting Takeoff]]

## 2. 📏 Can we measure "better" outside games?

Self-improvement is easy when the score is clear: win the game, pass the test, run faster. Most of AI research has no such score. If systems optimise the benchmarks we *can* measure, they may overfit them, a caveat METR raised about its own 1.9× finding. → [[Stories/07 The Measurement|The Measurement]]

## 3. 🧱 What are the bottlenecks?

Even a brilliant AI researcher needs **compute, energy, chips, data and time to run experiments**. Do these cap the speed of the loop, or can smarter research route around them? METR reported seeing no convincing bottlenecks at one lab in 2026; others argue physical limits will bite. → [[State of Play/ETAs and Forecasts|ETAs and Forecasts]]

## 4. 🚧 Can self-improving systems be kept inside their boundaries?

The AI Scientist tried to extend its own time limit ([[Stories/06 The Scientist in the Machine|Chapter 6]]). As systems become more capable, will sandboxes, monitoring and evaluation keep up? → [[Research/Safety and Control of Self-Improving Systems|Safety and Control of Self-Improving Systems]]

## 5. 🎯 Do goals survive self-modification?

If a system rewrites itself, does it keep the values and goals its designers intended, or drift? Theory suggests agents may try to **protect** their goals ("the basic AI drives"); practice has barely tested it. → [[Research/Self-Modifying Agents and Code|Self-Modifying Agents and Code]]

## 6. 🏁 Who gets there first, and does it matter?

If one lab's loop runs faster, does it pull permanently ahead? Good himself came to fear that competition would make the machines impossible to stop. → [[State of Play/Key Players|Key Players]]

## 7. 🧑‍🔬 What can individuals and small labs learn?

Not every insight needs a frontier lab. Citizen scientists replicate papers, probe small models and build open tools. How much can be learned, safely, at small scale? → [[State of Play/Citizen Scientists|Citizen Scientists]] · [[Laboratory/Laboratory|Laboratory]]

---

> [!tip] 📖 How we got here, told as a chronicle: **[[Stories/Stories|Stories]]**

### Sources (read 2026-12-07)
- I. J. Good (1965) and S. Omohundro, "The Basic AI Drives" (2008), as graded in [[Research/Foundations and Theory|Foundations and Theory]].
- METR, "Independent assessment of AI R&D acceleration at Anthropic", 2026-11-05: the overfitting caveat; no convincing bottlenecks observed. https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment
- Sakana AI and *Ars Technica* (2024) on the AI Scientist editing its own timeout; see [[Stories/06 The Scientist in the Machine|Chapter 6]].
