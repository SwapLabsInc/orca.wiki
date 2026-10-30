Installation record updated 2026-10-30 for signed CI release `1.4.214-swaplabs.202610301022`, integration commit `0d270950b70c`. Earlier build records are retained below.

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
   fork build stays on SwapLabs. On macOS, only builds signed with the SwapLabs
   Orca certificate update themselves in-app; a local ad-hoc build does not.
   Older single-source builds still offer upstream updates; accepting one loses
   the fork patches. There is no in-app setting to disable periodic checks.
8. Update the fork wiki's Release notes and installed-build/verification record.
   Name the comparison baseline, summarize included changes and known limits,
   publish the wiki commit, and link it in the final report.

Do not edit appId, productName, packageName or the publish block as a build step.
```

## Install on macOS from a release (recommended)

Most Macs should install a **signed CI release**, not a local build. The fork's CI signs every
macOS build with the self-signed **SwapLabs Orca** certificate and publishes, per architecture, a
DMG, a zip and an Ed25519-signed update manifest. With the in-app self-updater
([fork PR #16](https://github.com/SwapLabsInc/orca/pull/16)), a Mac running a signed build installs
later SwapLabs releases in place: it verifies the manifest signature, checksum, bundle ID, version
and signing identity, swaps the app on restart and rolls back if the new build doesn't start.

**The first install on each Mac is manual.** The build already on the Mac (upstream, or an older
ad-hoc fork build) doesn't contain the self-updater, so it can't install the first signed build
itself. After that one install, updates happen in-app.

### Install it with an agent (example prompt)

Give this to an agent in **Terminal or over SSH, not inside Orca**: quitting Orca ends an agent
running in it.

```text
Install the newest signed SwapLabs Orca release on this Mac. This is the one-time
manual install; later SwapLabs releases install themselves in-app.

