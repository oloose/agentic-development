# ast-grep evaluation

- Date: 2026-11-18
- Goal: decide whether ast-grep (instruction file + skill) improves AI agent code search in a test production repository compared to `rg`, `grep_search`, `read_file` and the other workspace tools
- Outcome: no measurable quality gain, higher effort on most questions; instruction file and `ast-grep` skill removed, only a short `ai-tooling` note about optional CLI tools kept

## 1. Summary

- 10 questions on a test production repository, run in 4 rounds with separate subagents (about 70 agent runs)
- Final answers were equal in 8 of 10 questions in every round; ast-grep never produced a better answer than `rg` / `grep_search` + reading
- ast-grep cost more tool calls and more retries on text-shaped questions; it was cheaper only where method bodies were needed (Q10) in round 2
- Real risk of ast-grep: silent false negatives from pattern shapes (`?.`, `new T { }`, generic calls, members without `public`); every result needs an exact `rg -c` baseline
- When agents are told nothing about tools they choose by question shape: `rg` for text (2 calls), ast-grep only after reading the instruction file (4 of 10 runs, 3 used it); results were equivalent
- The instruction file only decides whether ast-grep is used at all; it is not needed for answer quality

## 2. What we did

| Step | What | Result |
| ------ | ------ | -------- |
| Round 1 (eval 1) | 10 questions x 2 agents: A with ast-grep (skill + instruction file), B restricted to `grep_search`, `file_search`, `semantic_search`, `read_file`, `Select-String`; `rg` not installed | ast-grep ~32% fewer calls and ~73% fewer file reads, same conclusion in 8 of 10 |
| Round 2 (eval 2) | 10 questions x 2 agents: A with ast-grep, B with `rg`, `grep_search`, `read_file`, LSP etc. (ast-grep forbidden); `rg` installed (winget) | B cheaper on text-shaped questions, A ~8% more calls (~32% with doc reads), twice the retries; same conclusion in 8 of 10 |
| Tooling added | `scripts/sg.ps1` helper, `references/csharp_pitfalls.md`, jq installed, instruction file renamed to `search.instructions.md` with pitfalls, baseline rule, jq notes | verified every pitfall with ast-grep first |
| Round 3 (rerun 2) | A side only, 7 questions, sequential, with helper + jq + pitfalls | -10% calls (excl. Q10), retries 14 -> 9; B stays ~25% cheaper |
| Round 4 (rerun 3) | all 10 questions, one agent each, sequential, question + scope + report format only, no tool mentioned | agents chose tools themselves; 110 calls total, 3 retries; equivalent answers |
| Decision | remove `search.instructions.md` and the `ast-grep` skill, merge reports, add a short `ai-tooling` instruction | |

Why round 1 and 2 disagree: round 1 baseline had no `rg` (only `grep_search` and friends, workspace-bound, truncating results, no multi-line mode). Round 2 baseline had `rg` with multi-line (`-U`), globs, counts, any path on disk, which removes most of ast-grep's advantages.

## 3. Questions

