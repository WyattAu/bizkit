# Loop handoff — iteration 1 stopped at wall-clock limit (180 min)

Goal of the iteration: bizkit reports true insert counts (measurement
honesty). Full spec in `.loop/plan.md` (same directory). Nothing was
implemented; the loop spent its budget on research and planning only.

## Phase state

- **Research: DONE.** Root cause located and quoted:
  `crates/bizkit-core/src/store.rs:66` `record_filings` runs
  `INSERT ... ON CONFLICT DO UPDATE` and increments `stored` on every
  hit; rusqlite `execute` returns 1 for BOTH insert and conflict-update,
  so the return value is hits-processed. `filings.doc` is the PRIMARY
  KEY; the DO UPDATE touches only `score` and `last_seen`, so `query`
  and `first_seen` are first-seen-wins (already correct — the fix must
  preserve this). Both callers identified: `crawl` and `watch` in
  `crates/bizkit/src/main.rs`.
- **Live evidence (from the production store, bizkit.db):**
  - Oct 25 watch: reported 180 hits; table grew 190 -> 334 (+144 true).
  - Oct 29 watch: reported "300 new" (3 x 100); table grew 334 -> 480
    (+146 true).
- **Prove: NOT STARTED.** The regression test
  (`record_filings_counts_true_inserts`) is fully specified in
  plan.md, including the three assertions that must fail on the old
  code.
- **Implement: NOT STARTED.** Design settled: `INSERT OR IGNORE`
  (returns 1 only on a true insert) + explicit
  `UPDATE filings SET score = ?, last_seen = ? WHERE doc = ?` when the
  insert was ignored; count only inserts; split hits vs new in the
  `watch`/`crawl` summaries.
- **Test: NOT STARTED.**
- **Validate: NOT STARTED.**

## Artifacts

- `.loop/plan.md` — full spec, acceptance criteria per phase, house
  rules mapping (no em-dashes, cargo validation ladder, commit+push on
  visible tree).
- `.loop/handoff.md` — this file.
- Commits: NONE this iteration (loop stopped pre-implementation). Last
  commit on main remains `v0.1.3` / "watch: curated daily M&A pass..."
  (published to crates.io as bizkit-core 0.1.3 + bizkit 0.1.3).

## Deferred permission-blocked actions

- None. Everything in this iteration's scope is doable from this
  machine without user intervention.

## Environment gotchas a future session will hit

- The bizkit working tree at
  `/home/wyatt/dev/src/github.com/WyattAu/bizkit` FLAPS (estate btrfs
  issue): if a path vanishes, wait 30 seconds and retry; commit and
  push immediately once the tree verifies visible.
- crates.io publish rate-limits hard after a few publishes (HTTP 429);
  wait ~4 minutes between publishes.
- GitHub search API: 30 req/min authenticated; pace repo sweeps at
  ~3s/request.
- `npm` is not installed on this fleet; use `bun` (the agentic-awesome
  skills catalog validates with `bun run validate`).

## What a future session should pick up first

1. Write the regression test exactly as specified in plan.md
   ("Prove" phase), run it, and confirm it FAILS on the current code
   (expected: returns 1 and 2 where 0 and 1 are asserted).
2. Apply the store.rs fix, then the main.rs summary split (hits vs new).
3. Reconcile live: run `bizkit watch` twice back-to-back (same window);
   second run must report 0 new per query and the filings count must
   not change. Sum of per-query `new` must equal the table growth.
4. Gates: `cargo test --workspace`, `cargo fmt` on touched files only
   (check for pre-existing drift first), `cargo clippy --workspace
   --all-targets -- -D warnings`.
5. Commit (no em-dashes), push origin main immediately, then bump,
   tag, and publish bizkit-core + bizkit.
6. After shipping: the waves repo (WyattAu/waves, 2026-W44/README.md)
   quotes the Oct 29 "300 new" number — correct it to the honest 146
   with a new citing file, per the waves write-once policy.

## Adjacent state a future session should know (not this loop's scope)

- trendkit 0.6.2 (weekday-scaled forecasts) shipped Oct 28; the hard
  seasonal test (Monday-made 3.03x batch targeting Tuesday) grades
  Nov 3 from the forecasts table: compare per-kind band coverage for
  for_day = 2026-11-03 against the 47 percent Monday baseline.
- Digest delivery streak: digest_runs shows ok=1 for Oct 26, 27, 28.
- User-side queue unchanged: sys-sync (installs bizkit-collect.timer at
  08:30 + trendkit digest --forecast 6 + sys-check digest alert),
  sys-save (4 local chezmoi commits), npm auth for pele-rehype.
- Contribution board: aas#2139 MERGED (Oct 27); impeccable#1142 and
  ai-memory#1471 carry our analysis, awaiting maintainer response;
  graphify#4694 open in review; fetch-kit#11 quiet.
