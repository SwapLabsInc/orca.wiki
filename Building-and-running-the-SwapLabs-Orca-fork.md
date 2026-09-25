As of 2026-09-25, checked against integration commit `35567ddd7089`.

## What this is

`SwapLabsInc/orca` is a fork of `stablyai/orca`. Build **`swaplabs/main`**, the integration branch
carrying our fixes. `main` is a pure upstream mirror. See [Release notes](Release-notes)
for changes by revision and known limits.

A fork build **replaces the existing Orca app**: it retains `com.stablyai.orca`, the product name
`Orca`, and the Linux package name `orca-ide`. Do not edit these identifiers or the publish block as
part of a build. Current integration code supports a fork release registry and publish destination
through environment variables; use that checked-in configuration below.

## Prerequisites

- **Node 24 and pnpm 12**, as pinned by `package.json`. Check `node --version` and `pnpm --version`
  before building. An older Corepack shim may not launch pnpm 12 correctly; verify the executable
  actually works rather than relying on the package-manager declaration alone.
- **`jq`**, used to read the build identity.
- **`orca-fork-ops`**, installed separately from the fork-operations skill. It does not arrive with
  the Orca clone. The existing skills installer is:

```sh
git clone git@github.com:SwapLabsInc/SwapLabs.git
cd SwapLabs
skills/install.sh
orca-fork-ops --help
```

Return to your Orca checkout for every command below. Use the native build tools for the target OS;
Windows packaging must run on Windows. The macOS procedure below was verified on Apple Silicon.

## Install it in one go (example prompt)

```text
Build and install the SwapLabs Orca fork on this machine.

1. Confirm origin = SwapLabsInc/orca and upstream = stablyai/orca; add upstream
   if missing. Fetch both. Check out swaplabs/main and fast-forward it from
   origin/swaplabs/main. Never build main or a topic branch.
2. Run orca-fork-ops status --mirror origin/main and show what the fork carries.
   Stop on a dirty tree or an integration branch missing the mirror. If the
   mirror is stale, report it; use --allow-stale-mirror only if I have authorized
   that exception. Do not require new approval for an exception already granted.
3. Under set -euo pipefail, use orca-fork-ops build-version --mirror origin/main
   --delta <UTC-YYYYMMDDHHMM>.<next-numbered-revision> --json. Assign its
   localBuildVersion to ORCA_LOCAL_BUILD_VERSION and git rev-parse --short=12 HEAD
   to ORCA_BUILD_COMMIT, then export both. Use numbered suffixes (.4, .5, ...),
   not .local. Configure the release-source and publish environment from this wiki.
4. Install frozen dependencies in both the root and mobile directory. Run the
   fork packaging verifier. Build for this host. On macOS, preserve the stamp
   with the direct electron-builder commands below; do not use pnpm build:mac
   or the Apple-credential-dependent release path.
5. Before replacing the app, report the artifact's exact version and commit.
   Verify the bundle, packaged metadata and CLI agree; check the fork update
   configuration and the macOS signature.
6. Back up saved state and the previous app. Quit Orca, then install. If normal
   quit fails, explain the risk to unsaved state before force quitting unless
   that fallback is already authorized. Confirm the installed identity.
7. Explain update behavior for this artifact: a correctly configured current
   fork build stays on SwapLabs. macOS ad-hoc releases require manual installation.
   Older single-source builds still offer upstream updates; accepting one loses
   the fork patches. There is no in-app setting to disable periodic checks.
8. Update the fork wiki's Release notes and installed-build/verification record.
   Name the comparison baseline, summarize included changes and known limits,
   publish the wiki commit, and link it in the final report.

Do not edit appId, productName, packageName or the publish block as a build step.
```

## Prepare the integration branch

For a new checkout, clone `SwapLabsInc/orca`. Set `origin` to that fork and `upstream` to
`stablyai/orca`, then work in a clean tree:

```bash
set -euo pipefail
git remote -v
# Only if upstream is missing:
# git remote add upstream https://github.com/stablyai/orca.git
git fetch upstream --tags
git fetch origin
git checkout swaplabs/main
git merge --ff-only origin/swaplabs/main
test -z "$(git status --porcelain)"
git merge-base --is-ancestor origin/main HEAD
orca-fork-ops status --mirror origin/main
```

`--mirror origin/main` avoids reading an old local `main` checked out in another worktree. Do not
switch to or edit another worktree to repair that local ref. If the canonical mirror needs syncing,
follow the fork-operations skill's sync procedure; never merge integration changes back into `main`.

The status command classifies patch/PR matches and reports merge resolutions separately. “Local
forever” means no upstream match was found, not necessarily that a commit is intended to stay local.
Read its prefix and scan-limit warnings before interpreting the counts.

