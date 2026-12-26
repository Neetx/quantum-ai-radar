---
name: radar-ledger-update
description: |
  Safely update TRENDS.md (the Quantum AI Radar ledger): append evidence, move stages, manage observation_queue, source_rotation and strategy_notes without breaking the file contract. Use every time TRENDS.md is edited, before committing radar updates, and when promoting or archiving trends.
  observation_queue keeps only its live bullets inline; its historical resolution narration lives in logs/queue_history.md (externalized 2026-11-14, W46).
  Each trend's notes field keeps only its most recent 1-2 dated entries inline; older history lives in logs/trend_notes_history.md (externalized 2026-12-26, W52).
---

# Update the ledger safely

`TRENDS.md` is the single source of truth and later sessions parse it. The
structure is a contract.

## File contract (do not change)

- Header: `# Trend ledger — Quantum AI Radar`, then `Last updated: YYYY-MM-DD`, then the
  stage legend.
- Sections, in this order: `## Active trends`, `## observation_queue`,
  `## source_rotation`, `## strategy_notes`, `## study_shelf`, `## calibration`.
- `## source_rotation`, `## strategy_notes` and `## calibration` are POINTER stubs only: their real
  append-only content lives in `logs/source_rotation.md` and `logs/calibration.md`
  respectively. Keep the two stub headers (the section order is the contract) but
  NEVER inline log lines back into TRENDS.md — appends go to the `logs/` files.
- `## observation_queue` is NOT a pointer stub — it keeps its live bullets inline (that is
  the whole point of a working set) — but its HISTORICAL resolution narration ("Daily"/
  "Weekly recalibration" burndown summaries, "Checked-but-excluded" notes, capture-leak
  backstop lines) externalizes the same way, to `logs/queue_history.md` (applied
  2026-11-14, W46, per the W45 cooling-period proposal). When a run resolves an item
  (promotes or drops it), append the one-line resolution reason to `logs/queue_history.md`,
  not back into TRENDS.md; TRENDS.md keeps only the section header, its fixed format
  description, and the current live bullets.
- Trend block: `### [id: slug-NNN] Title` with fields `alias`, optional
  `pinned: true`, `stage`, `confidence`, `first_observed`, `last_evidence`,
  `evidence:` (list), `notes:`.
