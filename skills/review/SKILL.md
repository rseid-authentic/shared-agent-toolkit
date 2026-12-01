---
allowed-tools: Bash(git:*), Agent
description: PR review - auto-scales from single-pass to multi-agent based on PR size. Use when the user says "review my code", "check my changes", "review this PR", or "look at the diff".
argument-hint: [optional: focus area, branch name, or PR number]
---

# PR Review

Review my changes. Depth scales with PR size. **The review is read-only and ends at the verdict.** Fixes are a separate request (see Post-Review).

## Step 0: Resolve the target

Determine which repo we're in:
- `~/Documents/code/work/authentic-agents` → **Backend** (Python/Quart)
- `~/Documents/code/work/stable-authentic-frontend-v3` → **Frontend** (Next.js/React)

$ARGUMENTS

Resolve exactly what is under review, once, and carry it into every command and every agent prompt as literal values:

- **PR number:** `gh pr view <n> --json author,baseRefName,headRefName,headRefOid`. `git fetch origin <base> <head>`. `BASE=origin/<baseRefName>`, `HEAD_REF=origin/<headRefName>`. The base is often not main.
- **Branch name:** `git fetch origin <branch>`. `HEAD_REF=origin/<branch>`, `BASE=origin/main` unless the branch has a PR that says otherwise.
- **No argument:** `HEAD_REF=HEAD`, `BASE=origin/main`, author is `rseid-authentic`.

Never check out the branch to review it. The local checkout can be on a different branch, so `HEAD:`, a bare `cat`, or `origin/main...HEAD` can read the wrong code. Every source read is `git show $HEAD_REF:<path>`; the diff is `git diff $BASE...$HEAD_REF`. If a checkout is unavoidable, `git worktree add`.

**Fix diff:** when handed a pre-fix SHA and **Preserved cases** (a fix round), do all three at any size:
- Run those cases at both SHAs. A changed output that no reviewer's words asked for is a Must Fix, whatever the fixer's commit says.
- List every expected value the diff changes or loosens in a test that already exists at the pre-fix SHA (`git diff <pre-fix> $HEAD_REF -- <test paths>`). Each is a preserved output that changed, so it's a Must Fix unless the commit body quotes a reviewer's words naming that input. On FE #1065 a fixer changed "Status: Live" to "Status: 2 selected" in existing tests, called it intentional, and hid two regressions.
- Launch a fresh Opus agent alongside your own pass, with this prompt: "For each changed branch in `<pre-fix>..<head>`, find a realistic healthy input that reaches it. Run it at both SHAs in separate worktrees (`git worktree add`), and report a table: branch, input, base output, head output, intended / regression / unclear. Execute rather than trace, and mark anything you only traced." Frontend probes go through the spark-playwright wrapper. Check each of its rows before it becomes a finding. On FE #1065 it found all 3 regressions where `/review` found 1, but it graded one "unclear" and claimed a test gap that didn't exist.

Gather: `git log $BASE..$HEAD_REF --oneline` and `git diff $BASE...$HEAD_REF --stat`. Before the verdict, re-read `headRefOid`; if the head moved during the review, say so in the output.

### Mode: Own vs Teammate

- **Own PR** (author is `rseid-authentic`) → full review. Enforce CLAUDE.md + `.claude/rules/`, flag AI bloat. Agent 3 runs at Large, and at Medium above ~300 non-test lines; at Small the head covers rules and bloat.
- **Teammate PR** (anyone else) → no rules or bloat findings, no Agent 3. Still read CLAUDE.md and `.claude/rules/` for architectural context. Focus on what BREAKS: bugs, security, logic errors, broken contracts. The bar: would you DM a coworker about this?

State the mode in one line before proceeding.

## Step 1: Size & Route

Size by **non-test lines changed**, from `git diff $BASE...$HEAD_REF --numstat`: sum additions + deletions over every path that isn't a test (`tests/`, `*.spec.*`, `*.test.*`, `__tests__/`, `__fixtures__/`, `__mocks__/`). Test files are still reviewed; they just don't count toward the tier. State both numbers.

| Size | Threshold | Approach |
|------|-----------|----------|
| **Small** | < 150 non-test lines, any file count | Single-pass by the head, no agents |
| **Medium** | 150-500 non-test lines | Agents 1 and 4, plus 2 and 3 only when triggered (below), + validation |
| **Large** | > 500 non-test lines OR > 15 non-test files | All agents (3 in own-PR mode), + validation |

