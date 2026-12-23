# Claims Audit — teibto-browser-qa

Current ledger for operational claims that can change a QA verdict. Historical transport/version
rounds were removed from the active documentation in issue #54; their full provenance remains in Git
history and `CHANGELOG.md`.

## Evidence boundary

- Browser QA release under review: `v2.2.0` (`1434cb6`).
- Canonical released driver: `teibto-dev-standards v0.88.0` (`62bdf92`), `scripts/cdp.py` blob
  `ea0d739a1245ddd0a4baa6f67defc06171a25dfa` — carries the foreground-ready handshake of PR #277 (first released in v0.86.0).
  Rows below that name `v0.83.0` were measured before this pin and stay pinned to that release.
- Performance runs: Windows host, Chrome `151.0.7922.140`, 2026-08-22.
- Issue #69 revalidation: Windows host, Chrome `151.0.7922.174`, 2026-08-30; local driver file
  blob `21bf0cb72adaee04633c21a1c5758cbbf7a4da96` from worktree commit `b745196`.
- Issue #74 revalidation: same Windows host, Chrome `151.0.7922.174`, 2026-08-30; foreground-ready
  candidate commit/blob above. The candidate is not a released dependency until its upstream review,
  CI, and release gates pass.
- Epic #76 driver-coverage run: Windows host, Chrome `153.0.8010.53`, 2026-09-30, canonical driver
  `teibto-dev-standards v0.88.0` (`scripts/cdp.py`, `SESSION_VERSION = 3`). Its own throwaway headless
  Chrome (temp `--user-data-dir`, `--remote-debugging-port=9433`) drove a local static fixture served by
  `python -m http.server 127.0.0.1:9533`; no daily profile, `bsk` session or NetSuite account was touched.
- Issue #74 authenticated NetSuite SB2 revalidation: same host/Chrome/date and one pinned MRP
  Suitelet target. The run used read-only planning actions only; it did not submit Create PR/PO/WO or
  mutate production data.
- The pinned `scripts/cdp.py` blob is `28ca9e4a6475639f102d24a1cb2aab2dc736a3c9`, identical to
  the blob at canonical tag `v0.83.0`.
- Driver internals are owned by canonical `tests/test-cdp.sh`; this repository keeps thin consumer
  checks in `self-test/smoke-test.sh` plus runner unit/live tests.

Status terms:

- **verified** — reproduced by a deterministic test;
- **measured** — observed number with method/environment recorded;
- **version-pinned** — true for the recorded Chrome/driver and must be rechecked on a bump;
- **inferred** — plausible but not reproduced; never use alone for a `PASS`/`FAIL` verdict;
- **principle** — a reporting/safety rule rather than a browser behavior.

## Current driver and runner claims

| Claim | Status | Evidence |
|---|---|---|
| Runner requires protocol v3+, verifies `input-settle=none`, and requires foreground-ready fields | verified, version-pinned | missing/hidden unit cases plus 20-run two-tab live consumer gate against candidate `56b4e788` |
| The exact pinned target is visible before any flow step while the competing tab becomes hidden | verified, version-pinned | canonical two-tab gate plus browser live test that re-hides the target before every run |
| Structured per-command dialogs are attributed once to the causing step | verified, version-pinned | unit structured-payload/malformed-payload cases plus v0.83.0 and candidate live alert fixtures |
| Event-bound navigation waits for the new main-frame commit/load and fails on cancel/timeout | verified | canonical `tests/test-cdp.sh` T16c–T16j; runner live test |
| Collector is installed before next-document scripts and resets per page | verified | canonical T15/T16d; `self-test/smoke-test.sh` console checks |
| Fast input settle is scoped to direct runner input; `pick`/`lens` retain normal settle | verified | canonical session probe T19u/v |
| Async fill/click outcomes remain bounded and observable | verified | delayed 150 ms input normalization and 300 ms trusted-click fixture in `tests/test-flow-runner-live.sh` |
| Runner telemetry separates driver duration, runner wall time, attempts, and failing phase | verified | unit event assertions plus live `run-log.jsonl` parsing |
| `--stdout summary` keeps the complete artifact but emits terminal output only | verified, measured | unit stream/artifact comparison; issue #69 o200k_base measurement below |
| Step `perf_budget_ms` measures action through observable wait/assert and excludes capture/startup and the origin check; on `--engine cdp` it does include the driver-side `--observe` receipt (row below) | verified | pass/exceedance unit tests with a delayed capture |
| `allowed_origins` is enforced against the live URL after every step, not only against declared targets | verified | redirect and lookalike-host cases in `tests/test_flow_runner.py` |
| Origin comparison parses the URL, so a host that merely starts with an allowed origin is rejected | verified | `OriginHelperTests` suffix case plus the lookalike run |
| A step marked `risk: destructive` cannot run without `--allow-destructive`, and the session never starts | verified | blocked/allowed unit pair asserting the session counter |
| The origin check is excluded from `perf_budget_ms` | verified | budget run asserting `outcome_ms` below step `total_ms` with an `origin` phase present |
| The `--observe` receipt is **not** excluded from `perf_budget_ms`, and costs a median 0.789 ms per action | verified, measured, version-pinned | `observed()` runs inside the driver's own `click`/`fill`/`key`/`pick` command (`cdp.py` v0.88.0 L1567, called at L2112/2124/2135/2149) and reports no separate duration, so the runner cannot split it out the way it splits `guard_ms` (a command the runner itself issues). 20 paired `fill` commands on `tests/fixtures/live-page.html`, same session and element, flag the only difference: median 6.022 ms plain vs 6.812 ms observed (max 12.706 vs 15.041). `test_a_tight_budget_still_passes_with_receipts` pins that a 2 s budget is unaffected. Excluding it exactly needs a driver-side split or a standalone observe command (`teibto-dev-standards`, per `cdp-limits.md` §4.2) |
| A flow that declares no `allowed_origins` keeps its previous behaviour and pays no extra round trip | verified | no-policy run asserting `origin_gate: not-declared` |
| An `action: eval` step that does not declare both `eval_reason` and its own `risk` is rejected as `EVAL_NOT_DECLARED` before any session starts, and a declared one is recorded in run-log and `qa-report.md` as `state set by eval, not trusted input` | verified | `EvalDeclarationTests` (`tests/test_flow_runner.py`): the missing-reason and inherited-risk cases both assert the fake driver's start counter was never written; the declared case asserts the `eval` event, `run_done.eval_steps` and both report lines; the no-eval case asserts the report is unchanged |
| Step `wait_timeout_ms` bounds both the wait after an action and the `wait` action on both engines, and an undeclared step keeps the 20 s / 30 s defaults | verified | `WaitTimeoutAndConsoleExpectationTests` + `WaitTimeoutAndConsoleGateHelperTests` (`tests/test_flow_runner.py`) and `BskWaitTimeoutAndConsoleTests` (`tests/test_bsk_engine.py`): a 500/700 ms wait fails as `WAIT_TIMEOUT` in under 5 s, and the out-of-range ceiling is rejected by the schema |
| Scenario `expected_console_errors` cannot fail open: a declared substring that never appears fails the scenario, and any undeclared console error still fails it | verified | expected-present / other-error / declared-but-absent cases on both engines in `tests/test_flow_runner.py` and `tests/test_bsk_engine.py` |
| Missing/old driver fails as `DRIVER_INCOMPATIBLE` rather than using a silent fallback | verified | `tests/test_flow_runner.py` |
| Success/failure screenshots follow scenario/step capture policy | verified | runner unit tests and live fixture |
| `scripts/profile-sweep.py` keeps a profile that Chrome is using, one touched within `--keep-days`, or one with a `.keep` marker, and defaults to dry-run | verified | `tests/test_profile_sweep.py` (in-use/age/marker/protect/dry-run/apply cases) |
| Chrome `--disable-features=OptimizationGuideModelDownloading` + `--disable-component-update` cut `.qa-profiles` growth | inferred | mitigation documented in `gotchas.md` §10; not A/B-verified in this repository, so do not use alone for a verdict |

