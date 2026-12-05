# Treehouse worktree lifecycle

Read this reference only when the user or project has selected Treehouse for this task. Omakase does not require Treehouse or worktree isolation for every change. Reuse a suitable checkout and follow higher-priority host provisioning rules.

When acquiring a Treehouse allocation, check the installed command's supported interface. Retain its absolute path, `lease_id`, and `lease_holder`. Fetch needed refs once; use supported no-fetch acquisition if they are already current. Verify the allocated checkout, branch, and base before editing. Attach the existing checkout through the host when needed; do not provision a duplicate through a second provider.

Use repository setup for dependencies and generated artifacts required by the current task. Treehouse hooks and warmed caches do not replace those checks. Keep the task allocation while it is needed for authorized CI or review follow-up. Attachment does not transfer lifecycle ownership: return a Treehouse allocation through Treehouse, not another provider's archive/delete command.

Do not reconcile other leases as a side effect of normal delivery. Inspect the wider pool only when the task is actually managing it.

Before return, prove that the task landed or the user authorized its disposition, the path is the recorded allocation, both lease identity fields match live status, the checkout is clean, and no process still needs it. Use the supported conditional return interface, for example:

```bash
treehouse return --if-lease-id "$lease_id" --if-lease-holder "$lease_holder" "$path"
```

Read back the allocation's state. Do not force a return, delete an ambiguous or active checkout, discard unmerged work, or delete remote branches without authorization. A protected active chat checkout can remain available; cleanup is not a condition of task completion.
