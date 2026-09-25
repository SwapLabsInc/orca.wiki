As of 2026-09-25, at integration commit [`30875b577ddf`](https://github.com/SwapLabsInc/orca/commit/30875b577ddf).

The SwapLabs fork improves recovery of agent sessions and remote work, and now carries its own
release-source selection and build pipeline. It still installs as **Orca**, replacing the existing
app under `com.stablyai.orca`.

## Changes since rev 4 (rev 5)

Rev 5 is **`1.4.197-swaplabs.202609251906.5`**, built from `30875b577ddf`.
The previous installation was **`1.4.197-swaplabs.202609251728.4`**, at `b6a4bf8ff98d`.
The [comparison since rev 4](https://github.com/SwapLabsInc/orca/compare/b6a4bf8ff98d...30875b577ddf)
contains **12 commits: 4 fork commits, 6 upstream commits and 2 merges**.

### Download and update buttons

**Yes: rev 5 includes the new Settings → Updates buttons**, from
[fork PR #14](https://github.com/SwapLabsInc/orca/pull/14). Rev 4 had the release-source backend,
but did not yet include these controls.

- Each configured release source gets its own download control, and the running source is marked
  **Current source**. A source that cannot be installed in-app offers **Open download page**.
- The running source does not offer its current or an older listed version as a new download.
  A failure to list one source does not hide the other source's result.
- A staged download keeps its selected version and source. Further in-app downloads and
  **Check for Updates** wait until it is handled; download-page links remain usable.
- A local-build offer is kept separate from the release-source buttons.

These buttons preserve platform installation rules. On this Mac, switching to upstream opens a
download page; it does not bypass the signing restrictions. Fork CI currently supplies manual DMGs
without a macOS updater manifest. A fork row can remain unavailable when there is no newer,
installable release; installing this local build does not publish one.

### Upstream fixes added in this sync

- Leaving a native chat releases it so its idle timer can start
  ([#22801](https://github.com/stablyai/orca/pull/22801)).
- A chat stays alive while subagents or background commands are still running
  ([#22794](https://github.com/stablyai/orca/pull/22794)).
- Claude chat can start again after its root process exits with descendants whose status cannot
  be verified ([#22802](https://github.com/stablyai/orca/pull/22802)).
- A single terminal pane has a close button
  ([#22770](https://github.com/stablyai/orca/pull/22770)).
- Spanish, French, Japanese, Korean and Chinese translations cover 85 additional keys
  ([#22746](https://github.com/stablyai/orca/pull/22746)).
- Unused native-chat terminal handoff code was removed
  ([#22783](https://github.com/stablyai/orca/pull/22783)).

The mirror and integration were synced through upstream commit `01ed4b92f7` before this build.

## Changes since rev 2

The [full comparison from rev 2 through rev 5](https://github.com/SwapLabsInc/orca/compare/683b94227b88...30875b577ddf)
contains **93 commits: 26 fork commits, 55 upstream commits and 12 merges**. It includes the rev 5
changes above and the earlier changes below. Counts describe commits, not distinct fixes.

### Earlier changes: rev 2 to rev 4

Rev 2 means **`1.4.197-swaplabs.resume.2`**, built from
[`683b94227b88`](https://github.com/SwapLabsInc/orca/commit/683b94227b88). The
[comparison through `b6a4bf8ff98d`](https://github.com/SwapLabsInc/orca/compare/683b94227b88...b6a4bf8ff98d)
contains **81 commits: 22 fork commits, 49 upstream commits and 10 merges**. These counts describe
commits, not distinct fixes.

#### Fork changes added by rev 4

| Change | What it fixes or adds |
| --- | --- |
| Auto-resume distinguishes typing from terminal reports | After a host restart, mouse motion or focus reports could mark a pane as in use and consume its only recovery attempt. Recovery now checks actual keystrokes, IME input and paste, excluding mouse/focus protocol traffic. See [the fix](https://github.com/SwapLabsInc/orca/commit/8700b70a5960). |
| Updates stay with the running build's release source | Correctly packaged SwapLabs builds select `SwapLabsInc/orca` for routine checks. They do not silently fall back to upstream when the running version is unrecognized. See [the source registry change](https://github.com/SwapLabsInc/orca/commit/31241cd09e). |
| Releases must have matching update metadata | The updater checks the manifest's version, repository and platform/CPU assets before offering an install. Explicit build selections use the same source rules; macOS and Windows refuse in-app switches between differently signed sources. Missing or mismatched metadata is refused. |
| The fork has a build and publish workflow | Pushes to `swaplabs/main` trigger a dedicated workflow. Linux builds supply updater manifests; macOS builds are ad-hoc signed, unnotarized, manual-download DMGs. There is no Windows CI leg. A version-order check prevents publishing a build that would not advance over the last published fork version. See [pipeline details](https://github.com/SwapLabsInc/orca/blob/b6a4bf8ff98d/docs/reference/swaplabs-fork-builds.md). |
| The titlebar identifies the base and revision | The former `Orca (SwapLabs)` label now includes the upstream base and the final version segment. A version ending in `.4` displays `Orca 1.4.197 (SwapLabs/4)` where the app-name label is shown. See [the titlebar change](https://github.com/SwapLabsInc/orca/commit/120f528ead). |

The remaining fork commits harden these paths, update the translation catalog, and add packaging
and mobile terminal regression coverage.

#### Upstream improvements added by rev 4

These came from `stablyai/orca`; they are included in the fork, rather than exclusive to it.

- **Terminal recovery and rendering:** durable checkpoints follow the live terminal; dead programs
  no longer leave input modes armed; resizing preserves the correct visible rows and alternate-screen
  output; restarting Codex replaces its process instead of reattaching the old one.
- **Native chat:** sessions that were working offer a resume with activity context; an empty Codex
  chat reopens after restart; Claude startup no longer has a fixed deadline and Retry starts fresh.
  Model pickers appear immediately, older messages load automatically, and sent messages gain a copy
  button.
- **Agent status and history:** cancellation no longer hides live work, Pi subagent workflows no
  longer pin panes on working, Claude API errors end the affected helper turn, and child-work records
  describe their activity and outcome. Older Pi sessions appear in workspace/project history.
- **Search and skills:** ripgrep is bundled for local, WSL and SSH search; symlinked provider skill
  roots are recognized.
- **Mobile:** browser streaming recovers when returning to the app, slow-phone rendering and double
  taps are handled better, terminal bottom rows remain above the command dock, and paired machines
  can be named.
- **Other additions:** ZCode agent support; notebook setup can create a virtual environment when
  system pip is restricted; feedback can fall back to a text-only report when screenshots are too
  large.

The comparison above links the individual upstream PRs and implementation commits.

## Fixes already present in rev 2

These remain part of the fork; they are not new in this update.

| Fix | What it is intended to do | Original fork PR |
| --- | --- | --- |
| Agent sessions auto-resume after a host restart | Recover the agent session when its execution host returns, rather than leaving a dead pane. | [#6](https://github.com/SwapLabsInc/orca/pull/6) |
| A pane keeps its resume handle | Clear a resume handle only when the host explicitly says it is void; loss of contact does not discard it. | [#1](https://github.com/SwapLabsInc/orca/pull/1) |
| Delegated workers nest in the sidebar | Place a delegated worker under its coordinator. | [#4](https://github.com/SwapLabsInc/orca/pull/4) |
| Unreachable hosts no longer trap projects | Allow removal of a project whose host is unreachable. | [#3](https://github.com/SwapLabsInc/orca/pull/3) |
| An unknown host is not assumed to be SSH | Park an unprovable connection locally instead of guessing an SSH host. | [#5](https://github.com/SwapLabsInc/orca/pull/5) |

## Build identity and updates

Manual builds should end in a numbered revision: **`<base>-swaplabs.<UTC timestamp>.<revision>`**.
For example, `1.4.197-swaplabs.202609251906.5` displays revision 5 in the titlebar. The timestamp is
required by the current packaging verifier and keeps timestamped builds ordered. `.local` was an
optional label on one manual build, not a required suffix. Use `.6`, `.7`, and so on for subsequent
manual revisions. The older `swaplabs.resume.2` format is the historical baseline, not the current
packaging format. [SwapLabs tooling PR #110](https://github.com/SwapLabsInc/SwapLabs/pull/110)
adds CLI enforcement of the numeric final segment and has merged. Update the installed skills
checkout to pick it up; it does not allocate a global counter.

**The old upstream-update warning needs qualification.** Rev 2 and other single-source builds
check upstream every 24 hours; accepting an upstream update replaces the patched app. There is no
in-app switch to disable that check. The current build, compiled with the fork's release registry
and publish configuration, instead keeps routine checks on **SwapLabs**. Automatic downloading is
still disabled. Current macOS fork releases have no installable updater manifest: download and
install the DMG manually, or rebuild. Do not assume an older build acquired this behavior merely
because its version contains `swaplabs`.

## Verification and remaining limits

For rev 5, **61 tests across five files passed**, covering the Settings update controls, listing
release sources, cross-source installation rules, and build-channel selection. These are automated
component/backend tests, not an interactive desktop walkthrough.

The September 25 macOS arm64 rev 5 build, **`1.4.197-swaplabs.202609251906.5`** at
`30875b577ddf`, was packaged and installed. The desktop build/typechecks,
native helper builds, packaging guards, bundled daemon startup check and strict code-signature
verification passed. Packaging used a bounded first-load warm-up: macOS native
module validation took about 30 seconds, exceeding the normal 10-second check. After that warm-up, the
original packaging checks passed unchanged. The artifact and installed app agreed on the fork
version and commit;
`app-update.yml` named `SwapLabsInc/orca`, and the compiled app carried both release sources.

This verifies the local artifact and its configuration. It does **not** establish that the public
CI pipeline has published successfully, that a real host restart resumes every provider correctly,
or that all desktop/mobile flows pass an end-to-end test. Those checks were not run during this
installation.

The previous **“session snapshot could not be saved”** error is not established as fixed. Normal
quit succeeded when installing rev 4. For the rev 5 reinstall, the running app did not exit after
the normal quit request, so the previously authorized force-quit fallback was used. Saved state
and the previous app were backed up; the installed app was verified and left closed. This is not
a root-cause diagnosis of the snapshot error. Backups of saved state cannot preserve changes held
only in memory.

Earlier wiki notes listed resume/SSH edge cases and baseline test failures on September 23. They
have not been revalidated against this commit, so they should not be treated as a current test
report. Likewise, the status tool's “local-only” classification indicates missing upstream PR/patch
matches, not a decision that every change should remain fork-only.

## Getting it

Follow [Building and running the SwapLabs Orca fork](Building-and-running-the-SwapLabs-Orca-fork).
Build from `swaplabs/main`, verify the complete version and commit before installing, and preserve
the existing application identity. macOS builds are ad-hoc signed and not notarized; Gatekeeper may
require explicit approval on first launch.
