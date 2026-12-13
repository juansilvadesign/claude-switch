# Upstream review fix round: PRs #5–#11 (2026-12-07)

Abhishek21k reviewed the whole stack on 2026-12-07 06:04 UTC and tested it on macOS (Rust 1.90).
He plans to merge #5 → #11 with merge commits once his points are addressed. He requested
changes on #5–#10 and approved #11 as is. Full reviews:
`gh pr view <n> -R Abhishek21k/claude-switch --json reviews`; inline comments: none.

## Method

- The stack is linear, and each branch builds on the one below it:

  | PR | branch (`origin/`) | tip at review |
  |---|---|---|
  | #5 | `upstream-pr/1-realign-sync` | `6504d13` |
  | #6 | `upstream-pr/2-limits-ledger` | `daede53` |
  | #7 | `upstream-pr/3-keys-codex` | `51b3f89` |
  | #8 | `upstream-pr/4-usage-spend` | `67d0f6d` |
  | #9 | `upstream-pr/5-antigravity` | `1c9d42a` |
  | #10 | `upstream-pr/6-statusline` | `65d533a` |
  | #11 | `upstream-pr/7-rates-verify` | `2fbe6a0` |
- Work bottom-up. Add **fix commits** on top of each branch; never rebase or force-push the
  history he already reviewed. After fixing branch N, merge N into N+1 (resolve conflicts there).
- At each tip: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and
  `cargo test --no-fail-fast`. Each fix gets a test that fails without it.
- Then reconcile `main` with the final `7-rates-verify` tip.
- Reply on each PR with one line per review point: either "fixed in `<sha>`" or "deferred because…".
- Juan's decision: **include profile-name validation** (#7 nit) even though the bug is on main.

## #5: realign + sync

- [x] S1 (`8c69294`): `cswitch use <name> -- …`: drop a single `--` that comes straight after the profile name,
      then pass the rest through (`src/main.rs:42-48`, test `:541`).
- [x] S2 (`4fbcf02`, `2a58166`): Windows `create_link` (`src/skills_sync.rs:781-788`): fall back to `copy_dir_all_filtered`
      when the link fails, as `symlink_to` already does (`9691bc1`).
- [x] S3 (`be2d68a`, `2fb11c9`): `remove_profile` (`src/profile.rs:217-228`): also remove `backups/skills/<profile>/` and
      the `.<name>.lock` files.
- [x] N (`d9aab8d`): `sync <name>` must not recreate a deleted profile dir; tell the user to re-add it (`skills_sync.rs:89-91`).
- [x] N (`0eadd38`): add `rust-version = "1.89"` to `Cargo.toml`.
- [x] N (`9ffb898`): the atomic registry write must keep a symlinked `registry.json` and its permissions (`profile.rs:99-132`).
- [x] N (`b252de2`): fix the macOS-only clippy warning `needless_return` in `extract_platform_credentials`.

  #5 verified by the manager at `2a58166` (9 commits on `6504d13`): fmt, clippy `-D warnings`, 120 tests,
  cross clippy Windows + macOS, MSRV 1.89 all pass; 6/6 known-bad legs caught. Briefs, reports, legs:
  `knowledge/ideas/briefs/claude-switch-upstream/fixround/`. Not pushed.
