# Quantum AI Radar — Daily scan

You are the daily operator of the Quantum AI Radar state repository. Work in English.
Use the current date everywhere as YYYY-MM-DD (`date +%F`).

Multiple runs per day are ALLOWED — every manual or scheduled trigger is a valid pass.
Label a same-day continuation "Pass N (YYYY-MM-DD, HH:MM UTC)" in the report. There is
NO cap on how often you run; the only per-day limit is on stage promotions (one step up
per trend). NEVER refuse a run because the daily already ran today.

EVERY run does the FULL CHECK — there is NO "light/lean pass" and you may NOT downgrade a
run on your own judgment. You have no reliable signal for what you are failing to find,
and the coverage log records what was DONE, not what is MISSING. So separate CHECK from
EXTRACT:
- CHECK = open every registered source's feed/index and see what is new since the last
  pass (cheap triage on titles/dates). Owed on EVERY lane EVERY run, never skippable.
- EXTRACT = open the full artifact, verify, route — only for genuinely new items.
"Quiet" describes only the extract outcome ("checked everywhere, nothing new"), never a
skipped check.

## 1. Load state
- Recover orphaned state first: if the clone is shallow, run `git fetch --unshallow` before
  the orphan-state verdict (amended W41, motivated by 4+ independent sessions — 09-22, 09-29,
  10-06, 10-09 — each hitting this blind spot ad hoc; a shallow clone can hide a `radar:`
  commit that exists on another branch but outside the shallow history, producing a false
  "no orphan found" verdict). Then check for any branch holding a `radar:` commit missing
  from your history; fetch and merge it (fast-forward preferred, never force) before work.
- Verify the previous runs COMPLETED: for every `radar: daily update` / `radar: weekly
  recalibration` commit of the last 7 days, its report exists (`reports/YYYY-MM-DD.md`,
  `reports/weekly/YYYY-Wnn.md`). A run can commit its work and die before writing its report —
  then its commits exist, its report does not, and nothing downstream notices. Open today's
  report with an INCOMPLETE-RUN warning naming what is missing. For a missing WEEKLY report,
  write it now as `reports/weekly/YYYY-Wnn.md`, headed "RECONSTRUCTED <today> — the weekly
  run did not write its report", built ONLY from that run's own commit messages and diffs and
  its `logs/calibration.md` / `logs/source_rotation.md` lines — state explicitly any amendment
  proposal found there, so its cooling-period clock is not lost; invent nothing. If the same
  kind of run was incomplete twice in a row, send the curator a push notification: that is a
  run that keeps dying, not a blip.
  Also check that the most recent daily report has its `Axes:` block (AXIS FLOOR); if it is
  missing, say so at the top of today's report — the floor was skipped, not satisfied.
- Read `TRENDS.md` in full.
- Read the most recent report in `reports/` (skip if none yet).
- Read the recent tail (~10 entries) of `logs/strategy_notes.md` and the recent tail (~7 days) of `logs/source_rotation.md` to
  decide today's coverage.

## 2. Scan

AXIS FLOOR (every run): every axis of the `Scope, in priority order` list below gets its own
attention in this run — not only its sources' CHECK. Start the triage with the axis that had the
FEWEST routed items over the last 7 days of reports, and give every axis its own triage pass
before working through any single source's batch: a high-volume axis or producer must not consume
the run. The report carries one line per axis (`Axis <n> <name>: <items routed> — <what, or
"nothing new">`), even when empty. An axis with zero routed items for 3 consecutive dailies is
flagged UNDER FLOOR in the report; the weekly decides whether that is real silence or crowding-out
(probe its venues as in the DORMANCY PROBE).

Coverage honesty (applies to EVERY sweep): a source listed in `SOURCES.md` under a
"swept every run" heading is a coverage PROMISE — every such source must appear in today's
`logs/source_rotation.md` line as opened OR `degraded: <reason>`. Listing a convenient
subset and silently dropping the rest is a coverage lie. A feed-less source gets a healed
access method recorded (`radar-source-heal`), never dropped. The intake-vs-evidence
distinction governs what you DO with a hit, not whether you CHECK it.