- Evidence line: `- YYYY-MM-DD — URL — one line of context`.
- `notes:` is a single-line field but keeps only the trend's most recent 1-2 dated entries
  (the last 2 `Weekly recalibration (...)`/`Daily (...)` markers onward) — its OLDER history
  externalizes to `logs/trend_notes_history.md` (applied 2026-12-26, W52, per the W51
  cooling-period proposal; motivated by TRENDS.md reaching 607KB, exceeding the standard
  file-read tool's size limit, with individual `notes` fields up to 51KB). When a trend's
  notes field accumulates a 3rd+ dated marker beyond the 2 being kept inline, move the older
  prefix (verbatim) to `logs/trend_notes_history.md` under that trend's own `### trend-NNN`
  heading, and prepend a one-line pointer sentence to what remains inline (see existing
  examples in TRENDS.md and the log file for the exact phrasing). This is routine ledger
  hygiene, not a daily-run requirement — do it whenever a trend's notes field grows unwieldy
  (a weekly run is the natural point to check, same cadence as the queue/study_shelf
  burndown), never by deleting or editing the moved history.

## Rules

- Match findings to existing trends via id and `alias` before creating a new
  trend. New trends take the next free NNN and start at `seed` or `emerging`.
- ROUTE a captured primary, don't default to "queue it": (a) if it lands on an
  EXISTING trend's axis, append it as EVIDENCE there — a single primary suffices
  for an existing trend; the ≥3-source bar is only for CREATING a trend; (b) if
  the queue now holds ≥3 independent groups on one untracked sub-theme, promote
  that cluster to a `seed` trend; (c) else it stays a queue item. Leaving an
  on-axis primary in the queue (hoarding evidence) or a named primary in report
  prose only is a routing failure.
- Max 10 evidence items per trend — drop the oldest. Keep `last_evidence` equal
  to the newest evidence date.
- Stage moves: at most ONE stage up per trend per day, only on new independent
  evidence, justified in `notes`. Demotions are always allowed. 21+ days without
  evidence → `dormant`; at 45+ days the weekly pass moves the entry to
  `ARCHIVE.md` as a one-line post-mortem.
- Pinned trends (`pinned: true`): NEVER auto-archived, no matter how long
  without evidence — they are the curator's standing-watch axes. They still
  follow the normal stage rules, INCLUDING going `dormant` when quiet (the
  ledger stays truthful about activity); they simply never leave the board.
  Only the curator adds/removes a pin (or the agent proposes it via amendment).
- `observation_queue` items are dated and marked "unverified" unless opened. It
  is a WORKING SET (signals pending verification), not a knowledge store — keep it
  bounded to a soft cap of ~25 live items by a CAP-DRIVEN burndown that runs every
  session, including quiet/no-evidence passes: while the queue is OVER the cap,
  resolve the oldest items toward the cap that run regardless of what the scan
  found; at/under the cap it stops on its own (resolve only the 1–2 oldest if
  stale). This is owed every run, never deferred to the weekly — a no-evidence
  pass is not a no-op for the queue. Items leave ONLY by resolution: promoted to a
  trend (the signal is captured there) or dropped with a one-line reason in the
  day's/week's report AND in `logs/queue_history.md` (write-once, permanent). NEVER
  silently delete — because every removal is either a promotion or a recorded drop,
  shrinking the queue loses no knowledge. Re-date an item only if it is genuinely still
  worth watching.
- Append one dated line per session to `logs/source_rotation.md` (the coverage
  log; not the TRENDS.md stub). Append dated corrections to `logs/strategy_notes.md`
  (the strategy log; not the TRENDS.md stub); never delete curator entries. Append
  queue-resolution narration (burndown summaries, checked-but-excluded notes,
  capture-leak backstop lines) to `logs/queue_history.md`, not into TRENDS.md.
- `study_shelf`: newest first, format `date — [name](url) — one line of why`;
  single-artifact items allowed (the trend bar does not apply), opened primary
  sources only.
- `calibration` (now `logs/calibration.md`) is append-only and written by weekly
  runs only (see the `radar-self-eval` skill); daily runs never touch it.
- Update the `Last updated` line. Keep everything in English.

## Validate before commit

```bash
grep -n '^## ' TRENDS.md
# expected, in order: Active trends, observation_queue, source_rotation, strategy_notes, study_shelf, calibration
grep -c '^### \[id: ' TRENDS.md          # trend count matches expectations
grep -nE '^  - [0-9]{4}-[0-9]{2}-[0-9]{2} — ' TRENDS.md | head -3   # evidence format
grep -n '^Last updated:' TRENDS.md       # date is today
# the five externalized logs must exist and only grow (append-only):
for f in source_rotation strategy_notes calibration queue_history trend_notes_history; do
  test -f logs/$f.md && printf '%-16s ' $f && tail -1 logs/$f.md | head -c 70 && echo
done
# TRENDS.md must NOT have regrown a log body — source_rotation/strategy_notes/calibration
# stay short POINTER stubs; observation_queue stays header+description+LIVE BULLETS ONLY
# (no "Daily"/"Weekly"/"Checked-but-excluded"/capture-leak narration lines).
# A stub over ~10 lines means a run wrote the log INTO the ledger instead of logs/:
awk '/^## /{if(s)printf "  %-16s %d lines%s\n",s,n,(n<10?"  ok":"  <- REGROWN, move it to logs/");s="";n=0}
     /^## (source_rotation|strategy_notes|calibration)/{s=substr($0,4)} {n++}
     END{if(s)printf "  %-16s %d lines%s\n",s,n,(n<10?"  ok":"  <- REGROWN, move it to logs/")}' TRENDS.md
# observation_queue must hold no historical narration lines (only live "- YYYY-MM-DD —" bullets):
awk '/^## observation_queue/{f=1;next} /^## /{f=0} f' TRENDS.md | grep -E '^(Daily|Weekly|\*\*capture-leak|Checked-but-excluded)' \
  && echo "  <- REGROWN: historical narration leaked back into TRENDS.md, move it to logs/queue_history.md" \
  || echo "  observation_queue: no historical narration inline  ok"
```

If a check fails, fix the file before committing. Commit and push per the
conventions in AGENTS.md.

The expected section order above IS the file contract. When a check finds a section
missing or out of order, RESTORE that section in TRENDS.md — never edit this list, or any
check in this block, to match the broken file. A check rewritten to accept a defect is how
a lost section stays lost: every later run validates clean against it.

Collection trends (BATCH PRODUCERS, routines/daily.md): a batch producer's collection is an
ordinary trend block — same fields, same 10-item evidence cap. Its notes point to the producer's
section in `logs/results_catalog.md`, where the individual items live one line each; an item is
promoted out to its own block only when it clears the bar by itself.
