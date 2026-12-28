# Worked example: one character's face part

A real run of this harness, anonymised. The part: make the face of one game
character from two turntable videos (body and face), using Google's GNM Head.
The domain skill (inputs, tools, per-stage criteria) is not part of this repo;
this page shows only how the harness ran the part.

## The brief (excerpt)

- Maker owns one folder; cameras already solved. Limit: 4 rounds.
- Do not paint any facial feature. Do not touch frozen parts.
- Every round: the fixed comparison sheet (video | before | now, same crop).
- Pass: features within 1 px of the reference at the working size; a judge
  answers "the same person at first sight?" yes.

## What actually happened

| round | what was tried | verdict |
|---|---|---|
| 1 | GNM fit with the model's own focal estimate (1,450 px) | flat, wrong head. Judge: no |
| 2 | focal fixed to the solved value (5,850 px), identity prior 0.02, 2,000 steps | shape usable; eyes too small (a known GNM trait) |
| 3 | mesh moved onto the photograph's lines; photograph laid on unaltered | same person at 0°, faults remain at the lids |
| 4 | lid rings rebuilt on the ball; lash cards from the same photograph | pass in stills; then checked in the real scene (sun / shade / night) and frozen |

Two lessons the harness exists for showed up here:

- Round 1 → 2 was a **method** change (who sets the focal), not a number tweak.
- Earlier attempts outside this run had failed four times by **painting**
  features onto evened skin. The brief forbade it, so the round went to the
  mesh instead.

## Measured numbers (kept beside the pictures, per rule 7)

Every round was measured against the videos: pixel offsets of the jaw,
profile and eye corners before and after the mesh was moved onto the
photograph's lines, and a per-part triangle budget for the finished
character. The measurements themselves stay with the project that produced
them; what transfers is the habit — numbers beside the pictures, every round,
and numbers only ever used to reject.

## RESUME.md at the end of the part (shape)

```
USE: best/face_4
FROZEN: eyes, nose, mouth (owner)
OPEN, worst first: brow tail patch visible at 45–90° in flat light
NEXT: hair part
TRIED AND DROPPED: painting features -> refused 4 times; focal by the model -> flat head
```

No videos, photographs, models or measurements are included in this repo.
The round log is enough to see the harness working; the artefacts stay with
the project that made them.
