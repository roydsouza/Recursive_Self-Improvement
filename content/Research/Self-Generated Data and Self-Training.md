---
title: "Self-Generated Data and Self-Training"
type: research-area
updated: 2026-10-30
---

[[index|Recursive Self-Improvement]] › [[Research]] › Self-Generated Data and Self-Training

![[Self-Generated Data and Self-Training Banner.svg]]

# 🔁 Self-Generated Data and Self-Training

> [!abstract] What this area is
> Models that create their own training signal: generating and filtering their own reasoning, judging their own answers, playing against themselves, or proposing their own problems.

## ❓ The questions it's trying to answer
- Does self-generated data keep improving a model, or collapse it?
- Where does the ground truth come from: verifiers, execution, self-judgement?
- How far can 'zero external data' approaches go?

## 📚 Papers
*Newest first. Each entry is verified at the source before it is listed. Grades follow the [[Grading Rubric]].*

| Paper | Date | What it does | How it relates | Value (graded 2026-11-02) | Impact (graded 2026-11-02) | Evidence |
|---|---|---|---|:-:|:-:|:-:|
| [On-Policy Self-Training: Data-Free Self-Improvement in Large Language Models](https://arxiv.org/abs/2610.32770) | 2026-10-23 | Generates queries and privileged reasoning from topic descriptions, then self-distills on-policy. | Extends self-training toward on-policy, data-free learning; compare with zero-data self-play below. | 🔮 4 | 🔮 1 | 🟡 Preprint |
| [Self-Play Pretraining with Zero Data](https://arxiv.org/abs/2609.30063) | 2026-09-24 | Co-evolves a sequence generator and learner from random initialization using computable targets. | Moves self-play earlier than Absolute Zero’s task-level reasoning loop, starting from random initialization. | 🔮 5 | 🔮 1 | 🟡 Preprint |
| [ForTIFAI: fending off recursive training induced failure for AI model collapse](https://www.nature.com/articles/s44387-026-00127-w) | 2026-07-04 | Uses confidence-aware training to tolerate more synthetic data before model collapse. | Counterpoint to the collapse results below: tests a training method that delays degradation under synthetic data. | 🔮 4 | 🔮 3 | 🔵 Peer-reviewed |
| [Aligning Large Language Models via Fully Self-Synthetic Data](https://arxiv.org/abs/2510.06652) | 2025-10-08 | SAO generates prompts, responses, and preference labels for its own alignment training. | Broadens self-training from generated answers to self-generated preferences, alongside Self-Rewarding Language Models. | 🔮 4 | 🔮 1 | 🟡 Preprint |
| [Absolute Zero: Reinforced Self-play Reasoning with Zero Data](https://arxiv.org/abs/2505.03335) | 2025-05-06 | Proposes and solves verifiable code-reasoning tasks through self-play reinforcement learning. | Builds on verifier-based self-training such as STaR, but lets the model propose its own coding tasks. | 🔮 5 | 🔮 3 | 🔵 Peer-reviewed |
| [How to Synthesize Text Data without Model Collapse?](https://arxiv.org/abs/2412.14689) | 2024-12-19 | Studies synthetic-data ratios and distribution shift; proposes editing generated tokens against human data. | Proposes token-level mitigation complementary to the broader mixing strategies in Collapse or Thrive? | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Collapse or Thrive? Perils and Promises of Synthetic Data in a Self-Generating World](https://arxiv.org/abs/2410.16713) | 2024-10-22 | Compares replacement and accumulation strategies for synthetic training data. | Qualifies the model-collapse warning: accumulation with original data can fare better than replacement. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [AI models collapse when trained on recursively generated data](https://www.nature.com/articles/s41586-024-07566-y) | 2024-07-24 | Demonstrates loss of distribution tails and model collapse under recursive generated-data training. | Motivates the synthetic-data mitigation studies above; establishes the collapse risk under recursive replacement. | 🔮 5 | 5 | 🔵 Peer-reviewed |
| [Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking](https://arxiv.org/abs/2403.09629) | 2024-03-14 | Trains models to generate token-level rationales that improve next-token predictions. | Applies self-generated reasoning at token level, preceding later rationale bootstrapping and self-play methods. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020) | 2024-01-18 | Uses an LLM as its own judge during iterative preference optimization. | Shares the iterative self-training pattern with SPIN, adding a model-generated reward signal. | 🔮 5 | 4 | 🔵 Peer-reviewed |
| [Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models](https://arxiv.org/abs/2401.01335) | 2024-01-02 | SPIN iteratively trains against generations from the previous model, starting from human SFT data. | Complements Self-Rewarding Language Models: self-play supplies comparisons while human SFT remains the starting anchor. | 🔮 5 | 4 | 🔵 Peer-reviewed |
| [STaR: Bootstrapping Reasoning With Reasoning](https://proceedings.neurips.cc/paper_files/paper/2022/hash/639a9a172c044fbb64175b5fad42e9a5-Abstract-Conference.html) | 2022-03-28 | Generates rationales, keeps those that yield correct answers, and fine-tunes iteratively. | Earlier rationale self-training foundation later extended by Quiet-STaR and verifier-guided self-play. | 🔮 5 | 🔮 3 | 🔵 Peer-reviewed |

## 🔗 How this area connects
- Other research areas: [[Research]]
- Who is doing it now: [[Key Players]] · [[Candidate Models]]
- Try it yourself: [[Laboratory]]

## 📝 My notes
*Roy's notes: questions, hunches, experiment ideas.*