1. Detect the architecture (uname -m: arm64 -> arm64, x86_64 -> x64). Find the
   newest swaplabs-v* prerelease on SwapLabsInc/orca that lists
   orca-macos-<arch>.dmg, swaplabs-update-mac-<arch>.json and its .sig. It must
   be swaplabs-v1.4.214+202609291918 or newer: older builds cannot find their
   own updates (fork PR #27). Download the DMG with gh release download -R
   SwapLabsInc/orca.
2. Tell me the tag and version you are about to install.
3. Quit Orca (osascript -e 'quit app "Orca"'). If it does not quit, explain the
   risk to unsaved state and ask me before force-quitting.
4. Move the current /Applications/Orca.app to ~/Orca-previous-<YYYYMMDD>.app.
   Mount the DMG, copy Orca.app into /Applications, and unmount.
5. Before opening it, verify:
   codesign --verify --deep --strict /Applications/Orca.app; the Authority is
   "SwapLabs Orca"; the signing certificate's SHA-256 is
   4d3b0e27cb1fd090b60f1eea57816660221f6b26962055b635257f87b3797f22; and
   codesign -d -r- shows a certificate-based designated requirement, not cdhash.
   If anything differs, restore the backup and stop.
6. Remove quarantine (xattr -dr com.apple.quarantine /Applications/Orca.app) and
   open Orca.
7. Report the installed CFBundleShortVersionString and the release tag. Remind me
   to re-grant Accessibility, Screen Recording and file access if macOS asks
   (once per Mac), and to confirm Settings -> Updates shows SwapLabs as the
   Current source.
```

### Install it by hand

1. Open the newest `swaplabs-v…` prerelease on the
   [releases page](https://github.com/SwapLabsInc/orca/releases) and download the DMG for your Mac:
   `orca-macos-arm64.dmg` (Apple Silicon) or `orca-macos-x64.dmg` (Intel). Use a release that also
   lists `swaplabs-update-mac-<arch>.json` and `.json.sig`, and is
   `swaplabs-v1.4.214+202609291918` or newer. Older releases predate signing, lack the in-app
   self-updater, or can't find their own updates ([fork PR #27](https://github.com/SwapLabsInc/orca/pull/27)),
   so they won't update themselves.
2. Quit Orca (see the quit caveats under [Verify, back up, and install](#verify-back-up-and-install)),
   then drag **Orca** from the DMG over `/Applications/Orca.app`.
3. Check the app is the genuine SwapLabs build before opening it:

   ```bash
   codesign --verify --deep --strict /Applications/Orca.app && echo "signature ok"
   codesign -dvv /Applications/Orca.app 2>&1 | grep '^Authority='   # Authority=SwapLabs Orca
   d=$(mktemp -d) && codesign -d --extract-certificates="$d/c" /Applications/Orca.app 2>/dev/null \
     && shasum -a 256 "$d/c0" && rm -rf "$d"
   ```

   The certificate hash must be
   `4d3b0e27cb1fd090b60f1eea57816660221f6b26962055b635257f87b3797f22`. Stop if it differs.
4. Open it. The certificate isn't Apple-issued, so macOS blocks the first launch: open
   **System Settings → Privacy & Security** and choose **Open Anyway** for Orca. Alternatively,
   after step 3 passes, run `xattr -dr com.apple.quarantine /Applications/Orca.app`.
5. Grant the permissions macOS asks for again (Accessibility, Screen Recording, file access). This
   happens **once per Mac**, because the signer changed. Later in-app updates keep the same signer,
   so the grants carry over.
6. Confirm the titlebar shows **SwapLabs** and **Settings → Updates** shows **SwapLabs** as
   **Current source**.

An agent can do steps 1–3 and the swap for you over SSH or from a plain Terminal. It shouldn't run
inside Orca on the same Mac, because quitting Orca ends its own session. The permission prompts
in step 5 need a person.

### Signing material

The certificate (`.p12` and its password) and the Ed25519 update-signing key live in 1Password as
**"Orca SwapLabs Mac signing (2026-09-28)"**, and in the repository's Actions secrets
`SWAPLABS_MAC_CERT_P12`, `SWAPLABS_MAC_CERT_PASSWORD` and `SWAPLABS_UPDATE_SIGNING_KEY`. The public
key is the Actions variable `SWAPLABS_UPDATE_PUBLIC_KEY`
(`2eShbmRYrxTKQut8duaRUZ9bnlFu548BOgRGsMqIzaA=`). The certificate is valid for ten years from
28 September 2026. Losing it, or rotating either key, means every Mac needs the manual first
install again; `config/scripts/swaplabs-mac-signing-setup.mjs` generates replacements.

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

For everyday use, install a signed release instead (see
[Install on macOS from a release](#install-on-macos-from-a-release-recommended)). A local build is
for testing a change before it's merged. It is ad-hoc signed, so it **doesn't update itself**, and
switching between it and a signed build makes macOS ask for permissions again. To install a signed
release over it later, repeat the manual first install.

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

**Signed CI release installed on 30 October 2026:** Anatolies-MacBook-Pro (macOS arm64) has
`1.4.214-swaplabs.202610301022`, from
[`swaplabs-v1.4.214+202610301022`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610301022),
source [`0d270950b70c11e833b2a0625f0a53c7efba7107`](https://github.com/SwapLabsInc/orca/commit/0d270950b70c11e833b2a0625f0a53c7efba7107).
It includes upstream through `c610633ed0194daa06c5e2c9bc4cb3c825ceb55a` and replaces stock Orca
`1.4.245`, whose build commit `219e99984631` it contains. This Mac has minidev-tolie1 saved as a
remote runtime. This installation used the published artifact; it did not build or change source.

**30 October 2026, minidev-tolie1 (Linux x64):** server version
`1.4.214-swaplabs.202610301022`, release
[`swaplabs-v1.4.214+202610301022`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610301022),
source [`0d270950b70c11e833b2a0625f0a53c7efba7107`](https://github.com/SwapLabsInc/orca/commit/0d270950b70c11e833b2a0625f0a53c7efba7107).
Applied the repository's Orca role at merged [SwapLabs PR #278](https://github.com/SwapLabsInc/SwapLabs/pull/278)
(`b607ea85576ac0b7ae8d2076a8b736809c804c34`), limited to this host. The previous upstream
AppImage is retained as `/opt/orca/orca-linux.pre-278.AppImage`. The hourly fork updater is
now enabled. No Mac installation or desktop pairing was performed.

**Signed CI release installed on 30 September 2026:** kiwiM5 (macOS arm64) has
`1.4.214-swaplabs.202609301707`, from
[`swaplabs-v1.4.214+202609301707`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202609301707),
source [`0727f8ed9d7fe760660b4896f5ae103728aa9496`](https://github.com/SwapLabsInc/orca/commit/0727f8ed9d7fe760660b4896f5ae103728aa9496).
It includes upstream through `d2dbe2c385c30fb02be12dceb71fc5f19a560ecc` and replaces stock
Orca `1.4.217`. This installation used the published artifact; it did not build or change source.

The following are earlier local build records, not confirmation that matching public releases were published.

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

**Signed CI release, 30 October 2026 (Anatolies-MacBook-Pro, macOS arm64):**

- The DMG, update manifest and detached signature matched their GitHub SHA-256 digests.
  The manifest's Ed25519 signature verified against the public key documented above.
- The staged and installed app passed `codesign --verify --deep --strict`. The signing authority
  is `SwapLabs Orca`, the certificate SHA-256 matches the pinned value above, and the designated
  requirement names the certificate leaf rather than a `cdhash`. That requirement's SHA-256 also
  matches the signed manifest's `designatedRequirementSha256`. `spctl` rejects the app, as
  expected without an Apple Developer ID signature or notarization; the downloaded files carried
  no quarantine attribute.
- `Info.plist`, ASAR package metadata, the build manifest and the installed CLI agree on
  `1.4.214-swaplabs.202610301022`; the build manifest records commit `0d270950b70c`.
  `app-update.yml` points to `SwapLabsInc/orca`, and the compiled main and renderer code contain
  the SwapLabs release-source registry. The release, `origin/swaplabs/main` and a fresh checkout
  named the same full commit.
- The operator quit stock Orca normally; no force quit was used. Before the quit, five SQLite
  databases were copied with SQLite's online backup and the state directory was copied without
  caches; after the quit, the state and databases were copied again. The SQLite copies passed
  `quick_check`. The stock app is at `~/Orca-previous-20261030.app` and the backups are in
  `~/Orca-previous-20261030-state/`.
- One Claude session was running in an Orca terminal. The terminal daemon (protocol 54) and that
  Claude process kept their PIDs across the quit and install. The new build, also protocol 54,
  reattached the same terminal (`session-attached` in `daemon.log`); no input was sent to it.
  About 30 seconds after the relaunch, that terminal was closed from the app (`operator_close`):
  the session exited with code 0, no processes remained under the daemon, and the daemon kept
  running.
- The installed app was reopened, and its runtime reported ready in about 8 seconds. The new CLI
  reached the saved minidev-tolie1 runtime (`ready`, `connected`). Permission prompts, the
  Settings → Updates display, in-app update and rollback were not checked.

The read-only `orca-fork-ops status` check carried 92 non-merge commits: 0 matched upstream,
0 matched a pending upstream PR, and 92 had no upstream PR match, compared with 66 in the
30 September record. It also found 15 merges carrying resolutions and 30 commits without
`LOCAL:` prefixes. It scanned 6537 upstream commits and stopped after five pages of closed PRs,
so this is not proof that all 92 changes are permanently local. The release's upstream base
(`c610633ed019`) was 16 commits behind `upstream/main` (`564d20854e1`) when checked. This
operation installed the newest signed fork release without syncing or rebuilding its source.

**30 October 2026, minidev-tolie1:**

- Ansible completed with 23 successful tasks, 7 changed, and no failures or unreachable hosts.
  The installed AppImage's SHA-512 matches the repository pin; running server package metadata
  reports `1.4.214-swaplabs.202610301022`. No macOS signing or notarization check applies to this
  Linux host rollout.
- `orca-serve` is active and listening on port 6768. The updater timer is active and enabled;
  its first service run completed successfully and reported the installed pin current.
- All 16 preexisting Claude PIDs survived both the install restart and a second service restart.
  The existing daemon (PID 1821, bundle `0.1.0+033018f7660d`) stayed in
  `/user.slice/user-1000.slice/user@1000.service/app.slice/orca-daemon-b2c38b68-8c9c-4449-9dcc-a488597fe1f6.scope`,
  with lingering enabled. Its extracted Node runtime remained usable after the old AppImage's
  mount became disconnected. This verifies continuity, not adoption of the new daemon bundle.
- A disposable terminal's shell and `sleep 100000` kept their PIDs across the second restart.
  Once the runtime was ready, the same terminal accepted a command and returned
  `PR278_TERMINAL_SURVIVED`. Closing it succeeded, and both probe processes were gone.
- Desktop matching/pairing, full VM reboot, and new daemon-side fixes remain unverified.
  The existing daemon was deliberately preserved with its live sessions.

**Signed CI release, 30 September 2026 (kiwiM5, macOS arm64):**

- The DMG, update manifest and detached signature matched their GitHub SHA-256 digests.
  The manifest's Ed25519 signature verified against the public key documented above.
- The staged and installed app passed `codesign --verify --deep --strict`. The signing authority
  is `SwapLabs Orca`, the certificate SHA-256 matches the pinned value above, and the designated
  requirement names the certificate rather than a build-specific `cdhash`. This is self-signed,
  with no Apple Developer ID signature or notarization.
- `Info.plist`, ASAR package metadata, the build manifest and installed CLI agree on
  `1.4.214-swaplabs.202609301707`; the build manifest records commit `0727f8ed9d7f`.
  `app-update.yml` points to `SwapLabsInc/orca`, and the compiled app contains the SwapLabs
  release-source registry. The public tag and `swaplabs/main` both named the full source commit
  when checked.
- Orca was confirmed closed before replacement; no force quit was used. Saved profiles, session
  state and SQLite backups were preserved. The stock app is at `~/Orca-previous-20260930.app`;
  the state backup and installation receipt are in the workspace's
  `.context/fork-install-20260930/` directory. Quarantine was removed only from the verified app.
- The installed app was left closed. No rendered UI, permission prompts, in-app update/rollback,
  terminal lifecycle or host restart checks were run. No other host was changed. The earlier
  snapshot-save and terminal-cleanup issues remain unverified.

The read-only `orca-fork-ops status` check carried 66 non-merge commits: 0 matched upstream,
0 matched a pending upstream PR, and 66 had no upstream PR match, compared with 42 carried in
the rev 6 record. It also found four merges carrying resolutions and 17 unlabelled commits.
This is not proof that all 66 changes are permanently local: the scan lacked two commits from
upstream PR #22925 and stopped after five pages of closed PRs. It scanned 637 upstream commits
through `cfe4c633eb`; the release's upstream base was 17 commits behind that head. This operation
installed the newest signed fork release without syncing or rebuilding its source.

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
- **macOS fork releases:** since the signing secrets were added on 28 September 2026, CI signs
  macOS builds with the SwapLabs Orca certificate and publishes a signed update manifest next to
  each DMG and zip. [PR #16](https://github.com/SwapLabsInc/orca/pull/16) is merged: a Mac
  running a current signed build downloads requested SwapLabs releases in the background and
  installs them on **Restart to update** or the next quit, with rollback if the new build does
  not start. Start with `swaplabs-v1.4.214+202609291918` or newer, which includes the feed fix.
  On any ad-hoc or older build, install a signed DMG manually first. In-app installs **between**
  sources (SwapLabs ↔ upstream) are still refused on macOS and Windows, because the signers
  differ; use **Open download page**.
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
Macs install a current signed DMG manually once, then follow SwapLabs releases in-app.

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