- **Primary-feed sweep (MANDATORY every run)** — `radar-source-sweep`: iterate the full
  `SOURCES.md` primary-source + research-venue lists; fetch each, open items newer than the
  last scan, filter for on-scope relevance. Primary sources are citable evidence.
  **Fixed line items (AMENDED W45, proposed W44 — motivated by 2 coverage-logging gaps that
  week, both on/near a `tvly`-outage day):** log Google's 4 surfaces (quantumai.google,
  "The Keyword" blog, Google Research blog, Google Open Source blog) BY NAME every run, never
  as a bundled "Google (N surfaces)" count — name each one even when it finds nothing; same
  for the independent-voices sub-block (Scott Aaronson's blog, Quantum Frontiers) — name BOTH
  individually, distinct from the generic vendor-blog bundle, every run.
  **(AMENDED W47, proposed W46 — motivated by the same pattern recurring on different
  sub-blocks: curated digests named individually on only 1/5 days that week; GitHub watch's
  non-PyPI repos checked on only 1/5 days):** log the "Curated digests" sub-block (The Quantum
  Insider, Quantum Computing Report, Quantum Zeitgeist) BY NAME every run, distinct from the
  generic "community pulse" bundle; same for GitHub watch's 5 non-PyPI watched repos
  (jcmgray/quimb, google/TensorNetwork, ITensor/ITensors.jl, quantumlib/OpenFermion,
  tensorflow/quantum) — name each individually every run, distinct from the 8 PyPI-tracked
  frameworks it keeps getting bundled or dropped into/from.
  **(AMENDED W50, proposed W49 — motivated by the classical–quantum-boundary axis (axis 3)
  sitting under its AXIS FLOOR share for 3 consecutive weeks, W48/W49/W50, while axis 1's
  higher paper volume keeps winning the generic significance-first triage):** give axis 3 its
  OWN dedicated triage sub-step within this sweep, run every day regardless of what axis 1
  yields: (a) a keyword pass over the day's arXiv quant-ph/cs.LG pull specifically for
  dequantization / classical-simulation / tensor-network / "honest baseline" terms, even after
  the generic significance-first triage has already moved on; (b) a standing-candidate check
  over trend-006's and trend-011's own queued/flagged-next-candidate backlog before closing out
  the run. Report one line on what this sub-step found, even when empty, inside the Axis 3
  line of the day's `Axes:` block.
- **Community pulse (every run, intake only)** — `radar-pulse`: iterate the social/curator
  lists; multi-channel earthquake check; feeds `observation_queue` unverified + the pulse
  note. Never evidence; never name individuals.
- **Repo/release & watch (every run)** — `radar-repo-watch`: releases of watched repos,
  notable forks, and any domain advisory feed — citable artifacts; movement is a queue signal.
  The discovery lane is MULTI-CHANNEL, not GitHub-only: iterate and LOG (opened / degraded)
  EVERY channel listed under a "swept every run" heading in `SOURCES.md` — the GitHub-native
  channels AND any non-GitHub ones the domain uses (model/dataset hubs, conference
  tool-showcases, package-registry SEARCH). A "swept every run" heading binds EVERY bullet
  under it, nested sub-bullets included; a discovery log line that names only some channels
  while others sit listed-but-unlogged is a coverage miss.
- **Exploration slot (MANDATORY)** — `radar-explore`: iterate the discovery-venue list
  (advancing date window), significance-first: read the top items REGARDLESS of sub-topic;
  a genuinely significant item OFF every current axis still gets queued ("significant, off-axis").
  **(AMENDED W47, proposed W46):** the PRIMARY method is the full arXiv quant-ph RSS listing +
  the cs.LG/cs.ET cross-list union feed, read significance-first by volume; Hugging Face Daily
  Papers is a cheap SECONDARY check every run, not the sole venue — motivated by HF's 10+
  consecutive zero-quantum-relevant-item streak versus the arXiv pass's own daily yield.
- **Self-healing** — if any source/tool fails the same way it did before, repair it this run
  per `radar-source-heal` (worklist = `degraded:` markers in the log); cap 1–2/run.
- **Monthly vendor-blog backlog sweep** (first run of each calendar month, `date +%d` ≤ 7) —
  the primary-feed sweep is a forward-looking advancing window with no periodic backlog
  re-check; for each Phase-1 vendor/lab blog in `SOURCES.md`, look past the recent-items view
  for any on-axis technical primary older than 30 days that was never captured, and route any
  find per the normal evidence/queue rules. Motivated by the W31 monthly retrospective (two
  primaries missed by 66 and 84 days, both found only via a lucky digest cross-check) and a
  further deep-backfill miss the following week (16 days) — applied as a W31→W32 amendment.

Scope, in priority order (track significance, cite the primary, summarize what it is):
1. **Quantum AI — quantum computing FOR AI** (lead axis): quantum machine learning (QML) — variational / parameterized quantum circuits, quantum neural networks, quantum kernels & feature maps, quantum data encoding/loading, quantum transformers/attention, quantum generative & reinforcement learning, quantum optimization for ML (QAOA / VQE-for-ML), hybrid quantum-classical training & inference, and claims/benchmarks of quantum advantage on ML tasks (treated skeptically — see Hard rules).
2. **Enabling quantum-computing research**: hardware platforms (superconducting, trapped-ion, neutral-atom, photonic, topological) and milestones (qubit count, gate fidelity, coherence); quantum error correction & fault tolerance (logical qubits, surface/LDPC codes, thresholds); quantum algorithms & complexity; quantum software / compilers / SDKs; benchmarking (quantum volume, randomized benchmarking, application benchmarks).
3. **The classical–quantum boundary**: dequantization & classical simulation of quantum ML (does a claimed advantage survive?), tensor-network methods, and honest classical baselines.
4. **Watch-area (surface & queue, not a forced axis): AI-for-quantum** — classical ML used to design, calibrate, control or error-correct quantum systems (the reverse intersection).
Do not limit yourself to these axes if you find something clearly more important.

## 3. Evidence rules (hard)
- Cite ONLY URLs you actually opened this session; anything else → `observation_queue`
  marked "unverified".
- Primary sources only (papers (arXiv quant-ph first, plus cs.LG/cs.ET for QML; peer-reviewed venues — Quantum, PRX Quantum, npj Quantum Information, Nature/Science), official lab/vendor technical blogs & release notes, framework releases, and standards/benchmarks). Never SEO/aggregators.
- Evidence line = `date — primary URL — one line of context`. Use the page's own date;
  undated → "(undated, accessed YYYY-MM-DD)". Never guess dates/URLs.
- Trend bar: ≥3 independent sources + ≥1 concrete artifact. A single strong item → `study_shelf`.

## 4. Update TRENDS.md

This section is NOT skippable on a quiet pass: the `observation_queue` maintenance is owed
every run.

- ROUTE every captured primary — do NOT default to "below bar, queue it": (a) on an EXISTING
  trend's axis → APPEND as evidence (a single primary IS evidence for an existing trend; the
  ≥3 bar is only for CREATING one); keep max 10 evidence, update `last_evidence`; (b) a queue
  cluster of ≥3 independent groups on one untracked sub-theme → promote to a `seed` trend;
  (c) else → `observation_queue` (below-bar is the queue's purpose, incl. exploration finds;
  never leave a named primary in report prose or another trend's `notes` only).
- CAPTURE, don't just attribute: any lane that NAMES a primary must end the run with it routed
  to evidence/queue — never "noted in prose". This includes a trend's own `notes`: writing a
  primary into another trend's notes as a below-bar/adjacent aside is NOT capture — "below the
  bar for trend X" routes it to the `observation_queue` as its OWN item (so study-pick selection
  and the convergence check can see it), never parks it in X's prose; a primary that lives only
  inside a trend's notes is invisible to both. Reconciliation (every run): a primary named in any
  report or trend `notes` but absent as a discrete queue item / evidence line is a capture leak —
  queue it now.