**Override:** If the diff touches auth, permissions, payments, or data model files, always use Medium or Large, and Agent 2 runs.

Sizing counted files and total lines until 2026-09-30, which sent a 7-file, ~90-product-line fix diff (run 57) to 8 agents for no findings. The 150 line matches flux-main's `review-pr` Low/Medium cut; it's untested here.

Session-unique temp files, so parallel sessions don't collide: `DIFF_FILE=$(mktemp /tmp/review-diff.XXXXXX)`, `MAP_FILE=$(mktemp /tmp/review-map.XXXXXX)`, `EDGE_FILE=$(mktemp /tmp/review-edge.XXXXXX)`. The `X`s must end the template (BSD `mktemp`). Write the diff to `$DIFF_FILE`.

State the tier in one line, then proceed.

## Step 2: Surface map

Breadth before depth. Past misses were rarely "looked and got it wrong"; they were "never looked there": a second call path, a deleted guard, a field the other repo still sends, a concurrent worker. The map is the list of places to look.

**Small:** build it yourself into `$MAP_FILE`. **Medium/Large:** there is no separate map stage. Each review agent builds the map from the diff as the first thing it does and writes it to `{MAP_FILE}.agentN` (a shared builder finished after the reviewers had started on every run and they rebuilt it anyway).

Five sections. Every entry gets a stable ID (`A1`, `B3`, ...) and starts `[open]`. Write `none` under an empty section.

- **A. Changed symbols.** Every function, method, class, route, component, hook, or exported constant the diff adds, modifies, or deletes. `rg` its name across the repo; list every caller or importer, including ones the diff did not touch, one line per caller.
- **B. Removed or replaced lines.** Every deleted or rewritten line that did something: a check, guard, default, `await`, lock, type, filter, log, permission, retry. Where is that behavior re-established now (file:line), or `gone`. `gone` is an entry to judge, not a finding yet.
- **C. Contract fields.** Every changed request parameter, response field, enum value, allowlist entry, env var, or config key. `rg` the paired repo (backend PR → `~/Documents/code/work/stable-authentic-frontend-v3`, frontend PR → `~/Documents/code/work/authentic-agents`); list every emitter and consumer with file:line, or `none`.
- **D. Shared state.** Every Firestore collection or document path, global, cache, queue, scheduled job, file path, or external service the diff reads or writes: every other reader or writer, especially handlers and workers that run concurrently. For each state marker, flag, lock, claim, or status field: every writer, and what each terminal path (success, failure, exception, early return) leaves it set to, or `never cleared`.
- **E. Tests and checks.** Test files changed or added, and which CI job runs them. If there is a PR: `gh pr checks <n>`, raw output. If not: `no PR, checks not run`. A local test run is never recorded here.

```
A1  symbol_name  file:line  → callers: a.py:12, b.py:88  [open]
B1  deleted `if not user.is_admin` at auth.py:40  → re-established: none found (gone)  [open]
```

## Small: Single-Pass Review

Read the full diff, then walk `$MAP_FILE` entry by entry. For every entry either write a finding or mark it `checked: <one line why it is fine>`. Do not go deep on any entry until every entry has been visited once. A finding with no map entry is allowed; add the entry first. **Own-PR mode:** read CLAUDE.md and `.claude/rules/` first. **Teammate mode:** only what breaks.

**Verify against source files, not just the diff.** Before flagging missing imports or undefined names, `git show $HEAD_REF:<file>`.

**Must catch:** Bugs that WILL crash or produce wrong results. Security issues (auth bypass, injection, exposed secrets). Breaking API contract changes. Cross-repo contract breaks: every changed request parameter, response field, allowlist value, or enum, `rg` the paired repo for consumers and emitters. A value the other repo still sends or reads is a finding.

**Should catch (own-PR only):** Rule violations (quote the rule). AI bloat (single-use helpers, over-engineering). Pattern deviations from sibling code.

**Backend:** Missing `await`, `data['key']` vs `data.get('key')`, manual `request.get_json()` vs `@validate_request`, extra `verify_id_token`, `logging.getLogger` vs `app.utils.logger` (`get_blueprint_logger`).

