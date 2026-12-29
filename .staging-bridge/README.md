# STAGING-BRIDGE lab addendum (ADDITIVE, MARKED — 2026-12-29)

OUR fork surface only. Upstream tree untouched: the fork's root commit carries the
byte-identical tree of kernel.org staging-next
`ec4bfec84a86f7dc056c3d44d7bf27e394e2c2d7` (tree
`37931e206edc0b476954c1d2440bd58cac506c1e`). Everything here is additive:

- `.github/workflows/works-battery.yml` — the works battery (probe8 3-pin +
  I1-I5 + WORKING staging job + FULL 7-key receipt), `runs-on:
  [self-hosted, linux, x64, rig]`; pinned 3-pin payload embedded.
- `.staging-bridge/STAGING-CHURN-ROWS.jsonl` — 30 parent-connected, non-merge
  commits touching `drivers/staging` from a depth-50 shallow fetch; the row-set
  the runner re-derives its churn distribution from (sha256[:12]
  `7356908f2211`, 54 file touches).
- `.staging-bridge/STAGING-WINDOW.json` — the window definition, the excluded
  merge/shallow-boundary commits, the pins, and the honesty note.

KIT DISCIPLINE: seam-pin kit `1dd4e7f2c566abd2be60605ea5fff9af` + ARK/Logos,
evidence-tags, sha256[:12], falsifier self-check. No upstream submission of any
kind; promote/delete drafts are DRAFT-NOT-SENT.