All on the production code of the test production repository (C#; an API, services A-D, shared libraries), excluding `bin`, `obj`, `_generated`, tests, unless noted:

| # | Question | Scope |
| --- | ---------- | ------- |
| 1 | catch blocks that log the exception but do not rethrow, so the queue message is silently dropped | service A |
| 2 | message handlers that take no `CancellationToken` or never pass it to awaits | services A-D (not API) |
| 3 | async methods returning `Task<Result<...>>` that `throw` instead of returning a failure | API libraries |
| 4 | `new HttpClient()` instead of `IHttpClientFactory` | whole repository |
| 5 | configuration read directly on `IConfiguration` (indexer, `GetValue`, `GetSection(...)`, `GetConnectionString`) instead of `IOptions<T>` | API, services A-D |
| 6 | log calls using string interpolation `$"..."` | API, services A-D, plus baseline count of all log calls |
| 7 | `Activity.SetTag` / `AddTag` calls and distinct tag names, constants resolved to literals | services A-C (+ shared libraries for constants) |
| 8 | Dapper / raw SQL calls built by concatenation or interpolation, split into (a) unsafe and (b) fixed fragments | API data access layer |
| 9 | `Task.Run`, `.Result`, `.Wait()`, `GetAwaiter().GetResult()` in handlers (and elsewhere, labelled) | API, services A-D |
| 10 | public methods/ctors with a nullable parameter but no null guard | service C |

Agents derived their own rules and reported: assumed rules, findings as `file:line` with TP / likely FP, totals, tool calls, manual reading, blind spots, friction.

## 4. Method and caveats

| Round | Setup | Caveats |
| ------- | ------- | --------- |
| 1 | 20 agents in parallel, one shared terminal | foreign output in several runs, wall times unusable (Q4-Q6 ~300 s everywhere); I re-checked only Q2 and Q7 |
| 2 | 20 agents, pairs in parallel, shared terminal | foreign output in Q1, Q8, Q9, Q10 inflates retries for both sides; I verified only Q6 (rg re-count: service A has 6 log calls, ast-grep reported 4) |
| 3 | A only, one agent at a time | code base changed (Q9 test hit gone, service C grew: Q10 found 28 members instead of 12, not comparable); terminal swallowed output even with one agent (Q10) |
| 4 | one agent at a time, neutral prompt | code base changed again, Q7 / Q10 scope readings differ from earlier rounds |

- Single run per cell, subagents are non-deterministic: tendencies, not statistics
- Tool call counts and retries are self-reported (one terminal call may contain many `rg` / ast-grep invocations); wall time and token cost not measured
- No independent ground truth: coverage = union of what the agents found
- Report totals contained arithmetic slips (Q7 sites per tag, Q8 "13 findings" vs 7)
- Result sets were small (mostly < 40 hits), scalability differences are not visible
- Most questions have 0 or few true positives in the code base, so recall differences show only in Q2 and Q7

## 5. Round 1: ast-grep vs workspace tools without `rg`

### Findings

| # | ast-grep | grep tools | Agreement |
| --- | ---------- | ------------ | ----------- |
| 1 | 4 candidates, 0 TP | 8 catch blocks read, 0 TP | same conclusion |
| 2 | 37 sites, 33 TP / 4 FP | 20 sites, 14 TP / 6 FP, plus systemic note (no method of one repository interface takes a token, ~25 calls) | partial, each missed real items |
| 3 | 1 TP | same 1 TP, 4 more hits to triage | identical |
| 4 | 7 hits: 2 TP, 2 likely-FP (CLI tool), 3 test | 7 hits: 4 TP, 3 test | same locations |
| 5 | 17 hits: 11 TP, 5 borderline (`.Get<T>()`), 1 FP | 18 hits: 11 TP, 7 likely-FP | same 11 TP |
| 6 | 1 TP | same | identical |
| 7 | 47 sites (service A 20), 30 distinct tags, constants resolved | 45 sites, constants unresolved | ast-grep complete (CLI reach into the shared library) |
| 8 | 6 `string.Format` sites, 0 TP | same | identical |
| 9 | 0 production hits | 0 production hits | identical |
| 10 | 12 candidates, 0 TP | 14 locations, 0 TP | same |

### Efficiency (self-reported)

| # | ast-grep calls | grep calls | ast-grep `read_file` | grep `read_file` | ast-grep retries | grep retries |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 9 | 9 | 6 | 7 | 1 | 0 |
| 2 | 20 | 29 | 5 | 22 | 5 | 4 |
| 3 | 5 | 7 | 3 | 4 | 0 | 0 |
| 4 | 6 | 7 | 5 | 1 | 0 | 3 |
| 5 | 8 | 10 | 2 | 0 | 3 | 3 |
| 6 | 10 | 8 | 3 | 1 | 4 | 2 |
| 7 | 8 | 20 | 2 | 6 | 2 | 4 |
| 8 | 10 | 17 | 6 | 6 | 3 | 1 |
| 9 | 8 | 12 | 2 | 1 | 3 | 2 |
| 10 | 6 | 14 | 2 | 12 | 0 | 0 |
| **Sum** | **90** | **133** | **36** | **60** | **21** | **19** |

- About 20 of the ast-grep calls were reading the skill and instruction file (net ~70 vs 133)
- Source reads: ast-grep ~16, grep 60; the match text carries the context
- Retries equal: ast-grep from tooling friction (multi-line YAML in PowerShell, `Rule must specify kind`, exit code 1 on no match, `ConvertFrom-Json` on empty output), grep from empty `includePattern` globs, truncated results and the missing `rg`

### Relevancy and coverage

- ast-grep more precise where the question has structure: Q2 33/37 TP vs 14/20, Q3 1/1 vs 1/5 (rule `has: throw_*` inside a `Task<Result` method removes ctor guards and rethrows)
- Equal on names and literals (Q4, Q5, Q8, Q9)
- Q5: `$C[$K]` indexer pattern matches every indexer (no receiver type), noise discarded manually
- Q1: ast-grep flagged `ExceptionDispatchInfo.Capture(e).Throw()` as "no rethrow" (not a `throw_statement`)
- Q2 recall: ast-grep missed one call without token in service B and two calls in service C because the rule was scoped to `Handle*` and did not follow delegates; grep summarised ~30 service A call sites as "systemic" instead of line level
- Q7: grep missed 2 call sites and the values of 12 shared-library constants because the shared libraries are not a workspace root (scope effect of the CLI vs the workspace index, not of AST vs text)
- Q6: grep needed a multi-line workaround (17 multi-line log calls) with residual uncertainty; ast-grep matches argument nodes across line breaks
- Q9: ast-grep proved "0" with a sanity pattern (`await $X` = 555 matches)
- Neither tool can express type questions (callee overloads, receiver type) or "no guard on parameter X"

## 6. Round 2: ast-grep vs `rg` and workspace tools

### Overview

| # | Real findings | A = B? | Winner (my view) |
| --- | --------------- | -------- | ------------------ |
| 1 | 0 | yes | B (cheaper, A got 1 extra FP) |
| 2 | ~7 root causes | no, each missed items | tie: A deeper in service B, B found service D |
| 3 | 1 | yes | B (4 vs 11 calls) |
| 4 | 8 prod sites | yes (A needed rg to complete) | B |
| 5 | 13 sites | yes | B |
| 6 | 0 | result yes, baseline no | B (A baseline missed 2 `?.` calls) |
| 7 | 37 sites, 21 tags | yes | B |
| 8 | 0 unsafe, 6-7 fixed-fragment | yes | tie |
| 9 | 0 (1 in tests) | yes | A (stronger evidence for "0") |
| 10 | 12 candidates, 0 real | yes | A for retrieval (bodies in JSON), B for total effort |

### Results per question

| # | A (ast-grep) | B (no ast-grep) |
| --- | -------------- | ----------------- |
| 1 | 0 TP, 4 FP?; one rethrow via `ExceptionDispatchInfo` wrongly flagged; 8 catch blocks | 0 TP, 3 FP?; same minus the rethrow; notes that no catch contains an `ILogger` call |
| 2 | 30 handlers, 23 TP / 40 FP? (per line); service B call chain without token (handler and downstream classes), three calls in service C; service A repository calls classed FP? | 29 handlers, ~63 unforwarded awaits; found **a method in service D that never forwards its token**; service A repository calls classed TP (systemic gap); did not verify one service B interface |
| 3 | 1 TP; 23 `Task<Result<>>` methods | same |
| 4 | 7 TP + 1 FP?, 10 test hits excluded | 8 TP, same sites |
| 5 | 12 TP + 3 FP? | 13 TP + 2 FP?, same sites |
| 6 | 0 TP, baseline **30** log calls (service A 4) | 0 TP, baseline **32** (service A 6) |
| 7 | 37 sites, 21 tags, 0 unresolved | identical table and inconsistency list |
| 8 | 0 unsafe, 7 (b), 2 FP, baseline ~42 | 0 unsafe, 6 (b), 2 FP, baseline ~38 |
| 9 | 0 prod, 1 test; AST rule + rg | same; one multi-line check polluted by foreign output |
| 10 | 12 candidates, 0 real, 3 unused params, 12 bodies read from JSON `text` | same 12, extra note: two ctors use `?? throw new ArgumentException` |

### Efficiency

| # | Calls A | A excl. 2 doc reads | Calls B | Retries A | Retries B |
| --- | --------: | --------------------: | --------: | ----------: | ----------: |
| 1 | 9 | 7 | 4 | 0 | 0 |
| 2 | 20 | 18 | 19 | 0 | 1 |
| 3 | 11 | 9 | 4 | 1 | 1 |
| 4 | 7 | 5 | 4 | 0 | 1 |
| 5 | 10 | 8 | 7 | 1 | 1 |
| 6 | 7 | 5 | 4 | 0 | 0 |
| 7 | 11 | 9 | 6 | 3 | 0 |
| 8 | 14 | 12 | 14 | 3 | 1 |
| 9 | 12 | 10 | 4 | ~5 | 0 |
| 10 | 10 | 8 | 18 | 1 | 2 |
| **Sum** | **111** | **91** | **84** | **~14** | **~7** |

- A ~8% more calls than B without the doc reads (~32% with them), about twice the retries
- B clearly cheaper on text-shaped questions (Q1, Q3, Q4, Q6, Q9)
- A cheaper only on Q10 (10 vs 18): ast-grep returns the full method body in `--json` `.text`
- Q2 and Q8 equal: both sides end up reading bodies

### Coverage gaps (silent misses)

| # | A missed | B missed |
| --- | ---------- | ---------- |
| 2 | the service D method (class is not `*Handler` / `*Function`) | the service B call chain |
| 4 | `new HttpClient($$$)` does not match `new HttpClient { }`; found only via rg cross-check | nothing |
| 6 | 2 `logger?.LogInformation` calls in one extension class: `$X.LogX($$$)` does not match `?.`; "30 vs 32" accepted as "close" | nothing |
| 8 | `$X.QueryAsync($$$)` returned 0, generic calls need `<$$$T>`; caught by sanity check | nothing |
| 10 | one interface member (no `public` modifier), caught by rg | nothing |

- Verified by me: Q6, service A has 6 log calls, not 4
- Both blind to indirect forms (`var m = $"..."; Log(m)`), non-`.cs` files, SQL text in another project (Q8 scope)

## 7. Round 3: A side with helper, jq and pitfalls file

- Questions: Q2, Q3, Q5, Q7, Q8, Q9, Q10 (the ones where A had retries in round 2)
- Added: `sg.ps1` (prints `file:line: text`, filters bin/obj/tests), `csharp_pitfalls.md`, jq

| # | Calls run 1 | Calls run 2 | Calls B | Retries run 1 | Retries run 2 | Retry causes run 2 |
| --- | ------------: | ------------: | --------: | --------------: | --------------: | -------------------- |
| 2 | 20 | 24 | 19 | 0 | 3 | pattern shapes `class $C : $$$B`, `CancellationToken $N` matched nothing; 20 KB rg spill |
| 3 | 11 | 8 | 4 | 1 | 0 | |
| 5 | 10 | 12 | 7 | 1 | 0 | |
| 7 | 11 | 8 | 6 | 3 | 1 | `$A.SetTag` matched nothing (all calls use `?.`), pitfalls read only after the miss |
| 8 | 14 | 11 | 14 | 3 | 2 | invented a `-Kind` parameter on `sg.ps1`; generic-call pattern skipped |
| 9 | 12 | 7 | 4 | ~5 | 0 | |
| 10 | 10 | 31 | 18 | 1 | 3 | terminal swallowed output, `--debug-query --stdin` dump; code changed, not comparable |
| **Sum** | **88** | **101** | **72** | **~14** | **9** | |
| **Excl. Q10** | **78** | **70** | **54** | **~13** | **6** | |

- Excluding Q10: ~10% fewer calls than run 1, retries more than halved, B still ~25% cheaper
- `sg.ps1` used in 5 of 7 runs, jq in 4, pitfalls file read in all
- Retries that the tooling removed: missing jq, 0-based lines, bin/obj/tests filtering, foreign output; new retries: pattern-shape misses and helper misuse
- Q2 now also finds the service D method (7 awaits, none forwarded) and keeps the service B chain; the improvement comes from better rule scoping, not from the helper
- Pitfalls help only if read before the first query (Q7) and applied (Q8 listed generic calls and still used the non-generic pattern)
- New pitfall: record primary-constructor parameters are not matched by the nullable-parameter rule (Q10)

## 8. Round 4: neutral prompt, current instructions only

- Prompt = question + scope + report format; no tool mentioned; agents decide themselves whether to read the instruction / skill files

| # | Calls | Retries | Instruction read | Skill / pitfalls read | Tools used | Calls A (run 1 / 2) | Calls B (run 1) |
| --- | ------: | --------: | :---: | :---: | ------------ | --------------------: | ----------------: |
| 1 | 7 | 0 | no | no | grep_search, read_file | 9 | 4 |
| 2 | 38 | 1 | yes | no | ast-grep (inline rules), jq, rg, read_file | 20 / 24 | 19 |
| 3 | 6 | 0 | yes | yes | ast-grep, rg, jq, read_file | 11 / 8 | 4 |
| 4 | 2 | 0 | no | no | rg | 7 | 4 |
| 5 | 2 | 0 | no | no | rg | 10 / 12 | 7 |
| 6 | 11 | 2 | yes | yes | ast-grep, rg, PowerShell JSON | 7 | 4 |
| 7 | 7 | 0 | no | no | rg, read_file | 11 / 8 | 6 |
| 8 | 12 | 0 | no | no | grep_search, read_file | 14 / 11 | 14 |
| 9 | 2 | 0 | no | no | rg | 12 / 7 | 4 |
| 10 | 23 | 0 | yes | no | rg, grep_search, read_file | 10 / 31 | 18 |
| **Sum** | **110** | **3** | 4 of 10 | 2 of 10 | | 111 / 101 (7 Qs) | 84 |

- 49 calls for the 8 questions other than Q2 and Q10
- `sg.ps1` never used; ast-grep (3 of 10 runs) always called directly

| # | Same real findings as before? | Note |
| --- | ------------------------------- | ------ |
| 1 | yes | 0 TP, same 8 catch blocks |
| 2 | yes, most complete so far | service D method and service B chain; 78 TP / 26 FP?; 60 awaits outside handler files not classified; no `rg -c await` reconciliation |
| 3 | yes | baseline reconciled exactly (rg 24 vs ast-grep 23, `Func<>` parameter) |
| 4 | yes | same 8 sites; agent searched initializer and target-typed forms itself; labels from matched line only |
| 5 | yes | same sites; classification from `rg` lines only, 0 files read |
| 6 | yes | baseline rg 49 = ast-grep 49 (service A 6 correct), no repeat of the `?.` miss |
| 7 | partly | 33 calls in the 3 services plus 44 shared-library helper calls reported separately; scope reading differs; arithmetic slip again |
| 8 | yes | 0 unsafe, 7 fixed-fragment; extra hardening note: a public table-name parameter formatted into SQL; baseline estimated by hand |
| 9 | yes | 0 hits; control search (`async Task` in 106 files) shows the scope was not empty |
| 10 | not comparable | 16 members with nullable parameter (earlier 12 / 28), 0 real findings |

What it shows:

- Tool choice follows question shape without steering:
  - text-shaped questions (Q4, Q5, Q9) went to `rg` alone, 2 calls each, same findings as the earlier 7-12 call runs
  - structure-shaped questions (Q2, Q3, Q6) went to ast-grep, after reading the instruction file
  - Q1 and Q8 used only `grep_search` + `read_file`, also with the same result
- The instruction file was read in 4 of 10 runs; the other 6 never opened it and still got equivalent answers; no agent that skipped it used ast-grep
- Where the instruction and pitfalls were read (Q3, Q6) the exact-baseline rule was followed; Q6 matched exactly where round 2 missed 2 `?.` calls (one run, cause not proven)
- Q10 read the instruction but still chose `rg` + 18 `read_file` instead of ast-grep JSON bodies: the question where ast-grep was strongest was not routed to it
- Agents without the instruction gave "0" claims with a different sanity check (control search, hand estimate) or none

## 9. Analysis

### Effort

| Metric | Round 1 (no `rg`) | Round 2 (with `rg`) | Round 3 (helper) | Round 4 (neutral) |
| -------- | ------------------: | --------------------: | -----------------: | ------------------: |
| ast-grep side calls | 90 | 111 | 101 (7 Qs) | 110 (agents' own choice) |
| baseline calls | 133 | 84 | 72 (7 Qs) | - |
| ast-grep retries | 21 | ~14 | 9 | 3 |
| baseline retries | 19 | ~7 | - | - |

- With only `grep_search`-style tools ast-grep saved calls and reads; with `rg` available the baseline wins on text-shaped questions
- Helper and jq reduce friction but the extra doc reads (instruction, skill, pitfalls, helper source) cost about what they save

### Quality

- Same real findings on 8 of 10 questions in every round
- ast-grep better: Q3 (return type + `throw` in body, 1 hit instead of 5), Q9 (strong evidence for 0), Q10 (bodies in JSON, round 2)
- `rg` / reading better: Q1 (cheaper, no extra FP), Q4, Q5, Q6 (round 2), Q7, Q2 on service D in round 2
- Q2 recall depends on rule scoping (delegates, class names), not on the tool; the union of both sides was the most complete answer in rounds 1 and 2
- ast-grep false negatives are silent and shape-dependent (see appendix); each was caught only by an `rg` cross-check

### Where ast-grep wins and loses

| Question shape | Better tool | Why |
| ---------------- | ------------- | ----- |
| names, literals, config keys, single-line calls | `rg` | same hits, 2 calls |
| return type + body content (`Task<Result<>>` with `throw`) | ast-grep | scope by node, removes ctor guards and rethrows |
| multi-line calls, argument content (`$"..."` in log call) | ast-grep, with exact `rg -c` baseline | line breaks irrelevant |
| method body retrieval for manual guard review | ast-grep (`--json` `.text`) | saves file reads |
| "0 results" proof | ast-grep rule + sanity pattern + exact baseline | needs exact reconciliation |
| paths outside the workspace roots | `rg` or ast-grep by path | `grep_search` / `file_search` cannot see them |
| type questions (token overloads, receiver is `ILogger`) | neither, LSP / usages | no type info in AST or text |
| "no guard on parameter X", data flow | neither, read the bodies | not expressible |

### Tool gotchas observed

| Tool | Gotcha | Seen in |
| ------ | -------- | --------- |
| ast-grep | `?.` is a different node than `.` | Q6, Q7 |
| ast-grep | `new X($$$)` does not match `new X { }` | Q4 |
| ast-grep | generic invocations need `<$$$T>` | Q8 |
| ast-grep | `$X[$Y]` has no receiver type | Q5 |
| ast-grep | no type info | Q2, Q9 |
| ast-grep | `scan` has no exclude flag (bin/obj/tests) | Q2, Q3, Q9 |
| ast-grep | `--json` lines 0-based | Q3, Q5, Q7 |
| ast-grep | multi-line YAML breaks in PowerShell one-liners, exit code 1 = no match | several |
| ast-grep | syntactic only: `ExceptionDispatchInfo.Throw()` is not a `throw` | Q1 |
| `rg` | no scope (method/class), `\n` needs `-U`, lookahead needs `--pcre2` | Q2, Q3, Q8, Q10 |
| `rg` | output > 20 KB spills to a file, the middle is truncated | Q2, Q7 |
| `rg` | not on PATH in fresh terminals after winget install | Q9 |
| `grep_search` | workspace-bound, ignores gitignored files, truncates results, empty result for absolute `includePattern` | Q2, Q5, Q7 |
| all | parallel agents share one terminal and get each other's output; single agents also lost output once | Q1, Q8, Q9, Q10 |

## 10. Assessment

- ast-grep does not pay for itself on this code base: results equal, effort higher, plus the silent-miss risk that needs a second tool anyway
- The instruction file does not improve answers; it only routes agents to ast-grep. Agents without it pick `rg` / `grep_search` + reading and get the same results
- The one thing in the instruction file that measurably helped is the exact-baseline rule (Q6), which is a general search hygiene rule, not an ast-grep one
- Telling agents to assume `rg` and `jq` are installed made them use them even when missing; optional tools should be documented as optional, not mandated
- Not tested: larger result sets (hundreds of hits), CI usage with stored rules, ast-grep rewriting, other languages; ast-grep may still pay off there

## 11. Decision and what changed

- Removed: `.github/instructions/search.instructions.md`, the `ast-grep` skill (`SKILL.md`, `scripts/sg.ps1`, `references/`), `docs/ast-grep-eval-1.md`, `docs/search-eval.md`
- Added: `.github/instructions/ai-tooling.instructions.md`, a short list of optional CLI tools (`rg`, `jq`, `ast-grep`) that help agents when installed; it tells agents to check availability and not to assume
- Kept: the `ast-grep` binary, `rg` and `jq` installed locally; the `outline` skill (wraps `ast-grep outline`, not part of this evaluation)

## Appendix A: C# pattern pitfalls (verified with ast-grep 0.51)

| You want | Pattern that matches | Pattern that silently misses |
| ---------- | ---------------------- | ------------------------------ |
| call on a possibly null receiver | both `$X.Foo($$$)` and `$X?.Foo($$$)` | one of them |
| object creation | `new T($$$)` (also `new T(a) { }`) plus `new T { $$$ }` plus `new()` | `new T($$$)` alone misses `new T { Timeout = t }` and `T x = new();` |
| generic method call | `$X.Foo<$$$T>($$$)` plus `$X.Foo($$$)`, or `kind: invocation_expression` with a regex on `function` | `$X.Foo($$$)` misses `db.Foo<Row>(q)` |
| indexer read `cfg["k"]` | `$X[$K]` then filter by receiver text | matches every array / dictionary access (36-40 hits for 13 real reads) |
| qualified name | bare and fully-qualified form | `Foo.Bar($$$)` misses `Ns.Foo.Bar(...)` |

- Node kinds: `catch_clause`, `throw_statement`, `throw_expression` (`a ?? throw x`), `invocation_expression`, `member_access_expression`, `await_expression`, `method_declaration`, `constructor_declaration`, `interpolated_string_expression`, `binary_expression`
- `has` on `binary_expression` with `stopBy: end` also matches nested `??` and `is not null`
- Interface and abstract members have no `public` modifier; record primary-constructor parameters are not matched by constructor-parameter rules
- Do not scope by method name alone (`Handle*`): delegates and helpers in classes not named `*Handler` are missed
- Cannot express: types, data flow, "parameter never guarded", constant values (resolve with `rg` in the declaring class, also in shared libraries)
- Unsure about a kind: `--debug-query=ast` on a snippet starting with `class A{ ... }`

## Appendix B: helper script (removed)

- `sg.ps1` wrapped `ast-grep run` / `scan` with `--json=compact`, printed `file:line: text` (1-based, whitespace collapsed) and a `-- N matches in M files` footer, and filtered `bin`, `obj`, `_generated`, `node_modules` and test folders
- Parameters: `-Pattern | -RuleFile | -InlineRules`, `-Path`, `-Lang` (default csharp), `-Capture`, `-IncludeTests`, `-MaxText`
- Never chosen by agents in the neutral round; one agent invented a `-Kind` parameter in round 3