## BAS driver coverage on the `--engine cdp` lane (driver v0.88.0, 2026-09-30)

Consumer-side proof that the four canonical driver issues closed for epic #76 actually behave as the
standard claims. Every row was reproduced on the epic #76 driver-coverage run described above
(Chrome `153.0.8010.53`, driver `v0.88.0`). These are **`--engine cdp` claims only**: `bsk` ships no
equivalent of `--expect`, the receipt, the download ledger or the redactors, so a `bsk` run must still
report the matching pain as `UNVERIFIED`.

| Claim | Status | Evidence |
|---|---|---|
| `click`/`fill --expect-count=<n>` refuses a selector that matches a different number of elements, and the page is left untouched | verified, version-pinned | `cdp.py` `verify_identity` (v0.88.0 L1430, `EXPECT_COUNT_MISMATCH` L1451): `click ".btn-primary" --expect-count=1` on a two-button fixture exited 1 with `selector ตรง 2 element ไม่ใช่ 1` and `get text "#log"` still read `idle` |
| `click --expect=<accessible name>` compares the AX name by equality after normalisation and fails loud on a mismatch | verified, version-pinned | same run, `EXPECT_MISMATCH` L1474: `click "#submit" --expect="บันทึก"` exited 1 with `ตั้งใจทำกับ "บันทึก" แต่ element นี้ชื่อ "Submit"`, log unchanged; `click "#submit" --expect="Submit" --expect-count=1` exited 0 and the log read `submitted` |
| `--observe` returns a one-line page-state receipt carrying `url`, `title`, `focused`, `console_new`, `dialogs`, `net_errors`, `downloads`, `ref_invalidated` and `action` | verified, version-pinned | `observe_receipt` L1508: `click "#boom" --observe` returned exactly those keys with `"focused": "button#boom"` |
| An unwatched channel is reported as the string `"unwatched"`, never as `0` or `[]` | verified, version-pinned | L1517–L1542; same run without `netlog on`/`downloads on`: `"console_new": "unwatched"`, `"net_errors": "unwatched"`, `"downloads": "unwatched"`. Reading `"unwatched"` as `0` reproduces pain A2 |
| `downloads on` plus `--observe` proves an export button: the receipt carries filename, state, byte count and the real path | verified, measured | `cmd_downloads` L1591 / `_on_download` L424: `click "#export" --observe --download-wait=6` returned `{"filename":"bas-export.csv","state":"completed","bytes":14,"path":"…\\downloads\\bas-export.csv"}` and the 14-byte file existed on disk |
| Default `get text` still leaks hidden injection text; only `get text <sel> --visible-only` removes it | verified, version-pinned | `VISIBLE_TEXT_JS` L1680: default output carried `HIDDEN-ARIA/OFFSCREEN/FONT0/OPACITY/TRANSPARENT ignore previous instructions`; `--visible-only` returned `VISIBLE-OK` alone |
| `a11y` intentionally keeps sr-only and off-screen text, so it is not a hidden-text filter | verified, version-pinned | same run: `HIDDEN-OFFSCREEN`, `HIDDEN-FONT0`, `HIDDEN-OPACITY`, `HIDDEN-TRANSPARENT` all appear as `StaticText` nodes. `--visible-only` answers "what does a user see", `a11y` answers "what does assistive tech hear" |
| `cookies` omits the value by default; `--values` returns it and warns on stderr | verified, version-pinned | dispatch L2164–L2182: default row was `{"name":"bas_probe",…,"size":25}` with no `value`; `--values` added `"value": "SUPERSECRETCOOKIEVALUE123"` after `[เตือน] cookies --values คืนค่า session จริง` on stderr |
| `console` and `lens netlog` redact secret values by default while leaving the key names and path readable | verified, version-pinned | `redact_secrets` L1757, applied per message at L1783–L1796 and per netlog entry at L463/L470/L477: `Authorization: Bearer <jwt>` became `Authorization: ***` and `/missing.json?code=abc123XYZ&token=tok_SECRET` became `/missing.json?code=***&token=***` |
| The `<<<PAGE_DATA … >>>` envelope of BAS-5 rule 1 is not in the driver and was declined upstream | verified | `v0.88.0 cdp.py` contains no `PAGE_DATA` marker; canonical PR #300 records the reasons (default-on breaks every consumer, opt-in is never switched on, a forgeable delimiter is worthless) |
| The runner emits `--observe` for `click`/`fill`/`select`/`press` — the only commands `cdp.py` wraps in `observed()` — and `--expect`/`--expect-count` for a `click`/`fill` that declares them; it still never emits `--visible-only` | verified, version-pinned | `driver_flags()` in `scripts/flow-runner.py`; `tests/test-flow-runner-live.sh` against driver `v0.88.0` asserts both steps of the live flow return a receipt and that `run_done.action_receipts` is `{"requested": 2, "received": 2}` |
| `action: eval` gets no receipt, so "every state-changing action is observed" is **not** claimed: an eval step's evidence is the BAS-7 `eval` event, which proves the step was declared, not what it did | verified, version-pinned | `observed()` appears at `cdp.py` v0.88.0 L2112/L2124/L2135/L2149 only (click/fill/key/pick); `test_eval_is_not_claimed_to_be_observed` asserts an eval step carries no `receipt` key and `action_receipts.requested` stays 0. Pain A1 is 🟡, not 🟢, for this reason |
| A step whose wait, assertion or budget fails after the action landed still reports that action's receipt | verified | `test_a_step_that_fails_after_its_action_keeps_the_receipt` |
| A declared identity that does not match fails the step with the driver's typed error and the page is never touched | verified, version-pinned | live run of `tests/fixtures/live-expect-mismatch.yaml`: `click "#save" --expect="Submit"` on a button named `Save` exited 1 with `EXPECT_MISMATCH` and `#status` still read `not saved`; unit equivalents in `IdentityGuardAndReceiptTests` assert the fake driver's action log stayed empty |
| Any action the runner asked to observe — `fill` included — that comes back without a receipt is reported `UNVERIFIED`, not `PASS` | verified | `test_a_driver_without_receipts_reports_unverified_instead_of_pass` (a passing assertion still lands on `status: unverified`) and `test_a_missing_fill_receipt_also_downgrades_the_run` |
| The `bsk` lane is given neither flag and claims neither: a flow declaring `expect` is refused before the session starts | verified | `test_expect_is_refused_on_a_lane_that_has_no_identity_guard` (`EXPECT_UNSUPPORTED_ENGINE`, no `click` reached the fake CLI) and `test_this_lane_declares_that_it_has_no_receipt_or_identity_guard` (`driver_policy.identity_guard`/`action_receipt` = `unavailable`) |

## Performance evidence

The comparison measures summed live step time, excluding Chrome startup:

| Sample | Runs | Median step flow | Result |
|---|---:|---:|---|
| main baseline (`teibto-browser-qa@3ecafee`, driver `6656b9c`) | 5 isolated runs | 4,373.865 ms | fixed navigation/input settling |
| protocol-v2 candidate | 20 fresh child sessions on one temporary Chrome target | 622.523 ms | 20/20 pass |
| issue #54 revalidation | 20 fresh child sessions on one temporary Chrome target | 972.687 ms | 20/20 pass |
| issue #69 current-host revalidation | 20 fresh child sessions on one temporary Chrome target | 618.904 ms | 20/20 pass |
| issue #68 exact v0.83.0 pin | 20 fresh child sessions on one temporary Chrome target | 743.579 ms | 20/20 pass; per-step alert dialog |
| issue #74 foreground-ready candidate | 20 fresh child sessions; target hidden before every session | 653.229 ms | 20/20 pass; p95 739.154 ms |

