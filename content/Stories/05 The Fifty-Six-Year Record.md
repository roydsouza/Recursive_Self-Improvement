---
title: "The Fifty-Six-Year Record"
type: story
chapter: 5
updated: 2026-12-07
tags: [rsi, stories, alphaevolve, algorithms]
---

[[index|Recursive Self-Improvement]] › [[Stories/Stories|Stories]] › Chapter 5

# 🧮 Chapter 5: The Fifty-Six-Year Record

*1969. A German mathematician surprises the world.*

Multiplying two grids of numbers, **matrices**, is one of the most common calculations on Earth. It runs inside weather forecasts, graphics cards and, above all, the neural networks of modern AI. The schoolbook method for multiplying two 2×2 matrices uses eight multiplications. Everyone assumed that was the minimum.

In **1969**, **Volker Strassen** showed it could be done with **seven**. Applied over and over, his trick makes large matrix multiplications fundamentally faster. 🟢 It started a hunt that has run ever since. For one particular case, multiplying two **4×4 matrices of complex numbers**, Strassen's method needed **49** multiplications, and for more than half a century nobody found a general way to do better. 🟢

## The evolver

In **May 2025**, Google DeepMind announced **AlphaEvolve**. It pairs a large language model, which proposes changes to computer programs, with automated tests that score each version. The best variants survive, are mutated again, and are tested again. It is the "try, measure, keep what works" road of [[Stories/02 The Child Machine|Chapter 2]], run at machine speed. 🔵

Among its results: an algorithm that multiplies two 4×4 complex matrices using **48** scalar multiplications, the first improvement in that setting over Strassen's 1969 method. 🔵

## The loop closes, a little

Then came the part that makes this chapter belong in *this* vault.

AlphaEvolve was set loose on Google's own infrastructure. It found a better way to schedule work across Google's data centres that, by DeepMind's account, recovers about **0.7%** of the company's worldwide computing resources. And it found a smarter way to split up a key matrix-multiplication routine inside the architecture of **Gemini**, the very model family that powers AlphaEvolve. That routine ran **23%** faster, cutting Gemini's overall **training time by about 1%**. 🔵

One per cent sounds small. But it is **an AI system making the training of AI systems faster**, its own lineage included. That is a single, measurable turn of the loop Jack Good described sixty years earlier.

## Why it matters

Good's intelligence explosion needs AI to improve AI. AlphaEvolve did, modestly and under close human supervision, on problems with clear scores. The open question is how far this reaches beyond problems where success is easy to measure.

> [!success] 🔭 **Where the story goes next.** AI systems that do parts of AI research themselves, graded paper by paper → [[Research/Automated AI Research|Automated AI Research]]

**Next:** [[Stories/06 The Scientist in the Machine|Chapter 6: The Scientist in the Machine]]

---

### Sources (read 2026-12-07)
- Google DeepMind, "AlphaEvolve: A Gemini-powered coding agent for designing advanced algorithms", 2025-05-14: 48 scalar multiplications for 4×4 complex-valued matrices, improving on Strassen's 1969 algorithm; recovering on average 0.7% of Google's worldwide compute; a 23% kernel speed-up giving a 1% reduction in Gemini's training time. https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/
- V. Strassen, "Gaussian elimination is not optimal", *Numerische Mathematik* 13 (1969).
- Rating 🔵: company-reported results with an accompanying technical report; independent replication of the infrastructure claims is not possible from outside.
