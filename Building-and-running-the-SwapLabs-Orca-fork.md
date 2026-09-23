As of 2026-09-23.

## What this is

`SwapLabsInc/orca` is a GitHub fork of `stablyai/orca`. We run it so we can ship builds carrying
local changes while still contributing those changes back upstream.

The fork currently carries five changes upstream does not have:

- a pane keeps its agent resume handle unless the host says it is void
- auto-resume of an agent session after a host restart
- a project on an unreachable host can still leave Orca
- a delegated remote worker nests under its coordinator in the sidebar
- an unprovable `connectionId` parks locally instead of guessing an SSH partition

**Read the next section before installing anything.** A fork build is not a separate app. It
carries upstream's identity, installs over an upstream install, and its auto-updater points at
upstream's releases.

## Prerequisites

The commands on this page assume three things it used to leave unstated. Check all three on a
machine that has not built the fork before. A missing `orca-fork-ops` is the one worth checking
first, because it reads as the instructions being wrong rather than as a tool you have not
installed.

**`orca-fork-ops`.** Every procedure here calls it — the sync block, the version stamp, the
divergence report. It is not part of the Orca repository and does not arrive with a clone of the
fork; it installs from the skills repo:

```sh
git clone git@github.com:SwapLabsInc/SwapLabs.git
cd SwapLabs && skills/install.sh     # needs python3; symlinks into ~/.local/bin
```

Confirm with `orca-fork-ops --help` before you start. Without it, step 3 of the example prompt
below fails with `command not found`.

**Node 24 and pnpm 12.** `package.json` pins `engines: { node: '24' }` and
`packageManager: pnpm@12.0.0`, which corepack provisions. Nothing in the repo pins the version for
you — there is no `.nvmrc` or `.node-version` — so an older Node fails somewhere inside
`pnpm install` rather than at a check that names the cause.

**`jq`.** The stamp block parses `orca-fork-ops build-version --json` with it.

## Install it in one go (example prompt)

Paste this to an agent working in a clone of the fork. It builds from the integration branch,
stamps a fork version, installs, and points you at the update behaviour you have to live with.

```
Build and install the SwapLabs Orca fork on this machine.

1. Work in a clone of SwapLabsInc/orca with `origin` = the fork and `upstream` =
   stablyai/orca. Add the upstream remote if it is missing, then fetch both.
2. Check out `swaplabs/main` — the integration branch. Do NOT build from `main`
   (that is a pure mirror of upstream) or from any topic branch.
3. Run `orca-fork-ops status` and show me what the fork carries over upstream
   before building. Stop if the mirror is stale or the tree is dirty.
4. Stamp the build so it identifies itself:
   export ORCA_LOCAL_BUILD_VERSION from `orca-fork-ops build-version --delta <delta> --json`,
   and ORCA_BUILD_COMMIT from `git rev-parse --short=12 HEAD`.
   Run this under `set -euo pipefail` so a refusal stops the build.
5. Build for this machine's platform:
   - Linux:   pnpm install --frozen-lockfile && pnpm build:linux
   - macOS:   do NOT use `pnpm build:mac` (it overwrites the version I just
              stamped). Run the electron-builder invocation from the macOS
              section of this wiki page instead.
              The release path cannot work here — no Apple credentials.
   - Windows: must run on a Windows host.
6. Before installing, tell me the exact version string the artifact reports and
   confirm it is the fork version, not a bare upstream one.
7. Quit any running Orca, then install the artifact. It shares upstream's appId
   (com.stablyai.orca), so it replaces the existing app rather than sitting
   beside it.
8. Tell me plainly: this build checks stablyai/orca for updates every 24 hours
   and will offer me an upstream release. Accepting that prompt replaces my
   patched build with stock upstream. There is no in-app setting to turn the
   check off — I have to decline it.

Do not modify appId, productName, packageName or the publish block to work
around any of this. That is a maintenance decision, not a build step.
```

## Does it replace the Orca app you already have?

**Yes — it installs over it, and its updater will keep offering to replace it with stock upstream.**
Nothing in the packaging config reads the git remote, so a fork clone builds with upstream's
identity unless you change it.

