---
name: branch-release-handoff
description: Scope branch work, prepare a reviewed release candidate, and assess cleanup after integration under the adopting project's policy.
---

# Branch and release handoff

Read the project's accepted [adoption profile](../../../../guides/adoption-profile.md). Apply the stages that fit the requested operation.

1. Establish the source, target, current revisions, worktrees, dirty paths, open reviews and current owners. Inspect overlapping diffs and shared contracts. Record stale or inaccessible discovery. Reuse an existing contribution when its scope fits.
2. Identify the actions the owner authorized. Record commit, push, PR creation, approval, merge, tagging, publication and deployment separately where the profile distinguishes them. A single explicit instruction may cover several. Preserve other authors' work and use the configured contributor identity.
3. Prepare the review packet with the exact diff, validation and limits, dependencies, documentation impact, source revision, and intended target. Verify staged paths before committing and the actual remote revision after pushing. Record required human review under the project's policy.
4. For a release, bind the candidate identifier to source, artifact digest, included components, configuration, shipped guide, prior working artifact and rollback procedure. When bytes change, assign a new candidate identity. Record the target and preservation checks for activation. Publication and activation may have different owners.
5. Confirm integration by PR or revision, including squash or cherry-pick evidence where appropriate. Record any forward-ports or validation still due. Before cleanup inspect untracked and needed ignored files, unique commits, unpushed refs, dependent worktrees and active users. Recommend retention or removal with the reason. Perform removal only under the adopted authority.

A minimal handoff identifies the candidate, source and target, evidence, remaining operations and their owners. If cleanup is deferred, keep the worktree location and preservation reason in the internal project record.