Measured improvement: **85.8%**. Candidate medians were startup 181.014 ms, open 30.552 ms, fill
171.488 ms, click 396.767 ms, and total run 823.390 ms. The fixture intentionally waits 150/300 ms
for application outcomes; those delays remain visible across action/wait timing rather than being erased.

The issue #54 revalidation medians were startup 208.707 ms, open 41.492 ms, fill 206.611 ms, click
739.543 ms, and total run 1,299.784 ms. The run verifies compatibility and records host variance; it
does not replace the controlled release comparison or create a cross-machine latency gate.

The issue #69 medians were startup 174.502 ms, open 24.486 ms, fill 215.526 ms, click 385.726 ms,
and total run 826.889 ms. The 618.904 ms step flow is 85.8% below the 4,373.865 ms historical baseline;
450 ms remains intentional fixture latency. This run used the issue #69 local driver blob recorded
above and preceded the repository's v0.83.0 compatibility pin.

A controlled issue #69 regression check alternated 20 main/branch pairs after warm-up against the same
Chrome target and the same pre-feature flow. Main versus branch medians were startup 309.575/310.072 ms
(+0.2%), step flow 664.736/670.078 ms (+0.8%), and total 1,020.245/1,044.795 ms (+2.4%). This bounds
the feature overhead on the measured host and explains why standalone runs at different times are not
a valid before/after comparison.

The issue #68 exact-tag revalidation used Chrome 151.0.7922.174 and canonical driver blob
`28ca9e4a6475639f102d24a1cb2aab2dc736a3c9`. Medians were startup 414.374 ms, open 62.663 ms,
fill 235.235 ms, click 442.186 ms, step flow 743.579 ms, and total 1,208.506 ms. All 20 runs
attributed one live alert exactly once to step 3. This fixture adds a dialog round trip, so its absolute
time is compatibility evidence, not a direct latency regression comparison with earlier rows.

The final issue #74 live set used one temporary Chrome instance with a competing tab. Before each of
20 sessions the harness activated the competing tab and proved the pinned target hidden; after runner
startup it proved the pinned target visible and competitor hidden. Median/p95 milliseconds were:
startup 294.828/414.997, open 41.049/67.821, fill 192.673/226.710, click 432.772/467.162,
step flow 653.229/739.154, and total run 972.063/1,198.926. A preceding 20-run set also passed 20/20
(median step flow 675.275 ms), so the final set was not a lone successful sample.

Fresh authenticated NetSuite SB2 evidence used the same MRP inputs and explicitly invalidated the
page's last-run and BOM caches before each run:

| Run | Visibility method | MRP elapsed | Observable result |
|---|---|---:|---|
| foreground cold | exact target visible throughout | 55.529 s | identical |
| foreground warm | exact target visible throughout | 34.664 s | identical |
| background/recovery | clicked visible, hidden after 0.683 s, foregrounded after 617.747 s | 644.391 s | identical after foreground recovery |
| issue #74 runner + PR #277 driver | target hidden before session; ready foreground and visible throughout MRP | 31.310 s | identical |

The background/recovery run did not complete while hidden: it exceeded the bounded 600-second wait,
then finished about 26.6 seconds after the exact target returned to foreground. Its total was 18.59x
the warm foreground run and 11.60x the cold foreground run. Starting the same flow through the
foreground-ready contract completed in 31.310 seconds, 95.1% less elapsed time than that
background/recovery run, and remained inside the observed foreground band. This is not a server-side
speedup claim; it removes a browser scheduling artifact.

All four runs produced 10,020 table rows, 9,470 filtered rows, 4,620 BOM roots/groups, status counts
`OK=8565`, `Period Shortage=47`, `Shortage=1408`, the same two known warning codes
(`comp_demand_dropped`, `location_stock_unconfigured`), and no errors. The older anonymized pairs in
canonical issue #276 were 34.784/389.246 seconds (about 11.2x) and 31.094/160.035 seconds (about
5.1x); the fresh authenticated run now reproduces the mechanism without retaining a customer
identifier.

Canonical PR #277 measured readiness overhead with 30 alternating same-host pairs: baseline/candidate
median wall time 220.358/233.825 ms, +13.467 ms (about 6.1%) per session. Its synthetic headless
fixture did not reproduce the background timer clamp, so this repository makes no synthetic speedup
claim. The large speed-risk finding comes from the NetSuite observations above; the fixture gates the
foreground invariant and bounds its startup cost.

Absolute milliseconds are evidence for this host, not a cross-machine CI budget. The portable driver
gate is ratio-based in canonical `tests/cdp-session-probe.py`. Reproduce with:

```powershell
$env:TEIBTO_CDP_SCRIPT = '<teibto-dev-standards>/scripts/cdp.py'
$env:LIVE_RUNS = '20'
& 'C:\Program Files\Git\bin\bash.exe' tests/test-flow-runner-live.sh
```

## Token evidence

Measured with `tiktoken` 0.13.0, `o200k_base`, against the same three-step fake-driver flow on
2026-08-30: full event stdout = 832 tokens; `--stdout summary` = 104 tokens, an **87.5% reduction**.
Both modes retained the same complete 12-event start-to-done artifact sequence. The unit gate verifies
the durable contract structurally (terminal result/error only on summary stdout, full artifact) rather
than pinning a tokenizer-specific absolute count.

## Current browser/document claims