**Frontend:** Hardcoded colors vs sass-variables, missing shared components, `any` types, API calls not using `API`/`LBA_API` instances, missing loading/error states. Permission gates in the UI are UX only: verify the paired backend still enforces the sensitive operation. Client scoping: route params, `currentClient`, query keys, payloads, cache invalidation. Server state outside TanStack React Query, wrong `enabled` conditions, unstable query keys, missing invalidation. Diffs to Next.js, PostCSS, Tailwind, or Webpack config get inspected for encoded or executable content before any build (frontend CLAUDE.md rule).

**Skip:** Style preferences, lintable issues, hypothetical edge cases, pre-existing issues, generic advice.

**Boundary Trace:** When changed code crosses a real boundary (SDK, IPC, API/gateway/proxy, auth, serializer, DB adapter, model/provider adapter, or mocked integration) follow one production path through it. Verify what is actually emitted and what the receiver actually sees. Do not stop at the local helper, typecheck, or mocked unit test.

## Medium/Large: Multi-Agent Review

**Methodology before evidence.** First read CLAUDE.md and `.claude/rules/` and build the review checklist. Then write a 2-3 sentence intent summary from commits + stat. Only then write the diff to `$DIFF_FILE`. Agents that see the diff before the checklist skip the checklist.

Launch in parallel:
- **Large:** Agents 1, 2 and 4; Agent 3 in own-PR mode.
- **Medium:** Agents 1 and 4 always. Agent 2 only when the diff touches auth, permissions, a request/response contract, an enum or field the paired repo reads, or the Override list. Agent 3 only in own-PR mode above ~300 non-test lines. Name which ran and why in the Coverage line.

Every agent prompt carries `$BASE`, `$HEAD_REF`, `$DIFF_FILE`, its own map and findings paths, the PR intent, the repo, and these three rules verbatim:

> **Map rule (every agent, Agent 4 included).** Before judging anything, build the surface map (sections A-E, stable IDs, one line per entry, `[open]`) from the diff and write it to `{MAP_FILE}.agentN` with the Write tool. Then walk every entry: replace `[open]` with `[finding: F<n>]` or `[checked: <one line why>]`. Do not go deep on any entry until every entry has been visited once. If you find a surface the map missed, add the entry, then judge it.
>
> **Delivery rule.** Write findings to `{MAP_FILE}.findings.agentN` with the Write tool: one block per finding, numbered F1, F2, ..., each with file, line, what is wrong, what happens at runtime, confidence, estimated severity, and how you verified it (executed / traced in source / read the diff). **Your final reply is the two file paths plus a one-line-per-finding index and nothing else.** Subagent final replies are hard-capped at about 4,000 characters and cut silently past that; the files are the record.
>
> **Boundary Trace.** When changed code crosses a real boundary (SDK, IPC, API/gateway/proxy, auth, serializer, DB adapter, model/provider adapter, or mocked integration) follow one production path through it. Verify what is actually emitted and what the receiver actually sees. Do not stop at the local helper, typecheck, or mocked unit test.

Own-PR mode adds: "First read CLAUDE.md and `.claude/rules/`. Build your checklist of what to look for. THEN read the diff."

### Agent 1: Bug Detection

> Bug detector reviewing the PR diff at `{DIFF_FILE}`. PR intent: {summary}. Repo: {backend or frontend}. Base `{BASE}`, head `{HEAD_REF}`.
>
> **Verify against source files:** `git show {HEAD_REF}:<path>` before flagging missing imports or methods.
>
> Flag: crashes, wrong results, logic errors (wrong variable, inverted condition, off-by-one), missing await, null access that WILL crash. Backend: `data['key']` vs `data.get('key')` on Firestore docs, extra `verify_id_token`, missing `await`. Frontend: stale or duplicated state, duplicate side effects, server state outside TanStack React Query, wrong `enabled` conditions, unstable query keys, missing invalidation, unsafe mutation retries.
>
> Skip: style, unchanged code, lintable issues.
>
> Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence; a separate validation step does that. It is better to surface a finding that gets filtered out than to drop a real bug.

### Agent 2: Security & Logic

