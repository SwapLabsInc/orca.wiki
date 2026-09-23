As of 2026-09-23.

## What's fixed

Five changes, all about agent sessions and remote hosts. Nothing touches packaging, the updater, or
the app's identity — which is why a fork build still reports upstream's appId and checks upstream
for updates.

| Fix | What you'll notice | PR |
| --- | --- | --- |
| Agent sessions auto-resume after a host restart | When a host goes away and comes back, the session reattaches instead of leaving you a dead pane. The big one — roughly 60% of the code. | [#6](https://github.com/SwapLabsInc/orca/pull/6) |
| A pane keeps its resume handle | The handle is only cleared when the host explicitly says it is void. Losing contact no longer throws it away. | [#1](https://github.com/SwapLabsInc/orca/pull/1) |
| Delegated workers nest in the sidebar | A worker spawned by a coordinator appears under it, instead of floating at the top level. | [#4](https://github.com/SwapLabsInc/orca/pull/4) |
| Unreachable hosts no longer trap projects | You can remove a project whose host is unreachable. Before, you were stuck. | [#3](https://github.com/SwapLabsInc/orca/pull/3) |
| An unknown host is not assumed to be SSH | When Orca cannot prove which host a session belongs to, it parks it locally rather than guessing. | [#5](https://github.com/SwapLabsInc/orca/pull/5) |

15 commits, 106 files, +6,887 / −221 against `upstream/main`.

## What to watch out for

- **Auto-resume has never been tested against a real host restart** — its entire premise. An inert
  chooser, and recovery attaching a plain shell instead of resuming, both survived roughly 14,000
  unit tests: a green test on a fail-safe path cannot tell "refuses correctly" from "never
  succeeds". Treat it as reviewed, not verified.
- **It replaces your Orca.** The build shares upstream's appId, so it installs over the stock app
  rather than sitting beside it.
- **It will offer you an upstream update within 24 hours.** Accepting replaces the patched build
  with stock upstream. There is no setting to turn the check off — declining is the only answer.
- **Eleven known issues are deferred.** Notably: Windows SSH hosts running cmd or Git Bash still get
  PowerShell quoting, and two split panes with ambiguous resume results each open their own chooser.
- **Nothing has reached upstream yet.** All five live only on the fork until PRs are opened and land.

## Getting it

Build steps, prerequisites and the update caveats are on
[Building and running the SwapLabs Orca fork](Building-and-running-the-SwapLabs-Orca-fork). Build
from `swaplabs/main`, never `main`.

The app should report **1.4.197-swaplabs.resume.1**. A bare `1.4.197` means the version stamp was
lost and you are running something else — do not hand that build to anyone.

No packaged fork build has been produced yet, so the first person to build it should expect to debug
the build itself. macOS artifacts are unsigned: Gatekeeper blocks the first open, so right-click →
Open.
