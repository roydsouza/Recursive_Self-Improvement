---
title: "Measuring and Forecasting Takeoff"
type: research-area
updated: 2026-12-26
---

[[index|Recursive Self-Improvement]] › [[Research]] › Measuring and Forecasting Takeoff

![[Measuring and Forecasting Takeoff Banner.svg]]

# 📈 Measuring and Forecasting Takeoff

> [!abstract] What this area is
> How we would know RSI is happening: measuring how long AI agents can work on their own, how fast capability compounds, and the models that forecast takeoff speed and timing.

## ❓ The questions it's trying to answer
- What is the best current measure of autonomous capability, and its trend?
- What would a 'tripwire' for the start of RSI look like?
- How do the main takeoff forecasts differ, and why?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value | Impact | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450) | 2026-12-24 | Benchmarks whether agents can improve their own harnesses — context, tools, feedback loops — with controls for luck and overfitting to the evaluation. | The tripwire question made concrete: watch harness-improvement numbers, not benchmark slopes. | 4🔮 | 2🔮 | 🟡 Preprint |
| [A System Dynamics Model for Physical Limits on Recursive Self-Improvement in Artificial Intelligence](https://arxiv.org/abs/2612.40616) | 2026-12-24 | Models RSI as a growth loop under compute and returns assumptions; growth stays finite unless each capability increment buys proportionally more research. | Takeoff speed as a parameter, not a vibe: the runaway condition stated and explored in a formal model. | 3🔮 | 2🔮 | 🟡 Preprint |
| [The Winner's Curse in Recursive Self-Improvement](https://arxiv.org/abs/2612.35155) | 2026-12-21 | Shows that picking the best of K edits by its largest observed gain overstates that gain, and proposes Double-Checked Acceptance: select on one half of the validation batch, evaluate on the other. | Selection bias as the quiet failure of self-improvement evaluation — the same caution as Lucky Runs, one level up. | 4🔮 | 3🔮 | 🟡 Preprint |
| [Lucky Runs or Real Lessons? Evidence-Gated Memory for Self-Improving Multimodal Agents](https://arxiv.org/abs/2612.32088) | 2026-12-19 | The same ReAct agent on the same 100 questions spans 7.7 accuracy points across three runs; gates memory writes on evidence instead of single-run validation scores. | A measured warning that run variance alone can fake improvement — the noise floor every keep/rollback decision needs. | 4🔮 | 2🔮 | 🟡 Preprint |
| [Benchmarking Frontier Models as Post-Training Researchers (Surge-RSI)](https://arxiv.org/abs/2612.32598) | 2026-12-19 | Gives a frontier agent 12 hours to post-train a model and measures the outcome, against the frontier labs' own announcements about automated AI R&D thresholds. | Turns "meets our threshold for automated R&D" from a claim into a task — the cleanest current tripwire for the start of RSI. | 4🔮 | 3🔮 | 🟡 Preprint |
| [RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement](https://arxiv.org/abs/2612.18769) | 2026-12-11 | Separates research autonomy, self-improvement and recursion into distinct evaluation axes, so RSI benchmarks stop talking past each other. | Vocabulary for the area's central confusion: most "RSI" evaluations measure one of three different things. | 3🔮 | 2🔮 | 🟡 Preprint |
| [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167) | 2026-12-03 | Separates the editor from the target system and measures second-order gains: self-modified harnesses improve their tasks, but evolved editors do not consistently make better edits. | Makes "improving at improving" a measurable quantity instead of a slogan — the area's defining question, operationalised. | 4🔮 | 3🔮 | 🟡 Preprint |
| [Blind to What They Can Fix: A Detection Gap in Self-Improving Agents](https://arxiv.org/abs/2611.29807) | 2026-11-22 | Agents that write their own runtime checks emit checks that fail silently; across five task domains, the byproducts of self-improvement are not trustworthy evidence. | A measured limit on trusting agent-emitted evaluations — the reason any RSI tripwire must be independent of the loop. | 4🔮 | 3🔮 | 🟡 Preprint |

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*
