# Proposed read-only project libraries for Kubernetes sandboxes

This proposal covers [#2480](https://github.com/bytedance/deer-flow/issues/2480).
It adds no configuration or API fields today.

A contract-review agent needs a library called `templates`. Two projects
use the same agent and expect files at `/mnt/resources/templates`. Each
project has a separate PVC in the sandbox namespace.

## From declaration to Pod

1. The operator registers each library under a distinct ID with its PVC
   and a read-only access limit. Registration alone grants no access.
2. The agent declares the logical name `templates`. The platform resolves
   that name using the authenticated user and trusted task context. A
   project mentioned in a prompt cannot select a claim.
3. The platform passes only approved resource IDs to the provisioner.
   The provisioner looks up the registered claim, rejects unknown IDs
   and conflicting destinations, and sets read-only on both the PVC
   volume source and the sandbox container's volume mount. Keep these
   claims separate from the shared user-data volume and the existing
   `extra_mounts` path checks.
4. The lead agent and its subagents share the thread filesystem. Only
   grant a library when every participant in that thread may read it.

## Check access before reuse

Resolve grants before returning a cached sandbox or adopting a discovered
Pod. A check confined to Pod creation misses both paths. Compare the
current thread owner, thread ID and resolved bindings (including claim,
destination and mode) with the running instance. If the bindings differ
or cannot be verified, withhold the old instance. Use a fresh Pod or
fail acquisition. An authorization service error must never restore a
previous grant.

| Request using the same agent | Expected result at `/mnt/resources/templates` |
| --- | --- |
| Thread A with a grant for project A | Only A's library is visible. Writes fail. |
| Thread B with a grant for project B | Only B's library is visible. Writes fail. |
| New thread without a grant | No library is mounted. |
| Thread A after revocation, with a cached or rediscovered Pod | The old Pod is never returned. A replacement has no library mount. |

These checks cover subsequent acquisitions. Revoking access during a
running task and removing files already copied into a workspace require
separate lifecycle and retention policies.
