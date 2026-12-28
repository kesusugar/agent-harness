# HARNESS: how the work is organised

日本語：同じ所を回らないための進め方。1つの部分に1人・短い指示・回数の上限。いつも同じ比べる物。作った人とは別の目で見る。受け入れた所は凍らせる。

A harness for running AI agents (Claude Code, Codex, etc.) on multi-part work
where quality is judged by a human: creative production, 3D, documents, code.
The point is not the prompts. The point is the organisation around them:
who makes, who judges, when to stop, and what "done" means.

## Rules

1. **One maker a part, one person at a time.** Split the work into parts
   (e.g. research / draft / figures / check). Parallel makers of whole
   deliverables burn tokens (each re-reads its long history) and wait for the
   same machine.
2. **Short brief, fresh agent.** The brief names the goal, the files, the
   limits, and the comparison sheet to deliver. History lives in RESUME.md,
   not in the conversation.
3. **Round limit.** Set a maximum number of rounds per part in advance
   (example: main part 4, secondary 3, mend 2). A round = change, build,
   sheet, verdict. At the limit: stop, report the honest state.
4. **Two rounds without a visible step: change the method** (write the new
   method in one line before starting), not the numbers.
5. **Fixed comparison sheet**: before | now, same crop, same size, same
   conditions, every round. Never change the frame between rounds.
6. **A judge who looks himself** (not the maker, not told what the maker
   thinks): lists faults worst first, each with a place and a cure or
   "unknown"; answers the pass question ("is this the thing that was asked
   for?") yes or no. He opens the outputs at full size and checks their file
   times (stale sheets get judged by mistake).
7. **Numbers beside pictures**: measurements can fail a round; only the
   deliverable itself, looked at, can pass it.
8. **Freeze what is accepted**: copy to `best/<part>_<n>/`, list it under
   FROZEN. Later stages must not change it.
9. **One queue, one lock**: heavy jobs run one after another through a shared
   lock (see `run_locked` pattern in the templates). Never delete another's
   lock; never end processes you did not start.
10. **File ownership**: each maker writes only into its own folder; the shared
    repository is changed by the leader alone.
11. **Watchdogs**: every job has a time limit and ends by itself; every script
    quits when it fails.
12. **Backups**: scripts and best states also outside the scratch folder, at
    the end of every accepted part.
13. **Honest reports**: what was looked at, what is still wrong, what was not
    tried.

## RESUME.md (one per part, under 40 lines, rewritten, not appended)

See `templates/RESUME.md`.

## Brief templates

See `templates/brief-maker.md` and `templates/brief-judge.md`. Fill in the
CAPITALS and paste. A brief always names: goal, owned folder, frozen parts
that must not be touched, round and time limits, the fixed comparison sheet,
the pass criteria, and the deliverables.

## Using it with Claude Code and Codex

| | Claude Code | OpenAI Codex |
|---|---|---|
| makers and judge | subagents, one at a time; judge = a fresh subagent that gets only the outputs and the brief | if no subagents are at hand, run the parts in sequence with the same files; finish a part, write RESUME.md, start the next as if new |
| judge without a second agent | - | view only the sheet and the target, before reading RESUME.md; write the fault list to `verdict.md` first, then compare |
| long jobs | background task | same lock runner; poll its log file |
| finding the rules | a line in CLAUDE.md / AGENTS.md pointing at this file, or a copy under `.claude/skills/` | AGENTS.md line, or a copy under `.agents/skills/` |

Handing over between tools and people: push RESUME.md, the settings file and
the scripts on a branch. Raw inputs and models move only where the owner has
said so.
