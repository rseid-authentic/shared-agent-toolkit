---
name: review
description: Review a code change for actionable bugs, security issues, and broken contracts. Use when asked to review a diff, branch, or pull request.
---

# Review a change

Review read-only unless the user asks for fixes or posting. Scale the depth to the size and risk of the change; a small, low-risk diff does not need a large review process.

## Establish the target

Identify the exact head and appropriate base. For a PR, use its actual base and head rather than assuming the default branch; read the code at the reviewed head, even if the working checkout is elsewhere. Understand the intended change, repository instructions, and relevant existing patterns. If the PR head moves, say which revision was reviewed.

## Map the affected surface

Before going deep, identify the relevant changed symbols and callers; removed guards or defaults; inputs, outputs, and cross-service contracts; shared state and concurrent readers or writers; and tests and checks. Follow changed behavior through real boundaries to what the receiver actually sees. Focus the map on surfaces the change affects rather than producing an inventory for its own sake.

Review for concrete bugs, security issues, incorrect results, and broken contracts. Consider both edge cases and ordinary inputs that must continue working. For larger or higher-risk changes, independent passes over bugs, security/contracts, and edge cases can help when the environment and user allow delegation; combine and validate the results before reporting.

## Validate and report

Check each potential finding against the full source and actual callers. Reproduce it with a focused test when practical, or trace the path and state what is not verified. Separate whether the behavior exists, whether a supported path reaches it, and what the consequence is. Don't promote a speculative or pre-existing issue to an introduced bug.

Lead with actionable findings, each with severity, file and line, triggering conditions, evidence (executed or source-traced), and concrete impact. Distinguish introduced issues from pre-existing ones. If there are no findings, say so and identify meaningful coverage gaps; do not treat unfinished checks as a clean result.

For findings needing a fix, identify nearby healthy cases and callers the fix must preserve. If several sites share the same failure, describe the common invariant and affected sites so a fix can address the cause rather than only one occurrence. For a fix round, compare the reported failure and preserved cases against the pre-fix revision when practical.