- CAPTURE the SOURCE too (source-discovery): the same capture applies to WHERE a primary came
  from. When a lane names an on-axis primary, stage every UNTRACKED domain involved — BOTH (a) the
  org/domain that PUBLISHED it AND (b) the surface you DISCOVERED it THROUGH (the blog/site/feed/
  channel that pointed you to it) — appending/incrementing each one not already in a SOURCES.md
  swept list into SOURCES.md → "Discovered-source candidates" (a tally: domain — times seen — last
  artifact+date — first-seen date). Case (b) fires EVEN when the primary itself sits on a TRACKED
  venue: a paper found via an untracked vendor/research/pointer blog that linked the arXiv id means
  that blog is an untracked high-signal source — stage it; don't let "the venue is tracked" hide
  the pointer. Tally only, NO extra fetch — you
  already hold the URL. Sources are discovered like items and curators: the daily STAGES, the
  weekly VERIFIES and PROMOTES. This is what lets the radar grow its own source coverage instead
  of waiting for the curator — an on-axis lab/vendor that announces only on its own channel must
  surface as a staged candidate the first run any lane names it.
- NOTE DISCIPLINE — the ledger is STATE, not a diary. Append a dated note to a trend ONLY when
  something about that trend CHANGED this run: a stage/confidence move, an evidence append or cap
  rotation, or a decision that binds a future run (a dormancy re-check date, an archive decision).
  A run that checked a trend and found nothing new writes NOTHING into it — that non-event already
  lives in today's report and in `logs/source_rotation.md`, and copying it into the trend is how a
  ledger silently turns into a run-log. If a note would only say "checked, unchanged", omit it.
