---
name: review
description: Review a code change for actionable bugs, security issues, and broken contracts. Use when asked to review a diff, branch, or pull request.
---

# Review a change

Understand the change's intent and review against the appropriate base. Read relevant repository instructions, the diff, and enough surrounding code and callers to understand the behavior. Check existing patterns before recommending a new one.

Prioritize concrete bugs, security problems, and contract breaks over style. Consider the changed behavior and nearby healthy cases, including inputs and callers that should not change. Verify likely findings with focused tests or other evidence when practical; distinguish executed checks from conclusions based on reading code.

Report actionable findings first, with severity, file and line, the conditions that trigger the problem, and the user-visible or runtime consequence. Explain what remains unverified. If there are no findings, say so and note meaningful coverage gaps. Do not change code or post a review unless the user asks.
