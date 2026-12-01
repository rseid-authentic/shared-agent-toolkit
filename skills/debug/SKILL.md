---
name: debug
description: Investigate a bug or unexpected behavior using evidence and focused experiments. Use when asked to diagnose or fix a specific problem.
---

# Debug a problem

Start with the observed behavior, expected behavior, and exact error or reproduction if available. Inspect the relevant code and recent changes before guessing. If the issue is unclear, gather the smallest useful evidence that can distinguish likely causes.

Form a few plausible hypotheses and test them one at a time. Choose a focused check that could rule each one in or out; update the working theory based on what actually happened. If the evidence doesn't support a cause, say so rather than presenting a guess as a finding.

When a fix is requested and the cause is understood, make a scoped change that follows existing patterns. Verify the failing case and nearby healthy behavior with the narrowest useful tests. Report what caused the issue, what changed, what was checked, and any remaining uncertainty. If the request is diagnosis only, report findings without modifying code.