- [ ] **Open (found 2026-12-07 during #7's check, not in the review; owner to decide): a flaky test from #5's sync code.**
      `concurrent_migrations_leave_one_backup_and_one_correct_link` (`skills_sync.rs`, from `72bdb4a`, in every tip) failed
      5 of 300 runs at `d00e1e2` with `Migrated` + not-`AlreadyLinked`. Cause: the launch that waits compares the profile's
      copy **outside** the lock (`byte_identical`, `skills_sync.rs:~229`) while the winner, under the lock, renames that copy
      into the backup, so the loser reads `NotFound` and reports a spurious failure. A rarer window: the loser sees `NotFound`
      first and links before the winner, giving `Linked` + `AlreadyLinked`. The end state is always right (one backup, a
      correct link); two simultaneous launches of one profile can print a bogus sync error. Fix sketch: on `NotFound` during
      the unlocked compare, take the lock and re-check (as the `rename` path already does via `recheck_link`); after its own
      rename, a winner whose link hits `AlreadyExists` with a correct link reports `Migrated`/`Adopted` (it did move the copy);
      the test accepts `Linked` or `AlreadyLinked` for the other launch. Placement options: a fix commit on #5 + re-merge
      #5→#6→#7(→#8), or in a later PR, or say it in the #5 reply.

## #6: limits + ledger

- [x] S1 (`04fae69`, test `7c31e0a`): Ingest rewrites only the month files that changed, plus sessions/summary/hourly/chats
      only when they changed; stream transcripts line by line (`ledger.rs:153-201`, `:285-286`).
      `hourly.json` (#8) and `chats.json` (#10) don't exist on this branch: carried into the PR8/PR10 briefs.
- [x] S2 (`c6120df`): When a transcript has no `ephemeral_5m/1h` breakdown, count `cache_creation_input_tokens`
      as 5-minute writes (`parse.rs:160-161`).
- [x] S3 (`c73c3bc`): Credit copied history to the profile it came from (default first, or the earliest mtime),
      not the name that sorts first (`ledger.rs:252-254`, `:378-379`, purge `:461-467`). Default first, then
      name order (birth times are unreliable; `--include-history` only copies from `~/.claude`); purge resets
      every cursor when it removes rows.
- [x] S4 (`45ba69e`): `usage verify`: reuse the `grouped` map instead of scanning every request per session (`report.rs:679-683`).
- [x] N (`8047f73`): README: state that rows also hold `cwd`, transcript paths and session titles; cap the `/rename` title length (`parse.rs:193-197`).
      Its test only passes from `04fae69` (fixture timestamp); `8047f73` and `a523b14` fail `cargo test` (bisect wart, said in the reply).
- [x] N (`97782fc`): write the usage directory with 0600 permissions (`atomic.rs:71`). Dir `0700`, files `0600`; #8/#10's
      new usage files get the same in their briefs.
- [x] N (`335b543`): `load()` skips and counts an unparsable line instead of failing (`ledger.rs:86-96`).
- [x] N (`a523b14`): an empty `project_globs` entry must not underflow `depth - 1` (`attribute.rs:162`).

  #6 verified by the manager at `7c31e0a` (9 commits on `b4b25ff`): fmt, clippy `-D warnings`, 172 tests,
  cross clippy Windows + macOS, MSRV 1.89 all pass; Codex's 7 legs reproduce, and the manager's extra leg
  (S1's touch-only dirty mark, which no test covered at `97782fc`) is caught by `7c31e0a`. Not pushed.

## #7: keys + Codex

  #6 merged in as `18f1098` (274 tests, msrv 0). Codex #2 built 9 commits on it (tip `a72203d`, `fixround/PR7-REPORT.md`).
  Verified by the manager at `a72203d` (2026-12-07 17:27): fmt, clippy `-D warnings`, 286 tests, cross clippy Windows +
  macOS, MSRV 1.89 all pass; Codex's 6 legs reproduce; unit tests pass at each of the 9 commits (clippy fails at
  `bea5076` and `e99b424` on `nonminimal_bool`, fixed by `a72203d`: a lint wart, said in the reply). 17 manager split legs
  (`fixround/legs/pr7-verify-*`): 14 caught; 3 parts had no test (N3's strict rule for NEW names, S1's precheck, S4's
  status-over-config precedence), and S3's wider filter dropped and retired `CLAUDE_CODE_SKIP_VERTEX_AUTH`. Fix round
  `fixround/PR7-FIX1.md` (F1 code + test, F2–F4 tests) sent to Codex #2 at 17:32:45; done at `d00e1e2` (`326c115` F1
  `CLAUDE_CODE_SKIP_<P>_AUTH` exempt, `9d091a5` N3 test, `7473c47` S1 tests, `d00e1e2` S4 test). Verified by the manager
  at `d00e1e2` (17:54): GATES PASS (292), msrv 0, Codex's 4 legs reproduce, all 17 split legs caught by the whole suite.
  ⚠ A 300-run loop of the test binary then showed two flaky tests: `claude_login_uses_config_email_only_with_missing_identity_evidence`
  (1/300, `ETXTBSY` on the freshly written fake `claude`: this round's own tests) and the pre-existing
  `skills_sync::tests::concurrent_migrations_leave_one_backup_and_one_correct_link` (5/300, see #5 below).
  `fixround/PR7-FIX2.md` (test only: write and prime each fake once) sent to Codex #2 at 18:00:48; done at `cc124c8`.
  ✅ #7 verified by the manager at `cc124c8` (18:05): GATES PASS (292), msrv 0, both legs reproduce, 300 runs show 0
  failures in the fake-`claude` tests (5/300 remain, all the pre-existing skills_sync flake), and the full suite
  (integration test included) passes at all 14 commits `676b1f8..cc124c8`. #7 = 14 commits on `18f1098`, tip
  `cc124c8`. The #7 reply is in `fixround/REPLIES.md`. Not pushed.

- [x] S1 (`e99b424`): `key set` refuses when the profile `env` already holds credential-named entries cswitch didn't write,
      unless a flag is passed (`key.rs:314-343`, `:760-774`). `--replace-env-credentials` removes them in the same edit; also
      refuses on credential-looking values (`user:pass@` URLs, `sk-`); backups omit recognized credential entries.
- [x] S2 (`e331b3f`): the helper path keeps the PATH-visible or symlink path, not `canonicalize` (`key.rs:379`), so it survives `brew upgrade`.
      Share this helper with #10: `crate::exe::path_visible` (`src/exe.rs`).
- [x] S3 (`bea5076`, `a72203d`): widen the credential filter (`gateway.rs:31-38`) to cover un-separated names (`apiKey`, `authToken`, `*APIKEY`)
      and AUTH, AUTHORIZATION, BEARER, PASSWD, PASSPHRASE, COOKIE; warn on `user:pass@` URLs and `sk-` values.
      Old stores keep working: flagged `gateways.json` entries are ignored with a warning, flagged manifest names retire on the next key edit.
- [x] S4 (`a663b63`): restore the `read_email_from_dir` fallback in `login_profile` (`profile.rs:1135-1145`).
- [x] N (`c6f6cd5`): Windows helper: add a README note (POSIX quoting, the `\\?\` path form).
- [x] N (`da1a4c0`): a malformed `keys/<name>.gateway` sidecar, or a `keys` path that isn't a directory, must not block `remove` (`profile.rs:848-850`, `key.rs:226-239`).
      A sidecar that is itself a directory still stops `remove` before anything changes (only regular files are deleted).
- [x] N (`385e0af`, Juan: include): validate every Claude profile name against `[A-Za-z0-9_-]` (closes `add ../../X --force`).
      New names: `[A-Za-z0-9_-]`; read/remove/overwrite paths: a single plain path component, so legacy `work.2` keeps working.
- [x] W (`676b1f8`, not in the review): the Windows cross clippy's 4 `key.rs` diagnostics, gated with `cfg(unix)`.

## #8: usage spend

  #7 merged in as `7262659` (parents `67d0f6d` + `cc124c8`; 2026-12-07 18:07): conflicts in `main.rs` (remove: #8's
  `remove_profile_with_usage` + #7's name check first) and `usage/report.rs` (verify: #6's grouping + #8's alias
  exclusion), plus two semantic fixes: `Store::ingest` records a new limit snapshot on #6's empty-ledger early return
  (#8's `ingest_calls_history_append_once_for_unchanged_snapshot` failed without it), and #6's pinned verify output
  takes #8's wording. GATES PASS (368 = 330 + 38 fix tests), msrv 0, cross clippy clean. #6 S3's purge cursor reset
  landed inside `purge_profile_locked` by itself. `fixround/PR8-BRIEF.md` sent to Codex #2 at 18:08:51. Codex reported
  at 18:14: `99d0700`, 3 commits (`f8e3936` S1, `32fffa7` N2, `99d0700` C1), N1 deferred (UTC hourly buckets can't be
  split at local midnight), 375 tests (`fixround/PR8-REPORT.md`).
  Verified by the manager at `99d0700` (18:17–18:29, fresh `.run/verify-pr8` with its own target dir): GATES PASS (375),
  cross clippy Windows + macOS 0 diagnostics, msrv 0, Codex's 3 legs reproduce. 20 manager split legs
  (`fixround/legs/pr8-verify-*`, `.run/mk-pr8-verify-legs.py`, `.run/run-pr8-verify.sh`): 17 caught; 3 uncaught at
  `tests::`: `S1loop` (the event loop's `take_ready_action` call: the loop needs a real terminal, so that wiring is
  read, not tested; accepted), `S1isfile` (the test's temp-named directory is fresh, so the age rule alone saves it),
  `C1bumpCursors` (no test moves only `cursors.json`). ⚠ A probe (`.run/mk-pr8-probe.py` + `.run/run-pr8-probe.sh`,
  `fixround/legs/pr8-verify-probe-freshness.result`) found a regression from C1: an ingest that finds nothing new
  writes no file, so `metrics::read`'s `generated_at` stays put; after a day without usage `cswitch info`/`list` say
  "usage figures are over 24 h old — run cswitch usage to refresh", and running it can't clear that (1500 min old
  after a no-op ingest at `99d0700`; reset at `7262659`). N1's deferral accepted (only "Today" is hit: the 7/30-day
  windows start on whole UTC hours; the fix belongs in the cache format). `fixround/PR8-FIX1.md` (F1: touch
  `cursors.json` at the end of every ingest and let `read` use only its mtime; F2 test only: age the temp-named
  directory) sent to Codex #2 at 18:31:38; done at `688987d` 18:33 (`493ebbe` F1, `688987d` F2).
  ✅ #8 verified by the manager at `688987d` (18:34–18:37, `.run/run-pr8-fix1-verify.sh`): GATES PASS (376), msrv 0,
  Codex's 3 FIX1 legs reproduce, the probe passes at the tip, 17 of the 18 split legs regenerated at the tip are caught
  by the whole unit suite (`pr8-verify-*-final`; `S1loop` is the accepted seam), a 300-run census shows 7 failures,
  all the pre-existing skills_sync flake, and the full suite (keys_cli included) passes at all 5 commits
  `f8e3936..688987d`. #8 = 5 commits on `7262659`, tip `688987d`. The #8 reply is in `fixround/REPLIES.md`. Not pushed.

- [x] S1 (`f8e3936`, test `688987d`): the TUI launch waits for an in-flight ingest ("finishing usage refresh…"; Esc or
      a second Enter launches at once); each ingest removes `atomic.rs` temp files over 15 min old (regular files only).
- [x] N (deferred): "Today" in half-hour zones. The hourly cache is UTC-bucketed; the fix belongs in the cache format
      (offset-aligned or 15-minute buckets) and its readers. Only "Today" is hit; the 7/30-day windows start on whole hours.
- [x] N (`32fffa7`): `limits.jsonl` appends end a cut last line first; history is parsed line by line as bytes.
- [x] C (`99d0700`, `493ebbe`; carried from #6 S1 + N2): `hourly.json` written only when its rows change; `hourly.json`
      and `limits.jsonl` `0600`; a refresh that finds nothing new touches `cursors.json`'s mtime, which `metrics::read`
      folds into `generated_at`.
  Manager, at the #7→#8 merge: #8 splits purge into `purge_profile_locked`; carry #6 S3's cursor reset (saved
  first, when rows were removed) and its dirty months into it.

## #9: Antigravity

  #8 merged in as `e5ae832` (parents `1c9d42a` + `688987d`; 2026-12-07 18:41, `.run/resolve-pr9-merge.py`): conflicts in
  README (#9's agy rows + #7's `--replace-env-credentials`), `main.rs` (remove: #9's `--force` + #7's name check first)
  and `profile.rs` (imports: `atomic` dropped, #5's inline registry write doesn't use it; #9's `agy_farm_health` beside
  #5's `require_profile_dir`), plus two semantic fixes: `login_agy_profile` calls #7's renamed `valid_profile_name`
  (seen in the dry run), and #9's Antigravity key test passes #7's new `replace_env_credentials` argument (seen by the
  gate). fmt 0, clippy 0, 432 passed, msrv 0, macOS cross clean; the Windows cross fails only on #9's own 2 unused
  imports in `agy.rs` (byte-identical through the merge) → point W. `fixround/PR9-BRIEF.md` (merge sha, baseline, both
  adjustments, the flake note, line numbers at `e5ae832`, W) sent to Codex #2 at 18:42:19.
  Codex reported at 18:51: `8c6ff61`, 6 commits, GATES PASS, legs 3/3 OK, 438 tests (`fixround/PR9-REPORT.md`); its
  own note: an empty directory left before the ownership marker is written still needs manual cleanup.
  Verified by the manager at `8c6ff61` (22:01–22:08, fresh `.run/verify-pr9` with its own target dir,
  `.run/run-pr9-verify.sh` + `.run/walk-pr9-gates.sh`): GATES PASS (438), cross clippy Windows + macOS 0 diagnostics,
  msrv 0, Codex's 3 legs reproduce, the full suite passes at all 6 commits. The full gate passes at 5 of 6: `1766a93`
  fails clippy (Linux + macOS) on `non_octal_unix_permissions` in N1's test (`from_mode(0)`), fixed in `8c6ff61` (say
  it in the reply, as for #7). Census: 300 unit runs, 4 failures, all the skills_sync flake; 100 `agy_login_cli` runs,
  0. 21 manager split legs (`fixround/legs/pr9-verify-*`, `.run/mk-pr9-verify-legs.py`), each against the whole suite:
  19 caught, `S2followHome` included (a clear that follows the stage's links into the fake HOME); uncaught:
  `S2codexWiring` (no test runs the Codex login command against a leftover) and `S2markerName` (no test pins the
  marker's name line). W leg: ungating the 2 imports fails the Windows cross clippy on exactly them. Probe with the
  real binary (`.run/run-pr9-probe.sh`, `fixround/legs/pr9-verify-probe.result`; SIGHUP to the login's process group,
  as a closed terminal does): agy and Codex leftovers are cleared by `remove` and by a retried `login`, a running login
  refuses a second `login` and a `remove`, and the fake HOME stays byte-identical. ⚠ An empty unmarked dir is refused by
  both (P7): a regression from the reviewed tip (an empty existing dir was used), and the state of Codex's open note.
  `remove` refuses an unmarked dir in the login's words (P8). `login-locks/<name>` stays for every name tried (P10; by
  design, said in the reply). kill -9 of cswitch alone orphans its agy and a retry proceeds (P6; accepted, the lock is
  the cswitch process's, as briefed). `fixround/PR9-FIX1.md` (F1 an empty dir is free, F2 refusals name the dir and the
  way out, F3 a Codex CLI test, F4 a marker-name test) sent to Codex #2 at 22:08:55; done at `287d58b` 22:11
  (`48dac36` F1, `96619b1` F2, `d2eba4f` F3, `287d58b` F4).
  ✅ #9 verified by the manager at `287d58b` (22:12–22:16, `.run/run-pr9-fix1-verify.sh`): GATES PASS (442), cross clippy
  clean, msrv 0; the probe passes at the tip (P7: an empty dir is used by `login` and cleared by `remove`; P8: each
  refusal names the directory in its own words); Codex's 4 FIX1 legs reproduce; all 23 split legs regenerated at the tip
  are caught by the whole suite (`pr9-verify-*-fix1`: the 19 still applicable + `S2loginClearF`, `S2markerF`,
  `F1emptyCheck`, `F2loginPath`); census: 2/300 unit runs, both the skills_sync flake, 0/100 `agy_login_cli`, 0/100
  `codex_login_cli`; the full gate passes at every fix commit. #9 = 10 commits on `e5ae832`, tip `287d58b`. Known
  wart, said in the reply: `1766a93` fails clippy (fixed in `8c6ff61`). The #9 reply is in `fixround/REPLIES.md`.
  Not pushed.
  Open for the owner: the Claude login has the same killed-login gap (pre-existing code). Proposed as a follow-up PR
  with the same helper, said in the #9 reply.

- [x] W (`048a914`; not in the review): the Windows cross clippy's 2 unused imports in `agy.rs` (`crate::atomic`,
      `Context`), gated to the `cfg(unix)` code that uses them.
- [x] S1 (`0886b33`): the macOS test `antigravity_login_message_and_detail_show_missing_email_and_home` builds its
      profile under a nested temp dir of ≥ 90 characters and renders the panel wide enough for it.
- [x] S2 (`8c6ff61`, `48dac36`, `96619b1`; tests `d2eba4f`, `287d58b`): Antigravity and Codex logins hold a per-name
      lock (`login-locks/<name>`) and write a stage marker; a later `login`/`remove` clears a marked or empty stage
      whose login is gone; an unmarked dir, a registered profile or a running login is left alone with a message.
      Claude logins: proposed follow-up.
- [x] N (`1766a93`): the `--force` check fails closed when listing HOME errors (a missing or linked HOME included);
      the TUI shows the error and doesn't delete.
- [x] N (`09c2ce6`): README: writes through the link farm land in the real HOME; only `HOME` moves (`~/Library`, `~/.config`, `XDG_*` stay shared).
- [x] N (`1ba1a43`): README notes that macOS Keychain sign-in for `agy` is still unverified.

## #10: statusline

  #9 merged in as `7aac819` (parents `65d533a` + `287d58b`; 2026-12-07 22:19, `.run/resolve-pr10-merge.py`, message
  `.run/merge-pr10-msg.txt`): only README conflicted (the usage paragraph keeps #6's storage sentences, then #10's
  sentence on `hourly.json`/`chats.json`). The `Ledger { … }` literals in `usage/chats.rs` needed nothing (they use
  `..Ledger::default()`). Baseline: fmt 0, clippy 0, msrv 0, cross clippy Windows + macOS clean, tests **511 passed,
  3 failed**: the 3 status line CLI tests break on #8's C1 (hourly.json skipped when its rows are unchanged + the
  cursors.json mtime folded into `metrics::read`'s `generated_at`) against #10's exact-stamp pairing. Proof
  (`fixround/legs/pr10-merge-c1-cause.result`): with #8's skip and fold reverted, those 3 pass and #8's 3 persistence
  tests fail. The merge message names them; disclose in the #10 reply that `cargo test` fails at the merge.
  `fixround/PR10-BRIEF.md` updated (merge sha, baseline, flake note, line numbers at `7aac819`, merge-time point C1
  first: pair on the stored stamps, freshness as its own value for `refresh_due`/`age_suffix`/info/list, write both
  files when either changes or their stamps differ, age `cursors.json` in the 2 staleness tests; N3 tied to C1),
  sent to Codex #2 at 22:22:28.
  Codex #2 done at 22:29 (`fixround/PR10-REPORT.md`): `be8dd8c` C1 + N3 in one commit (the pair needs both),
  `279e749` S1, `d68d7e9` N1, N2 deferred (cutting `chats.json` by age blanks a resumed old session's chat figure
  until the next refresh; a per-session index needs a new format; the 80 % peer reads pick the headroom profile).
  Manager's check at `d68d7e9` (22:33–23:00, fresh `.run/verify-pr10` + its own target dir,
  `.run/run-pr10-verify.sh`): GATES PASS (519), cross clippy clean, msrv 0; Codex's 7 legs reproduce; the full gate
  passes at `be8dd8c` (517) and `279e749` (518); census 5/300 unit runs (all the skills_sync flake), 0/300
  `statusline_cli` runs (the timing tests). C1 design read: pairing on the stored stamps (`read_stored`), freshness its
  own value (`metrics::freshness`, `DiskData::hourly_freshness`) for `refresh_due`, `today`'s `age_suffix` and
  info/list (`metrics::read`); `refresh_summary` writes both with one `now` when either's rows change or the stamps
  differ, else neither; the test diff is additions only (227 lines, no assertion dropped). 17 split legs
  (`.run/mk-pr10-verify-legs.py`, whole suite): 13 caught; **not caught:** `C1ageSuffix`, `C1infoRead`, `C1listRead`
  (the code is right, no test pins it) and `N1keyClear` (17 of the 18 `shift_remove`s in `key.rs` are unpinned).
  Probe with the real binary (`.run/run-pr10-probe.sh`, `fixround/legs/pr10-verify-probe.result`): every check
  passes (no-op refresh keeps the pair, same inodes, no `(10m)`, no new refresh; info/list lose the 24 h hint; the
  detached child heals a hand-edited stamp; S1 survives a simulated `brew upgrade` + cleanup; N1 install + uninstall
  is byte-identical, a trailing newline is still dropped); N2 render cost 9 ms bare, 24 ms at 2,000 extra sessions
  (527 KiB), 163 ms at 20,000 (5.3 MB). Found: README:170 still says "the resolved executable path" (false since S1).
  `fixround/PR10-FIX1.md` (F1 README, F2 `today` age test, F3 info/list freshness test, F4 key-clear order test, 6
  legs on the manager's patches) sent to Codex #2 at 23:04.
  Codex #2 done at 23:10 (`ed56c5d` F1 README, `301d3ff` F2, `5730903` F3, `6e85d76` F4; PR10-REPORT "Fix round 1").
  ✅ #10 verified by the manager at `6e85d76` (23:23–23:35, `.run/run-pr10-fix1-verify.sh`): GATES PASS (521), cross
  clippy clean, msrv 0; the probe passes at the tip (25 PASS, 0 FAIL; N2 on an idle machine, debug build: 5 ms bare,
  20 ms at 2,000 extra sessions, 149 ms at 20,000); Codex's 6 FIX1 legs reproduce; all 19 split legs regenerated at
  the tip are caught by the whole suite (`pr10-fix1-verify-*`, incl. the 4 former gaps and `N1keyClearBase`/`Owned`);
  census 4/300 unit runs (all the skills_sync flake), 0/100 `statusline_cli`; the full gate passes at every commit
  (`be8dd8c` 517, `279e749` 518, `d68d7e9` 519, `ed56c5d` 519, `301d3ff` 519, `5730903` 520, `6e85d76` 521). #10 = 7
  commits on `7aac819`, tip `6e85d76`. Known wart, said in the reply: the merge `7aac819` fails 3 tests (fixed by
  `be8dd8c`). The #10 reply is in `fixround/REPLIES.md`. Not pushed.
  #10 merged into #11 as `8850d24` (parents `2fbe6a0` + `6e85d76`; 2026-12-07 23:38, `.run/resolve-pr11-merge.py`,
  message `.run/merge-pr11-msg.txt`; proven first on a throwaway `.run/trial-pr11`, same tree `d889cea`): 4 files
  conflicted (README usage paragraph; report.rs imports, `refresh_summary`, `verify`; metrics.rs + chats.rs rollup
  signatures), 3 places adapted (tier_tests.rs → `save(dir, &rollup(...))`; #8's verify-output test + #11's per-class
  totals; F3's `Bucket` + `prompt_tier: None`). Baseline GATES PASS 543, cross clean, msrv 0
  (`fixround/legs/pr11-merge-baseline.result`). `fixround/PR11-BRIEF.md` updated (merge, baseline, flake note, what #10
  changed under R2, line numbers at `8850d24`).

- [x] S1 (`279e749`; README `ed56c5d`): `--install` writes the PATH-visible path, via #7's `crate::exe::path_visible`.
- [x] N1 (`d68d7e9`; test `6e85d76`): serde_json `preserve_order` + `shift_remove` for every settings removal; install +
      uninstall is byte-identical; gateway diagnostics sorted explicitly; `Cargo.lock` gains only `indexmap`.
- [x] N2: deferred, reason in the reply (resumed sessions need their rollup; an index needs a format + migration).
- [x] N3 (`be8dd8c`, with C1): `chats.json` untouched when nothing changed; `0600` on create + in the restrict list.
- [x] C1 (merge, from #8; `be8dd8c`, tests `301d3ff`, `5730903`): pair on the stored stamps; freshness its own value.
  Manager, at the #9→#10 merge: test `Ledger { … }` literals in `usage/chats.rs` need #6's new `malformed_rows` field.
  Manager, at the #9→#10 merge (from #8's C1): `hourly.json` is written only when its rows change, and
  `metrics::read` folds `cursors.json`'s mtime into `generated_at`, while #10 writes `chats.json` on every refresh with
  that refresh's `now`. The statusline pairs the two by an exact `generated_at` match (`statusline.rs:363` at
  `65d533a`), which then never matches, so the chats data is dropped. Redesign the pairing together with N3 below
  (e.g. write both files when either changes, and pair on the stored stamps); check that `refresh_due`'s 300 s rule
  and `age_suffix` read the freshness value.

## #11: rates + verify (approved)

- [x] R1 (`11a6a08`): `claude-fable-5-2` seeded at $8/$40/$10/$16/$0.20 (read 2026-12-07), no fast or long card.
- [x] R2 (`1c8fda7`; test `495a8f1`): built-in models missing from the user's `rates.json` priced in memory (file never
      rewritten; user cards + same-name aliases win; alias edits may target them); one-line hint for unpriced models.
  Manager, at the #10→#11 merge: `Ledger { … }` literals in `usage/chats.rs` and `usage/tier_tests.rs` need `malformed_rows`.
  (Done at `8850d24`: none needed, both use `..Ledger::default()`.) `fixround/PR11-BRIEF.md` sent to Codex #2 ~23:42.
  Codex #2 done 23:50 (`fixround/PR11-REPORT.md`): `11a6a08` R1 (Fable 5.2 card $8/$40/$10/$16/$0.20, source string),
  `1c8fda7` R2 (`read_rates` merges `seed()` models in memory for `load_or_seed` + `read_or_seed`; user cards and
  same-name aliases win; `edit_alias` may target a built-in-only model and writes only the alias; one-line hint for
  unpriced models in the text tables, escaped, skipped in `--json`/`--explain`/`--unattributed`; README). Manager's
  check at `1c8fda7` (23:54–23:59, fresh `.run/verify-pr11`, `.run/run-pr11-verify.sh`): GATES PASS (545), cross clean,
  msrv 0, Codex's 3 legs reproduce, full gate at `11a6a08` (543); census 7/300 unit (all the skills_sync flake), 0/100
  `prompt_tier_cli`; every rates reader goes through the merged loader (refresh rollups, `usage`, `verify`,
  `metrics::load_settings` for the status line + info/list). Probe with the real binary (`.run/run-pr11-probe.sh`,
  `fixround/legs/pr11-verify-probe.result`): all PASS (old file without Fable 5.2 → $8.00, bytes + mtime unchanged by
  every reader; user card / alias win; alias edit writes only the alias; the hint is one line, `evil\nmodel` escaped).
  10 split legs (`.run/mk-pr11-verify-legs.py`): 8 caught; **not caught:** `R2hintEscape`, `R2hintViews` (the code is
  right). `fixround/PR11-FIX1.md` (F1: one test-only commit pinning both) sent to Codex #2 at ~00:02.
  Codex #2 done at 00:08 (`495a8f1` F1). ✅ #11 verified by the manager at `495a8f1` (00:08–00:12,
  `.run/run-pr11-fix1-verify.sh`): GATES PASS (545), cross clean, msrv 0; probe 15 PASS / 0 FAIL; Codex's 2 legs
  reproduce; **all 10 split legs caught** at the tip; census 2/300 unit (flake only), 0/100 `prompt_tier_cli`; the merge
  and every commit pass the full gate (`8850d24` 543, `11a6a08` 543, `1c8fda7` 545, `495a8f1` 545). #11 = merge +
  3 commits, tip `495a8f1`. The #11 reply is in `fixround/REPLIES.md`. Not pushed.
  ✅ **All 7 PRs fixed and verified; all 7 replies drafted. Waiting for the owner's OK on `fixround/REPLIES.md`.**
  ✅ **2026-12-08: owner OK (asked for short replies with a "thx" opener: rewritten, every sha kept, long drafts in
  `.run/REPLIES-long-2026-12-08.md`). The 7 branches were pushed (normal fast-forward push by Antigravity #2 from
  `.run/PUSH-HANDOFF-pr5-11.md`, 00:23; `git ls-remote` + every PR's head checked at the final tips) and the 7 replies
  posted as juansilvadesign (ids in `fixround/REPLIES.md`; one comment per PR, no duplicates).** Left of "Done when":
  `main` matches the final tip — not done: `main` (`0fae0d7`) and `7-rates-verify` (`495a8f1`) diverged from
  `9691bc1` (177 commits only on `main`, 211 only in the stack), and the live cswitch binary is built from `main`; needs
  its own look (what in `main` isn't in the stack) and the owner's call before anything moves.

## Done when

Every box is either ticked or deferred with a reason, every tip is green on fmt, clippy and tests, every PR has its reply,
the branches are pushed (normal push, no force), and `main` matches the final tip.