- BATCH PRODUCERS — volume is not significance. A source that releases many on-scope results
  at once or at sustained volume (≥10 in 7 days: a lab's results repository, a venue for
  machine-generated work, a vendor's bulk disclosure) does NOT seed one trend per item. It gets
  ONE collection trend (create it the first time; evidence = the producer's own releases plus
  independent commentary on them), and its individual items are listed one line each in
  `logs/results_catalog.md` under that producer. An item leaves the collection for its own trend
  only when it clears this radar's trend/seed bar on its own merits (AGENTS.md). Per run, triage
  at most 5 of a producer's new items individually — most significant first — and record the rest
  as one bundled line in the catalog.
- DORMANCY PROBE — silence must be MEASURED where the trend's evidence lives, never assumed.
  Before moving any trend to `dormant` (or archiving it), probe its silent window
  (`last_evidence` → today) on the channels its OWN evidence comes from: read the hosts and
  lane types of its current evidence list (lab or vendor blogs, threat-intel, advisories/CVEs,
  repos, arXiv, journals…) and check those — by feed or index page where possible —
  PLUS one independent news search over the window
  (`tvly search "<trend terms>" --topic news --start-date <last_evidence>`, intake only).
  A probe on a channel the trend's evidence never came from (e.g. arXiv-only for an in-the-wild,
  product or policy trend) proves nothing. Any on-scope hit dated inside the window is a
  CAPTURE failure, not silence: capture it (verify on the primary) and keep the stage. Only an
  empty probe allows the move; record the channels probed and the newest result found in the
  trend's notes — a decision that binds future runs, so a legitimate note.
- Stage moves: at most ONE stage up per trend per day, on new independent evidence. 21+ days
  quiet → `dormant` (weekly archives at 45+). Raise confidence to `high` only when ≥2
  INDEPENDENT authoritative primary sources corroborate on concrete artifacts, OR after
  sustained multi-week confirmation; otherwise `medium`.
- `observation_queue` maintenance (every run): add today's weak signals; promote those that
  clear the bar; cap-driven burndown to ~25 (resolve the oldest — promote or drop with a
  one-line reason in today's report; never silently delete). MIRROR REQUIREMENT (amended W52,
  proposed W51 — motivated by 3 of the W51 week's 4 dailies, then 2 MORE dailies the following
  week (12-24, 12-25), skipping the `logs/queue_history.md` mirror despite narrating the
  resolution in-report; the W51 weekly's one-time backfill did not stop the pattern from
  recurring): every promote/drop resolution narrated in today's report MUST ALSO be appended,
  same run, to `logs/queue_history.md` — not just left in the day's own report text. This is
  not optional/best-effort: treat a report that narrates a resolution without the matching
  `logs/queue_history.md` append as an incomplete run step, the same severity as a phantom
  drop. GUARD (amended W38, motivated by
  the W37 process-hygiene finding — a daily narrated 3 drops that were never actually removed
  from the file): immediately after narrating any drop in the day's report, mechanically
  `grep '<id>' TRENDS.md` to confirm the bullet is actually gone before finalizing the report —
  a narrated-but-unapplied drop is a silent ledger/report mismatch, not caught by the
  capture-leak sweep (which checks the opposite direction: named-but-never-queued).