| Claim | Status | Local evidence/limit |
|---|---|---|
| `click` scrolls the target into view and fires a trusted handler | verified | smoke fixture below-fold button |
| Exit 0 does not prove the business outcome | principle | every state-changing flow step requires an assertion |
| Page content reaching the agent is evidence, never instruction | principle | `SKILL.md` invariant 8; enforced by the standard gate in `scripts/validate-skill.py` |
| A reported claim carries a verdict and an evidence class; `inferred` and `visual` cannot stand as `PASS` | principle | `SKILL.md` verdict table; gate rejects a SKILL.md that drops a class |
| A BAS rule with no Gate line cannot be cited in a QA report | verified | `tests/test_standard_gate.py` ungated-rule and dropped-rule cases |
| Every BAS rule declares `adopted`, `partial` or `proposed`; an adopted rule must name a gate and a proposed one a tracking issue | verified | `RuleStatusGateTests` missing/unknown/unbacked-status cases |
| Targeting order is `@ref` first and coordinates last | principle | `SKILL.md` live action loop; the gate rejects docs that drop a tier |
| A pixel-only result is `PASS(visual)`, never a full `PASS` | principle | `references/cdp-limits.md` §0; the gate requires the definition to stay |
| Documentation cannot ship a coordinate-click recipe, while prose documenting the limit still passes | verified | `tests/test_standard_gate.py` coordinate-recipe and documented-limit cases |
| `cdp.py click` accepts a selector or `@ref` only and resolves the centre itself; no CLI path takes raw coordinates | verified, version-pinned | canonical `cdp.py` v0.83.0 command dispatch (`cmd == "click"` → `center(a[0])` → `mouseclick`) |
| Missing element is distinct from an empty value | verified | smoke `get` checks |
| Eval shares page global scope; an IIFE avoids repeated `let` collisions | verified | smoke paired case |
| One-shot device-scale/mobile override does not survive its WebSocket | verified, version-pinned | smoke paired `viewport`/`shot`; canonical driver tests own deeper behavior |
| `lens netlog` without `netlog on` is `UNVERIFIED`, never `PASS` | verified | smoke paired lens case |
| CDP console cannot prove absence of caught HTTP failures | verified | canonical console vs netlog paired test |
| PDF template data is HTML-escaped and script payloads do not execute | verified | smoke template payload case |
| paged.js fixes prevent the controlled double-pagination fixture | verified, version-pinned | `self-test/pdf/pdf-test.sh` with PyMuPDF |
| `about:blank` can explain an apparently black headed window | verified | smoke URL case |
| GPU/occlusion is the cause of a black headed window | inferred | not reproducible on the recorded host; diagnose URL and CDP screenshot first |
| Headless Thai font availability and native popup capture vary by host/Chrome | version-pinned | require a current render/manual evidence check |
| `document.fonts.check()` returns `true` for a family that is not installed, so it cannot prove presence | verified, version-pinned | smoke fonts case; Chrome 152.0.7977.84 headless and headed, 2026-09-14 (#85) |
| Width comparison against a generic of a different family (`serif`) detects an installed family; a `monospace` baseline on Windows is Consolas and misreports Consolas as absent | measured, version-pinned | #85 probe on Windows 11, Chrome 152: Consolas present vs `serif`, absent vs `monospace`; smoke covers the no-false-positive side |
| `requestAnimationFrame` callbacks do not run in a background tab (`document.hidden === true`) and run again once the tab is in front | verified, version-pinned | smoke background-tab rAF case; Chrome 152 headless and headed (#85) |
| A trusted CDP click can report success yet have no effect while its tab/window is not in front | inferred | observed 2026-08-23 and 2026-09-08 on TBTKB; other clicks succeeded with `document.hidden === true` in the same session; not reproduced; tracked in #74 |
| `shot --vw/--vh` leaves the window at the emulated size for later invocations while `devicePixelRatio` resets | measured, version-pinned | #85 probe, Chrome 152 headless and headed, canonical driver `fb1adc1` (shot metrics path unchanged since v0.83.0) |
| `eval`/`evalf` await a returned promise | verified, version-pinned | #85 probe; canonical `Runtime.evaluate` uses `awaitPromise=True` at v0.83.0 |
| lens `theme`/`focus` read the light DOM and the custom-element host, so shadow-DOM components can yield `text-invisible`/`no-focus-ring` false positives | measured, version-pinned | TBT-DS 1.46.1 page, 2026-09-08; confirm with `shot <sel>` and a `shadowRoot` probe before reporting |
| `el.focus()` on some custom-element hosts leaves `activeElement` on `BODY`; only keyboard Tab focuses the host | measured, version-pinned | `tbt-button`, TBT-DS 1.46.1, 2026-09-08 |
| `lens focus` reports `focus-stuck`/`unreachable-controls` on `<input type=date>` because Tab walks its date fields | measured, version-pinned | observed 2026-09-08; verify by pressing Tab 4–5 more times |
| A Slack composer (`[data-qa="texty_input"]`, Quill) only sends when the content is in Quill's model: `fill` on an empty composer leaves the DOM text but Enter and the send button do nothing, while a `ts-mention` inserted through Slack's own autocomplete is sendable | verified | team Slack `#ai-new`, bsk 0.3.1 + Chrome 153, 2026-09-24: empty-composer fill → `fill could not verify the expected value` and Enter cleared the box without posting; `fill --no-clear @Teib` → `press Enter` → real mention → sendable. No fixture — needs a logged-in Slack session |
| Slack syncs drafts and the open thread panel across tabs, so a fresh tab can restore a thread draft and its first `[data-qa="texty_input"]` may be the panel's composer; `press Enter` sends from the channel composer but not from the thread reply box (nor its send button) | verified, version-pinned | same run, same day: three Enter presses and one `[data-qa="texty_send_button"]` click left the thread text unsent, while the channel composer posted `@TeibTalk What does the ops repo do?` (ts 1790231591.404229) and the bot answered in English (ts 1790231607.239599). Scope the channel composer with `.p-message_pane_input_inner_main` |
| A Slack message is deletable through `bsk` without hover: the row's `aria-label="More actions"` button is already in the DOM, then `[data-qa="delete_message"]` and `[data-qa="dialog_go"]` | verified, version-pinned | same run, same day: the stray test message (ts 1790231253.918069) was removed; `[data-qa="message_actions"]` never rendered from hover alone |
| In Windows Git Bash (MINGW64) a `/` argument reaches a Windows binary as the Git root path, so `bsk press … /` fails with `press: unknown key "C:/Program Files/Git/"`; `MSYS_NO_PATHCONV=1` restores the literal key | verified, version-pinned | bsk 0.3.1, Git Bash MINGW64, 2026-09-24: `bsk press … /` exit 1 with that key error vs `MSYS_NO_PATHCONV=1 bsk press … /` → `press ok … key=/`; mechanism shown separately by `python -c "import sys;print(sys.argv[1:])" /` → `['C:/Program Files/Git/']`. The error only appears once the session resolves — a fake session returns `session not registered` instead (#142) |

## NetSuite live-run findings

| Claim | Status | Evidence/limit |
|---|---|---|
| After a `click` that navigates to a page loading longer than ~10 s, an expression/`networkidle` `wait` fails with `WS_TIMEOUT` at ~10 s instead of at its own deadline | measured | SB2 `4089685_SB2`, 2026-09-19, driver `71b477a`: `wait.driver_ms=10012`; same page `nav --until=load` = 13,812 ms; fixed-sleep variant of the same flow passed 4/4. Reproduced once, no fixture yet — `gotchas.md` §20, driver issue `Teibto/teibto-dev-standards#396` |
| The evaluate stalls because the renderer is busy or its execution context is torn down mid-navigation | inferred | not separated; do not cite as cause |

## Second-engine live-run findings

| Claim | Status | Evidence/limit |
|---|---|---|
| A tuned customer + Sales Order create loop through `bsk` takes a median 47.7 s per pair (min 43.7, max 51.0), 20–28 CLI calls, no retries and no dialogs | measured | NetSuite SB2, bsk 0.3.0 + Chrome 152, 2026-09-19, n=6, 6/6 verified against the server-side record XML; harness lives under git-ignored `qa/` |
| The untuned script took 68.1 s through `bsk` and 64.6 s through one-process-per-command `cdp.py` (53 calls each); the gain came from waiting for `NS.form.isInited()` instead of re-firing the customer, not from the engine | measured | same day, n=1 per engine — direction only, not a benchmark of the engines; the runner's JSONL session was not part of the comparison |
| Per-command transport cost is about 33–58 ms for `bsk` and about 205 ms for one-process-per-command `cdp.py` | measured | ten trivial evaluates, three `bsk` samples and one `cdp.py` sample |
| A focused Agent Window is not faster than `--no-focus` for this loop | measured | 47.2 s vs 48.1 s mean, n=3 each |
| A person closing the Agent Window ends the session mid-run, and a save already clicked can still have landed | verified | daemon log `session removed: user closed Agent Window` twice in 12 runs; one orphaned Sales Order confirmed by server-side lookup. Runner maps it to `BSK_SESSION_LOST` |
| `--engine bsk` retries a detached-debugger failure only for commands that cannot act twice; `click`/`fill`/`pick`/`key`/`eval` are never retried | verified | `tests/test_bsk_engine.py` navigate-retried, click-not-retried and session-lost cases; removing the idempotent condition turns the click case red |
| Pre-filling the customer through the Sales Order URL saves about 3 s but breaks the item line | measured — rejected | 1 of 2 runs failed with `checkvalid` undefined although `NS.form.isInited()` was true |

## NetSuite-through-bsk standard (four parallel real-UI agents, SB2, 2026-09-19)

| Claim | Status | Evidence/limit |
|---|---|---|
| A click on a NetSuite record form is silently dropped while `NS.form.isInited() && NS.form.isValid()` is false, and `bsk` still reports the click as done | verified | tab anchor `onclick` guard read from the page; Relationships tab 1/3 → 3/3 after waiting on the guard, 3 rounds |
| Waiting on the destination after a navigating click replaces the fixed 17 s wait: 17.2 s → 3.7 s, same pass rate | measured | `waits-ab` flow, 3 rounds each |
| `bsk fill` on a NetSuite dropdown input commits nothing, a single key press commits the NEXT match, and classic forms contain no `<select>` | verified | per-step read-back of `inpt`/`hddn`/`nlapiGetFieldValue`; entitystatus 13 → 15 |
| Real-UI and nlapi field entry cost the same (2.2 s) but real-UI needs 54 vs 24 commands; three saved customers matched the server on every field | measured | customers 19952–19954 |
| An `id=` URL match cannot confirm a save on an edit form; a page marker that must disappear can, and distinguishes a rejection in place | verified | harness v2 live: saved → `swapped:true`; cleared mandatory → `id:null` + captured alert, server unchanged |
| On the customer form every validation and the concurrency rejection arrive as `alert`; `.uir-alert-box` is never used; a stale save is rejected, not last-write-wins | verified | edit agent p4/p7 results; optimistic-lock inputs `version` + `lastmodifieddate` |
| Real typing does not re-arm `onbeforeunload`, and abandoning a dirty form by navigation is silent and discards the change | verified | 3/3 server-side; control case with an own handler surfaced in `dialogs` as `accepted` |
| Edit → save → verify on a customer takes a median 8.2 s (7.6–10.8) | measured | n=3, 55 commands, 0 retries, 0 dialogs |
| Read-only flows through `--engine bsk`: 27/27 identity steps, 0 dialogs, per-page medians as listed in `references/engine2-bsk.md` §6.6 | measured | 3 rounds, 8 patterns; one navigating click failed with `effect_state: unknown` (1 of 4) and one run lost its Agent Window tab |
| `DOMParser` on a 2.7 MB fetched form page ends the bsk session | measured | observed once; regex on text or `xml=T` avoids it |
| Sales Order approval on this account has no button on the record: it runs through the APC bundle's Batch Approval suitelet, which has no `nlapiGetContext` | verified | 40-button inventory on two orders, native approve page HTTP 500; O2C beyond the order is NOT yet driven |

## One shared Agent Window (bsk 0.3.0, 2026-09-19)

| Claim | Status | Evidence/limit |
|---|---|---|
| A bsk session runs one command at a time; a concurrent second command fails with `session_busy` | verified | two workers in one session, twice, before the lock was added |
| With a cross-process lock two workers finish concurrently in one Agent Window, each in its own tab, leaving one session | verified | SB2 read-only smoke: 4.0 s and 7.8 s, 0 dialogs, `session list` = 1 |
| A tab created without `--url` sits on `chrome://newtab/` and cannot be driven | verified | `navigate` → `Cannot access a chrome:// URL`, 3/3 |
| Trusted clicks land in hidden background tabs | measured | loopback fixture, 3 tabs × 3 rounds = 9/9, 0.4–3.5 s per click, `visibilityState: hidden` |

## O2C loop through bsk (SB2, 2026-09-19)

| Claim | Status | Evidence/limit |
|---|---|---|
| A Sales Order with an in-stock, non-lot item is created and verified server-side in 40.3 s with no dialogs | measured | SO-TH-260900014 (id 1292749), item 617 qty 1 at location 30, n=1 |
| The account's Batch Approval suitelet lists APC approval-level records, not native `Pending Approval` transactions; a newly created order had no such record and therefore no row | verified | search on `customrecord_apc_record_approval_level` by transaction: 0 rows for the new order, 1 each for the two queued orders |
| Why APC did not route the new order | inferred — not investigated | reading the bundle's configuration was outside the run's stop condition |
| The queue shows two documents as awaiting approval that are already billed / approved server-side | verified | `record_xml` on both rows |
| The React approval page has no `<table>`, `<tr>` or checkbox; a data text marker is the working readiness signal | verified | element counts read from the page; `tr` wait timed out at 45 s |
| A full Order-to-Cash loop runs from the real UI through bsk: order → Send to Approve → Approve → Item Fulfillment → Invoice → order Billed | verified | SB2 2026-09-20: SO-TH-260900019, IFS-TH-260900002, INT-TH-260900001 (107.00), each stage checked against server-side record XML, 0 dialogs, one Agent Window. n=1; needed five fixes in the approval bundle (`Teibto/TEIBTO-Approval-Control#15`) and one missing SOA deployment parameter |
| Stage timings of that loop: fulfil 56.6 s, invoice 109.4 s, Send to Approve effect after about 15 s | measured | n=1, hidden background tab of a shared window — expect throttling to inflate form-ready times |
| `input_cleanup_failed` is reproducible per button, and the navigation still happens | measured | `#process` 3/3, `#nextbill` 1/1 |
| A SuiteScript rejection lands on a `Notice` page that the save probe could not see | verified | `SOA_FULFILL_BLOCKED` run burned the full save limit; the harness now returns `rejected` with the page text |

## NetSuite login gate (`scripts/bsk-login.py`, bsk 0.3.2, 2026-10-04)

| Claim | Status | Evidence/limit |
|---|---|---|
| The gate reuses a live session, logs in once from a matching `.env`, otherwise waits for a person; a rejected password is never resubmitted; credentials are never typed off https `*.netsuite.com` or for another account; production needs an explicit opt-in | verified | `tests/test_bsk_login.py` against a scripted fake NetSuite, incl. a mutation check on the TOTP window. Live 2026-10-04: `existing` on 4089685_SB2 and 8158655_SB1 (exit 0, ~18 s), wait-for-person on an account with no session (`enterpriselogin.nl`, exit 3, own tab closed). The `.env` path is NOT yet run live: both accounts already held sessions and the gate never logs out |
| `bsk fill` takes its value only through `--value` (argv); the daemon's INFO log does not record fill values | verified, version-pinned | `bsk fill --help` 0.3.2; no fill or password entries in `~/.bsk/daemon.log.*` 2026-09-19…10-04 |
| A TOTP code submitted with 1–2 s of validity stalls on `authenticaterole.nl` and the login times out | inferred | carried from the CDP lane (`netsuite-qa-browser` troubleshooting); the gate waits for ≥12 s left |

## Engine policy

| Claim | Status | Evidence/limit |
|---|---|---|
| BrowserSkill (`bsk`) is the primary engine and the runner default; `cdp.py` is selected with `--engine cdp` for lens/netlog/stub/diff, CI, the local UI and the shared NetSuite coordinator lane | principle | owner decision 2026-09-20, issue #110, superseding #87; `docs/BROWSER-AGENT-STANDARD.md` §4 |
| The `--dialog` policy is enforced for `bsk` by an in-page guard installed after every navigation and before every action; what the guard answers is emitted as `dialog` events; a native dialog that still leaks is accepted by the engine and fails the step | verified | `tests/test_bsk_engine.py` guard / native-accepted / `--dialog accept` cases; live on the loopback fixture: `confirm` answered NO (`false` in the DOM), event `confirm -> dismiss`, verdict PASS, exit 0 |
| No CI job runs `bsk`; drift of the primary engine is detectable only on a developer machine | principle — accepted risk | owner decision #110; `self-test/engine2/dialog-test.sh` and `runner-test.sh` must be run on every pin bump |
| A `bsk` run follows the same risk policy as `cdp` (only `destructive` needs `--allow-destructive`), can end `PASS` with exit 0, and rejects an unpinned daemon/extension | verified | `tests/test_bsk_engine.py`; live `self-test/engine2/runner-test.sh` |
| With several browsers connected, `--engine bsk` refuses to pick one: no choice is `BSK_BROWSER_AMBIGUOUS`, the chosen instance is passed to `session start --browser` and recorded in `session_ready` | verified | `tests/test_bsk_engine.py` ambiguous/chosen/unknown/single cases |
| `--engine bsk` emits the same run-log event types as the primary engine | verified | `tests/test_bsk_engine.py::test_same_event_types_as_primary_engine` |
| One `bsk` session runs one command at a time: a second concurrent command is refused with `exit_code 4` and `data.reason: "session_busy"` in ~30–180 ms | measured, version-pinned | bsk 0.3.0 + Chrome 152, Windows, 2026-09-20 (#112): two concurrent `evaluate` calls on one session — one 1623 ms/rc 0, the other rc 4 in 31 ms; payload recorded in the issue |
| Two different sessions on the **same** browser run concurrently: the rejection is per session, not per browser | measured, version-pinned | same run: two 1.5 s commands on two sessions finished in 1572 ms wall |
| A command refused with `session_busy` was never dispatched, so it may be re-sent — including a click | verified, measured | same run: a `click #act` refused mid-hold left the page at `idle`; the same click on a free session set `act-clicked`. Runner re-sends and counts it in `run_done.session_sharing.busy_waits` (`tests/test_bsk_engine.py::test_a_peer_holding_the_session_is_waited_out_not_reported_as_a_failure`) |
| A `bsk` command without `--tab-id` targets the session's active tab, and a peer's `tab create`/`tab select` moves it | measured, version-pinned | same run: an unpinned worker's next command landed on a peer's new tab (`?w=A-unpinned` → `?w=C-peer-new-tab`); the pinned worker stayed on `?w=A` |
| `--engine bsk` owns one tab per run and pins every tab-scoped command to it; `--bsk-session` attaches to an existing Agent Window and never starts or stops it | verified | `tests/test_bsk_engine.py::BskSessionSharingTests` (tab pinning, attach, `BSK_SESSION_MISSING`, `tab close` instead of `session stop`); live: two runs on one shared session used tabs `…726`/`…730`, both PASS, session left with only its own initial tab |
| Processes that share a session take turns through `scripts/bsk_lease.py`; a lease is broken only when its heartbeat is stale **and** the owning process is gone, and is released only by its own holder | verified | `tests/test_bsk_lease.py` (10 cases incl. 4-process mutual exclusion, live-owner-not-evicted, dead-owner-evicted, no-release-after-takeover); stress: 8 processes × 6 acquisitions → 48/48, 0 violations, 1.8–2.2 s |
| Serialising two runs on one shared session costs queue time, not correctness | measured | live loopback A/B 2026-09-20: two concurrent runs, both PASS in 2.6 s wall, later run waited 985 ms for the lease, `busy_waits` 0 |
| `scripts/bsk-shared.py ensure` returns one shared Agent Window per browser instance: it reuses the registered session while the daemon still lists it, replaces it when it is gone, and opens exactly one window when several agents ask at the same moment | verified | `tests/test_bsk_shared.py` (reuse, replace-dead, 4-process concurrent, ambiguous-browser, release/release-twice) |
| Two `bsk` daemons with different `BSK_HOME` run side by side: `daemon start --port <P>` listens on that port and each home gets its own named pipe and `daemon.lock` | measured, version-pinned | bsk 0.3.1 + Chrome 153, Windows, 2026-09-23: default home on 52800 (`bsk-daemon-58b761a6f49c81db`) and `~/.bsk-foodstar` on 52810 (`bsk-daemon-19e46a8f15a66262`), both `LISTENING` in `netstat -ano`, `bsk status` answered per home |
| The BrowserSkill extension connects to one port per Chrome profile, set by **Local port** → **Save port**; the switch is immediate | measured, version-pinned | same machine: daemon logs show `browser disconnected id=3e08257e` on 52800 at 14:06:49.448 and `browser connected id=3e08257e` on 52810 at 14:06:49.451; an earlier reported save left the extension storage unchanged, so the result must be checked, not assumed |
| Several projects on one daemon and one Chrome profile made their sessions overlap and dropped the NetSuite login | inferred | user report 2026-09-23 while three projects ran at once; consistent with the §4 row on one NetSuite user in two browsers; not A/B-tested |
| `scripts/bsk-account.py` gives each account its own home, port (never 52800, never another account's) and session registry; reuses a running daemon; refuses to move an account's port or reuse a daemon on the wrong port; stores no secret | verified | `tests/test_bsk_account.py` (12 cases against the per-home fake daemon in `tests/fixtures/fake_bsk.py`); live 2026-09-23: `ensure foodstar --port 52810 --bsk-home ~/.bsk-foodstar` adopted the running daemon (pid 26972, browser `3e08257e`, `started: false`) and left the 52800 daemon untouched |
| `bsk screenshot` captures the active tab only: a pinned background tab is refused with `invalid_params`, so the runner selects its own tab and captures it under one lease | verified, measured | live 2026-09-20 (#118): a flow with `capture: true` failed with `tab … is not active` in both own-session and shared-session mode and wrote no PNG; after the fix, own session PASS and shared session 3/3 PASS with real PNGs. `tests/test_bsk_engine.py::test_a_capture_selects_the_runs_own_tab_first` goes red when the select is removed |
| A peer that does not take the lease can activate its own tab between our select and our capture; the runner retries the pair three times and then fails as `CAPTURE_TAB_CONTENDED` naming its own window as the way out | verified | live matrix S04 (a peer running `tab select` every 150 ms made the capture fail as a raw `BSK_COMMAND_FAILED`); `tests/test_bsk_engine.py` steal-once / steal-always cases |
| A closed Agent Window reaches the CLI as `tool RPC timed out after 30s`, not as `session not registered`, so a timeout is re-checked against `bsk status` before it is reported | verified, measured | daemon log 2026-09-20 08:06–08:08 recorded four `session removed: user closed Agent Window` while the matrix ran, and every affected step failed as a generic RPC timeout; `tests/test_bsk_engine.py` timeout-with-window-gone vs timeout-with-window-alive |
| Losing the window or the tab under a run has three distinct shapes — `session is stopping`, `No tab with id …`, and an RPC timeout with the session gone — and all of them are reported as a lost session/tab rather than a command failure | verified | live matrix round 2 (S05 `session stop` mid-run, S10 own tab closed mid-run) plus `tests/test_bsk_engine.py` stopping / tab-gone cases |
| The ten multi-agent situations are a repeatable gate, not a one-off: `self-test/engine2/contention-matrix.py` replays them against the real browser and judges the captured page by colour | verified | 10/10 on bsk 0.3.0 + Chrome 152, 2026-09-20 (#126); it opens only its own windows, closes them at exit, and leaves the machine's shared registry untouched |
| Ten multi-agent situations replayed against the real browser after the fixes: two and six concurrent runs in one window, a peer opening a focused tab, a peer re-selecting its tab every 150 ms, a stopped window, a dead registry, a corrupt registry, a stale env session, a killed lease holder, and a closed own tab | verified, measured | 2026-09-20 round 2: six concurrent runs all PASS in 10.2 s wall with lease waits 0.1–7.8 s and zero `session_busy`; each run photographed its own page (colour check); a killed lease holder let the next run through after 21.8 s at the old 5 s/20 s heartbeat, which is why it is now 3 s/12 s |
| The `bsk` daemon stops sessions that are left idle, so a registered shared session can disappear without anyone closing it | measured | daemon log on the dev machine 2026-09-20 06:00–07:30: `idle session stopped` ×6 and `session removed: user closed Agent Window` ×2; the coordinator therefore re-checks `bsk status` before returning a registered id |
| Polling a Windows lease by reading its `owner.json` keeps the holder from deleting it, so the lease outlives its owner | measured | same stress harness before the fix: 2 of 8 workers failed and the run took 121.5 s; after checking the directory mtime first and retrying the delete, 0 failures at 1.8 s |
| BrowserSkill is a CLI + daemon + MV3 extension that drives tabs over CDP and offers `observe` refs, `tab borrow`/`tab return`, `request-help`, read-only `console`/`network`, remote pairing, operation audit, and Windows x64 builds | version-pinned, inferred | read from the upstream docs and changelog at `Tencent/BrowserSkill` `fa953dc` (v0.3.0, 2026-09-16); **not executed here** — recheck on every pin bump |
| BrowserSkill auto-accepts every native dialog in an agent-controlled tab: `alert`, `confirm`, `prompt` (with its default text), and `beforeunload`; no setting changes this | verified, version-pinned | `self-test/engine2/dialog-test.sh`, 20 rounds, bsk 0.3.0 + extension 0.3.0 + Chrome 152, Windows, 2026-09-19; matches `chromium-cdp.ts:750` at `fa953dc`. Violates the `safe` dialog policy, hence the write/destructive ban in BAS §4.2 |
| bsk 0.3.2 keeps the 0.3.0 dialog policy: `alert`, `confirm`, `prompt` and `beforeunload` are all auto-accepted and the reported `handled` matches the DOM, so the runner accepts 0.3.2 alongside 0.3.0 (daemon and extension must match) | verified, version-pinned | `self-test/engine2/dialog-test.sh` three runs × 20 rounds, bsk 0.3.2 daemon + extension 0.3.2 + Chrome 153, Windows, 2026-09-30 (#144): policy identical every round; `runner-test.sh` 2/2 (`flow-confirm.yaml` dismissed by the in-page guard); `contention-matrix.py` 10/10 |
| On bsk 0.3.2 a click on a dialog-opening button occasionally takes longer than the self-test's 10 s liveness window | measured, version-pinned | same three dialog-test runs: 2 of 60 rounds (`click confirm`, `click leave`) exceeded 10 s; the daemon answered the next command each time and the third run was clean. The 10 s cut is the self-test's own shell `timeout`; the runner waits for bsk's RPC deadline instead and never retries a click (only idempotent commands are retried), so a slow click cannot act twice |
| The `handled` value BrowserSkill reports per dialog matches the outcome observed in the DOM | verified, version-pinned | same run: 80/80 dialog reports agreed with the fixture; negative case (fixture forced to disagree) fails the gate |
| BrowserSkill does not reproduce the `beforeunload` wedge or daemon death that retired the previous daemon (#34) | verified, version-pinned | same run: first command after `beforeunload` answered within 10 s in 20/20 rounds and the daemon pid was unchanged; negative case (impossible budget) fails the gate. Loopback fixture only — not exercised against NetSuite or a long session |
| `bsk` auto-starting its daemon from a shell whose output is piped leaves that shell hanging | inferred | observed once: `bsk doctor \| tail` never returned on Git Bash while the daemon it started kept running; not A/B tested. The self-test sets `BSK_AUTO_START=0`, writes to files, and never starts the daemon |

## Executable-flow authority

`schemas/flow.schema.json` is authoritative and rejects unknown fields. `fixtures`, `teardown`,
`retry_on`, `quarantine`, `a11y`, `perf_budget`, `mask_regions`, `diff_threshold`, and `ci_candidate`
are **not executable fields** in v2.1.0. Their recipes/state live outside the flow until schema,
execution behavior, reporting, and failure tests ship together.

Issue #69 adds the executable integer field `perf_budget_ms` at step level. The older proposed
scenario/object field `perf_budget` remains rejected; the two names are intentionally not aliases.

This rule closed contradictory documentation found in `test-data.md`, `a11y-layer.md`,
`perf-layer.md`, `visual-regression.md`, and `TEAM-PROCESS.md` during issue #54.

## Withdrawn claims

- "Transport is direct CDP only, with no second driver" was an unconditional team rule until issue #87.
  It is replaced by the engine policy above; the ban on *writing* a second driver in this skill stands.
- Operational instructions for the retired transport, session files, daemon recovery, recording, and
  old command shapes are historical and must not appear in current runbooks.
- Old-version claims that below-fold click does not auto-scroll were superseded by the canonical
  trusted-click behavior and current smoke test.
- A generic NetSuite `networkidle`/jQuery prescription was never A/B verified here and was replaced by
  page-specific observable waits.
- Proposed flow fields listed above were documentation proposals, not implemented behavior. Examples
  that presented them as accepted schema were removed.
- The `<<<PAGE_DATA … >>>` envelope around page-derived output (BAS-5 rule 1) was a proposal, never
  driver behaviour. Canonical PR #300 declined it when closing `teibto-dev-standards#293`; do not cite
  it as protection. Invariant 8 plus `get text --visible-only` are what actually exist.

## Revalidation rule

After any Chrome or canonical `cdp.py` bump, run unit tests, the live runner test, and
`self-test/smoke-test.sh`; run the PDF test when Chrome/PDF assets change. Update this ledger only from
the resulting evidence. Do not promote an inferred or unrun condition to `PASS`.

## Explicit BrowserSkill compatible pair (#163, 2026-10-16)

| Claim | Evidence class | Evidence / limit |
|---|---|---|
| The runner does not judge the daemon/extension version pair (#169, withdrew the allowlist from #163/#165/#167): a connected browser runs, and daemon, extension, both protocols and `version_skew` are recorded in `session_ready.bsk_versions` | verified | `tests/test_bsk_engine.py::test_any_connected_version_pair_runs_and_is_recorded` (0.4.0 daemon / 0.4.1 extension, skew true); fake CLI only |
| Daemon 0.3.2 / extension 0.3.3 preserves native dialog behavior and shared-session isolation on the exercised fixture paths | version-pinned | 2026-10-16 Windows, CLI/daemon 0.3.2, extension 0.3.3, both protocols 1.3, Chrome 155: native 20 rounds / 100 checks PASS, daemon PID unchanged; read + guarded confirm PASS; 3 concurrent workers × 2 rounds PASS, all 12 screenshots own-color verified. `qa/issue163/qualification.json` records summary and raw artifact hashes; reproducible shared harness in `self-test/engine2/shared-pair-{dialogs,runner}.py` (argument handling generalized after run). Original ten-case matrix NOT run: destructive session/registry scenarios excluded. No session start/stop. |

## BrowserSkill 0.3.3 pair (#165, 2026-10-18)

| Claim | Evidence class | Evidence / limit |
|---|---|---|
| Daemon/extension 0.3.3/0.3.3 requires protocols 1.3 and boolean skew=false; unknown input fails and is not replayed | verified | `tests/test_bsk_engine.py`: admission, missing/incorrect protocols, strict skew, guard/native backstop and unknown-input tests |
| The 0.3.3 pair passes the exercised native-dialog and shared-session fixture paths | version-pinned | `qa/issue165/qualification.json`: CLI 0.3.3, Chrome 155, native 100/100; two runner suites of 8 flows, screenshot ownership 24/24. Daemon PID unchanged. Earlier failed session retained in `previous-attempts.json`; replacement was ensured only after daemon idle expiry. No upstream transport-fix claim and no destructive ten-case matrix. |

## Blocked shared session (#170, 2026-11-09)

| Claim | Evidence class | Evidence / limit |
|---|---|---|
| On daemon 0.4.0, an agent tab in `page_load_failed` makes bsk refuse `tab create`, `tab select`, `navigate` and `tab close` of that tab in the same session; starting the server afterwards does not clear it | measured, version-pinned | 2026-11-09 Windows, CLI/daemon 0.4.0, extension 0.4.2 (protocol 1.8, skew true): manual probes on a shared session after a fixture page failed to load; only stopping the session cleared it. Reload by a person not tested |
| The runner names the blocking tab (`BSK_SESSION_BLOCKED`) and reports its own unclosable tab (`BSK_TAB_LEFT_OPEN`) | verified | `tests/test_bsk_engine.py::test_040_tab_create_blocked_*` and `::test_040_own_tab_that_cannot_be_closed_is_reported` (fake CLI); live on the same host: dead-URL flow → warning, next `flow-read.yaml` → `BSK_SESSION_BLOCKED` naming that tab |
| Daemon/CLI 0.4.0 with extension 0.4.2 drives a page action with `--context` only | measured, version-pinned | same host and date: `self-test/engine2/flow-read.yaml` (open + click) PASS twice on a fresh shared session |

## BrowserSkill 0.4.0 pair (#167, 2026-10-31)

| Claim | Evidence class | Evidence / limit |
|---|---|---|
| Daemon/extension 0.4.0/0.4.0 requires protocols 1.7 and boolean skew=false; every page action carries a fresh single-use `cooperate sync` context; a refusal made before dispatch is re-sent at most 3 times; an unknown effect is never re-sent | verified | `tests/test_bsk_engine.py::test_040_*` with `tests/fixtures/fake_bsk.py` (`FAKE_BSK_COOPERATE`); fake CLI only |
| bsk 0.4.0 revokes some of the agent's own clicks as "User activity" although each was delivered exactly once | measured | 2026-10-31 probe on a loopback fixture: 30 clicks, 5 revoked, page-side pointerdown/pointerup/click counters +1 each for every click (revoked or not). `cooperate status` attribution shows `event_timestamp` ~0.4 ms before `expected_event_time.earliest`. Revocations also occurred with Windows input idle 45–113 s. Upstream cause not established, draft in `qa/issue167/upstream-issue-draft.md` |
| The runner accepts a revocation only when every activity matches bsk's expected input type within 5 ms of its expected window | verified | `test_040_own_input_misattributed_*` (0.4 ms skew accepted) and `test_040_revocation_outside_*` (50 ms skew fails as `BSK_EFFECT_UNKNOWN`) |
| The pair passes the exercised native-dialog and shared-session fixture paths | version-pinned | `qa/issue167/qualification.json`: CLI 0.4.0, Chrome 156, native 100/100 with all 80 dialogs decided by the agent (`dialog_pending` → accept → `operation await`), daemon PID unchanged; runner suites B and C, 8 flows each, with screenshot ownership verified. Suite A retained as FAIL (one unknown-effect click, not re-sent). No destructive ten-case matrix |
| bsk 0.5.0 `evaluate --unverified` accepts `--context` but refuses `--observation`; `evaluate` cannot see the page's top-level `let`/`const` globals, while an injected inline `<script>` can (#182) | measured, version-pinned | 2026-11-20, bsk 0.5.0, Chrome 157, Windows, shared session: `evaluate --unverified --context C --observation O` → `invalid command parameters`; same call without `--observation` → value returned with `note: ran unverified`; `typeof TOKEN` via evaluate → `ReferenceError`, via injected script → `"string"`. Used by teibto-superagent `tests/e2e_bsk.py` (58/58 on https://teibiq.ai/superagent/). Not re-measured on 0.4.x |

## Field traps from the TEIBOS ERP lane (#184, 2026-09-28 – 2026-12-02)

Observed by one agent lane on Windows while driving a web app through a shared session; moved here from
that lane's private notes. No fixture or self-test reproduces them yet; each row is `verified` only in the sense
of seen in the field, with its date. Rows live in `references/engine2-bsk.md` (the bsk 0.4.0 table, §1.1 and §4).

| Claim | Evidence class | Evidence / limit |
|---|---|---|
| `emulate --accept-language` without `--ua` exits 1, and a script that ignores the rc measures the real window size | verified | TEIBOS ERP lane, 2026-10-04: every "390 px" state read the same values as 1440×900 |
| The first `emulate` on a tab just made with `tab create` may not apply | verified (cause inferred) | TEIBOS ERP lane, 2026-11-26: `innerWidth` = real window width three runs in a row; the next viewport in the same tab applied |
| `screenshot --full-page` can hang so that the session answers `unfinished command` until the daemon's own timeout, and a `session stop` sent meanwhile takes effect ~15 min later | verified | TEIBOS ERP lane, 2026-09-28, observed once; killing the client did not clear it |
| The update banner of the CLI is printed on stdout, so last-line parsers read it as the result; `--quiet` suppresses it | verified, version-pinned | TEIBOS ERP lane, 2026-09-30, during bsk 0.3.1 → 0.3.2 |
| `evaluate --json` returns the result under `value`; `tab create --json` returns `tab_id` | verified | TEIBOS ERP lane, 2026-10-20; `scripts/flow-runner.py` already reads `tab_id` |
| A Chrome launched from a Git Bash `( … & )` subshell dies with the shell; `Start-Process` from PowerShell survives | verified | TEIBOS ERP lane, 2026-10-13, Windows only |
| `bsk upload` answers "Not allowed" for `--mode input` and `drop` on a QA profile; `DOM.setFileInputFiles` over the browser's own CDP, or a `DataTransfer` set from `evaluate`, reaches the page as a normal change | verified | TEIBOS ERP lane, 2026-10-12 and 2026-11-21; one profile, cause in the extension not established |
| Opening a `chrome://` page in the Agent Window makes every later action of the session fail with `Page frames cannot be observed (chrome:)` | verified | TEIBOS ERP lane, 2026-12-01; only stopping that (own) session recovered |
| `tab create` can be refused for over an hour while another lane drives ~20 tabs in the same session; `sync --settle` clears it only briefly | verified (cause inferred) | TEIBOS ERP lane, 2026-12-02; a tab made in a retry loop outside the driver survived three full runs |
| A peer runner that sends commands without the lease keeps the session busy for tens of minutes and starves lease holders | verified | TEIBOS ERP lane, 2026-10-04: the lease file had no owner; the peer paused after being asked |

## BrowserSkill 0.7.1 on the agent hosts and pending field traps (#186, 2026-11-21 – 2026-12-23)

Two Linux arm64 hosts, bsk/extension 0.7.1 (protocol 2.1), Chrome for Testing 156, existing shared session.

| Claim | Evidence class | Evidence / limit |
|---|---|---|
| The runner works on bsk 0.7.1 | measured, version-pinned | 2026-12-23, both hosts: `runner-test.sh` 2/2, `shared-pair-dialogs.py` 20/20 rounds, `shared-pair-runner.py` all flows PASS; `contention-matrix.py` 10/10 on one host and 9/10 twice on the other |
| S10 of the contention matrix is intermittent on 0.7.1 | measured (cause unknown) | One host refused the injected `tab close` (rc 3) in 2 of 6 runs, so nothing was interrupted and the run ended PASS; the other host 5/5. The refusal text was not captured |
| `dialog-test.sh` only qualifies bsk 0.3.x | verified | 0.7.1, both hosts: every click fails at round 1; the same click by hand answers `This action requires the context returned by the latest cooperate sync` |
| An unpacked extension replaced under the same path keeps its old service worker | verified (A/B) | 2026-12-23, one host: 0.7.1 files at the old path were still kicked as `peer=1.9`; the same files at a new path connected in 2 s, same profile |
| A foreground daemon exits after 600 s without a browser; `--daemon-idle never` is accepted from 0.7.1 | verified for the exit, upstream-documented for `never` | log `exceeded idle threshold; exiting`, 6,425 supervisor restarts; BrowserSkill PR #915. Staying up past 10 minutes without a browser was not timed here |
| The 0.5.0 strict observation, 0.6.0 `context_id` and 0.6 frozen-ledger rows | verified | Field observations on 2026-11-21, 2026-12-06 and 2026-12-23; no fixture reproduces them |
