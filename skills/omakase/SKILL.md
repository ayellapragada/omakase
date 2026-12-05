---
name: omakase
description: Use when delivering repository changes through implementation, relevant verification, and authorized publication or follow-up. Do not use for read-only review, diagnosis without a fix, or one-off scripts.
---

# Omakase

Coordinate delivery without adding another approval process, harness, or tracker. User instructions, repository policy, and host tooling own authority and required checks.

## Start at the task's scale

Establish the requested result and inspect the relevant code and Git status. Reuse a suitable checkout. Isolate once when concurrent edits, an active editor, or repository policy make it necessary; let the host or configured provider own provisioning and cleanup. Do not inspect or reconcile unrelated worktree leases during ordinary intake.

For straightforward, agreed work, keep the plan inline and proceed. Seek design input only for a material unresolved choice. An approved design authorizes temporary planning and implementation until scope or risk materially changes. Superpowers and other specialized workflows are optional when task needs justify them; do not stack them by default.

Read supporting references only for an actual need:

- [Project guidance](references/project-guidance.md) for runtime, dependency, or machine-local setup.
- [Repository conventions](references/repository-conventions.md) when creating publication artifacts.
- [Visual work](references/visual-product-work.md) when a rendered change benefits from visual verification.
- [Treehouse lifecycle](references/treehouse-worktrees.md) only when this task actually uses Treehouse.

## Implement and verify

Preserve callers' behavior, validation, and error handling when changing shared code. Keep the diff within scope and preserve unrelated changes.

Follow repository-selected checks that exercise the behavior at risk. Prose needs documentation checks; standalone tooling needs tests of the tool; gameplay, startup, and packaging need relevant product coverage. A final check may serve as the focused development run when the diff is ready. Existing profile commands are hints for applicable work, not a requirement to run quick and full suites for every task.

Preserve valid passing results when retrying failures. Retry only failed suites under the repository's recovery policy; report recovered flakes and keep the original evidence. Broaden or repeat verification only when changes or failures invalidate earlier evidence. Never label a failing or unchecked result as passing.

Review changed tests with the diff for concrete regressions, meaningful outcomes, and duplication. Do not fetch another skill or audit unrelated tests just to complete ordinary delivery.

Self-review routine changes. Use independent review for substantial or high-risk work, consequential changes to validation gates, or an explicit request. Validate findings and rerun affected checks after material fixes. Do not add review rounds without a concrete reason.

## Publish within authority

Follow the user's publication permissions, including the destination's privacy and separate merge or release authorization. A request for a local fix alone is not a new grant to publish. Use the repository's PR template if present; otherwise write a concise problem, change, and validation summary. Read back the published result once.

Observe required checks when delivering the PR or following a run at the user's request. Prefer one bounded wait on the relevant process or check. Report meaningful progress, failure, recovery, completion, or required user action; avoid narrating unchanged polls. Schedule future follow-up only when the user requests it or the host explicitly requires it.

Finish authorized fixes and follow-up. Stop at a precise blocker when a material decision, permission, or external state is missing. Do not silently expand into unrelated repairs, provisioning maintenance, or cleanup. Preserve an active chat checkout when the host protects it; cleanup is not a condition of delivery.

Report the outcome, relevant checks and any recovered flakes, and material limitations. Do not rewrite a correct PR body after merge solely to duplicate status already visible in its checks.