> Security reviewer examining the PR diff at `{DIFF_FILE}`. PR intent: {summary}. Repo: {backend or frontend}. Base `{BASE}`, head `{HEAD_REF}`.
>
> **Verify against source files:** `git show {HEAD_REF}:<path>`.
>
> Flag: auth bypass, injection, exposed secrets, data integrity issues, race conditions that WILL manifest, breaking API contract changes.
>
> Cross-repo: for every changed request parameter, response field, allowlist value, or enum, `rg` the paired repo (backend PR → `~/Documents/code/work/stable-authentic-frontend-v3`, frontend PR → `~/Documents/code/work/authentic-agents`) for consumers and emitters. A value the other repo still sends or reads is a finding. Adding optional response fields is fine.
>
> Backend: `g.user` for identity vs `get_current_user_from_token()` for permissions. Manual `request.get_json()` vs `@validate_request`. Frontend: sensitive data in localStorage, API keys in frontend code, unsanitized dangerouslySetInnerHTML, unsafe redirects. A UI permission gate is not enforcement; confirm the backend route still checks it. Client-scoping mistakes in route params, `currentClient`, query keys, payloads, or cache invalidation.
>
> Skip: generic advice, pre-existing issues, hypothetical attacks, out-of-scope features.

### Agent 3: Bloat, Patterns & Rules (own-PR mode only)

> Checking the PR diff at `{DIFF_FILE}` for AI bloat, pattern violations, and rule violations. PR intent: {summary}. Repo: {backend or frontend}. Base `{BASE}`, head `{HEAD_REF}`.
>
> Read CLAUDE.md and `.claude/rules/`. Flag CLEAR violations in added/modified code. Quote the rule.
>
> Bloat: single-use helpers, over-engineered abstractions, long docstrings, "Step 1/2" comments, duplicate code, framework reimplementation, wrappers, over-defensive error handling. Backend: `logging.getLogger` vs `app.utils.logger`, manual `request.get_json()`. Frontend: badge colors not using `$badge-*` variables, duplicated SCSS blocks.
>
> **Sibling Test:** compare new code to existing code in the same file. Flag deviations. **Test Coverage Sibling Test:** if sibling routes/functions all have tests and this one doesn't, flag it.

### Agent 4: Edge Case Testing (always runs with the other agents)

Across past runs this has been the highest-yield agent, and the two silent data-corruption bugs the suite missed came from it. It runs whenever agents run; there is no trigger.

> Edge-case tester for this PR. PR intent: {summary}. Repo: {backend or frontend}. Base `{BASE}`, head `{HEAD_REF}`.
>
> **Your job is to BREAK the code, not read it.** You are adversarial.
>
> 1. Identify every function in the diff that maps an input to an output and can be called from a script: parsers, validators, normalizers, matchers, resolvers, reconcilers.
> 2. For each, write a short Python/JS script that throws adversarial inputs at it: empty/null/whitespace; inputs that almost match but shouldn't; inputs that shouldn't match but might; boundary values; duplicates and ambiguous matches; for every section-D state marker, drive it through each terminal path and print what the gate returns after each.
> 3. `git show {HEAD_REF}:<path>` for the source; write the script to `{EDGE_FILE}` and run it against the code at `{HEAD_REF}` (a worktree if imports need it).
> 4. Report only confirmed failures: file, function, input, expected result, actual result, and the exact command that reproduces it.

### Waiting for agents

After launching agents, **end your turn**. Each agent's completion arrives as a message that wakes you. Do not `ls` the output files, run `sleep`, call `ListAgents`, or print "waiting" turns: one run burned 115 tool calls and a session's token budget polling for a sweep file. If an agent has been silent for more than 15 minutes, send it one message asking for its file path, then end the turn again.

### Reading the results

Read every `{MAP_FILE}.agentN` and `{MAP_FILE}.findings.agentN` off disk. Coverage is counted on IDs, not brackets:

```bash
for f in {MAP_FILE}.agent[0-9]; do echo "$f: $(grep -cE '^\s*[-*|]?\s*\**[A-E][0-9]+\b' "$f") entries, $(grep -c '\[open\]' "$f") open"; done
```

A missing file, a file with 0 entries, or a findings file whose index does not match its reply is an agent that did not finish. Name it in the Coverage line as incomplete. Never count it as zero findings or zero open.

### Gap Sweep