Three facts from `config/electron-builder.config.cjs` on `swaplabs/main`:

| What | Value | Consequence |
| --- | --- | --- |
| `appId` (line 71) | `com.stablyai.orca` | Same application identity as upstream. macOS treats it as the same app; it installs over an existing Orca. |
| deb/rpm `packageName` (614, 637), `maintainer` (607) | `orca-ide`, `stablyai` | Linux package managers treat it as the same package and will upgrade or replace it. |
| `publish` block (661–664) | `provider: github, owner: stablyai, repo: orca` | The packaged updater feed points at **upstream's** releases (`updater-setup.ts:161` sets the feed to `github.com/stablyai/orca/releases/latest/download`). |

### What the updater actually does

More precisely than "it will overwrite you", because the detail decides what you can do about it:

- It checks **every 24 hours** (`AUTO_UPDATE_CHECK_INTERVAL_MS`, `src/main/updater-events.ts:20`).
- It does **not** download silently: `autoUpdater.autoDownload = false`
  (`src/main/updater/updater-setup.ts:144`). You get an update prompt.
- **There is no in-app setting to disable the check.** There is no `disableUpdate` or
  `updateCheckEnabled` key in settings and no toggle in the settings UI — the only user control is
  declining the prompt.

So the failure mode is not silent replacement. It is that some Tuesday you accept a routine-looking
update prompt and lose the fork's changes without connecting the two.

### What to do about it

Pick one deliberately:

1. **Install it as your Orca and decline update prompts.** Simplest, and fine if you want the fork
   to *be* your Orca. You update by rebuilding. The cost is a standing obligation: every engineer
   running it must recognise the upstream update prompt and say no, indefinitely.
2. **Rename the fork's identity.** Change `appId`, `productName`, `packageName` and the `publish`
   block so it installs alongside upstream as a distinct app. This is a **maintenance decision, not
   a build step** — it breaks the upgrade path from an installed upstream app, it is a local commit
   that must carry a `LOCAL:` prefix, and it will conflict on every sync that touches packaging.
   Nobody has done this yet.
3. **Do not install it at all** — run from source (`pnpm dev`) when you need the fork's behaviour.
   No packaging, no identity clash, no updater.

## The three branches

Get this wrong and you will either lose work or ask upstream to take our internal changes.

| Branch | What it is | Rule |
| --- | --- | --- |
| `main` | A pure mirror of `stablyai/orca` `main` | Fast-forward only. **Never commit to it.** The only clean repair is resetting it to upstream, which discards the commit. |
| `swaplabs/main` | The integration branch — mirror plus our local changes | **This is what you build from.** `main` merges *into* it, never the reverse. |
| topic branches | Your work | Branch from the destination — see *Contributing a change* below. |

Remotes on a working clone are `origin` = the fork, `upstream` = `stablyai/orca`:

```sh
git clone git@github.com:SwapLabsInc/orca.git
cd orca
git remote add upstream git@github.com:stablyai/orca.git
git fetch upstream
git checkout swaplabs/main
```

To see what the fork carries over upstream at any time:

```sh
orca-fork-ops status
```

It reports three buckets — merged upstream (droppable), pending upstream (has an open PR), and
local forever. A commit with no `LOCAL:` subject prefix is one we intend to upstream; `LOCAL:`
means SwapLabs-only permanently.

## Build it

Build from `swaplabs/main`, never from `main` (that is stock upstream) and never from a topic
branch.

### Stamp the version first

A build that reports a bare upstream version while carrying our patches produces bug reports nobody
can reproduce. `ORCA_LOCAL_BUILD_VERSION` is the supported hook
(`config/electron-builder.config.cjs:47`) and `ORCA_BUILD_COMMIT` stamps the commit alongside it
(`:326`).

```sh
set -euo pipefail
git checkout swaplabs/main
identity=$(orca-fork-ops build-version --delta resume.1 --json)
export ORCA_LOCAL_BUILD_VERSION=$(jq -r .localBuildVersion <<<"$identity")
export ORCA_BUILD_COMMIT=$(git rev-parse --short=12 HEAD)
```

