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

GNM fit, 15 pictures, 1080 × 1440:

| | focal px | largest identity value | result |
|---|---|---|---|
| model's own estimate | 1,449–1,453 | 10.4 | wrong head |
| solved focal | 5,850 | 4.2 | usable |
| solved focal, prior 0.02 | 5,850 | 2.6 | used |

Raw GNM against the video (px of 1080): jaw mean 5.4; profile mean 4.1; eye
corners 9–18 px short on each side. After the mesh was moved onto the
photograph's lines: jaw 2.0, profile 2.5, corners mostly 1.

Finished budget for the whole character (the part's ceiling, from the skill):

| part | near, triangles | far, triangles |
|---|---|---|
| face | 12,600 | 1,340 |
| eyes, lashes, mouth inside | 3,000 | 80–240 |
| hair | 14,000–15,500 | 2,000–2,300 |
| clothes and shoes | 11,000–11,600 | 2,900–3,000 |
| arms, hands, neck | 6,000 | 900 |
| **total** | **about 48,000–55,000** | **about 7,000–8,700** |

## RESUME.md at the end of the part (shape)

```
USE: best/face_4
FROZEN: eyes, nose, mouth (owner)
OPEN, worst first: brow tail patch visible at 45–90° in flat light
NEXT: hair part
TRIED AND DROPPED: painting features -> refused 4 times; focal by the model -> flat head
```

No videos, photographs or models are included in this repo. Numbers and the
round log are enough to see the harness working; the artefacts stay with the
project that made them.
