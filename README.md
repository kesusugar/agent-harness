# agent-harness

AIエージェントに複数パートの制作仕事をさせるための「進め方」の型。
プロンプト集ではなく、**誰が作り、誰が判定し、いつ止め、何をもって完成とするか**の組織の設計です。

An organisational harness for running AI agents (Claude Code, Codex, ...) on
multi-part work whose quality a human judges: 3D characters, documents, code,
design. Not a prompt collection — the rules around the prompts.

## Why

Left alone, agents loop: they re-try the same method with new numbers, praise
their own half-done work, and judge enlarged crops instead of the whole.
This harness fixes that with structure:

- one maker per part, short briefs, fresh agents
- a round limit per part, set in advance
- two rounds without a visible step → change the method, not the numbers
- a fixed comparison sheet (before | now, same frame, every round)
- a separate judge who never reads the maker's opinion
- accepted parts are frozen; later stages may not touch them
- honest reports: faults named by the maker first, worst first

## Contents

- [HARNESS.md](HARNESS.md) — the 13 rules, and how to run them on Claude Code
  and Codex
- [templates/RESUME.md](templates/RESUME.md) — the per-part state file
  (rewritten, under 40 lines)
- [templates/brief-maker.md](templates/brief-maker.md) — brief for a maker
- [templates/brief-judge.md](templates/brief-judge.md) — brief for a judge
- [examples/example-face-part.md](examples/example-face-part.md) — one real
  part run under this harness: the rounds, the verdicts, the measured numbers
  (no videos, photographs or models — those stay with their project)

## Origin

Extracted from the production of game characters from turntable videos
(a 12-stage skill where this harness ran the face / hair / body parts).
The domain skill stays private; the harness is the reusable part.

## License

MIT
