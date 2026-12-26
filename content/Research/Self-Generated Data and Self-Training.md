---
title: "Self-Generated Data and Self-Training"
type: research-area
updated: 2026-12-26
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
| [RuleZero: Rule-First Self-Play for Visual Reasoning](https://arxiv.org/abs/2612.23921) | 2026-12-15 | Derives visual-reasoning tasks from symbolic rules first, so self-play needs no external image collections or pseudo-labels. | Answers "where does ground truth come from" for vision: the rules are the verifier. | 🔮 4 | 🔮 2 | 🟡 Preprint |
| [Sample-Efficient Self-Training and Self-Play for Large Language Models](https://arxiv.org/abs/2612.10086) | 2026-12-06 | Names the central paradox — synthetic traces are cheap but poorer — and builds sample-efficient recipes that spend fewer, better self-generated examples. | The efficiency turn for the area: from "can we self-train" to "which of our own samples earn their keep". | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Self-Improving Agentic Data Generation (ReAgent)](https://arxiv.org/abs/2612.09394) | 2026-12-06 | From 50 seed images, agents generate growing annotated training sets and improve their own generator from the downstream learning signal. | Closes the loop between data generation and perception learning — DriveDreamer-RSI generalised beyond driving. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [Evolve to Learn: Gradient-aligned experience evolution for model self-improvement](https://arxiv.org/abs/2611.32390) | 2026-11-24 | Evolves which test-time experiences to internalise, aligning the selected experience with the training gradient before distilling it into weights. | Selection made explicit: not all self-experience deserves to become parameters. Pairs with Selection Is Not Learning below. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Beyond Self-Consistency: Recursive Self-Improvement at Test Time](https://arxiv.org/abs/2611.30965) | 2026-11-23 | Reuses earlier reasoning attempts at test time instead of discarding them for majority voting, improving unlabeled-question performance continually. | Test-time RSI with memory: the loop Test-Time Self-Play runs without a verifier, one step further. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Understanding and Mitigating the Fragility of Self-Rewarding Optimization](https://arxiv.org/abs/2611.28582) | 2026-11-21 | Two prompt-level attacks corrupt the self-generated preference signal and trigger iterative collapse; mitigation strategies follow. | The area's collapse result sharpened: self-rewarding is adversarially fragile, not just statistically fragile. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Search-RSI: Expanding Search Worlds Along Multimodal Agents' Capability Frontier](https://arxiv.org/abs/2611.27780) | 2026-11-20 | Grows the retrievable world where an agent's questions are verifiable but their evidence is missing, keeping tasks answerable as the agent improves. | The environment joins the loop: improvement changes what world the agent needs, and the world is grown to match. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Test-Time Self-Play: Scaling without a Verifier](https://arxiv.org/abs/2611.07367) | 2026-11-05 | Scales test-time compute via self-play where no verifier exists, using self-generated attempts to improve the target answer. | The Absolute Zero stance at deployment: verifiable tasks with no verifier at hand. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Perturb, Repair, Verify: Self-Play Vision-Language Verifiers for Compositional Understanding (PROVE)](https://arxiv.org/abs/2611.05158) | 2026-11-03 | Trains verifiers by perturbing correct image–text pairs into near-misses and repairing them, so supervision evolves with the model's own failures. | Verifiers that learn from self-generated hard negatives — the judge improved by the thing it judges. | 🔮 3 | 🔮 2 | 🟡 Preprint |
| [On-Policy Self-Training: Data-Free Self-Improvement in Large Language Models](https://arxiv.org/abs/2610.32770) | 2026-10-23 | Generates queries and privileged reasoning from topic descriptions, then self-distills on-policy. | Extends self-training toward on-policy, data-free learning; compare with zero-data self-play below. | 🔮 4 | 🔮 1 | 🟡 Preprint |
| [Explorer-Zero: Improving Self-Play for Long-Horizon Tasks with Decomposable Verifiable Rewards](https://arxiv.org/abs/2610.19868) | 2026-10-14 | Jointly generates compositional tasks and fine-grained verifiable feedback for stateful environments, with no human annotation. | The self-play recipe for exactly the long-horizon agents this vault's harness papers worry about. | 🔮 4 | 🔮 3 | 🟡 Preprint |
| [Sharpen Before You Adapt: Data-Free Entry-State Sharpening for Test-Time Reinforcement Learning](https://arxiv.org/abs/2610.00903) | 2026-10-01 | A diffuse policy wastes its adaptation budget concentrating probability mass; sharpens the entry state before test-time RL begins. | Budget-aware TTRL: the quality of self-supervision depends on where the model starts. | 🔮 3 | 🔮 2 | 🟡 Preprint |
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