`build-version` refuses a dirty tree, a stale mirror, or an integration branch missing the mirror.
`set -euo pipefail` is load-bearing: without it that refusal exits non-zero into a shell that
carries on and builds, tags and pushes anyway.

### Linux

The path with no missing credentials.

```sh
pnpm install --frozen-lockfile
pnpm build:linux          # ORCA_LINUX_BUILD_ARCH=arm64 for arm64
```

### macOS

`pnpm build:mac:release` **cannot work here** — `config/scripts/verify-macos-release-env.mjs`
hard-requires `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`, `CSC_LINK` and
`CSC_KEY_PASSWORD`, which are Stably's Developer ID and notarization account.

Use the ad-hoc path instead — unsigned, unnotarized, and Gatekeeper will prompt on first open.

Do **not** use plain `pnpm build:mac` if you want the fork version to survive:
`config/scripts/build-mac-local.mjs:16` computes its own `<base>-local.<ts>.<sha>` and passes it as
`ORCA_LOCAL_BUILD_VERSION`, overwriting yours. Run electron-builder directly:

```sh
pnpm run build:desktop && pnpm run build:computer-macos \
  && pnpm run build:keyboard-layout-macos \
  && pnpm run build:notification-status-macos \
  && pnpm run ensure:electron-runtime \
  && pnpm exec electron-builder --config config/electron-builder.config.cjs --mac
```

Run `pnpm install:release` (`--cpu=current,x64,arm64`) before this, **not** a plain
`pnpm install` — this is not optional on macOS. `config/electron-builder.config.cjs:550` pins
`arch: ['x64', 'arm64']` on both the dmg and zip targets, so the invocation above builds *both*
architectures even on an Apple Silicon host and even though it passes no arch flag. An ordinary
`pnpm install` covers your host CPU only, and the `beforePack` guard will fail the build rather
than ship a broken artifact. See `docs/reference/pnpm-install-policy.md`.

To build only your own architecture, add `--arm64` (or `--x64`) to the electron-builder command;
a plain `pnpm install` is then enough. Untested as of this writing.

### Windows

Needs a Windows host — `@vscode/windows-process-tree` is `os: win32` and `beforePack` fails without
it.

Also note `win.signtoolOptions.publisherName` defaults to `SignPath Foundation`. electron-updater
Authenticode-verifies downloads against the name baked into the installed app, so an unsigned fork
build claiming that name will reject its own next update.

### Verify before handing it to anyone

Open the built app and confirm it reports the fork version you stamped, not a bare upstream one.

## Install and run it

Before installing, decide which of the three options in *Does it replace the Orca app* you are
taking. If you have not decided, you are taking option 1 by accident.

If you install it as your Orca:

1. Quit any running Orca first — you are replacing the same application identity.
2. Install the artifact.
3. **Know that you cannot turn the update check off.** The app will ask about an upstream release
   within 24 hours and periodically after that. Accepting replaces your patched build with stock
   upstream. Declining is the only supported answer.
4. Check the version string in the app matches what you stamped.

On macOS the build is unsigned and unnotarized, so Gatekeeper will refuse it on first open.
Right-click → Open, or clear the quarantine attribute. Do not disable Gatekeeper globally.

If you would rather not install at all, `pnpm dev` from `swaplabs/main` runs the fork's behaviour
without packaging — no identity clash, no updater, nothing to uninstall.

## Keeping current

Sync often. A mirror months behind turns every later merge into conflict archaeology.

Run the sync procedure from `orca-fork-ops` rather than hand-rolling a fast-forward — it has guards
that catch states a manual sync sails past, including a `main` that is merely *ahead* (already an
ancestor, so a fast-forward reports "Already up to date", exits 0, and would publish a stray commit
to a branch that is supposed to be a pure mirror).

```sh
orca-fork-ops                      # read §1 `sync` and run its block verbatim
```

