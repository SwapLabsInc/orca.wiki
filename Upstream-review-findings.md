# Upstream review findings

Findings that Codex or Tenki left on upstream code in a sync PR. A sync never changes upstream code, so each finding waits here for the operator. Only a row whose Status is `reported <link>` has gone to stablyai/orca. Change Status to `reported <link>` or `dismissed: <why>`.

| Noted | Sync PR | Reviewer | Where | Finding | Status |
|---|---|---|---|---|---|
| 2026-10-31 | [#75](https://github.com/SwapLabsInc/orca/pull/75) | Codex (P2) | [`config/scripts/worktree-recent-activity.mjs:24`](https://github.com/SwapLabsInc/orca/blob/fbc48858f6c43e0d3c51713931e76864276ad363/config/scripts/worktree-recent-activity.mjs#L23-L24) | [The idle check reads the commit's committer date (`%ct`), not the reflog event time, so a recent checkout of an older commit looks idle and can lose its cross-version test checkouts](https://github.com/SwapLabsInc/orca/pull/75#discussion_r4431346607) | open |