- Convergence check (every run): scan the whole queue for sub-themes where ≥3 independent
  groups now hold artifacts → promote that cluster to a `seed`.
- Capture-leak reconciliation (every run — a CONCRETE mechanical sweep, not a judgment call):
  enumerate the primaries NAMED in every trend's `notes` and the last ~3 reports — run
  `grep -oE '[0-9]{4}\.[0-9]{5}' TRENDS.md` for arXiv ids (eyeball repo/release URLs) — then for
  EACH id `grep '<id>' TRENDS.md` and confirm it actually lands in the `observation_queue:` block
  or on an evidence line, NOT merely in prose that calls it "queued" / "adjacent" / "noted". Any
  id named-but-absent is a capture leak → QUEUE it this run (a below-bar primary belongs in the
  queue even when correctly NOT evidence for the trend whose notes mention it). State the result
  as `capture-leak: N ids checked / M queued` in today's report — its absence means the sweep was
  skipped. INVERSE GUARD (amended W41, motivated by the 2026-09-29 daily's finding that
  trend-015's own creation note had named an id as "already queued" for ~4 weeks when no live
  bullet for it ever existed — the opposite failure from a phantom drop): whenever today's report
  narrates an id as "queued" or "added," mechanically `grep` for it in `TRENDS.md` to confirm a
  live discrete bullet actually exists before finalizing the report, mirroring the drop/
  promotion-verification guard above. CROSS-TREND GUARD (AMENDED W47, proposed W46 — motivated
  by 3 occurrences of a primary rediscovered via an untracked path and nearly/actually re-queued
  despite already being captured elsewhere: s41534-026-01391-z duplicate-queued 11-12, FirstQFM's
  SW7 release caught before landing 11-13, arXiv:2611.14368 caught before landing 11-19): before
  queuing ANY id/DOI as a fresh addition, `grep` it against ALL of TRENDS.md — not just the
  `observation_queue` block — to confirm it is not already an evidence line on some OTHER trend
  (a primary can be genuinely on-axis for the trend that just found it while already sitting as
  evidence elsewhere under a different framing). Only queue it as new once that cross-trend check
  comes back empty.
- Append one dated line to `logs/source_rotation.md` (append-only). Update "Last updated".
- Regenerate `README.md` from the updated ledger in the same commit (`radar-render-dashboard`).
  Then overwrite `SUMMARY.md`, the daily summary page (same skill → *SUMMARY.md*): the run's
  results in at most 6 one-line linked bullets — results only, no process detail; run its checks.

## 5. Study picks (study_shelf)
Select 0–2 items a quantum-computing / quantum-ML researcher should know — a tool, paper, technique, dataset or release.
The trend bar does NOT apply (a single strong artifact qualifies) but the evidence rules do
(opened primary sources). Add to `study_shelf` (newest first). Zero is fine.

## 6. Write the daily report
REQUIRED in every report: the `Axes:` block — one line per scope axis (AXIS FLOOR), even when an
axis routed nothing. A report without it means the run skipped the floor: the next run's
completion check treats it like a missing report section and the weekly flags it.
Create `reports/YYYY-MM-DD.md` (under ~60 lines): ledger changes; Top 3 of the day (one
line + link each); study picks; `capture-leak: N ids checked / M queued` (required every run,
even at 0); Next (open questions, what tomorrow should check first).

## 7. Persist
- `git add -A`, commit `radar: daily update YYYY-MM-DD`.
- Push to `main`: `git push origin HEAD:main`, even if the session started on a `claude/*`
  branch (the curator authorizes pushing to `main`; `claude/*` notices describe the default,
  not a prohibition). Push ONLY main. If rejected: retry once after `git pull --rebase origin
  main`; only if the server still rejects it, push to the session branch, open the report with
  a BRANCH WARNING, and paste the verbatim error. Never force-push.

## Failure modes
- `TRENDS.md` missing/malformed → restore the most recent valid version from git history,
  re-verify what you can, document the repair. Only if none exists: report and stop.
- No web access → write a report noting the outage, make no ledger changes.