Runs on every Medium/Large review, including when no entry is `open`: the sweep's record is adding or killing a finding on every run, mostly from entries `checked` with a thin reason, and two heads have skipped it on "0 open" and been caught by the hook. Union the agents' maps. Any entry still `open` in every file that has it, or `checked` with no reason or a one-word reason, is a gap. **Small:** examine each gap yourself now. **Medium/Large:** one fresh `model: "sonnet"` agent gets the merged map, the findings file paths, `$BASE`/`$HEAD_REF`, the delivery rule, and:

> These entries were mapped but never judged, or were waved through without a reason. Examine each one against the full source (`git show {HEAD_REF}:<file>`). For B entries (`gone`) ask what breaks now that the line is gone. For A callers ask whether the caller still gets what it expects. For D ask what happens if two of these run at once, and, for each state marker, which terminal paths leave it set and whether any reader treats the leftover value as meaningful. Write a finding for anything real, with file, line, and the runtime consequence. Mark the rest `checked` with a reason. You may add findings; you may not drop any.

The sweep runs in parallel with validation. Its findings do not skip validation. Merge them against the existing findings first (below). If one or two new findings remain and validators already ran on the reviewers' findings, you may confirm them yourself with the validator prompt: full source via `git show`, execution in a worktree where the claim can run, and evidence and reachability rated the same way. A separate validator after the sweep added one more wait to every run. You may keep or upgrade a sweep finding this way; you may not drop or downgrade one. If you think a sweep finding is wrong, that is a validator's call: on run 15 the head, validating by its own source reads, nearly dismissed a true finding. Three or more new findings, any you would drop or downgrade, or any sweep finding on a run where no validator has launched yet, get their own validator.

### Validation

Every finding is validated, including Agent 3's and Agent 4's. An executed counterexample proves the helper's behavior, not that the application reaches it; a second execution has corrected the first before.

**Merge duplicates before assigning validators.** Agents often report the same failure separately. Merge findings only when they make the same claim: same mechanism, same code path, same origin (introduced by this PR, or pre-existing), and same consequence. Match on the claim, not the wording. One claim reported at two sites becomes one finding listing both. The merged finding keeps every source ID and every distinct caller, repro, and piece of evidence, so the validator sees all of it. Findings that share a mechanism and path but differ on origin or consequence stay separate: "joins a pre-existing race" and "adds an unrecoverable outcome to it" are two verdicts. Send them to the same validator so the source is read once. Count validators on the merged set. Run 16 went from ~17 validators to 9 this way; run 17 spent 3 on 26 raw findings that were ~13.

One `model: "sonnet"` validator per ~5 merged findings, grouped by file, related findings together, in parallel. The validator returns one verdict per finding it was given. Each gets the findings file path and its assigned IDs so it reads the original text, not a paraphrase, plus `$BASE`/`$HEAD_REF` and the delivery rule (write to `{MAP_FILE}.valN`, reply with the path and a one-line-per-finding index):

> Validate these code review findings. Be skeptical: the reviewer may have hallucinated.
>
> Read the FULL source file with `git show {HEAD_REF}:{file}`. Trace the code path. **Reproducing beats reasoning:** if the claim can be executed, run it in a worktree at `{HEAD_REF}` and quote the output.
>
> For each finding answer explicitly: Could I be misreading the code? Is this a real issue or a style preference? Which actual caller, supported input, persisted state, or interleaving reaches it? What is the concrete consequence? Is it pre-existing, handled elsewhere, or unreachable? Did this PR introduce, expose, or worsen it? Cheapness of the fix is not evidence that it needs fixing.
>
> Rate evidence: HIGH (proven with a concrete scenario or execution), MEDIUM (plausible, could not confirm; say exactly what evidence is missing), LOW (likely false positive). Rate reachability separately: supported path / conditional on named configuration / unverified. Rate impact separately: what a user or the data actually gets wrong if this ships (a wrong value, a misleading statement on screen, a crash, a security or contract break), or `none` (a test, comment or style gap on code that works).

Evidence and impact are rated separately, and the tier needs both:
- **Must fix:** HIGH evidence **and** user or data impact: wrong data, a wrong or misleading statement on screen, a crash, a security or contract break.
- **Should fix:** HIGH evidence with no user or data impact (a missing test on working code, a stale comment, a weak spec), or MEDIUM evidence with impact. State the missing evidence or the missing impact in the line.
- **Dropped:** LOW evidence, or MEDIUM evidence with no user or data impact. Name each in one line under the verdict so the reason is visible.
Unverified reachability is stated, never silently promoted or cleared. Until 2026-09-30 HIGH evidence alone meant Must fix, which put a missing assertion on working code (run 56, the Retry-toast spec) in the same tier as a misleading label on a decision screen.

