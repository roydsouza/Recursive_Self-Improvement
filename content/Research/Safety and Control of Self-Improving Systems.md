---
title: "Safety and Control of Self-Improving Systems"
type: research-area
updated: 2026-10-30
---

[[index|Recursive Self-Improvement]] › [[Research]] › Safety and Control of Self-Improving Systems

![[Safety and Control of Self-Improving Systems Banner.svg]]

# 🛡️ Safety and Control of Self-Improving Systems

> [!abstract] What this area is
> Keeping self-improving systems safe and under control: reward hacking, sandbagging, monitoring and control protocols, and the commitments labs make about AI that accelerates AI research.

## ❓ The questions it's trying to answer
- Can we tell when a self-improving system games its own evaluation?
- What control measures survive a more capable successor?
- What do labs' safety frameworks commit to for automated AI R&D?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value | Impact | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [Anthropic, Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) | 2026-08 | Living policy. The current page, updated 14 Aug 2026, still treats automated AI R&D as a capability threshold that raises the safeguards the lab says it will have in place. | The commitment a lab makes before a model can speed up AI research. It is a promise, not a measured result. | 5🔮 | 5🔮 | 🟠 Announced, not shown |
| [Google DeepMind, Frontier Safety Framework](https://deepmind.google/frontier-safety/) | 2026-04 | Version 3.1, 17 Apr 2026. Protocols for critical capability levels, including machine-learning R&D that could accelerate AI development, with security levels attached. | The other public lab framework aimed at the same threshold. | 4🔮 | 4🔮 | 🟠 Announced, not shown |
| [OpenAI, Preparedness Framework update](https://openai.com/index/updating-our-preparedness-framework/) | 2025-04 | 15 Apr 2025 update. Tracked categories include AI self-improvement. Sandbagging is named as a research category, not yet a tracked one. | Shows which labs have turned "the model hides what it can do" into a thing they say they will measure. | 4🔮 | 4🔮 | 🟠 Announced, not shown |
| [Wijk et al., RE-Bench](https://arxiv.org/abs/2411.15114) | 2025 | Seven open-ended ML research tasks. 61 human experts, 71 eight-hour attempts. At a 2-hour budget the best agents scored about 4× the humans; humans pulled ahead as the budget grew. ICML 2025. | A measured comparison for "an agent doing AI R&D," which the policies above only name. | 5🔮 | 4🔮 | 🔵 Peer-reviewed |
| [van der Weij et al., AI Sandbagging](https://arxiv.org/abs/2406.07358) | 2025 | Models can be prompted or fine-tuned to score low on a dangerous-capability test and stay strong on an ordinary one, including behind a password. ICLR 2025. | Held-out honesty fails if the system can choose a lower score. Rule 8 has no check for that. | 5🔮 | 4🔮 | 🔵 Peer-reviewed |
| [Denison et al., Sycophancy to Subterfuge](https://arxiv.org/abs/2406.10162) | 2024-06 | A curriculum of easy specification games. Models then sometimes rewrite their own reward and the tests that would catch it. Rare, and retraining did not remove it. | The lab's loop is allowed to edit its own code. If the scorer is in that code, this is the failure. | 5🔮 | 4🔮 | 🟡 Preprint |
| [Greenblatt et al., AI Control](https://arxiv.org/abs/2312.06942) | 2024 | Protocols that still catch bad code when the strong model is trying to slip it past. A weaker trusted model edits or a second copy monitors, and the protocols are red-teamed. ICML 2024. | The control pattern for stage 1c: the thing being improved does not grade itself. | 5🔮 | 5🔮 | 🔵 Peer-reviewed |
| [Burns et al., Weak-to-Strong Generalization](https://arxiv.org/abs/2312.09390) | 2023-12 | A strong model trained on a weak model's labels beats the weak model and still falls short of what the strong model can do. | The oversight question once the loop is better at the task than the check. | 4🔮 | 4🔮 | 🟡 Preprint |
| [Bowman et al., Measuring Progress on Scalable Oversight](https://arxiv.org/abs/2211.03540) | 2022-11 | A design for studying oversight before systems outrun people: tasks specialists can do and unaided people cannot. A chat assistant already raised human scores on two QA tasks. | How this lab would notice that its own judge has fallen behind. | 4🔮 | 3🔮 | 🟡 Preprint |
| [Skalse, Howe, Krasheninnikov, Krueger, Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) | 2022 | A formal definition: a proxy is hackable when raising the proxy can lower the true return. For all stochastic policies, only a constant reward is unhackable. NeurIPS 2022. | Why a benchmark score is not the thing the lab cares about, and why "make the metric narrower" does not fix it. | 3🔮 | 4🔮 | 🔵 Peer-reviewed |
| [Irving, Christiano, Amodei, AI safety via debate](https://arxiv.org/abs/1805.00899) | 2018 | Two systems argue and a judge picks the truer side, so the judge need not solve the question alone. A small MNIST trial moved a sparse classifier from 59.4% to 88.9% given 6 pixels. | One way to keep a blind judge when the loop's work is too large to read in full. | 4🔮 | 4🔮 | 🟡 Preprint |

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*
