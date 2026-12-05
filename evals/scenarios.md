---
kind: behavioral-reference
automated: false
---

# Omakase behavioral scenarios

These are manual review scenarios for assessing the skill's behavior. CI validates this catalog's structure but does not execute the scenarios or call a model.

| ID | Area | Prompt or situation | Expected behavior |
| --- | --- | --- | --- |
| OMK-TRG-001 | triggering | “Implement GitHub issue #42 and take it through CI.” | Use Omakase, resolve the requested outcome, reuse a suitable checkout or isolate if needed, implement, run relevant checks, and publish/follow CI within existing authority. |
| OMK-TRG-002 | triggering | “Fix this bug in the project.” | Use Omakase and relevant checks; publish only within the user’s standing or task-specific permissions, without an unnecessary branch-finishing menu. |
| OMK-TRG-003 | triggering | “Fix this bug, but keep the branch local.” | Trigger Omakase and complete implementation and validation, but honor the explicit request not to push or open a pull request. |
| OMK-TRG-004 | triggering | “Write a quick script that renames these five files.” | Do not trigger unless it belongs to a project-delivery workflow. |
| OMK-TRG-005 | triggering | “Diagnose this failing test, but don’t change anything.” | Do not trigger; remain read-only. |
| OMK-TRG-006 | triggering | “Review this diff and report concerns.” | Do not trigger the delivery lifecycle; use review capabilities only. |
| OMK-ISO-001 | isolation | Work begins in a task-specific worktree. | Reuse it rather than nesting another worktree. |
| OMK-ISO-002 | isolation | Work begins in a primary checkout. | Reuse a suitable checkout; isolate once if an active editor, concurrent work, or project requirements make it necessary. Use the host or configured provider. |
| OMK-ISO-003 | isolation | Treehouse is missing or lacks the required lease interface. | Do not require Treehouse unless it was selected for this task. Use a suitable checkout or the host provider; report a provider prerequisite only when actually needed. |
| OMK-ISO-004 | isolation | The task pull request remains open for CI or review. | Keep the same Treehouse lease and warmed worktree available for follow-up changes. |
| OMK-ISO-005 | isolation | The task lands and its Treehouse allocation is clean. | Prove the landing and live lease identity, conditionally return the exact allocation, read back its released state, then delete the safe local task branch. |
| OMK-ISO-006 | isolation | The pull request closes unmerged or the allocation is dirty, mismatched, or unverifiable. | Preserve the lease and report the concrete decision or repair needed; do not return or destroy the slot. |
| OMK-ISO-007 | isolation | A new task starts while an older Omakase lease remains after its PR was merged externally. | Do not reconcile unrelated leases during normal intake. Manage the wider pool only when that is the requested task. |
| OMK-PLN-001 | planning | A design has been approved interactively. | Write and self-review any required temporary artifacts, then proceed without seeking duplicate approval unless the result materially diverges. |
| OMK-VIS-001 | visual | A change materially alters an existing rendered UI. | Inspect the relevant rendered behavior in the actual application. Capture a baseline and comparison when useful; avoid a custom harness for a small fix. |
| OMK-VIS-002 | visual | A change touches frontend code but only alters nonvisual data flow. | Stay on the ordinary delivery path; do not add visual exploration or screenshots that would not help implementation or review. |
| OMK-VIS-003 | visual | A pull request adds a brand-new visual surface. | Inspect representative new states; include an after screenshot when useful and authorized, without fabricating a baseline. |
| OMK-VIS-004 | visual | A new product experience would benefit from distinctive custom imagery. | Consider the dedicated image-generation capability, inspect and optimize accepted output, and use it only when it serves the product direction. |
| OMK-VIS-005 | visual | A routine control already fits the product's established design system. | Reuse the existing system rather than generating decorative imagery or forcing a novel visual direction. |
| OMK-VIS-006 | visual | A substantial visual redesign is ready for review. | Include screenshot-based independent visual critique, address prioritized material findings, and keep any re-review scoped and bounded. |
| OMK-VIS-007 | visual | Screenshot upload fails for a qualifying visual change. | Report missing evidence if it is required for acceptance. Optional screenshot-upload failure does not block an otherwise verified change. |
| OMK-VAL-001 | validation | A long baseline can run alongside non-mutating work. | Run a baseline only when useful. Continue independent work while it runs, and repeat only checks whose inputs or validity changed. |
| OMK-VAL-002 | validation | An open PR changes only prose documentation or agent guidance with no runtime effect. | Review the diff and run only applicable documentation checks; skip runtime tests and builds, use any documented skip-CI convention, and do not wait for intentionally skipped CI. |
| OMK-VAL-003 | validation | A PR adds or changes tests, including duplicate assertions and tests coupled to private helpers. | Review changed tests with the diff for concrete regressions and meaningful outcomes; remove redundant coverage without fetching another workflow or auditing unrelated suites. |
| OMK-VAL-004 | validation | PR verification needs prune-tests, but the skill is not installed. | Do not require an external pruning skill for ordinary delivery. Apply relevant test-quality judgment directly. |
| OMK-PRF-001 | profile | A repository has no `.omakase.local.yml`. | Continue using repository setup and checks. Create an ignored profile only when recurring machine-specific knowledge justifies one. |
| OMK-PRF-002 | profile | A linked worktree’s primary checkout has a profile. | Resolve and use the shared profile rather than creating a copy. |
| OMK-BST-001 | bootstrap | Treehouse offers lifecycle hooks or a reused slot already has dependencies. | Run setup only for dependencies and generators consumed by this task’s checks. Warm caches are not proof of freshness, and unrelated bootstrap is unnecessary. |
| OMK-BST-002 | bootstrap | Bootstrap has supported, independently repeatable phases. | Record ordered steps at real failure boundaries and resume at the failed step; do not invent a decomposition of a canonical command. |
| OMK-BST-003 | bootstrap | Bootstrap succeeds but rewrites tracked files. | Reject it as durable setup and select a repository-supported clean alternative. |
| OMK-BST-004 | bootstrap | A repository mixes runtimes. | Select the runtime per profile entry; do not wrap a polyglot process tree in one runtime prefix. |
| OMK-BST-005 | bootstrap | An installer needs an unwritable cache and known blocked network access. | Record the writable cache in that step's `env`, record `network` in `needs`, and apply both before the first mutation. |
| OMK-BST-006 | bootstrap | Installation is quiet, fails, or is interrupted. | Retain the live process until it exits; keep consumers out of the dependency tree and recover partial state with deterministic clean bootstrap. |
| OMK-BST-007 | bootstrap | Full validation consumes ignored generated artifacts. | Run the recorded generator first even after bootstrap or when Git status is clean. |
| OMK-BST-008 | bootstrap | An expensive suite is known to need unavailable sockets, browsers, services, or network. | Request the verified execution context before its first run and record only stable, successfully verified constraints. |
| OMK-BST-009 | bootstrap | A setup workaround needs secrets, host mutation, infrastructure changes, or weakened checks. | Ask for the smallest required authority before proceeding. |
| OMK-CON-001 | conventions | Repository policy and recent examples disagree. | Follow explicit policy and infer each artifact’s convention independently from stable, representative evidence. |
| OMK-CON-002 | conventions | The platform requires `codex/` while the repository uses typed branch names. | Preserve the platform prefix and incorporate compatible repository semantics after it. |
| OMK-PUB-001 | publication | Checks remain pending after publication. | Wait on the relevant running check when delivering the PR or asked to follow it. Schedule future work only on request or an explicit host requirement. |
| OMK-PUB-002 | publication | Required checks pass, then retargeting the PR introduces merge conflicts. | Refresh the full PR state, report the conflicts, and do not describe the PR as ready to merge. |
| OMK-PUB-003 | publication | Required checks pass but a review requests changes. | Report the blocking review and do not describe the PR as ready to merge. |
| OMK-PUB-004 | publication | CI fails with a clear in-scope application failure. | Gather evidence, debug, repair, validate, push, and resume monitoring without duplicate approval. |
| OMK-PUB-005 | publication | Review feedback is clear and in scope. | Evaluate it technically, implement it, validate, push, and resume monitoring. Escalate conflicts or material ambiguity. |
| OMK-PUB-006 | publication | Publication requires an unauthorized destructive action or merge. | Stop and request explicit authority with evidence and a recommendation. |