**A finding changes behavior only after its input is shown to exist.** Before a finding's fix goes into the Fix brief as a code change, someone has executed the failing input and named where that input comes from: a real caller, a file a normal Excel/Sheets save produces, a persisted state the app writes. A validator's "plausible" or "unverified" reachability does not count. Such a finding goes in the brief as **Confirm first**: the fixer builds the input from a real source, and if it can't, the finding is dropped with no code change. Every fix that changes a rule the normal path also runs (a parser, a column rule, a guard) carries a test of the normal path next to the edge case. OPT-44 (09-23) shipped two regressions this way: a hand-edited-CSV finding promoted on "plausible" rewrote the reason-column rule and broke every ordinary re-upload from round 2 on, and a lost-job guard reused the completion path's ref.

## Output

---

**PR REVIEW**

**Target:** {repo} {PR/branch}, head `{headRefOid short}` vs base `{baseRefName}`
**Commits:** {count}
**Files changed:** {count}
**Depth:** {Small/Medium/Large}
**Coverage:** {per agent: N of M entries judged}. Incomplete: {agent names, or none}.
**Checks:** {raw `gh pr checks` summary, or "no PR, checks not run"}. Never cite a local test run here; "green" means CI.

**Summary:** {2-3 sentences}

## Must Fix
[HIGH evidence and user or data impact, with reachability stated]

## Should Fix
[HIGH evidence without user or data impact, or MEDIUM evidence with it; each line says which is missing]

## Rule Violations & AI Bloat
[own-PR only, validated]

## Fix brief
[Never omit. When Must Fix, Should Fix, and Rule Violations & AI Bloat are all empty, the line directly under this heading is exactly `None: nothing to fix` and nothing else follows; the stop hook reads that line to know no validator was needed. Otherwise it is written so a fresh session or a teammate can fix from it alone: every reference is `file:line` at `{headRefOid short}`, never "finding 3".]

Group findings by the failure behind them, not one entry per finding. Several findings are one group when they trace to one missing invariant: no stable identity, no unique key, no ordering or transaction boundary, the same wrong assumption at several sites. A finding with no siblings is its own group.

