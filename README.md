# rrl — Reverse RL for your brain

A Claude Code skill that flips the answer loop: **you predict the AI's answer before seeing it, then get graded against a blind reference.** The human is the policy being trained; the AI is the reward model.

![An rrl round in the terminal](assets/round.png)

## Why

The failure mode of working with AI all day is quiet: you stop retrieving, stop deciding, and start accepting. Research keeps confirming it (AI assistance measurably reduces independent performance and new skill formation), and every common countermeasure lives *outside* your workflow: separate practice apps, AI-free assessments, digital abstinence.

`rrl` puts the rep *inside* the moment you were about to offload. You were going to ask the question anyway. The rep costs only your prediction, and the AI's answer is a free answer key.

## How it works

```
/rrl how does prompt caching work in the Anthropic API?
```

1. Claude does **not** answer. It immediately spawns a background subagent whose prompt is your question verbatim and nothing else: no conversation context, no hint that a game is being played. That subagent writes the reference answer while you type.
2. You write your prediction of the answer.
3. Claude grades your prediction against the committed reference on a fixed rubric, reveals both, and appends the round to a markdown log.

The two properties that make the grade trustworthy:

- **Blindness.** The reference answer is committed by a fresh context that never saw your prediction or your session. If the topic already came up in the session, the round is honestly tagged `degraded` instead of `blind`.
- **A frozen scale.** Ungoverned LLM grading drifts: in baseline testing, the same prediction scored 4, 5, 5, 4, 6 across five runs, on scales that shifted between runs (5/10 one time, 2.5/3 another). The rubric below collapsed that to 4-of-5 runs producing the identical scoreboard.

## The rubric

- **correctness 0-10**: are your claims true? A confidently false load-bearing claim caps it at 4.
- **coverage 0-10**: each load-bearing point of the reference scores 1 (captured), 0.5 (direction right, specifics missing), or 0 (absent). A point you state but contradict elsewhere scores 0.
- **bonus +0-2**: correct points you had that the reference *lacked*, credited only after independent verification. Catching what the AI missed is the best outcome in the game.
- **overall** = round(0.5 x correctness + 0.5 x coverage) + bonus, capped at 10.

Every round appends a grep-able record:

```
## 2026-07-15 - michael jordan is the best nba player of all time
scores: correctness=8 coverage=5 bonus=0 overall=7 mode=blind
missed:
- the definitional reframe: "best" forks into peak vs cumulative career value
- the two-way case: DPOY + 9 All-Defensive First Teams
caught:
- none
```

Your misses accumulate into a reviewable list of blind spots; the scores line is stable enough to chart a trend once you have volume.

## Install

```bash
git clone https://github.com/Kejixu/rrl ~/.claude/skills/rrl
```

Then edit the **Log** section of `SKILL.md` to point at wherever you keep notes (an Obsidian vault works well). Invoke with `/rrl <question>` in Claude Code.

## What makes a good question

Factual, multi-point answers in a domain you half-know: "how does X work", "what are the tradeoffs of Y". Opinion questions work too, but they grade as argument-coverage (did you anticipate the case it makes, including its hedges), not correctness. The highest-value rounds are questions you feel *confident* about: high-confidence wrong answers are the most instructive entries in the log.

## How it was built

With TDD for skills: baseline runs first (watch ungoverned grading fail), then a minimal contract targeting the observed failures, then a refactor pass with re-testing. Two findings that shaped the design:

- Judge variance is a wording problem. The output contract fixed formatting instantly; the judgment rules took one refactor cycle (an explicit tie-break for contradicted points, and "round halves up" because `round()` is ambiguous).
- A rubric edit changes the grade regime: the same prediction scored 7 before an edit and 5 after. If you modify the rubric, treat old and new rounds as different datasets.

## Roadmap

v2 (`/rrl-work`, designed, not yet built) extends the gate to real work: commit your pick before the AI decides, predict the approach before it builds, with tiered integrity labels and a written-reflection queue for decisions whose outcomes never materialize.

## License

MIT
