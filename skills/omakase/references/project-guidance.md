# Project setup and local knowledge

Use the repository's documented setup and checks. Read this reference when selecting a runtime, preparing dependencies, or resolving machine-local requirements; ordinary prose and tooling changes do not require product bootstrap.

## Optional local profile

An existing `.omakase.local.yml` can record verified executable paths, prerequisites, environment values, required local files, and useful commands. It supplies machine knowledge, not authority or a mandatory validation checklist. Select commands relevant to the current change; do not run every quick/full entry by default.

Resolve a shared profile in the primary checkout with [profile_path.py](../scripts/profile_path.py) when needed. Absence of a profile does not block delivery or require creating one. If recurring setup work justifies adding or updating a profile, use the [example](../assets/omakase.local.example.yml), verify that Git ignores its destination, keep secrets out, and record only successfully verified durable knowledge. Do not create a profile at an unignored path or ask the user to repair ignore settings just to continue a task that does not need it.

The existing version-1 fields remain usable: `bootstrap.steps`, `validation.quick/full`, `worktree.required_local_files/notes`, `ci`, and `publication`. A command entry may contain `runtime`, `run`, non-secret `env`, and execution capabilities in `needs`. Apply relevant environment and known execution requirements before the first attempt. These fields do not grant permissions or broaden required coverage.

## Prepare only what the check consumes

Use existing setup entrypoints. Run required generators before checks that consume their outputs; a clean Git status does not prove ignored artifacts are fresh. A warm worktree does not prove dependencies are current, but a docs-only change does not justify reinstalling them.

Keep mutation of one dependency tree exclusive. Wait for an installer to exit before another installer or consuming check uses it. If installation fails after mutation, recover through the documented clean setup rather than layering uncertain incremental installs. Resume independently repeatable setup phases at the failed phase when supported.

Resolve only the runtime needed by the selected command. In asdf projects, invoke Ruby binstubs and Bundler with the configured Ruby; keep project Node executables ahead of language-global paths. Do not wrap a polyglot process tree in `asdf exec`, which can shadow project executables.

Use a verified host/sandbox requirement on the first attempt rather than repeating a known failing context. Persist stable constraints only after successful verification. Treat transient network errors and one-off failures as observations, not permanent profile changes. Ask before secrets, infrastructure changes, destructive recovery, or new authority are required.