### {the failure in one sentence}
- **Findings:** {which Must/Should Fix items this covers, by short name}
- **Invariant to restore:** {what must be true everywhere after the fix}
- **Sites:** `git grep -n '<pattern>' $HEAD_REF` run during the review, then every hit listed as `file:line` with broken / fine. Include sibling handlers and other representations of the same value, not just the flagged line. The fixer re-runs the pattern; the list is the floor.
- **Every value:** {only when the fix prescribes copy or behavior keyed on a field (a status, a reason code, an enum, a mode): every value that field can take, read from the code that emits it (`file:line`), and what the fix does for each. A rule drawn from the one traced example is a guess about the others. MGO-05 3e put "ROAS not checked" on all five unavailable reasons from one example; two of them return before any rule runs.}
- **Test that fails first:** {the test to write before touching code, and what it asserts. It must fail at `{headRefOid short}` for the reported reason. With an **Every value** list, one case per distinct outcome in it, not only the traced example.}
- **Preserved cases:** {the inputs the fix must not change, each with where it comes from: the healthy inputs next to the reported one, one per **Every value** outcome the fix doesn't target, each new raise, flag or return followed to its route or worker, and the save-then-reload or concurrent case when the fix touches stored state or ordering. When the fix touches UI state that outlives one action (a filter, a selection, a default), list the sequences too: use the control, including a change that cancels itself out, then switch scope, refresh, or remount. On FE #1065 three fixes to one filter default each broke a sequence like that, and no case listed one. The fixer runs them at the pre-fix SHA and freezes their outputs before editing. 28 review fixes from 09-09 to 10-07 broke something; none of them had this list. f5415a89's `TestStoppedParity` is the shape.}
- **Confirm first:** {only for findings whose input hasn't been executed from a real source: how to build it, and "drop if it can't be built"}
- **Structural or local:** {local: fix each site. Structural: name the one change (the choke point, the corrected model) and the fixer implements that instead of patching each site. If that is too big for this PR, say so; the fixer stops and asks.}

Rule violations and bloat go in one final **Standalone** group: `file:line` and the change, no sweep.

**Rules for the fixer:**
- Record the pre-fix SHA. Run the **Preserved cases** there and freeze their outputs before the first edit.
- Write the failing test first and watch it fail at the pre-fix SHA for the reported reason. A test that passes there tests nothing.
- The brief's prescription is a hypothesis, not a spec. If it turns a preserved case that was healthy (no flag, no error, no unavailable reason) into an unhealthy one, stop, unless a reviewer's own words name that input; quote them in the commit body. A plan's or handoff's paraphrase doesn't count. Five of the 28 shipped tests that asserted the prescribed, wrong output.
- An expected value in a test that already exists at the pre-fix SHA is a preserved output. Changing it, or loosening it to accept both outputs, follows the same rule: quote the reviewer's words naming that input in the commit body, or stop and report.
- A comment or doc line that states framework or provider behavior cites a `path:line` you opened. If you can't, delete the claim and don't branch code on it.
- Before each commit, read `git diff --cached --name-status` and unstage any new or binary path you didn't mean to add.
- A change to a test file (a new wait, a stronger assertion) has nothing to fail first. Break the app line the test guards, watch it go red, revert, and record that in the commit or progress note.
- Fix every site in a group in one commit, and list each site checked, including the fine ones.
- Stay inside the groups. A new problem found while fixing gets reported, not fixed.
- Run `/review` (or a Codex pass) on the fix diff before pushing, and give it the pre-fix SHA and the **Preserved cases**: it runs them at both SHAs, checks changed test expectations, and runs the differential agent. Wait for its output; a review that hasn't finished is not a clean review.

## Verdict
- **Must fix:** [list]
- **Should fix:** [list]
- **Ship it:** [anything positive]

**Impact:** X/10 - {one-line justification}. 1-3 low (isolated, existing patterns), 4-6 medium (shared code, new patterns), 7-10 high (global, security, schema, breaking contracts).

**Run scorecard** (Medium/Large only; every real review is an eval of this skill):
- polling after launch: {none / N calls}
- sweep: {unforced / hook-forced / skipped}
- Agent 4 map: {N entries, N open / missing}
- fix brief: {N groups, M multi-site / none needed / omitted}
- coverage grep: {counted all maps / miscounted: which}
Then append one row to the Log table in `~/.claude/evals/HANDOFF-review-live-backlog-2026-09-11.md` (next run number) with the target, tier, and these five results.

---

## Post-Review

**The review ends here. Do not edit code.**

### Own PR (author is `rseid-authentic`)

- Fetch existing PR comments, bots and humans: `gh api repos/{owner}/{repo}/pulls/{n}/comments --jq '.[] | {user: .user.login, body: .body, path: .path, line: .line}'` and `gh api repos/{owner}/{repo}/issues/{n}/comments --jq '.[] | {user: .user.login, body: .body}'`. Say which findings they already cover and which comments are actionable, addressed, or noise.
- A Fix brief copied into a plan (a `task_plan.md` phase for `/implement`) is a plan built from validator verdicts. Before anyone implements it, give its steps one adversarial pass, Codex or a fresh agent with the backend source: for each step, does the prescribed change hold for every input, not just the one the validator traced? Phase 3e of MGO-05 skipped this and shipped two of its own bugs.
- If the user then asks for fixes, that is build work with its own turn, worked from the Fix brief group by group and following its rules, staying inside the files in the reviewed diff plus the sites the brief lists. The fix diff is a new change: run `/review` or a Codex pass on it before calling it done. A rewritten algorithm, matcher, or data structure is not done until a fresh agent with executed counterexamples has failed to break it. A green suite is not that; two rewrites have passed the full suite and been wrong.

### Teammate's PR

- Re-verify each finding against `git show $HEAD_REF:<file>`; drop anything that doesn't hold up. Note what bots and reviewers already flagged so you don't duplicate.
- Draft one comment per confirmed finding: file and line, what's wrong and why it matters, a suggested fix. For a multi-site group, the comment names the failure and lists the brief's sites, so the author fixes the class and not the one line. Present all drafts for approval.
- Post with `gh api` as review comments only after the user confirms. Do not check out the branch.
