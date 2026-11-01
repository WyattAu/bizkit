# Iteration 1: bizkit reports true insert counts (measurement honesty)

## The problem

`bizkit watch` on Oct 29 printed "watch complete: 300 new filings" while
the filings table grew by exactly 146. Root cause found by reading
`record_filings` (crates/bizkit-core/src/store.rs:66): the loop does
`INSERT ... ON CONFLICT DO UPDATE` and increments `stored` on every hit,
but rusqlite's `execute` returns 1 for both a fresh insert and a
conflict-update. The returned count is hits-processed, not rows
inserted. A measurement platform whose scraper over-reports its own
ingest by 2x violates its own standard; the same wrong number feeds the
per-query summary lines and the fleet log.

Secondary finding while researching: a filing matched by two watch
queries in the same pass is inserted once (PK on `doc`) but counted
twice; its `query` attribution stays first-seen (the DO UPDATE only
touches score and last_seen), so attribution is already correct and
must stay that way after the fix.

## House rules this plan follows

- Estate AGENTS.md + fleet-rules: no em-dashes in commits or comments;
  validation ladder per crate (fmt, clippy -D warnings, tests); commit
  and push immediately while the tree is visible.
- bizkit has no CONTRIBUTING.md of its own; PR-less direct push to
  origin main matches the repo's history.
- Measurement honesty is the product: counts must reconcile with the
  table.

## Phases

### Research (done during planning, re-verified first)
- Confirmed: `record_filings` counts every hit (insert OR update).
- Confirmed: `filings.doc` is the PRIMARY KEY; the DO UPDATE sets only
  `score` and `last_seen`; `query` and `first_seen` stay first-seen.
- Confirmed live: Oct 29 watch reported 300, table grew 334 -> 480
  (+146). Callers: `crawl` and `watch` in crates/bizkit/src/main.rs.

### Prove (regression test first, red before the fix)
- New store test `record_filings_counts_true_inserts`:
  1. Insert hit H (query "a") -> returns 1; row exists; `query` = "a".
  2. Re-insert H (query "b") -> returns 0; `last_seen` updated;
     `query` still "a"; `first_seen` unchanged.
  3. Batch [H2, H2-duplicate] -> returns 1.
- Run it against the unfixed code: it must fail (returns 1 / 2 where
  the assertions expect 0 / 1). That is the old-behavior proof.

### Implement
- `record_filings`: switch to `INSERT OR IGNORE` (returns 1 only on a
  true insert) and, when ignored, run an explicit
  `UPDATE filings SET score = ?, last_seen = ? WHERE doc = ?` so
  re-seen filings still refresh their observation metadata. Increment
  `stored` only on the insert path. Return the true insert count.
- `watch` in main.rs: track `hits` and `new` separately; per-query line
  becomes `"<phrase>: {hits} hits, {new} new"`; summary becomes
  `"watch complete: {new} new filings ({hits} hits), window ..."`.
- `crawl`: same hits-vs-new split on its summary line.
- No schema change, no migration: `filings` table is untouched.

### Test
- `cargo test -p bizkit-core`: new regression test green; existing
  store tests green.
- `cargo test --workspace`: all green.
- Manual reconciliation run: `bizkit watch` twice back-to-back with the
  same window; the second run reports 0 new filings for every query and
  the `SELECT COUNT(*) FROM filings` total is identical after both runs
  (only `last_seen`/`score` churn inside existing rows).

### Validate
- `cargo fmt --all -- --check` on the touched files (whole-repo check
  if the repo is clean of pre-existing drift; if drift exists in
  unrelated files, scope formatting to touched files only).
- `cargo clippy --workspace --all-targets -- -D warnings` green.
- The reconciliation arithmetic: sum of per-query `new` equals the
  table growth between the two runs of the manual test.
- Commit (no em-dashes) and push to origin main; tree-flap rule means
  push happens immediately after the tree verifies visible.

## Done means

- `record_filings` returns true insert counts, proven by a test that
  fails on the old code and passes on the new.
- `watch` and `crawl` report hits and new separately; the summary
  arithmetic reconciles with `SELECT COUNT(*) FROM filings`.
- All local gates green; pushed to origin main; the bizkit series fed
  to waves from now on quotes the honest number.
- Out of scope (later iterations): a `watch --json` machine summary,
  the fleet digest carrying bizkit numbers, and the weekly seasonal
  re-fit for trendkit.