## Stamp and configure the build

Keep these exports in the **same shell** as compilation and packaging. The assignments precede
`export` so an assignment failure is not hidden by a successful `export` command.

```bash
set -euo pipefail
export ORCA_BACKGROUND_LAUNCH=1
unset ORCA_MAC_RELEASE ORCA_MAC_HOURLY ORCA_MAC_DAILY ORCA_MAC_ADHOC
unset ORCA_WIN_HOURLY ORCA_WIN_DAILY ORCA_WIN_ADHOC ORCA_BUILD_IDENTITY

build_revision=7  # Example: next manual revision after rev 6; choose the next unused number.
build_stamp=$(date -u +%Y%m%d%H%M)
identity=$(orca-fork-ops build-version --mirror origin/main --delta "${build_stamp}.${build_revision}" --json)
ORCA_LOCAL_BUILD_VERSION=$(jq -er .localBuildVersion <<<"$identity")
ORCA_BUILD_COMMIT=$(git rev-parse --short=12 HEAD)
export ORCA_LOCAL_BUILD_VERSION ORCA_BUILD_COMMIT

export ORCA_RELEASE_SOURCES='[{"id":"upstream","label":"Orca upstream","repo":"stablyai/orca","prereleaseIdentifier":null},{"id":"swaplabs","label":"SwapLabs","repo":"SwapLabsInc/orca","prereleaseIdentifier":"swaplabs"}]'
export ORCA_PUBLISH_OWNER=SwapLabsInc
export ORCA_PUBLISH_REPO=orca
```

`build-version` refuses a dirty tree, a stale mirror, or integration missing the mirror. If the
owner has explicitly accepted a stale mirror, add **`--allow-stale-mirror`** to that command.
This exception does not permit building a dirty tree, a topic branch, or integration without the
selected mirror. `set -euo pipefail` ensures a refusal stops the build.

Current packaging requires **`<base>-swaplabs.<YYYYMMDDHHMM>[.<delta>]`**. Choose a numeric delta
for manual revisions, for example `1.4.197-swaplabs.202609251906.5`. The titlebar uses the final
segment and displays `SwapLabs/5`. Older tooling allowed `.local`; updated fork tooling enforces a
numeric final segment. Do not use `.local` for these numbered builds. Returning to the old
`swaplabs.resume.4` spelling would require changing the packaging
policy and addressing version ordering; it is not necessary to obtain a numbered titlebar.

The timestamp uses UTC and precedes the revision so successive timestamped builds sort by time.
The public pipeline checks that each release advances over the last published fork version. A
manual rebuild is not a release: these instructions create no tag and publish nothing.

## Build for the host

Install both dependency sets; the desktop build bundles the mobile web app too:

```bash
pnpm install --frozen-lockfile
pnpm --dir mobile install --frozen-lockfile
```