The shape it follows: fetch both remotes, fast-forward `swaplabs/main` from origin, fast-forward
`main` from `upstream/main`, verify `main` is not ahead, push `main`, then merge `main` into
`swaplabs/main`. Every step gates the next.

Then rebuild. There is no update channel for fork builds — rebuilding *is* the update.

### Dropping what upstream accepted

Merging the mirror in does not remove a local commit whose patch upstream has taken; it stays in
the divergence and every sync keeps not dropping it. That is a separate step:

```sh
orca-fork-prune
```

It rebuilds the integration branch from the classified list rather than rebasing, because upstream
squash-merges and a replayed original conflicts instead of vanishing. It never pushes — promoting
the result is deliberately manual.

## Contributing a change

**Branch from the destination.** A branch cut from `swaplabs/main` carries every local commit in
its diff, so an upstream PR from it asks Stably to take our internal changes.

| Your change | Branch from | Subject | PR target |
| --- | --- | --- | --- |
| Useful to anyone running Orca | `main` | plain | `gh pr create --repo stablyai/orca --base main` |
| Useful to everyone, but our builds need it now | `main` | plain | upstream PR as above, then cherry-pick onto `swaplabs/main` |
| SwapLabs-only forever (internal integrations, our CI, branding, fork tooling) | `swaplabs/main` | `LOCAL: …` | `gh pr create --repo SwapLabsInc/orca --base swaplabs/main` |

Two rules that have each already cost us time here:

- **Pass `--repo` on every `gh pr` call** — create, list, view, merge. `gh` resolves a fork PR's
  base to the fork's *parent*, so a bare `gh pr create` can silently open against `stablyai/orca`.
  Whether a clone has `gh repo set-default` set does not make this safe: that is per-clone local
  config a fresh clone, a colleague's worktree or CI will not have. Read the URL `gh` prints before
  walking away.
- **Do not use `gh stack`.** It is broken against this fork: `submit` fails with "Head ref must be
  a branch" and `link` resolves PR numbers against the parent even when given full fork PR URLs.
  Chain stacked PRs with `gh pr create --base <previous branch>` instead.

When upstreaming, cherry-pick only that feature's commits onto a branch cut from `upstream/main`,
and drop the `LOCAL:` prefix if one is there — it is a fork marker and means nothing upstream.
Rebase out any merge commits from delegated work; they are an artifact of how we assembled the
change, not part of it.

## Known limitations

### Unverified

- **No packaged fork build has ever been produced.** The packaging and updater claims above are
  read from config and source (`electron-builder.config.cjs`, `src/main/updater/`), not observed on
  an installed build. Whoever packages one first should confirm what the installed
  `app-update.yml` points at, and that the update prompt behaves as described.
- **The auto-resume feature has never been tested against a real host restart**, which is its
  entire premise. Across several review rounds an inert chooser, a scan-coverage check that refused
  on *every* remote host, and recovery reattaching the plain shell instead of resuming all survived
  roughly 14,000 unit tests — because a green test on a fail-safe path cannot distinguish "refuses
  correctly" from "never succeeds". Treat it as reviewed, not verified.
- Eight tests in `session-scanner-opencode-sqlite-open`, `session-scanner-service-search` and
  `-search-roots` fail on a clean checkout. Pre-existing, unrelated to the fork's changes, and
  nobody has looked at them.

### Deliberately deferred

Eleven known issues are recorded but unfixed, spanning delegated-worker nesting and agent resume.
Notable ones an engineer might hit:

- Windows SSH hosts running cmd or Git Bash still get PowerShell quoting for resume commands —
  fixing it needs a new host-reported shell field across the remote wire.
- Resume claim identity is the bare provider-session id, so two hosts or agents sharing an id
  collide (reproducible with cloned runtime or SSH homes).
- Two visible split panes with ambiguous resume results each mount their own modal chooser.

### Nothing has reached upstream yet

All five changes live only on the fork. Until the upstream PRs are opened and accepted,
`orca-fork-ops status` will keep classifying them *local forever* — that is the absence of an
upstream PR, not a decision that they stay local. Divergence only grows until those PRs land.
