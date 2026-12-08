---
title: "Zero"
type: story
chapter: 4
updated: 2026-12-07
tags: [rsi, stories, alphago-zero, self-play]
---

[[index|Recursive Self-Improvement]] › [[Stories/Stories|Stories]] › Chapter 4

# ♾️ Chapter 4: Zero

*London, 2017.*

The AlphaGo that beat Lee Sedol ([[Stories/03 Move 37|Chapter 3]]) had a teacher: humanity. It first studied a large collection of games played by strong human players, and only then improved by playing against itself.

DeepMind's next question was bolder. **What if you gave it no teacher at all?**

## A blank board

The new program, **AlphaGo Zero**, was given the rules of Go and nothing else: no human games, no opening books, no hints. It started out playing randomly. Then it played game after game **against itself**. After each game it adjusted its neural network to predict the moves and winners of its own games a little better, which made it a slightly stronger opponent for itself, which made the next games better teachers. 🟢

That is a loop. It is not the full intelligence explosion Good imagined ([[Stories/01 The Last Invention|Chapter 1]]), because the program couldn't change its own design, only its own skill, and only within one game. But inside that box, it was **a system improving itself by generating its own training data**.

## Three days

After **three days** of self-play, AlphaGo Zero played the version of AlphaGo that had beaten Lee Sedol. It won **100 games to 0**. 🟢 The results were published in *Nature* in **October 2017**. 🟢

Along the way, it rediscovered many patterns human players had developed over thousands of years, and then **abandoned some of them** for moves of its own.

Two months later, a more general version, **AlphaZero**, taught itself chess and shogi the same way, reaching superhuman strength in each within hours of training. 🟢

## Why it matters

AlphaGo Zero showed that, in a domain with clear rules and a clear score, **human data can be a ceiling rather than a floor**. A system that generates its own experience and learns from it can go further than its teachers.

The hard question this vault asks is what happens when the "game" is **writing better AI**: a domain with fuzzy rules and no simple score, but where the prize is everything.

> [!success] 🔭 **Where the story goes next.** Self-play's descendants, systems that generate their own training data and improve on it, are tracked in → [[Research/Self-Generated Data and Self-Training|Self-Generated Data and Self-Training]]

**Next:** [[Stories/05 The Fifty-Six-Year Record|Chapter 5: The Fifty-Six-Year Record]]

---

### Sources (read 2026-12-07)
- Google DeepMind, "AlphaGo Zero: Starting from scratch" (2017): no human data; after three days of self-play it beat the version that defeated Lee Sedol by 100 games to 0. https://deepmind.google/blog/alphago-zero-starting-from-scratch/
- D. Silver et al., "Mastering the game of Go without human knowledge", *Nature* 550 (October 2017); "AlphaGo Zero", Wikipedia. https://en.wikipedia.org/wiki/AlphaGo_Zero
- D. Silver et al., "A general reinforcement learning algorithm that masters chess, shogi and Go through self-play", *Science* 362 (2018), preprint December 2017.