An ordinary root install covers the host OS/CPU. Cross-architecture packaging requires
`pnpm install:release` before packaging; see the repository's
[install policy](https://github.com/SwapLabsInc/orca/blob/30875b577ddf/docs/reference/pnpm-install-policy.md).

### macOS

Use ad-hoc signing without Apple release credentials:

```bash
unset CSC_LINK CSC_KEY_PASSWORD APPLE_ID APPLE_APP_SPECIFIC_PASSWORD APPLE_TEAM_ID
export CSC_IDENTITY_AUTO_DISCOVERY=false
node config/scripts/verify-swaplabs-packaging.mjs
pnpm run build:desktop
pnpm run build:computer-macos
pnpm run build:keyboard-layout-macos
pnpm run build:notification-status-macos
pnpm run ensure:electron-runtime
pnpm exec electron-builder --config config/electron-builder.config.cjs --mac dmg:arm64 zip:arm64 -c.mac.identity=- --publish never
```

This invocation builds **Apple Silicon only**. On an Intel Mac, substitute `dmg:x64 zip:x64`.
Specify the architecture on each target: `--mac --arm64` alone does not override the explicit
x64/arm64 target lists in this config. Omitting explicit targets builds both architectures and
therefore needs the cross-architecture install.

`-c.mac.identity=-` explicitly ad-hoc signs the app. It is not Developer ID signing or
notarization. `CSC_IDENTITY_AUTO_DISCOVERY=false` alone would skip signing the outer app.
Gatekeeper may require explicit approval when opening a downloaded build.

Do **not** use `pnpm build:mac`: its wrapper overwrites the fork stamp with a local version.
`pnpm build:mac:release` requires Apple signing and notarization credentials and is not this path.

Keep build backups outside packaged input. At this revision, electron-builder does not exclude
Conductor's `.context` directory just because Git ignores it. The rev 6 packaging wrapper appended
`!.context{,/**/*}` to the existing `files` exclusions; the extracted ASAR was checked to contain
no `.context` entries. This was a local packaging override, not a committed application fix.

### Linux

After the shared exports and dependency installs:

```bash
node config/scripts/verify-swaplabs-packaging.mjs
pnpm build:linux  # Set ORCA_LINUX_BUILD_ARCH=arm64 for arm64.
```

The checked-in fork workflow has separate required Linux x64 and arm64 legs. The September 25
rollout validated its Linux x64 AppImage on minidev-alex1; Linux arm64 was not tested locally.

### Windows

Build on a Windows host with the equivalent exported identity. The current fork CI has no Windows
leg. `@vscode/windows-process-tree` is Windows-only and packaging checks its presence. The default
publisher identity is `SignPath Foundation`; unsigned fork updates cannot satisfy that signature
check. Do not change the signing identity as an incidental build workaround.

## Verify, back up, and install

Before replacing Orca, verify the artifact itself, not just the requested environment variables:

1. Record its complete fork version and commit. On macOS, inspect `Contents/Info.plist`,
   `Contents/Resources/orca-local-build.json`, and the package metadata inside `app.asar`. A bare
   upstream version means the fork stamp was lost.
2. Verify the packaged `app-update.yml` points to `SwapLabsInc/orca` and the compiled app includes
   the configured release registry. The pre-build packaging verifier checks the input config;
   inspecting the artifact checks the output.
3. On macOS, run `codesign --verify --deep --strict` on the extracted app. Preserve the previous
   app and back up saved profiles/session state before replacement.
4. Request normal quit. If it fails with “session snapshot could not be saved”, do not claim that
   copying files saves in-memory changes. Force quit only with an authorized fallback.
5. Install the artifact over the existing Orca, then verify its version/commit and CLI version
   again. Leave the app closed unless launching is requested. Agent-launched checks use
   `ORCA_BACKGROUND_LAUNCH=1`.

### Installed builds

These are local build records, not confirmation that matching public releases were published.

| Revision | Full version | Integration commit |
| --- | --- | --- |
| Rev 6 (macOS arm64, 25 September 2026) | `1.4.197-swaplabs.202609252113.6` | [`35567ddd7089`](https://github.com/SwapLabsInc/orca/commit/35567ddd7089) |
| Rev 5 | `1.4.197-swaplabs.202609251906.5` | [`30875b577ddf`](https://github.com/SwapLabsInc/orca/commit/30875b577ddf) |
| Rev 4 | `1.4.197-swaplabs.202609251728.4` | [`b6a4bf8ff98d`](https://github.com/SwapLabsInc/orca/commit/b6a4bf8ff98d) |
| Rev 2 | `1.4.197-swaplabs.resume.2` | [`683b94227b88`](https://github.com/SwapLabsInc/orca/commit/683b94227b88) |

On 25 September 2026, **minidev-alex1 (Linux x64)** was installed from
[`swaplabs-v1.4.197+202609252008`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.197%2B202609252008),
reporting `1.4.197-swaplabs.202609252008`. Its release body identifies the same `35567ddd7089`
commit as Mac rev 6; the CI timestamp and manual revision are different build identities.

Rev 6 includes upstream through `acf8e679ea69`; rev 5 included `01ed4b92f7`. Numbered manual suffixes are enforced by
[SwapLabs tooling PR #110](https://github.com/SwapLabsInc/SwapLabs/pull/110), which has merged.
Update the installed skills checkout to pick it up; the tool does not allocate a global counter.

### Verification record

**Rev 6, 25 September 2026:** frozen dependency installs, desktop typechecks/build, native helper
builds, packaging guards and strict ad-hoc code-signature verification passed. The DMG's bundle,
ASAR metadata, build manifest and packaged CLI agreed on the version and commit, as did the
installed app. The update feed points to SwapLabs, with both configured release sources present.
No Apple Developer ID signature or notarization was added. The app was left closed after installation.

The minidev rollout verified the published AppImage's SHA-512 through Ansible, enabled login-user
lingering and read the fork version from the **running daemon's mount**. The daemon runs under
`/user.slice/user-1000.slice/user@1000.service/app.slice/orca-daemon-*.scope`, outside
`orca-serve.service`. A `sleep 100000` process and the daemon kept the same PIDs/start times across
a second service restart; the same pane then accepted a command and returned its output. The old
AppImage mount remained readable. A second Ansible run made **zero changes**. This tests service
restarts, not full VM reboots or automatic agent recovery.

Closing the test pane afterward returned `terminal_stop_unverifiable` and the daemon exited.
Orca respawned a daemon from the new service's mount, again reporting the fork version and using
a separate user scope. The probe processes were gone and the service remained active. This
cleanup failure is unresolved; the successful restart/command exchange does not establish that
every terminal lifecycle operation is reliable.

Saved state, the host's SQLite database, the prior AppImage/service and the prior Mac app were
backed up. Coordinators checkpointed and pushed before the initial host restart stopped their
old terminals. The Mac needed the authorized force-quit fallback, so the snapshot-save error is
still unverified. Build backups were excluded from the final ASAR after the initial packaging
attempt exceeded ASAR's size limit. The native-module warm-up described below was retained.

Fork status: 42 non-merge commits carried, 0 matched upstream, 2 pending upstream and 40 with no
upstream PR match. The report separately identified one merge carrying resolutions and 17 commits
without `LOCAL:` prefixes; its closed-PR scan stopped at five pages. These limits still apply.

**Earlier rev 5 verification:**

The September 25 macOS arm64 rev 5 artifact passed these checks and was installed:

- **61 tests across five files:** Settings update controls, release-source listing, cross-source
  installation rules and build-channel selection.
- **Build and packaging:** desktop typechecks, native helper builds, packaging guards, bundled
  daemon startup and strict code-signature verification.
- **Artifact and installed identity:** bundle metadata, package metadata and CLI agreed on the
  version and commit. `app-update.yml` named `SwapLabsInc/orca`; the compiled app included both
  release sources.

Packaging used a bounded first-load warm-up because macOS native module validation took about
30 seconds, exceeding the normal 10-second check. The original packaging checks passed unchanged
after the warm-up.

Saved state and the previous app were backed up. Orca did not exit after the normal quit request,
so the authorized force-quit fallback was used. The installed app was verified and left closed.
This does not establish that **“session snapshot could not be saved”** is fixed. Backups of saved
state cannot preserve changes held only in memory.

Full desktop/mobile flows, recovery after a real host restart, and successful public CI publication
were not verified during that rev 5 installation. Earlier September 23 test-failure and SSH/resume
notes were not revalidated against this build.

## Update behavior

Starting with rev 5, **Settings → Updates** lists each configured release source separately and
marks the running source **Current source**. Use its **Download** control when an in-app install is
supported, or **Open download page** for a manual install. The running source's current/older listed
build is not offered as a new download. An already staged build remains selected: in-app downloads
and **Check for Updates** wait, while manual download-page links remain usable. See
[rev 5 release notes](Release-notes#rev-5).

The new release-source code and the environment above change the old upstream-update behavior:

- **Current, correctly configured fork builds:** routine checks select `SwapLabsInc/orca`. An
  unrecognized running version does not fall back to upstream. A release needs matching version
  metadata and an asset for the current platform/CPU before it becomes installable.
- **macOS fork releases:** the workflow publishes ad-hoc DMGs for manual download, without a macOS
  updater manifest. Install a newer DMG manually or rebuild. In-app cross-source installs on macOS
  and Windows are refused because their signing identities differ.
- **Older builds, including rev 2, or builds compiled without the fork registry:** the updater
  checks `stablyai/orca` every 24 hours. Accepting an upstream release replaces the fork patches.
  Decline those prompts and install a properly configured fork build manually.

The periodic check remains on a 24-hour cadence, automatic downloading is disabled, and there is
no in-app switch to turn the check off. A version suffix alone does not configure the source.

## Keeping current

Fetch both remotes and follow the **sync procedure in the `orca-fork-ops` skill** when the canonical
mirror or integration branch needs updating. `main` stays a pure mirror; it merges into
`swaplabs/main`, never the reverse. Build only the clean, updated integration branch.

The checked-in [fork workflow](https://github.com/SwapLabsInc/orca/blob/30875b577ddf/docs/reference/swaplabs-fork-builds.md)
triggers on pushes to `swaplabs/main`, skips an already released head, and publishes fork prereleases.
The rev 6 host rollout used a published CI AppImage from the same source commit as the Mac build.
macOS users still install the DMGs manually.

Update [Release notes](Release-notes) after every sync, build and installation. Compare against the
previous recorded commit, keep unbuilt sync changes under **Unreleased**, and record exact versions,
targets and validation results when installed. A no-op sync needs only a check that the notes are
current. Commit and push the separate wiki repository before reporting documentation complete.

Dropping patches upstream has accepted is a separate operation. `orca-fork-prune` prepares a
replacement integration branch and never pushes it. Review merge resolutions and the fork's branch
rewrite policy before promoting such a replacement; a normal sync does not authorize a force-push.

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
