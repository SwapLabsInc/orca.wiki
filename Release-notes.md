Release notes for SwapLabs Orca. Each revision includes the earlier changes.
For all changes since rev 2, read the rev 5 and rev 4 entries below.

## Rev 5

**25 September 2026 · Changes since rev 4**

- **Update buttons:** Settings → Updates now has separate controls for SwapLabs and upstream,
  with the running source marked. The current or an older build of that source is not offered
  as a new download. ([Fork PR #14](https://github.com/SwapLabsInc/orca/pull/14))
- **Pending updates:** A downloaded update keeps its selected version and source. Further in-app
  downloads wait, while links to manual downloads remain usable.
- **Chat lifecycle (upstream):** Leaving a chat starts its idle timer, but running subagents and
  background commands keep it alive. Claude chat can restart after its main process exits even
  when child process status cannot be verified.
- **Terminal panes (upstream):** Single terminal panes now have a close button.
- **Translations (upstream):** Added 85 translated keys across Spanish, French, Japanese, Korean
  and Chinese.

macOS fork updates still require manual installation. The new buttons do not change that.

[Full changes from rev 4 to rev 5](https://github.com/SwapLabsInc/orca/compare/b6a4bf8ff98d...30875b577ddf)

## Rev 4

**25 September 2026 · Changes since rev 2**

- **Session recovery:** Mouse movement and terminal focus events no longer count as typing,
  which could interfere with automatic recovery after a host restart.
- **Update source:** Fork builds check SwapLabs for updates instead of falling back to upstream.
  Updates must have matching version, repository and platform metadata before installation.
  The separate download buttons were added in rev 5.
- **Build version:** The titlebar shows the upstream version and numbered fork revision,
  for example `Orca 1.4.197 (SwapLabs/4)`.
- **Terminals:** Upstream fixes improve resizing and restored output, clear stale input modes,
  and make restarting Codex replace its process instead of reattaching the old one.
- **Native chat:** Upstream fixes improve reopening and retries. Model pickers appear immediately,
  older messages load automatically, and sent messages have a copy button.
- **Agent status:** Upstream fixes reduce incorrect activity indicators after cancellation and
  background tasks, and improve session history.
- **Mobile and remote work:** Upstream fixes improve mobile reconnection and terminal layout,
  bundle search for local, WSL and SSH use, and recognize symlinked skill directories.
- **Builds:** Added a dedicated fork build and release workflow with version-order checks.
  Its configuration is documented in the [build guide](Building-and-running-the-SwapLabs-Orca-fork#keeping-current).

[Full changes from rev 2 to rev 4](https://github.com/SwapLabsInc/orca/compare/683b94227b88...b6a4bf8ff98d)
· [All changes from rev 2 to rev 5](https://github.com/SwapLabsInc/orca/compare/683b94227b88...30875b577ddf)

## Rev 2

The earlier fork changes, already included in rev 2:

- Recover agent sessions after a host restart. ([#6](https://github.com/SwapLabsInc/orca/pull/6))
- Keep a pane's resume handle when contact with its host is lost.
  ([#1](https://github.com/SwapLabsInc/orca/pull/1))
- Nest delegated workers beneath their coordinator in the sidebar.
  ([#4](https://github.com/SwapLabsInc/orca/pull/4))
- Allow removing projects whose hosts are unreachable.
  ([#3](https://github.com/SwapLabsInc/orca/pull/3))
- Avoid treating an unknown host as SSH. ([#5](https://github.com/SwapLabsInc/orca/pull/5))

## Known limits

- **“Session snapshot could not be saved” is not confirmed fixed.** The rev 5 installation
  still needed the approved force-quit fallback after backing up saved state.
- macOS fork updates require a manual DMG install or rebuild. Installing upstream replaces
  the fork patches. See [update behavior](Building-and-running-the-SwapLabs-Orca-fork#update-behavior).
- Rev 5 passed 61 targeted tests and the local build/install checks. Full desktop/mobile flows,
  recovery after a real host restart, and public CI publication were not verified during this
  installation. See the [verification record](Building-and-running-the-SwapLabs-Orca-fork#verification-record).

For exact versions, commits and installation steps, see the
[build guide](Building-and-running-the-SwapLabs-Orca-fork#installed-builds).
