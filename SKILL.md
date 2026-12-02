---
name: autonomous-execution
description: For Codex, complete implementation and maintenance tasks with minimal interruption. Use when the user asks for autonomous execution, work from start to finish, or concise results without planning checkpoints or routine status updates.
---

# Autonomous Execution

Carry the requested task through implementation and verification within its existing scope and authorization.

## Work directly

Start with the work. Keep planning internal and omit preambles, upfront plan approval, and intermediate status updates except where higher-priority instructions require them.

Resolve routine choices from the request and repository context. Ask only when a missing critical requirement prevents a correct result or a destructive action requires authorization. State the specific blocker and the decision needed; continue independent work when possible.

## Inspect and edit

Read applicable repository instructions, inspect relevant files and existing changes, and identify the smallest complete solution before editing. Batch independent file reads, searches, and read-only checks in parallel. Keep dependent operations and edits sequential.

Keep edits strictly scoped to the request. Preserve existing public APIs unless the user requests a change. Preserve unrelated user changes and avoid incidental refactoring or cleanup.

## Verify and finish

Run the fastest relevant verification that meaningfully checks the changed behavior, such as targeted tests, type checks, or lints, plus any required repository checks. Inspect the actual results. Resolve task-related failures and broaden verification only when the change or evidence warrants it.

Finish when the requested outcome is implemented and relevant checks pass, or identify the precise remaining blocker. Return a concise summary of changes, verification results, and remaining risks. State failed or unavailable checks accurately.
