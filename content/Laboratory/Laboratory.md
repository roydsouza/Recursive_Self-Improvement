---
title: "Laboratory"
type: blueprint
updated: 2026-12-02
---

[[index|Recursive Self-Improvement]] › Laboratory

![[Laboratory Banner.svg]]

# 🧪 Laboratory: a citizen scientist's RSI lab

> [!abstract] In brief
> A plan for Roy's own **citizen-scientist RSI lab** on the M5 laptop: reproduce small, known self-improvement loops, score them honestly on tests the loop never saw, then ask an original question and perhaps publish. **Nothing runs yet:** the safety rules must be finished and Roy must pick a first experiment.

> [!warning] Blueprint, not yet running
> Nothing runs until Roy approves a specific experiment, after the Lab Safety Rules are in force.

## 🎯 What the lab is for
To **learn by doing**: reproduce known self-improvement results at small scale on the M5 laptop, measure them honestly, then ask original questions, and perhaps publish one day.

## 🪜 The stages
| Stage | What happens | You'd come away with |
|---|---|---|
| **0 · Ground rules** | the Lab Safety Rules written, reviewed by Lilith, approved by Roy; the experiment template agreed | a lab that is safe by construction |
| **1 · Reproduce** | small, known loops. **(a)** A prompt that improves itself on a fixed benchmark (OPRO / PromptBreeder style). **(b)** A small local model that trains on its own filtered reasoning (STaR style). **(c)** A coding agent improving its own scaffold on a toy repository (self-improving-agent style). | hands-on understanding; a measuring harness |
| **2 · Measure** | a held-out evaluation ratchet, as in the Coven's Self-Improving Mules: every claimed improvement is scored blind on data the loop never saw | the habit that separates science from a diary |
| **3 · Ask** | an original question at the edge of what's known, chosen from [[Research]] gaps (e.g. *when do self-modifications plateau?*) | a result nobody has written down |
| **4 · Share** | a write-up: a blog post, then perhaps a workshop paper or an arXiv preprint, with code and data | a public contribution |

## 🧰 What we already have
- **Local models on the M5:** MLX and a model server that `lab-run` starts **for each run, on its own port** (never the factory's shared server), so small loops cost nothing per token.
- **The ratchet pattern:** held-out, blind-judged evaluation (Samira, Self-Improving Mules).
- **Sandboxing:** deny-by-default `sandbox-exec` profiles, or a Lima VM for code-writing agents, under a supervisor (`lab-run`) that owns the caps and writes the record. See Lab Safety Rules.
- **The Coven as staff:** Nemesis builds, Athena reads the literature, Minerva checks claims, Lilith attacks the setup, Serenity draws the figures, Galena coordinates. They prepare runs *inside* the run folder; the folder is hashed and reviewed at approval (rule 10).

## 📋 Every experiment gets
A page in the [[Experiment Log]] with: the hypothesis · the method · the budget and time cap · the safety review · the results with the held-out score · what it means · what's next.

## ❓ Open choices (for Roy)
- First experiment: (a), (b) or (c) above?
- How much local compute and time per week?
- Publish under your name, or a project name?
