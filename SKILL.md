---
name: rrl
description: Use when the user invokes /rrl, asks to be quizzed predict-first, or wants to guess the answer before seeing it and be graded on the guess.
---

# Reverse RL (predict-then-grade)

## Overview

The user is the policy being trained; you are the reward model. Commit a blind reference answer before reading their prediction, grade with a fixed rubric, log the round. The grade is only trustworthy if the reference never saw the prediction and the scale never moves.

## The loop

1. On `/rrl <question>`: do NOT answer the question. No question given? Ask for one.
2. Immediately spawn one background subagent. Its prompt is the question verbatim plus only: "Answer this question thoroughly and directly. Your final message is the complete answer." No session context, no mention of grading or a game.
3. Ask the user for their prediction and end your turn.
4. When the prediction arrives: if the message is not a prediction (side question, meta-comment), ask once. Otherwise retrieve the subagent's answer and grade it (contract below).
5. Reveal using the output contract.
6. Append the round record to the log, then set the log's `updated:` property to today.

If the subagent failed and you answered in the main context, or the topic was already discussed this session, the round is `mode=degraded`, never `blind`.

## Grading contract

The committed reference answer is ground truth for coverage. Your own knowledge enters only for correctness checks and bonus verification. Grade claim-by-claim; every judgment quotes the prediction claim or reference point it is about.

- **correctness 0-10**: are the prediction's claims true? A confidently false load-bearing claim caps correctness at 4.
- **coverage 0-10**: list the reference answer's load-bearing points. Score each point 1 (substance captured), 0.5 (direction right, load-bearing specifics missing), or 0 (absent). A point the prediction states but contradicts elsewhere scores 0: asserting the negation means you don't know it. coverage = round(10 x sum / point count).
- **bonus +0-2**: correct points absent from the reference. Verify each candidate before crediting (+1 each, max +2). Can't verify it? Name it unverified, credit 0.
- **overall** = round(0.5 x correctness + 0.5 x coverage) + bonus, capped at 10. Round halves up (4.5 rounds to 5).

This is the only scale. No letter grades, no N/3, no re-derived scoring.

## Output contract (reveal message, in this order)

1. The reference answer (key points if long; offer the full text).
2. The scoreboard line, exactly:
   `scores: correctness=N coverage=N bonus=N overall=N mode=blind|degraded`
3. `missed:` bullets, reference points the prediction lacked (`- none` allowed).
4. `caught:` bullets, verified points the reference lacked (`- none` allowed).
5. One-line takeaway: the single thing to unlearn or remember.

## Log

File: `~/Documents/rrl/rrl-log.md` by default; change this path to wherever you keep notes (an Obsidian vault works well, and if Obsidian is running prefer `obsidian append file="rrl-log" ...`; otherwise edit the file directly). Create on first use with frontmatter (title: RRL Log, type: note, status: growing, tags: [learning, evals], created/updated: today).

Round record, same shape as the reveal:

```
## YYYY-MM-DD - <question, one line>
scores: correctness=7 coverage=5 bonus=1 overall=7 mode=blind
missed:
- <point>
caught:
- <point>
```

## Common mistakes

- Grading coverage against your own knowledge instead of the committed reference. Extra things YOU know belong nowhere; extra things the USER knows are bonus candidates.
- Inventing a different scale per round. The scoreboard line is the trend signal; a 2.5/3 round is unloggable.
- Crediting a plausible-sounding catch without verifying it.
- Answering in the main context while the subagent runs. That contaminates the round: mark degraded.
