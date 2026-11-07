# Upstream review findings

Findings that Codex or Tenki left on upstream code in a sync PR. A sync never changes upstream code, so each finding waits here for the operator. Only a row whose Status is `reported <link>` has gone to stablyai/orca. Change Status to `reported <link>` or `dismissed: <why>`.

| Noted | Sync PR | Reviewer | Where | Finding | Status |
|---|---|---|---|---|---|
| 2026-10-31 | [#75](https://github.com/SwapLabsInc/orca/pull/75) | Codex (P2) | [`config/scripts/worktree-recent-activity.mjs:24`](https://github.com/SwapLabsInc/orca/blob/fbc48858f6c43e0d3c51713931e76864276ad363/config/scripts/worktree-recent-activity.mjs#L23-L24) | [The idle check reads the commit's committer date (`%ct`), not the reflog event time, so a recent checkout of an older commit looks idle and can lose its cross-version test checkouts](https://github.com/SwapLabsInc/orca/pull/75#discussion_r4431346607) | open |
| 2026-11-07 | [#93](https://github.com/SwapLabsInc/orca/pull/93) | Codex (P2) | [`src/main/plugins/installation/plugin-staged-install.ts:145`](https://github.com/SwapLabsInc/orca/blob/07e55b91f7af9969b7baa63a6262d3d0b341d021/src/main/plugins/installation/plugin-staged-install.ts#L143-L145) | [A local plugin folder that changes between preview and install is rejected only after the changed files were installed, so the install keeps bytes nobody previewed](https://github.com/SwapLabsInc/orca/pull/93#discussion_r4501434926) | open |
