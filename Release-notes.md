Release notes for SwapLabs Orca. Each revision includes the earlier changes.
For all changes since rev 2, read the September 30 release and the rev 6, rev 5 and rev 4 entries below.

## 26 December 2026 upstream sync (unreleased)

**Unreleased · Changes since the 24 and 25 December sync below (`aab7472cab11`)**

Brings in 1,254 upstream commits, upstream's `main` as of the morning of 26 December (release
1.4.323), through [fork PR #209](https://github.com/SwapLabsInc/orca/pull/209). Fourteen files
conflicted, and no fork feature changed.

- **Upstream:**
  - **Mail waits while your unsent text shows.** Orca no longer types a mail notice into an agent's
    prompt while text you typed there is still on screen. Mail also waits while Codex asks a question
    mid-turn, and Kimi now gets waiting mail when its turn ends.
  - Settings: Orca Account has its own page, and the profile is pinned in Settings.
  - Chat: Claude's subagents and workflow runs are easier to read. A message being sent when Orca
    quits, or when the connection drops, is no longer lost.
  - Bots: Orca reopens the last bot item you viewed after a restart.
  - Browser tabs an agent is driving have an inner glow and a larger cursor.
  - Editor: recovered unsaved text says where it is and which host it waits for.
  - Mobile: workspace videos can be saved to the Android gallery, and the worker countdown banner has
    a new design.
  - Windows: setup offers to add a WSL distro as a host, and a move to WSL brings back the tabs, name
    and unsaved text of a workspace that stayed behind.
  - macOS: Orca restarts into an update even when macOS is slow to prepare it.
  - An experimental setting repacks shallow Git clones.
  - Speed: 85 changes. Fixes: 1,017.
- **Fork:** unchanged for users. Upstream rebuilt the updater, the runtime and the orchestration
  database, so the fork's parts of them (the macOS self-update, the single release source, the update
  help link and the nested remote workers) were moved onto the new code.
- **For pull requests into the fork:** the three upstream class chains are gone, so fork code can no
  longer extend them: call it from the class that owns the job. A new RPC method must declare its
  `callers` where it is defined.

**Build:** in progress for
[`3234c7d4fac3`](https://github.com/SwapLabsInc/orca/commit/3234c7d4fac3f5f6c87277587d961740708563a2)
([run 51940074208](https://github.com/SwapLabsInc/orca/actions/runs/51940074208)). No installation of
this build was checked for these notes.

**Known in this build:**

- The Bun runtime gap described in the 23 December entry still applies
  ([issue #200](https://github.com/SwapLabsInc/orca/issues/200)).
- On a Mac, if a newer build is published while an update downloads, the update card can stay on
  "downloading" until Orca restarts. This is older than this sync
  ([issue #210](https://github.com/SwapLabsInc/orca/issues/210)).

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 1,436 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. Temporary tests covered the updater and nesting code that moved.
Not run: the full test suite, upstream's mobile tests, the end-to-end tests, a macOS self-update, and
the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/aab7472cab11...3234c7d4fac3)

## 24 and 25 December 2026 upstream sync

**`1.4.323-swaplabs.202612251121` · Changes since the 23 December sync below (`3411a25f6464`)**

Brings in 2,148 upstream commits, upstream's `main` as of the morning of 25 December (release
1.4.322), through [fork PR #207](https://github.com/SwapLabsInc/orca/pull/207). Fourteen files
conflicted across its two merges, and no fork feature changed. It carries two days, because the
24 December run died just before it could merge.

- **Upstream:**
  - **Coordinators get fewer mail notices.** While an agent is working and has not read its mail,
    Orca types one notice per turn, not one per message. Escalations still go at once.
  - **The app name and logo in the title bar hide when the sidebar is collapsed**, and now sit
    after the sidebar button.
  - Chat: Muse Code chats and bots, a choice of Enter or Cmd/Ctrl+Enter to send, Shift+Enter as a
    send shortcut, Cmd/Ctrl+Shift+T to reopen a closed chat, and a workflow's phases and agents
    shown in the chat. Question cards have a new look.
  - GitHub: pull request reviews can be submitted from Orca, with Approve beside the merge button.
  - Sidebar: choose what worker rows show, and drag bots, workspaces, projects and tabs between
    windows. Bots, group chats and folders can be pinned to the top.
  - Settings: Appearance moved to second, Advanced has its own page, Settings reopens on the last
    section, and projects can be added from Project Settings. The account menu is shorter.
  - Phone and tablet emulators: install and launch apps, tap by label, drop files on the pane,
    choose a device frame, and control tabs from the command line.
  - Workspaces: `.worktreeinclude` accepts `.gitignore` patterns.
  - Teams can turn off full access for agents.
  - Mobile: a bot's question can be answered in the chat, and Enter replaces History in the terminal
    toolbar.
  - macOS: the download window has a new background, and terminal access to the local network is an
    opt-in experiment.
  - Speed: 194 changes. Fixes: 1,570.
- **Fork:** unchanged for users. The rule that agent mail waits while you type now works together
  with upstream's new one-notice-per-turn rule: mail has to pass both.
- **For pull requests into the fork:** upstream deleted about 5,700 test files it judged low value.
  New lint rules ask for the shared error helpers (`errorMessage`, `isDefinitiveAbsence`).

**Build:** [`swaplabs-v1.4.323+202612251121`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.323%2B202612251121)
from [`aab7472cab11`](https://github.com/SwapLabsInc/orca/commit/aab7472cab1123491e379cca1a0add916023068a),
published on 25 December for Linux, x64 and arm64, and for macOS on Apple silicon and Intel
([run 51776943671](https://github.com/SwapLabsInc/orca/actions/runs/51776943671)). The base moved to
1.4.323 because upstream published `v1.4.321` and `v1.4.322`.

minidev-alex1 installed this build at 12:00 UTC on 25 December, and its updater record still named
it at 11:07 UTC on 26 December. No other installation was checked for these notes.

**Known in this build:** the Bun runtime gap described in the 23 December entry still applies
([issue #200](https://github.com/SwapLabsInc/orca/issues/200)).

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 2,506 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. Seven files failed at first because the build host's proxy
answered for test servers. They fail the same way on upstream's own code there, and pass on this
merge without the proxy. Not run: the full test suite, upstream's mobile tests, the end-to-end
tests, a macOS self-update, and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/3411a25f6464...aab7472cab11)

## 23 December 2026 upstream sync

**`1.4.321-swaplabs.202612231113` · Changes since the 21 December sync below (`65038b10584a`)**

Brings in 954 upstream commits, upstream's `main` as of the morning of 23 December (release
1.4.320), through [fork PR #204](https://github.com/SwapLabsInc/orca/pull/204). Three files
conflicted, and no fork feature changed. It carries two days, because the 22 December run died
before it could merge.

- **Upstream:**
  - **Agent command-line tools now update themselves by default** for anyone who never chose a
    setting. A card at the bottom announces it and can switch back to reminders. A choice you
    already saved stays.
  - Terminal: a live pane can be dragged between tabs, and a split pane by its leading icon. When a
    remote terminal is replaced, the rest of a half-typed line is no longer run in the new one.
  - Sidebar: sections can be shown, hidden and dragged to fill the sidebar. Agents and folders can
    be reordered in any sort mode, nesting shows as soon as you drop, and worker rows read as a
    task name with a state or time.
  - Chat: a header button splits chats to fit the pane.
  - Bots and assistants: `/compact` and the context ring work in group chats, side chats can be
    closed from the command line, and assistants say what they are doing while a comment waits.
    Feishu/Lark replies can tag people, and `orca telegram` can find and post messages.
  - Claude: prices for Opus 5.6 and Sonnet 5.6, and effort levels for Haiku. A resumed conversation
    is never started fresh in another account.
  - Agent Sleep: an idle Codex pane can sleep after the pointer has passed over it.
  - Workspaces: deleting one keeps commits made during a paused rebase, and warns about unpushed
    work in submodules.
  - Settings: live-status hooks can be seen and changed for each agent.
  - Browser: pinch to zoom in browser tabs and HTML previews.
  - Mobile: a calmer chat, cleaner Feed, Bots and Sessions pages, and Tasks opens on what is yours.
  - Speed: about 110 changes. Fixes: more than 600.
- **Fork:** unchanged for users. The fork's rule that agent mail waits while you type now sits
  beside upstream's new input tracking for Agent Sleep, and neither reads the other.
- **For pull requests into the fork:** the scheduled Windows computer-use job follows upstream to
  Windows 2025. The fork already ran it there.

**Build:** [`swaplabs-v1.4.321+202612231113`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.321%2B202612231113)
from [`3411a25f6464`](https://github.com/SwapLabsInc/orca/commit/3411a25f64645d230ab31284b3037c24664f8d21),
published on 23 December for Linux, x64 and arm64, and for macOS on Apple silicon and Intel
([run 51318073379](https://github.com/SwapLabsInc/orca/actions/runs/51318073379)). The base moved to
1.4.321 because upstream published `v1.4.317` to `v1.4.320`.

minidev-alex1 installed this build at 11:41 UTC on 23 December, and its updater record still named
it at 10:49 UTC on 25 December. No other installation was checked for these notes.

**Known in this build:** upstream has switched its Bun-compiled runtime on for all Linux desktops
and half of the Macs, and fork builds read that setting. Fork packages do not include that runtime
and the download address does not exist for a fork version, so they are expected to stay on Node
([issue #200](https://github.com/SwapLabsInc/orca/issues/200)).

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 1,016 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. Four files had failures. Three (upstream's Lark setup, ZCode
credentials and cloud session tests) fail the same way on upstream's own code on the build host.
The fourth, a bot resume test, failed once in the full run and passed each time it was run alone.
Not run: the full test suite, upstream's mobile tests, the end-to-end tests, a macOS self-update,
and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/65038b10584a...3411a25f6464)

## 21 December 2026 upstream sync

**`1.4.317-swaplabs.202612211128` · Changes since the 20 December sync below (`afbf1e95bd78`)**

Brings in 401 upstream commits, upstream's `main` as of the morning of 21 December (no new
upstream release since 1.4.316), through
[fork PR #202](https://github.com/SwapLabsInc/orca/pull/202). Two files conflicted, and no fork
feature changed.

- **Upstream:**
  - Chat: a wheel at the cursor browses and searches a chat's earlier messages, with a preview
    fitted to the selected message and its age on hover. Tool output no longer shows terminal
    colour codes, and Codex shows an edit card when it adds or deletes a single file.
  - Bots: a search bar in the Items panel, hover cards on items with quick answers and a preview
    of the description, a bot's tools can be edited from Connectors, and Backspace selects and
    then removes the "Replying to" pill.
  - Connectors: an `orca lark chat` command line for Feishu/Lark, on a chat engine the connectors
    now share, and open Slack question cards refresh.
  - Servers: a desktop on one of upstream's hourly or one-off builds no longer offers that build
    to a paired server, since those builds have no server download.
  - Worktrees: a worktree removed from Orca stays hidden while git still lists it.
  - Browser: a typed address such as `devbox:3000` opens as a host and port.
  - Settings: `orca` can read and switch a host's workspace cleanup rules, Skills is hidden for
    new users, and the status bar shows a Mistral Vibe monthly budget.
  - Toasts and notification cards close from the top-right corner.
  - Windows: 45 fixes for WSL, and shared Codex servers behind the experimental setting. The fork
    publishes no Windows build.
  - Speed: about 90 changes, many in the terminal and in closing and selecting tabs.
  - About 270 fixes.
- **Fork:** unchanged for users. The fork's rule for a paired server from the other release series
  (a fork desktop with an upstream server, or the reverse: "update by hand", no offer) now sits in
  front of upstream's new server-update rule above, and decides the same cases as before.
- **For pull requests into the fork:** upstream's new mobile test typecheck job runs on
  Blacksmith's ARM runners.

**Build:** [`swaplabs-v1.4.317+202612211128`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.317%2B202612211128)
from [`65038b10584a`](https://github.com/SwapLabsInc/orca/commit/65038b10584a6c15f295525285c028e24eacdd7b),
published on 21 December for Linux, x64 and arm64, and for macOS on Apple silicon only
([run 50790511789](https://github.com/SwapLabsInc/orca/actions/runs/50790511789)). The base stays
1.4.317 because upstream published no release in this range.

**No Intel Mac build:** signing the Intel app failed twice because Apple's timestamp server gave no
timestamp, so an Intel Mac stays on `1.4.317-swaplabs.202612201124` until the next build.

minidev-alex1 installed this build at 12:03 UTC on 21 December, and its updater record still named
it at 10:34 UTC on 23 December. No other installation was checked for these notes.

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 586 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. 582 pass and three are skipped by their own conditions. Five
cases in upstream's Lark setup test fail, as they do on upstream's own code on the build host. The
fork's rule for a server from the other release series was also run in a test that was not
committed. Not run: the full test suite, upstream's mobile tests, the end-to-end tests, the server
update dialog in the app, a macOS self-update, and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/afbf1e95bd78...65038b10584a)

## 20 December 2026 upstream sync

**`1.4.317-swaplabs.202612201124` · Changes since the 19 December sync below (`99751c857862`)**

Brings in 381 upstream commits, upstream's `main` as of the morning of 20 December (release
1.4.316), through [fork PR #199](https://github.com/SwapLabsInc/orca/pull/199). Four files
conflicted, and no fork feature changed. These notes were published on 21 December, because the run
that merged this sync stopped before publishing them.

- **Upstream:**
  - Sidebar: bots and group chats can be put into folders, and bots and folders share one manual
    order. An experimental Threads sidebar lists agent conversations across workspaces.
  - Terminal: hovering a GitHub or web link shows a preview, and scrollback uses less memory.
  - Mobile: Home groups bots by the desktop's folders with their icons and colours, the Side
    chat's bot list can be searched, Activity is the fourth tab with Usage under More, and the app
    saves a crash report and asks before sending it.
  - Settings: the Advanced settings sit in a card in General, and confirmations and form errors
    show next to the control instead of in a toast.
  - Source control: a paused cherry-pick or revert shows as in progress, Force Push no longer asks
    for confirmation, and Pull and Sync follow `pull.ff=only`.
  - Agent launcher: the prompt comes first.
  - Runtime: desktop installers now carry a Bun-compiled `orca-runtime`. It stays off until
    upstream raises a rollout percentage in a policy file on its `main` (0 on 21 December).
  - Speed: 117 changes, many in the terminal and at startup.
  - About 190 fixes, 19 of them for WSL.
- **Fork:** unchanged for users. Two fork lines followed code that upstream moved: the "How to
  update" link of a managed server is back in the update dialog's file, and the sidebar's minimum
  width for the titlebar buttons sits in upstream's new resize hook. Upstream now also handles a
  titlebar wider than the sidebar, by widening the sidebar to it. The fork keeps its own fix, where
  the titlebar never widens the sidebar and the app name is cut short instead.
- **For pull requests into the fork:** the first job of the checks runs on ARM runners, as
  upstream's now does.

**Build:** [`swaplabs-v1.4.317+202612201124`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.317%2B202612201124)
from [`afbf1e95bd78`](https://github.com/SwapLabsInc/orca/commit/afbf1e95bd78dbf1788bab92b3bd2811066a3a2b),
published on 20 December for Linux and macOS, x64 and arm64
([run 50618767776](https://github.com/SwapLabsInc/orca/actions/runs/50618767776)). The base moved
to 1.4.317 because upstream published `v1.4.315` and `v1.4.316`.

minidev-alex1 installed this build at 12:08 UTC on 20 December, and its updater record still named
it at 10:56 UTC on 21 December. No other installation was checked for these notes.

**Known in this build:** a fork build reads the runtime rollout policy above from upstream's
repository, so it would switch to the Bun-compiled runtime when upstream raises the percentage
([issue #200](https://github.com/SwapLabsInc/orca/issues/200)).

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 257 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. 255 pass and two are skipped by their own conditions. The
sidebar's moved minimum width was also run in a test that was not committed. Not run: the full test
suite, upstream's mobile tests, the end-to-end tests, the sidebar in the app on macOS, a macOS
self-update, and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/99751c857862...afbf1e95bd78)

## 19 December 2026 upstream sync

**`1.4.315-swaplabs.202612191118` · Changes since the 18 December sync below (`2fc01338d09b`)**

Brings in 309 upstream commits, upstream's `main` as of the morning of 19 December (release
1.4.314), through [fork PR #197](https://github.com/SwapLabsInc/orca/pull/197). One file
conflicted, and no fork feature changed. These notes were published on 21 December, because the run
that merged this sync stopped before writing them.

- **Upstream:**
  - Chat: "Send all" works while the agent is working, on desktop and mobile. The divider shown
    when a chat switches agents names the models, where the agent came from and the time. Chat
    visuals and artifact previews are rounded cards.
  - Editor: a video opened in a tab can be annotated and the notes sent to an agent. The Explorer
    folds a folder with a single child into one row.
  - Tasks: GitHub label colours on task chips and pickers, and a Blocked badge on an issue whose
    blocking issues are still open.
  - Bots: simpler setup, search and item review, and a change of a bot's agent or model is staged
    in its Home Chat first.
  - Browser: each host remembers its default profile for new tabs, and agents are told a page's
    HTTP status and sign-in notices.
  - Accounts: sign-in and Google verification happen inside AI Accounts.
  - Servers: upstream's AppImage and .deb servers can be updated from a paired desktop, and a
    signed-in server can publish artifacts and share skills.
  - New profiles name their first Home workspace "My Workspace".
  - Speed: 36 changes.
  - About 215 fixes.
- **Fork:** unchanged for users. In the macOS self-update code, a new upstream listener sits beside
  the fork's line without touching it.

**Build:** [`swaplabs-v1.4.315+202612191118`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.315%2B202612191118)
from [`99751c857862`](https://github.com/SwapLabsInc/orca/commit/99751c8578628d1b71c0d1c01dfd9d6763d042b9),
published on 19 December for Linux and macOS, x64 and arm64
([run 50480898905](https://github.com/SwapLabsInc/orca/actions/runs/50480898905)). The base moved
to 1.4.315 because upstream published `v1.4.314`.

minidev-alex1 installed this build at 13:29 UTC on 19 December and ran it until the 20 December
build replaced it. No other installation was checked for these notes.

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 317 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. 316 pass and one is skipped by its own condition. Not run: the
full test suite, upstream's mobile tests, the end-to-end tests, a macOS self-update, and the app
itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/2fc01338d09b...99751c857862)

## 18 December 2026 upstream sync

**`1.4.314-swaplabs.202612181120` · Changes since the 17 December sync below (`e1334f7850b9`)**

Brings in 332 upstream commits, upstream's `main` as of the morning of 18 December (release
1.4.313), through [fork PR #195](https://github.com/SwapLabsInc/orca/pull/195). Two files
conflicted, and no fork feature changed.

- **Upstream:**
  - Several windows: links, workspace ports, Markdown previews, plugin files and bot items open in
    the window that owns the workspace.
  - Mobile: choose the tabs of the Home bar, manage paired computers from Settings, browse sessions
    and workspaces across paired computers, a new Activity page with an unread filter, artifacts
    below Tasks, and one rail above the prompt for everything still running.
  - Agents: a setting to compact Codex, Claude and OpenCode chats in the background. Queued mail
    now reaches an idle Codex terminal that reports no status. In chats that steer by default,
    Cmd/Ctrl+Enter on an empty prompt steers with the first queued message.
  - Accounts: one sign-in menu for all AI accounts with "Copy sign-in link", and a guided Google
    verification for Antigravity.
  - Settings: Updates moved to the top of General, and a new "Keep the screen on" setting.
  - Connectors: Feishu/Lark stops sending while its monthly quota is used up, sends the final
    answer as a new message so it notifies, and shows the real reason when connecting fails.
    Telegram keeps a file ahead of the message that follows it.
  - New profiles start in a Home folder of their own.
  - Speed: 33 changes, among them faster worktree creation and less code loaded at startup.
  - About 215 fixes.
- **Fork:** unchanged for users. The "How to update" link of a managed server followed upstream's
  server row into a new file.
- **For pull requests into the fork:** upstream's description check now asks for a `## Problem`
  section as well as `## Performance`.

**Build:** [`swaplabs-v1.4.314+202612181120`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.314%2B202612181120)
from [`2fc01338d09b`](https://github.com/SwapLabsInc/orca/commit/2fc01338d09b8acae1e99979476893751197cbeb),
published on 18 December for Linux and macOS, x64 and arm64
([run 50284598176](https://github.com/SwapLabsInc/orca/actions/runs/50284598176)). The base moved
to 1.4.314 because upstream published `v1.4.313`.

minidev-alex1 installed this build at 12:11 UTC on 18 December, the first it accepted since
`…161911`, and ran it until the 19 December build replaced it. No other installation was checked
for these notes.

**Known in this build:** mail to an idle Codex terminal that reports no status is new in upstream.
On the fork it can arrive up to two minutes after your last key, when you typed there without
sending and Orca cannot read the prompt as empty. This is the fork's existing hold for an unsent
draft ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)). One upstream test waits for
that hold on the fork.

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 654 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. One new upstream case failed on the fork's hold above and passes
once it waits for it. Nine cases fail as they do on upstream's own code on the build host: five in
the Lark setup test and four in the OpenAI transcription test. Not run: the full test suite,
upstream's mobile tests, the end-to-end tests, a macOS self-update, and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/e1334f7850b9...2fc01338d09b)

## 17 December 2026 upstream sync

**`1.4.313-swaplabs.202612171120` · Changes since the fork changes of 16 December (`3ee6673c5b8d`)**

Brings in 453 upstream commits, upstream's `main` as of the morning of 17 December (release
1.4.312), through [fork PR #193](https://github.com/SwapLabsInc/orca/pull/193). Three files
conflicted, and no fork feature changed.

- **Upstream:**
  - Servers: the update dialog can update a server this desktop manages over SSH. SSH prompts and
    hardware security keys work through the system's own SSH client.
  - Agent CLI updates: Orca checks a CLI against the tool that installed it (Homebrew, mise, Volta
    or a system package), shows npm's reason when an update fails, and no longer stops a download
    that is still running.
  - Mobile: a More menu on Home with Activity and Automations, search across computers, starting a
    session from Feed, chat step details in sheets, and deleted lines in pull request threads.
  - Connectors: files can be sent through Feishu/Lark, Telegram and iMessage, Feishu/Lark groups
    can ask a bot by @mention, and new Telegram connections use private-chat topics.
  - Chat: a more compact card for changed files, failed background commands on one line with their
    exit code, and attachments that stay where you put them.
  - Orchestration: a worker on a paired server can be released once its process is proven gone
    after a restart.
  - Command line: `orca` can list the models of every installed agent at once.
  - Speed: 85 changes, many of them to load less code at startup.
  - About 265 fixes.
- **Fork:** unchanged for users. The "How to update" link of a managed server moved to a file of
  its own, and the sidebar's setup card now loads the way upstream's does.

**Build:** [`swaplabs-v1.4.313+202612171120`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.313%2B202612171120)
from [`e1334f7850b9`](https://github.com/SwapLabsInc/orca/commit/e1334f7850b9f3e2440f6a76df0147dc87291f27),
published on 17 December for Linux and macOS, x64 and arm64
([run 50040872356](https://github.com/SwapLabsInc/orca/actions/runs/50040872356)). The base moved
to 1.4.313 because upstream published `v1.4.312`.

minidev-alex1 did not install this build. Its own smoke test rejected it at 11:56 UTC on
17 December ("Profile state persistence failed"), as it rejected the two builds before it, most
likely because the login user's `/tmp` quota is still full
([SwapLabs issue #620](https://github.com/SwapLabsInc/SwapLabs/issues/620)). The host still runs
`1.4.312-swaplabs.202612161911`. No other installation was checked for these notes.

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 731 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. Two new upstream cases failed on the fork's closing-turn wait and
pass after a fix in the fork's code. Five cases in upstream's Lark setup test fail, as they do on
upstream's own code on the build host. Not run: the full test suite, upstream's mobile tests, the
end-to-end tests, a macOS self-update, and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/3ee6673c5b8d...e1334f7850b9)

## 16 December 2026 fork changes

**`1.4.312-swaplabs.202612161911` to `1.4.312-swaplabs.202612170028` · Changes since the
16 December sync below (`fbac6361884a`)**

Four fork pull requests. Only the first changes the app; no upstream change is in this range.

- **Mail while you type** ([#186](https://github.com/SwapLabsInc/orca/pull/186)): when Orca types a
  mail notice into an agent's prompt and you type behind it, upstream's rule now decides wherever it
  can read the prompt. It does not press Enter while your text is there, and delivers the mail once
  the prompt is clear. Where it cannot read the prompt (Cursor, Droid, Amp), nothing changes: no
  Enter, and the mail waits for `check`. This fixes the nine upstream tests that had failed on the
  fork since 5 December ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
- **CI runners** ([#181](https://github.com/SwapLabsInc/orca/pull/181),
  [#189](https://github.com/SwapLabsInc/orca/pull/189),
  [#190](https://github.com/SwapLabsInc/orca/pull/190)): the fork's checks and release builds run on
  the organisation's own runners where a job passes there, and on Blacksmith otherwise. A few jobs
  stay on GitHub's runners.

**Builds:** all three were published for Linux and macOS, x64 and arm64.

| Release | Commit | Adds |
| --- | --- | --- |
| [`swaplabs-v1.4.312+202612161911`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612161911) | [`334a6a8d235b`](https://github.com/SwapLabsInc/orca/commit/334a6a8d235be82b646ad00829a7ad62aaad1f13) | #186 |
| [`swaplabs-v1.4.312+202612162209`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612162209) | [`df6bdc2b32ef`](https://github.com/SwapLabsInc/orca/commit/df6bdc2b32effdafbc7eefd37957cd730bbaf0ab) | #181, #189 |
| [`swaplabs-v1.4.312+202612170028`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612170028) | [`3ee6673c5b8d`](https://github.com/SwapLabsInc/orca/commit/3ee6673c5b8d8689344267499634e9cad2031646) | #190 |

minidev-alex1 installed `…1911` at 20:37 UTC on 16 December. It rejected the two later builds in its
own smoke test, most likely because the login user's `/tmp` quota was full
([SwapLabs issue #620](https://github.com/SwapLabsInc/SwapLabs/issues/620)); their app code is the
same as `…1911`. No other installation was checked for these notes.

**Not checked for these notes:** the app itself. This entry was written by the upstream sync from
the pull requests' own descriptions, which list what each one tested.

[Full changes](https://github.com/SwapLabsInc/orca/compare/fbac6361884a...3ee6673c5b8d)

## 16 December 2026 upstream sync

**`1.4.312-swaplabs.202612161121` · Changes since the second 15 December sync (`2747afba5070`)**

Brings in 211 upstream commits, upstream's `main` as of the morning of 16 December, through
[fork PR #185](https://github.com/SwapLabsInc/orca/pull/185). Two files conflicted, and no fork
feature changed.

- **Upstream:**
  - Accounts: when an account reaches its usage limit, only the terminal panes that hit it move to
    another account. Chats and terminals stopped by a limit resume on an account you already
    selected, and paused accounts show a pause badge.
  - Terminals: a pane whose shell ended shows as ended, with a Restart that works. On macOS, more
    live terminals move to the new daemon after an update.
  - Remote: the Space page works in the paired web app, a server's browser tabs reconnect to the
    same page after a network drop, folder projects can be linked across hosts, and new
    `~/.ssh/config` hosts show up without a restart.
  - Windows: Integrations finds a GitHub CLI that is installed only in WSL.
  - Plugins: the browser has highlights, sorting and filters.
  - Chat: image files preview when you hover their link, and the previews on question cards render
    Markdown.
  - Tasks: Linear due dates, with overdue tasks highlighted, and the reason a GitHub issue was
    closed.
  - Mobile: swipe between a chat's images, optional compact folders in Files, and a moon icon on
    sleeping workspaces.
  - Speed: less work at startup, and faster long and streaming chats.
  - About 130 fixes.
- **Fork:** unchanged. The macOS self-update's launch report moved to a file of its own, because
  upstream's startup file had reached its line limit.

**Build:** [`swaplabs-v1.4.312+202612161121`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612161121)
from [`fbac6361884a`](https://github.com/SwapLabsInc/orca/commit/fbac6361884a8a20681730a2f944a7031eef5e75),
published on 16 December for Linux and macOS, x64 and arm64
([run 49784703460](https://github.com/SwapLabsInc/orca/actions/runs/49784703460)). The base stays
1.4.312. Upstream has published `v1.4.311` again from a different commit; the fork's copy of that
tag still names the withdrawn one
([issue #103](https://github.com/SwapLabsInc/orca/issues/103)).

minidev-alex1 ran this build on 16 December, until it installed `…1911` that evening. No other
installation was checked for these notes.

**Known in this build:** nine upstream tests of its own mail holds fail on the fork, as before,
because the fork's typing hold answers first
([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, and 625 test files: the fork's own, upstream's changed desktop tests, and the tests beside
the source files the fork changes. 14 cases fail, none of them new: the nine above, which fail the
same way on the fork before this merge, and five in upstream's Lark setup test, which fail the same
way on upstream's own code on the build host. Not run: the full test suite, upstream's mobile
tests, the end-to-end tests, a macOS self-update, and the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/2747afba5070...fbac6361884a)

## 15 December 2026 upstream sync, second run

**`1.4.312-swaplabs.202612152237` · Changes since the fork tidy-up below (`9e3e15c96dc5`)**

Brings in 119 upstream commits, upstream's `main` as of the evening of 15 December, through
[fork PR #179](https://github.com/SwapLabsInc/orca/pull/179). Nothing conflicted, and no fork
feature changed.

- **Upstream:**
  - Mobile: paired servers and paired clients can @-mention bots across hosts, with a host badge
    beside each name. Switching the agent of a new chat updates its greeting and title.
  - Android emulator: text copied in the emulator reaches the host's clipboard.
  - Automations: an event rule's `from=` can name a Slack app.
  - Terminals: a pane starts its connection and restores its snapshot without waiting for WebGL.
  - Speed: switching worktrees and looking up files in large workspaces, Find in long chats,
    streaming Markdown lists, and bot rooms while a turn streams.
  - About 80 fixes.
- **Fork:** unchanged.

**Build:** [`swaplabs-v1.4.312+202612152237`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612152237)
from [`2747afba5070`](https://github.com/SwapLabsInc/orca/commit/2747afba50709dba3b0c1a0188145c5fe06dedad),
published on 15 December for Linux (x64 and arm64) and macOS x64
([run 49661247113](https://github.com/SwapLabsInc/orca/actions/runs/49661247113)). The macOS arm64
leg failed because the mobile web bundle did not build the same twice, the intermittent failure in
[issue #172](https://github.com/SwapLabsInc/orca/issues/172), so Apple silicon Macs get the next
build that carries it. The base stays 1.4.312.

minidev-alex1 has this build installed: its updater record named it at 10:48 UTC on 16 December. No
other installation was checked for these notes.

**Known in this build:** nine upstream tests of its own mail holds fail on the fork, as before,
because the fork's typing hold answers first
([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).

**Checked before the merge:** typecheck, lint, the ratchets, the desktop and mobile web bundle
builds, the fork's 24 test files, upstream's 145 desktop test files changed in this range and the
tests beside every source file the fork changes (362 files). 14 cases fail, none of them new: the
nine above, and five in upstream's Lark setup test that fail the same way on upstream's own code on
the build host. Not run: the full test suite, upstream's mobile tests, the end-to-end tests, and
the app itself.

[Full changes](https://github.com/SwapLabsInc/orca/compare/9e3e15c96dc5...2747afba5070)

## 15 December 2026 fork tidy-up

**`1.4.312-swaplabs.202612151706` to `1.4.312-swaplabs.202612152204` · Changes since the
15 December sync (`f2d43069d042`)**

Seven fork pull requests, merged on 15 December after the sync below. They remove fork features
that upstream now covers and shrink the rest, so that fewer upstream files carry fork lines and
fewer daily syncs conflict ([issue #168](https://github.com/SwapLabsInc/orca/issues/168)). 156
files now differ from upstream; before the resume removal it was 449. No upstream change is in
this range.

- **Removed:**
  - The fork's agent resume ([#173](https://github.com/SwapLabsInc/orca/pull/173)). Upstream's
    own resume decides now. There is no transcript-scan auto-resume and no "Which session should
    this terminal resume?" chooser; a resume uses the launch flags recorded for the session; a
    host can defer an automatic resume; a dismissed status row of a live agent and an agent killed
    by a signal can resume automatically; and a refused resume no longer falls back to a plain
    shell. Two fork rules stay: a remote pane resets its input modes when its process is replaced,
    and Claude ending a session for `bypass_permissions_disabled` counts as you quitting it.
  - The stale-daemon drain ([#169](https://github.com/SwapLabsInc/orca/pull/169)). It was opt-in
    and off on every host. Upstream's handover of live terminals applies.
  - Update sources ([#174](https://github.com/SwapLabsInc/orca/pull/174)). A fork build always
    updates from the fork's own releases. Settings → Updates is upstream's single row; the
    per-source rows and the one-click switch to upstream's builds are gone, and
    `ORCA_RELEASE_SOURCES` is read by nothing. The hidden channel picker lists fork builds under
    Stable. macOS self-update and the server update help link stay.
  - The "closing turn was cut off" warning on a released worker's output
    ([#171](https://github.com/SwapLabsInc/orca/pull/171)). The wait itself stays: a released
    worker gets up to 15 seconds to finish its last message before its terminal closes.
- **Changed:**
  - The fork's 22 strings left upstream's translation files for a file of the fork's own
    ([#178](https://github.com/SwapLabsInc/orca/pull/178)). The leaderboard's "Updated … ago" text
    and the empty tab group button follow a language switch at once. A plugin language pack can no
    longer translate the fork's strings. The fork's tests were cut from 45 files to 24.
  - Builds: the Linux legs fall back to Ubuntu's own archives when the package mirror in
    upstream's build image is down ([#167](https://github.com/SwapLabsInc/orca/pull/167)), a build
    stops when the fork has no upstream release tag to take its base from
    ([#84](https://github.com/SwapLabsInc/orca/pull/84)), and a push to a `fork-test/**` branch
    makes a draft test build that is never published.
- **Unchanged:** holding orchestration mail while you type, the nesting of delegated workers in
  the sidebar, the leaderboard, the titlebar name and the sidebar's fit to the titlebar.

**Builds:** each merge was built from `swaplabs/main`; the base is 1.4.312 throughout.

| Release | Commit | Adds | Platforms |
| --- | --- | --- | --- |
| [`swaplabs-v1.4.312+202612151706`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612151706) | [`60d6a3fc45f3`](https://github.com/SwapLabsInc/orca/commit/60d6a3fc45f3145171313e76dfeff1e56b826ec3) | #169, #171 | Linux and macOS x64; the macOS arm64 leg failed |
| [`swaplabs-v1.4.312+202612151739`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612151739) | [`6d61ab16c1a3`](https://github.com/SwapLabsInc/orca/commit/6d61ab16c1a326fdbc991697e4fe382c3a24ba5e) | #84 | all |
| [`swaplabs-v1.4.312+202612151820`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612151820) | [`79697eba479f`](https://github.com/SwapLabsInc/orca/commit/79697eba479ff3385846a40e0a8fd9dcd3178ff2) | #173 | all |
| [`swaplabs-v1.4.312+202612152107`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612152107) | [`b96fbe1b4651`](https://github.com/SwapLabsInc/orca/commit/b96fbe1b4651d46441ed7ea4f5dbf1e2962bc4e6) | #174 | all |
| [`swaplabs-v1.4.312+202612152204`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612152204) | [`9e3e15c96dc5`](https://github.com/SwapLabsInc/orca/commit/9e3e15c96dc5fb2261c5e4fbeb60add9ecf0b370) | #178 | all |

minidev-alex1 had `…1820` installed on the evening of 15 December and has moved on since (see the
entry above). No other installation was checked for these notes.

**Not checked for these notes:** the app itself. This entry was written by the upstream sync from
the seven pull requests' own descriptions, which list what each one tested. The page
[Building and running the SwapLabs Orca fork](Building-and-running-the-SwapLabs-Orca-fork) still
describes `ORCA_RELEASE_SOURCES`, which builds no longer read.

[Full changes](https://github.com/SwapLabsInc/orca/compare/f2d43069d042...9e3e15c96dc5)

## 15 December 2026 upstream sync

**`1.4.312-swaplabs.202612151635` · Changes since the 7 December sync (`3ed5afdde6e5`)**

Brings in 4,022 upstream commits, upstream's `main` as of 15 December (releases 1.4.296 to
1.4.311), through [fork PR #164](https://github.com/SwapLabsInc/orca/pull/164). It is the first
sync in eight days: the 8 December run stopped mid-merge and blocked every run after it until it
was dropped on 15 December. 60 files conflicted. Every fork feature is kept, and no operator
decision was needed for the merge; three resolutions that deserve a second look are listed in the
pull request.

- **Upstream:**
  - Windows: several full windows, and a workspace, a project or a tab can be popped out into its
    own window. Main now owns the layout of every window, and open windows are restored at launch.
  - Agents: an agent ended by a signal, a host power-off or an OS shutdown keeps its conversation,
    so its pane resumes after the restart. An agent you quit yourself stays a plain shell.
  - Terminals: a daemon from an older build hands its live terminals to the new daemon on Linux
    and Windows as well as macOS. The daemon protocol moves to 74.
  - Updates: a single update pill in the sidebar; update checks go through the configured proxy;
    remote updates are on for supervised Linux headless servers; local agent CLIs can update
    automatically; a team's update policy is enforced on remote updates. Windows moves to a new
    signing certificate through a bridge release.
  - Editor: Go to Definition, references, hover and outline without a language server, JSON
    schema validation, opt-in Vim keybindings, and more highlighted languages.
  - Chat: MCP Apps render in the transcript, `/plan` works in structured chats, the agent of a
    chat can be switched, and permission prompts appear in the sender's chat.
  - Browser: cookies can be imported for chosen sites from another browser, with page approval.
  - Linux: a system tray with minimize to tray, an unread badge on the launcher, and Orca no
    longer registers as the handler for Markdown files.
  - Bots and connectors: Feishu/Lark setup, @ mentions of bots, pinned side chats, and Slack
    cards for questions that need you.
  - Tasks: GitLab issues and merge requests are searchable.
  - About 2,800 fixes and 430 performance changes.
- **Fork:**
  - Host resume: upstream now keeps each pane's resume record in the main process on every host,
    and keeps it when an agent is ended by a signal. So most panes resume by upstream's rules:
    with the launch flags recorded for them, and waiting behind a restore pause. The fork's own
    rules (default flags, no waiting, a plain shell when the resume fails) now apply only to a
    pane that has agent status but no record
    ([issue #40](https://github.com/SwapLabsInc/orca/issues/40),
    [issue #41](https://github.com/SwapLabsInc/orca/issues/41)).
  - Resume handle: the main process applies the fork's rule that a status naming no session keeps
    the pane's saved session; before, only the window did.
  - An agent you quit is still not resumed. Upstream's new record would have brought it back; the
    fork now passes upstream the proof that you quit.
  - Draining a stale daemon stays opt-in and off by default. It is tried after upstream's
    handover declines, and only for the daemon the launch found.
  - Updates: the per-source update rows, the fork's macOS installer and the refusal of a paired
    desktop's pinned version on a fork host are unchanged. Fork builds read only their own
    releases, including in upstream's new Windows bridge step.
  - Holding orchestration mail while you type is unchanged, and still awaits a decision. Upstream
    now also holds the Enter when you typed after a notice was written
    ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
  - The resume chooser, the titlebar name, the leaderboard, the sidebar's fit to the titlebar and
    the nesting of delegated workers in the sidebar are unchanged. The leaderboard is hidden in a
    popped-out window, with the rest of the sidebar footer.

**Build:** [`swaplabs-v1.4.312+202612151635`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.312%2B202612151635)
from [`74af7dd9a44e`](https://github.com/SwapLabsInc/orca/commit/74af7dd9a44edc9c33199d421c1d2ddcbbb9ffb3),
published on 15 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 49590861555](https://github.com/SwapLabsInc/orca/actions/runs/49590861555)). The build of
the merge itself, `f2d43069d042`, failed on both Linux legs because a package mirror was down
([run 49581301702](https://github.com/SwapLabsInc/orca/actions/runs/49581301702)); this one adds
only the build fix for that ([#167](https://github.com/SwapLabsInc/orca/pull/167)). Upstream
released 1.4.296 to 1.4.311 in this range, so the base moved to 1.4.312. No installation of it was
checked for these notes.

**Not checked:** the app itself. Nothing in this sync was run in a window or on a host: not the
resume of a pane after a restart, not the daemon handover or drain, not the update rows. The
daemon protocol changed (72 to 74), so a host that updates to this build keeps its older daemon
and that daemon's terminals until they end.

**Known in this build:** eleven upstream tests fail on the fork, four more than in the
7 December build. The four new ones are upstream's tests of its own mail holds, which the fork's
typing hold answers first ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
The others are unchanged ([issue #116](https://github.com/SwapLabsInc/orca/issues/116),
[issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite, and the desktop and mobile web
bundle builds on the merged code. One ratchet
([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails as before, and the tests above.
End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/3ed5afdde6e5...f2d43069d042)

## 7 December 2026 upstream sync

**`1.4.296-swaplabs.202612071126` · Changes since the 6 December sync (`83c6880f3bc7`)**

Brings in 366 upstream commits, upstream's `main` as of 7 December (releases 1.4.293 to 1.4.295),
through [fork PR #162](https://github.com/SwapLabsInc/orca/pull/162). 4 files conflicted. Every
fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Terminals: the Rust terminal host is on by default and its Experimental setting is gone.
    Terminals run in a detached `orca-terminal-host` process, and a daemon from an older build of
    the same protocol hands its live terminals to the new daemon. If the binary is missing or
    fails to start, Orca falls back to the previous terminal backend;
    `ORCA_USE_RUST_PTY_HOST=0` turns it off. Split pane headers show the shell's or program's
    icon. The daemon protocol moves to 72.
  - Sidebar: a new Group by Host view lists workspaces under the machine they run on, and the
    Hosts filter now only filters. The filter, add-project and Bots header buttons appear on
    hover, and Minimal cards show pull request and Linear details on hover.
  - Usage: Claude's reset grants are shown and can be spent from the usage popover, with Refresh
    and Use reset actions. A saved account can be paused for automatic switching.
  - Updates: turning automatic updates off, or a team policy that disables them, cancels a
    background check that is already running.
  - Bots: the New Bot dialog can attach a project.
  - Settings: the Linear and Jira cards follow the Host menu, Settings → Projects shows the
    sidebar's project groups, and a Project Settings overview page replaces the Checkouts section.
  - Workspaces: a parent workspace cannot be removed while a child worker is live.
  - CLI: `orca linear view` lists and shows custom Linear views.
  - Standalone servers (`orcad`): an updater that checks, downloads and installs a version its
    paired desktop pins, protecting open terminals. It is not advertised to desktops yet.
  - Look: the tab strip takes the colour of the chat or terminal pane, and workspace panels have
    rounded corners.
  - About 260 fixes and 18 performance changes.
- **Fork:**
  - Sidebar: in the new Group by Host view a delegated worker stays nested under its coordinator,
    so it is listed in its coordinator's host section and not under its own host. Upstream nests
    its own cross-machine child workspaces the same way
    ([issue #92](https://github.com/SwapLabsInc/orca/issues/92)).
  - Updates: the per-source update rows and the refusal of a paired desktop's pinned version on a
    fork host are unchanged. Two of the fork's release-source functions moved into a fork-owned
    file, because the upstream file they sat in passed the repository's line limit
    ([issue #45](https://github.com/SwapLabsInc/orca/issues/45)).
  - Draining a stale daemon stays opt-in and off by default; upstream's handover is tried first.
  - Holding orchestration mail while you type is unchanged, and still awaits a decision
    ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
  - Auto-resume, the resume chooser, the titlebar name, the leaderboard and the sidebar's fit to
    the titlebar are unchanged.

**Build:** [`swaplabs-v1.4.296+202612071126`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.296%2B202612071126)
from [`3ed5afdde6e5`](https://github.com/SwapLabsInc/orca/commit/3ed5afdde6e52d4fdc0fcc673ed9c987ca1b9a68),
published on 7 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 47810112751](https://github.com/SwapLabsInc/orca/actions/runs/47810112751)). Upstream
released 1.4.293 to 1.4.295 in this range, so the base moved to 1.4.296. minidev-alex1 runs it:
on 15 December the host updater's record names this release as the installed one. No other
installation was checked for these notes.

**Not checked:** the Rust terminal host on a fork host, and the handover of live terminals. This
is the first fork build with the host on by default and the first of protocol 72, so a host that
updates to it keeps its older daemon and that daemon's terminals, as with every protocol change.
From the next build of the same protocol on, a host update is expected to hand live terminals to
the new daemon instead of keeping the old one; that was read from the code and not seen on a host
([issue #149](https://github.com/SwapLabsInc/orca/issues/149)). Also not looked at in a running
app: the Group by Host view with a delegated worker.

**Known in this build:** the same seven upstream tests fail on the fork as in the 6 December
build, and the app behaves as before in each case
([issue #77](https://github.com/SwapLabsInc/orca/issues/77),
[issue #116](https://github.com/SwapLabsInc/orca/issues/116),
[issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before, and the tests above. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/83c6880f3bc7...3ed5afdde6e5)

## 6 December 2026 upstream sync

**`1.4.293-swaplabs.202612061136` · Changes since the 5 December sync (`0243d24b63e7`)**

Brings in 280 upstream commits, upstream's `main` as of 6 December (release 1.4.292), through
[fork PR #160](https://github.com/SwapLabsInc/orca/pull/160). 3 files conflicted. Every fork
feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Projects: a project can hold several repositories, a task can live in a plain folder, source
    control is one view across a project's repositories, and a project can keep secrets.
  - Terminals: a terminal daemon kept across an update because it still had terminals or agents
    is now replaced as soon as it is idle, on every platform. It is checked again every 5 minutes;
    before, only macOS did this, and only when a new terminal was opened. On Linux, a daemon that
    reached systemd's task limit could no longer start terminals; the limit is lifted.
  - Look: the workspace frame, tabs and pane edges are refined, with one card around the panes.
    The app rail can hide itself like the macOS Dock. New profiles start with the app rail and
    the Activity Center on, and without the Workspace board.
  - Agents: Claude's "waiting" status clears once you approve its permission prompt. MiniMax Code
    is a supported terminal agent and Qoder CLI CN a chat agent. Saved Antigravity accounts can be
    given a display name.
  - Chat: notes on images, HTML attachments open as pages, and messages queued while a worktree
    is being created go into its first turn.
  - WSL: WSL hosts are out of Experimental, on by default, and connect at launch.
  - Mobile: video and image previews in artifacts, diffs and web pages.
  - Sidebar: the Non-Orca worktrees dialog groups its list by source.
  - Electron 45.6.1 and dependency security updates.
  - About 230 fixes and 10 performance changes.
- **Fork:**
  - Draining a stale daemon stays opt-in and off by default. Upstream's new idle replacement acts
    on a daemon the launch kept; a daemon the drain moved aside is not touched by it. The drain's
    two checks moved into a fork-owned file, because the upstream file they sat in reached the
    repository's line limit ([issue #44](https://github.com/SwapLabsInc/orca/issues/44)).
  - Holding orchestration mail while you type is unchanged, and still awaits a decision
    ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
  - Auto-resume, the resume chooser, the per-source update rows, the titlebar name, the
    leaderboard, the sidebar's fit to the titlebar and the nesting of delegated workers in the
    sidebar are unchanged.

**Build:** [`swaplabs-v1.4.293+202612061136`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.293%2B202612061136)
from [`83c6880f3bc7`](https://github.com/SwapLabsInc/orca/commit/83c6880f3bc74f350284ad3a51cb93ffebcc8757),
published on 6 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 47644670932](https://github.com/SwapLabsInc/orca/actions/runs/47644670932)). Upstream
released 1.4.292 in this range, so the base moved to 1.4.293. minidev-alex1 runs it: on
7 December its `orca-serve` process reported `1.4.293-swaplabs.202612061136`, and the host
updater's record names the same release. No other installation was checked for these notes.

**Not checked:** upstream's idle replacement of a kept daemon on a Linux host. A fork host that
updates to this build should now replace the previous build's daemon once its last terminal and
agent end, where it used to keep that daemon until someone recycled it; that was read from the
code and not seen on a host. Also not looked at in a running app: the sidebar and titlebar under
upstream's new workspace frame and with the app rail hidden.

**Known in this build:** the same seven upstream tests fail on the fork as in the 5 December
build, and the app behaves as before in each case
([issue #77](https://github.com/SwapLabsInc/orca/issues/77),
[issue #116](https://github.com/SwapLabsInc/orca/issues/116),
[issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before, and the tests above. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/0243d24b63e7...83c6880f3bc7)

## 5 December 2026 upstream sync

**`1.4.292-swaplabs.202612051152` · Changes since the 4 December sync (`9f9aebf71600`)**

Brings in 334 upstream commits, upstream's `main` as of 5 December (release 1.4.291), through
[fork PR #158](https://github.com/SwapLabsInc/orca/pull/158). 21 files conflicted. Every fork
feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Sharing: paired computers and shared agents. A teammate can be given access to an agent on
    your machine, limited to an allow-list, with their own tabs and terminals kept apart from
    yours.
  - Look: a redesign of tabs and panes. Split panes each carry a title header, and editor,
    Settings and dialog sections open and close with an animation.
  - Terminals: an experimental Rust terminal host, off by default. With it on, terminals live in
    a detached process, and a daemon from an older build of the same protocol hands its live
    terminals to the new daemon instead of being kept. The daemon protocol moves to 69.
  - WSL: a paired desktop lists and opens the WSL hosts of the machine it is paired with, and
    their terminals are relayed.
  - Agents: Gemini CLI is back as a terminal, Chat and bot agent. Automatic account switching is
    out of its experiment gate, as a Beta card in Settings.
  - Chat: Markdown is styled as you type, every attachment opens in a preview, you can decline an
    approval in your own words, attach files to an answer, and fork or rewind a chat for agents
    that have no such feature of their own. A rewind offers to rewind the workspace's files too.
    Text size and line height are settings.
  - Orchestration: `send --interrupt` works for every worker and stops a terminal's turn too.
    Mail typed into a terminal is no longer submitted when the terminal was waiting on a prompt
    and you have typed a draft over it in the meantime.
  - Files: the explorer's search finds file names and file contents together.
  - Mobile: the phone terminal's key row is a toolbar pill.
  - Diagrams: Mermaid diagrams are drawn by a different renderer.
  - Standalone servers (`orcad`): headless chats survive a restart of `orcad` and `orca serve` on
    Linux and macOS. Workspace Cleanup reports the disk space it reclaimed.
  - About 220 fixes and 16 performance changes.
- **Fork:**
  - Draining a stale daemon stays opt-in and off by default. Where upstream's new handover applies
    (the experimental Rust terminal host is on), it is tried first, and the drain covers the
    daemons it cannot move ([issue #44](https://github.com/SwapLabsInc/orca/issues/44)).
  - Holding orchestration mail while you type is kept as the fork has it: once you typed anything
    after the mail notice was written into the terminal, Orca presses no Enter and leaves the
    notice to you. Upstream's new check, which reads the prompt to decide, applies only when you
    typed nothing ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
  - Shared agents: a teammate cannot read the fork's leaderboard, and does not see the host's
    release source or its update offer.
  - Auto-resume, the resume chooser, the per-source update rows, the titlebar name, the
    leaderboard and the nesting of delegated workers in the sidebar are unchanged.

**Build:** [`swaplabs-v1.4.292+202612051152`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.292%2B202612051152)
from [`0243d24b63e7`](https://github.com/SwapLabsInc/orca/commit/0243d24b63e7de87be080a1958c97a76ba6cacbc),
published on 5 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 47516624255](https://github.com/SwapLabsInc/orca/actions/runs/47516624255)). Upstream
released 1.4.291 in this range, so the base moved to 1.4.292. minidev-alex1 runs it: on
6 December its `orca-serve` process reported `1.4.292-swaplabs.202612051152`, and the host
updater's record names the same release. No other installation was checked for these notes.

**Not checked:** the handover of live terminals, on any host. It needs the experimental Rust
terminal host and two builds of protocol 69, and this is the first fork build of that protocol
([issue #149](https://github.com/SwapLabsInc/orca/issues/149)). A host that updates to this build
keeps its older daemon and that daemon's terminals, as with every protocol change.

**Known in this build:** seven of upstream's tests fail on the fork. Five are new: they expect
upstream's rule for mail left in a prompt you typed into, and the fork keeps its own
([issue #77](https://github.com/SwapLabsInc/orca/issues/77)). The app behaves as before this sync
there. The other two are the same as in the 4 December build
([issue #116](https://github.com/SwapLabsInc/orca/issues/116),
[issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before, and the tests above. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/9f9aebf71600...0243d24b63e7)

## 4 December 2026 upstream sync

**`1.4.291-swaplabs.202612041129` · Changes since the 3 December sync (`7fe24eda019e`)**

Brings in 412 upstream commits, upstream's `main` as of 4 December (releases 1.4.288, 1.4.289 and
1.4.290), through [fork PR #156](https://github.com/SwapLabsInc/orca/pull/156). 8 files conflicted.
Every fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Terminals: the full Rust terminal daemon that became the default on 1 December is removed
    again, together with the handover of live terminals to it. Terminals run in the TypeScript
    daemon as before 1 December, which now drives each terminal through a small Rust helper
    instead of `node-pty`. The file watcher is a Rust helper as well, and `orcad` is built as a
    standalone program that needs no Node.
  - Updates: an automatic install that waits because restarting would end live terminals or chats
    now shows as ready, with "Restart to Update", where it showed "Update Error".
  - Chat: reply to a specific message, "Send all" for queued messages on desktop and paired
    phones, messages sent while a worktree is still being created are queued, and a Tab badge
    accepts the prompt suggestion.
  - Accounts: opt-in automatic account switching, reordering of saved accounts, DeepSeek API
    accounts with their prepaid balance, and GitHub Copilot CLI credits in the status bar.
  - Copilot: Build and Plan modes and "Approve for me" in chats, model and effort for workers, and
    a Copilot CLI terminal session can be continued in chat.
  - Bots: a bot can no longer close an item that has open PRs, live workers or waits, and an item
    can be reassigned to another bot or to its owner.
  - Agents: Reasonix is a supported terminal agent. The launch picker lists agents in a left rail.
  - Sidebar: worktrees backed by an external Git store are shown.
  - Mobile: Word, PowerPoint and Excel files open in Quick Look or the system viewer, browser tabs
    open in the Floating Workspace, and you can copy your own sent message.
  - Pairing: the desktop shows a toast for a CLI offer and for a device's first pairing, and
    device tokens are stored hashed.
  - About 275 fixes and 24 performance changes. An agent-hook consent prompt was added and
    reverted within this range: hooks install automatically, as before.
- **Fork:**
  - Draining a stale daemon stays opt-in and off by default. With the Rust daemon gone it works as
    it did before 1 December; there is no handover for it to follow
    ([issue #44](https://github.com/SwapLabsInc/orca/issues/44)).
  - Auto-resume on a paired host is unchanged. Two of its steps moved into a fork-owned file,
    because the upstream files they sat in reached the repository's line limit: opening a plain
    shell when a resume is refused, and letting several clients that re-open a pane at once start
    its agent a single time.
  - Keeping a pane's saved conversation, the per-source update rows, the titlebar name, the
    leaderboard and the nesting of delegated workers in the sidebar are unchanged.

**Build:** [`swaplabs-v1.4.291+202612041129`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.291%2B202612041129)
from [`9f9aebf71600`](https://github.com/SwapLabsInc/orca/commit/9f9aebf71600862b8475fb3f0ed6ece800f95d34),
published on 4 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 47325628204](https://github.com/SwapLabsInc/orca/actions/runs/47325628204)). Upstream
released 1.4.288 to 1.4.290 in this range, so the base moved to 1.4.291. minidev-alex1 runs it:
on 5 December its `orca-serve` process reported `1.4.291-swaplabs.202612041129`, and the host
updater's record names the same release. No other installation was checked for these notes.

**Not checked:** what this build does with a full Rust terminal daemon that an earlier build left
running. minidev-alex1 has one with live terminals (`orca-terminal-host` on the protocol 67
socket). This build no longer contains that daemon; it should keep talking to it the way it talks
to any daemon from an older protocol, until its terminals end, but that was read from the code and
not tried ([issue #149](https://github.com/SwapLabsInc/orca/issues/149)). What was seen on
5 December: a terminal this runtime opened reported the 3 December build's version, so new
terminals there still start on a terminal daemon an earlier build left running.

**Known in this build:** the same two upstream tests fail on the fork as in the 3 December build,
and the app behaves as before in both cases
([issue #116](https://github.com/SwapLabsInc/orca/issues/116),
[issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before, and the two tests above. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/7fe24eda019e...9f9aebf71600)

## 3 December 2026 upstream sync

**`1.4.288-swaplabs.202612031138` · Changes since the 2 December sync (`3f8bcb944c56`)**

Brings in 337 upstream commits, upstream's `main` as of 3 December (no new upstream release),
through [fork PR #154](https://github.com/SwapLabsInc/orca/pull/154). 7 files conflicted. Every
fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Updates: the check for a newer release no longer fails on a slow connection. The release list
    is retried and only gives up when the download stalls, where it used to stop after 5 seconds.
    Differential downloads from GitHub work again, and a Linux AppImage waits for Orca to exit
    before it relaunches.
  - Agent resume: a pane keeps its saved conversation when an agent reports "done" without naming
    its session, so a restart before the next turn no longer brings back a plain shell.
  - Antigravity: queued orchestration mail reaches an idle Antigravity terminal, a coordinator can
    approve or deny its prompts, chats show subagents and background commands, and "Approve for
    me" and `/new` work in chats.
  - Orchestration: mail is no longer typed into a terminal in the middle of a word you are typing.
  - Activity: read, unread and clear sync across paired devices.
  - Browser: select several elements, copy or cut them, and move through the page by keyboard.
  - Mobile: cancel a repository clone in progress, swipe the session title to switch tabs, and
    about 20 fixes to the phone note editor.
  - Account: a self-serve "Delete Orca account" flow.
  - New: DeepSeek Harness as an agent, and `orca agent models` to list a provider's model IDs.
  - Standalone servers (`orcad`): updates are staged and switched over with a journal, so a failed
    switch is undone.
  - About 220 fixes, among them PowerShell 7 found outside `PATH` on Windows and empty project
    groups staying inside their host section in the sidebar.
- **Fork:**
  - Fork builds get both updater fixes for their own release source too: the SwapLabs release
    list is read with the same retries and stall timeout.
  - Holding orchestration mail while you type is kept. Upstream now has a shorter hold of its own
    (1.5 seconds after a key); the fork's longer one (4 seconds, and 2 minutes for text you have
    not sent) still applies on top of it
    ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)).
  - Keeping a pane's saved conversation is kept as the fork has it, which is wider than upstream's
    new rule: the fork also keeps it when a status without a session arrives while the agent is
    working ([issue #116](https://github.com/SwapLabsInc/orca/issues/116)).
  - Auto-resume, the per-source update rows, the titlebar name, the leaderboard and the nesting
    of delegated workers in the sidebar are unchanged.

**Build:** [`swaplabs-v1.4.288+202612031138`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.288%2B202612031138)
from [`7fe24eda019e`](https://github.com/SwapLabsInc/orca/commit/7fe24eda019e6bfcd8d243af721e7fc16b47b9d8),
published on 3 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 47097839113](https://github.com/SwapLabsInc/orca/actions/runs/47097839113)). Upstream
released nothing in this range, so the base stays 1.4.288. minidev-alex1 runs it: the 4 December
sync's terminal there reported `1.4.288-swaplabs.202612031138`, and the host updater's record
names the same release. No other installation was checked for these notes.

**Known in this build:** two of upstream's tests fail on the fork, and the app behaves as it did
before this sync in both cases. Upstream's new test expects a pane's saved conversation to be
dropped when a "done" without a session looks like a new conversation, and the fork keeps it
([issue #116](https://github.com/SwapLabsInc/orca/issues/116)). The other is the 2 December one
([issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before, and the two tests above. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/3f8bcb944c56...7fe24eda019e)

## 2 December 2026 upstream sync

**`1.4.288-swaplabs.202612021136` · Changes since the 1 December sync (`9cd382819d14`)**

Brings in 371 upstream commits, upstream's `main` as of 2 December (releases 1.4.286 and 1.4.287),
through [fork PR #152](https://github.com/SwapLabsInc/orca/pull/152). 10 files conflicted. Every
fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Updates: the app you connect from now chooses the release a paired server installs, so a
    team's update rules (channel, delay, minimum version, off) apply to servers too. In Settings →
    About the Channel switcher is always shown instead of sitting in a fold.
  - Terminals: the Rust terminal host is the default on Windows as well. Where it runs, a small
    separate Node daemon starts only when a chat or a bot needs it.
  - `orcad` can be built as a standalone program that needs no Node on the server.
  - Chat: Find searches a chat's whole stored history, and a chat can switch harness.
  - Activity: read rows stay in the inbox, with an Unreads view and select and clear.
  - Sidebar: the default branch is hidden by default, with a one-time notice. A worktree offers
    a one-click Sync for commits that exist only on the local base branch.
  - Orchestration: `send --interrupt` works for chat workers.
  - Mobile: answer "Needs you" asks from an agent's Items, which opens as a page; rename a chat
    from the session menu; push notifications can hide their content
    (`ORCA_MOBILE_PUSH_MODE=redacted`).
  - Windows: hooks report the agent's process, so Orca can tell when an agent has exited.
  - Managed installs: policies to turn telemetry off and to sign in through the OS. A Gitea
    server URL setting. Finished bot worktrees are cleaned up by default.
  - About 30 performance changes and about 250 fixes.
- **Fork:**
  - A fork server still updates only from the SwapLabs release source. Upstream's new
    "client chooses the server's release" reads upstream's release list, so fork servers do not
    take part: they do not offer it and refuse such a request. If your Orca account's team
    manages updates, the app shows a fork server as "update manually", with upstream's wording
    that the server is too old, which is not the real reason
    ([issue #135](https://github.com/SwapLabsInc/orca/issues/135)).
  - The "New Terminal" prompt in a pane whose last tab a runtime closed is kept, rebuilt on
    upstream's new tab strip.
  - Settings → About keeps the note that explains why a fork build downloads an upstream build
    instead of switching to it in place (macOS and Windows).
  - Draining a stale daemon stays opt-in and off by default, and never applies to upstream's new
    Node daemon for chats and bots ([issue #44](https://github.com/SwapLabsInc/orca/issues/44)).
  - Auto-resume, the per-source update rows, the titlebar name, the leaderboard and the nesting
    of delegated workers in the sidebar are unchanged.

**Build:** [`swaplabs-v1.4.288+202612021136`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.288%2B202612021136)
from [`3f8bcb944c56`](https://github.com/SwapLabsInc/orca/commit/3f8bcb944c56decc7fb65077991dca9236ef27b5),
published on 2 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 46872841882](https://github.com/SwapLabsInc/orca/actions/runs/46872841882)). Upstream
released 1.4.286 and 1.4.287 in this range, so the base moved to 1.4.288. minidev-alex1 runs it:
the 3 December sync's terminal there reported `1.4.288-swaplabs.202612021136`. No other
installation was checked for these notes.

**Known in this build:** one of upstream's new tests fails on the fork, because the fork keeps a
pane's record after you end its Claude session and upstream's test expects it gone. The app
behaves as it did before this sync
([issue #151](https://github.com/SwapLabsInc/orca/issues/151)).

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before, and the test above. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/9cd382819d14...3f8bcb944c56)

## 1 December 2026 upstream sync

**`1.4.286-swaplabs.202612011453` · Changes since the 30 November sync (`9075bed92eef`)**

Brings in 1,501 upstream commits, upstream's `main` as of 1 December (releases 1.4.281 to 1.4.285),
through [fork PR #145](https://github.com/SwapLabsInc/orca/pull/145). It is the first sync to catch
up since 27 November, so it is large: 34 files conflicted. Every fork feature is kept, and no
operator decision was needed for the merge. The questions it raised are open issues, linked below.

- **Upstream:**
  - Terminals: a new terminal host written in Rust (`orca-terminal-host`) is the default on macOS
    and Linux. On the first launch after the update, upstream hands running terminals over from the
    old daemon to it without closing them. `ORCA_USE_RUST_DAEMON=0` keeps the old daemon.
  - File watching also moves to a Rust helper (`orca-sidecar`), on by default.
  - Updates: Settings has Off, Check and Install modes, a team can turn updates off, an update
    never moves an install to an older daemon protocol, and remote clients are told which chats and
    terminals an update restart stops. Windows on ARM64 gets native builds. The daily channel is gone.
  - Mobile: update a computer's Orca and its agent CLIs from the phone; browse, search, edit,
    create, share and upload workspace files; add, clone or create a project; sign in to Claude,
    Codex and Jira; attach several photos to a terminal. Most screens share one set of type,
    spacing and motion.
  - MCP servers can be turned on in Orca, and the `/mcp` tray lists and signs in to them before a
    chat's first message.
  - Chat: a worker dock shows the workers a chat started, and chats it handed work to count as
    workers.
  - Source control: a button switches between list and tree view, and a paused rebase, merge or
    cherry-pick shows in the HEAD row. The pull request page has a one-row header.
  - Editor: a Reload from Disk control. Terminal: a setting to draw bold text in normal colors.
  - About 475 performance changes, mostly code the app loads only when it is first used, and about
    700 fixes.
- **Fork:**
  - Settings → About keeps one update row per release source (SwapLabs and upstream). Upstream's
    Off, Check and Install setting and the team policy apply to these rows, and they gain
    upstream's "Skip delay" button. Upstream's own redesign shows a single row; whether the fork
    should follow it is open ([issue #147](https://github.com/SwapLabsInc/orca/issues/147)).
  - Upstream's "never move to an older daemon protocol" check does not apply to fork builds yet:
    fork release files do not state a daemon protocol. Nothing changes compared with earlier fork
    builds ([issue #146](https://github.com/SwapLabsInc/orca/issues/146)).
  - A managed server still links its update instructions in the update dialog. Upstream's new
    server popover on the About card does not show the link
    ([issue #148](https://github.com/SwapLabsInc/orca/issues/148)).
  - Draining a stale daemon stays opt-in and off by default. With the new Rust host, a drained
    Rust daemon is retired by the app, not by itself
    ([issue #44](https://github.com/SwapLabsInc/orca/issues/44)).
  - The TeamClaude leaderboard would have stopped loading after upstream changed how the app loads
    its internal calls; it is wired into the new mechanism.
  - Auto-resume, the titlebar name and the nesting of delegated workers in the sidebar are
    unchanged.

**Build:** [`swaplabs-v1.4.286+202612011453`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.286%2B202612011453)
from [`9cd382819d14`](https://github.com/SwapLabsInc/orca/commit/9cd382819d14f6ba9e03df72cab1fa8d72c38dba),
published on 1 December for Linux (x64 and arm64) and macOS (arm64 and x64)
([run 46672469041](https://github.com/SwapLabsInc/orca/actions/runs/46672469041)). Upstream
released 1.4.281 to 1.4.285 in this range, so the base moved to 1.4.286. minidev-alex1 runs it:
the 2 December sync's terminal there reported `1.4.286-swaplabs.202612011453`. No other
installation was checked for these notes.

**Known in this build:** this is the first fork build that can carry the Rust terminal host.
Whether the fork's build packages it, and how the handover behaves on a host with running agents,
was not checked ([issue #149](https://github.com/SwapLabsInc/orca/issues/149)). Without the host
the app keeps using the old daemon.

**Checked before the merge:** typecheck, lint, the full test suite and the mobile web bundle build
on the merged code. One ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails
as before. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/9075bed92eef...9cd382819d14)

## 30 November 2026 upstream sync

**`1.4.281-swaplabs.202611301458` · Changes since the 26 November sync (`a35f99d2ebb2`)**

Brings in 477 upstream commits, upstream's `main` as of 27 November, through
[fork PR #143](https://github.com/SwapLabsInc/orca/pull/143). The sync run started on 27 November,
died mid-merge and was finished on 30 November; upstream's later commits (about 1,160) come with
the next sync. 10 files conflicted. Every fork feature is kept, and no operator decision was needed
for the merge.

- **Upstream:**
  - Mobile: most screens are reworked. A session's tabs sit in a right-hand sidebar, the browser
    tab has a bottom bar, Files searches the whole workspace, diff lines can be selected and
    commented on, and a computer connects in one step.
  - Session history: a chat that was rewound is listed once, not once per conversation.
  - Orchestration: Orca checks that a mail notice typed into a worker's terminal was submitted,
    presses Enter once more if it was not, and then alerts the coordinator. A reply records the
    message it answers, `task-update --note` adds a note without waking anyone, and
    `worker-start --retry-of` keeps the agent, model and effort.
  - Pull request page: skeleton rows show while the conversation, checks and files load, and
    Graph moves into the Changes menu.
  - Terminal: keystrokes can no longer land inside a large paste, Cmd+click on a URL opens the
    URL, Linux terminals no longer inherit Chromium's lowered priority, and Atuin records Bash
    history.
  - Windows: an update stops every process left in the install folder without PowerShell and
    gives the quitting app 22 seconds first.
  - Browser: the annotate palette docks at the bottom with Grab as the default tool.
  - Many German, French, Spanish, Portuguese, Japanese and Russian translations, and about 85
    performance changes, mostly code the app no longer loads at startup.
- **Fork:**
  - Auto-resume after a host restart reads the session list as before. Its check for a cut-off
    list now also counts the rows upstream's new chat grouping hides, so a capped answer is not
    mistaken for a complete one.
  - Mail pointers are still held while you type to an agent. Upstream's new second Enter is
    pressed only while the prompt shows exactly the notice, so it does not send a draft.
  - The sidebar's titlebar-width fix and the leaderboard are unchanged; their lines moved out of
    an upstream file that reached its size limit.

**Build:** [`swaplabs-v1.4.281+202611301458`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.281%2B202611301458)
from [`9075bed92eef`](https://github.com/SwapLabsInc/orca/commit/9075bed92eef06321947abdc7bf2f5749718bcbd),
published for Linux (x64 and arm64) and macOS arm64
([run 46444752091](https://github.com/SwapLabsInc/orca/actions/runs/46444752091)); the macOS x64
leg was still building when these notes were written. It is the first build since
`swaplabs-v1.4.275+202611251123`, so it also carries the 26 November sync below, including the
move to Electron 45. The mobile bundle size check that failed that build
([issue #141](https://github.com/SwapLabsInc/orca/issues/141)) passes on this code. Upstream
released 1.4.279 and 1.4.280 in this range, so the base moves to 1.4.281. No installation of it
was checked for these notes.

**Known in this build:** upstream's `main` at this commit does not typecheck. The Details button
on the "chats resumed" card names a button style upstream had removed, so that one button shows
without its styling. Upstream restored the style the same day; the next sync brings it.

**Checked before the merge:** lint, the full test suite and the mobile web bundle build on the
merged code. Typecheck reports only the upstream error above, and one ratchet
([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails as before. End-to-end tests
were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/a35f99d2ebb2...9075bed92eef)

## 26 November 2026 upstream sync

**No build of its own; first shipped in `1.4.281-swaplabs.202611301458` · Changes since `swaplabs-v1.4.275+202611251123` (`fcde69d4e6c7`)**

Brings in 274 upstream commits through [fork PR #140](https://github.com/SwapLabsInc/orca/pull/140).
6 files conflicted. Every fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Orca moves from Electron 43 to Electron 45, which needs macOS 13 or newer.
  - Agent Sleep: a sleeping agent reads as idle to orchestration. A message, `terminal send` or
    `worker-start --terminal` wakes it in its own pane, and mail that arrives for a sleeping agent
    wakes it. Orca does not put an agent to sleep while mail is waiting for it.
  - Files: one search field finds file names and text.
  - Chat: a whole HTML page in a code block can be previewed and goes to Slack as an `.html` file,
    subagents open in a sheet inside the chat pane, and long replies no longer freeze while they
    stream.
  - MCP servers: they can be set per repository, a switch in Tools turns the host's servers on or
    off, and Orca offers to restart agent terminals that lost its MCP servers in a restart.
  - Sidebar: a failed auto-name shows a quiet card with Try again and Dismiss, linked items show
    one glyph with a hover peek, and a paired server's workers nest under their coordinator.
  - Items: the reply box is one row with its actions inline.
  - Orchestration: a worker's reports are accepted after a restart reissues its handle, and a
    completion report that timed out is retried.
  - Claude: terminal Claude starts without its bypass switch when the host user is root.
  - Paired servers: port forwards accept connections only from the same macOS account.
  - Many Korean and Simplified Chinese translations, and about 40 performance changes, mostly
    background work the main process no longer does.
- **Fork:**
  - Mail pointers are still held while you type to an agent, on upstream's reworked mail
    selection. Mail for a sleeping agent wakes it, as upstream does.
  - The fork's resume features are unchanged. Upstream's Agent Sleep rework was read against them
    and no contradiction was found.
  - An agent whose mailbox holds only old unread heartbeats (stored before upstream began marking
    heartbeats as handled, on 30 October) could be refused Agent Sleep, or woken with nothing
    typed to it, until it runs `check`
    ([issue #77](https://github.com/SwapLabsInc/orca/issues/77)). Not changed here.

**Build:** none. The fork build for
[`a35f99d2ebb2`](https://github.com/SwapLabsInc/orca/commit/a35f99d2ebb27fe37446a23ffa7d43f0574d03f5)
failed on Linux and macOS ([run 45810344950](https://github.com/SwapLabsInc/orca/actions/runs/45810344950)):
the mobile web bundle the app packages is 1,464 bytes over upstream's size limit. Upstream's own
code is 226 bytes over it, and the fork's changes add 1,238
([issue #141](https://github.com/SwapLabsInc/orca/issues/141)). The newest build is still
`swaplabs-v1.4.275+202611251123` stayed the newest build until the 30 November sync above, whose
build carries these changes. Upstream released 1.4.277 and 1.4.278 in this range.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code. One
lint step fails on an import cycle in two upstream files the fork does not touch, and one ratchet
([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails as before. End-to-end tests
and the app build were not run, so the size limit above was found only by the fork build.

[Full changes](https://github.com/SwapLabsInc/orca/compare/fcde69d4e6c7...a35f99d2ebb2)

## 25 November 2026 upstream sync

**`1.4.275-swaplabs.202611251123` · Changes since `swaplabs-v1.4.274+202611241116` (`b574f0cf96bd`)**

Brings in 270 upstream commits through [fork PR #138](https://github.com/SwapLabsInc/orca/pull/138).
6 files conflicted. Every fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Gemini CLI support is removed. Antigravity chats run on `agy`, with one sign-in choice.
  - Titlebar and tabs: the fold from the last sync is reverted, so titlebar controls no longer
    move into the pane's menu and tabs no longer condense to icons.
  - Orchestration: a finished worker whose terminal is already gone can be released once Orca
    proves its process exited, a finished chat worker sleeps its workspace and keeps its chat,
    stopping a worker leaves a setup that is still running alone, and a worker stopped on purpose
    reads as stopped, not failed.
  - Updates: checking a release no longer crashes Orca behind a proxy that asks for a sign-in.
  - App rail: on by default for new users, one account button replaces Help and Settings, and a
    Customize menu shows or hides rail pages.
  - Source control: a which-changes menu replaces the bottom Commits section, and a branch can be
    rebased from the base-branch row.
  - Agents: a card offers agent CLI updates, Google accounts can be chosen per agent, and Codex
    chats suggest prompts.
  - Paired servers: a server's port forwards come back after a restart.
  - Phones: a coordinator chat shows its workers, and Slack reply identity can be changed.
  - MCP servers per host (a Settings page, sharing with agent terminals and chats) arrive behind a
    switch that is off by default.
- **Fork:**
  - Titlebar: the "Forca … (SwapLabs/…)" name is back to how it was before the fold.
  - Updates: the fork's release checks take upstream's proxy fix; they still read only the fork's
    own release source.
  - Orchestration: a release still waits up to 15 seconds for a worker's closing turn, on
    upstream's reworked release.
  - Upstream's new exit proof does not know the fork's drained terminal daemons. A drained daemon
    that is alive but did not answer at launch could let a worker's release read as exited
    ([issue #44](https://github.com/SwapLabsInc/orca/issues/44)). Not changed here.

**Build:** [`swaplabs-v1.4.275+202611251123`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.275%2B202611251123)
from [`fcde69d4e6c7`](https://github.com/SwapLabsInc/orca/commit/fcde69d4e6c7a3013aefcdddf00cd14625ff992f),
published for Linux and macOS, x64 and arm64
([run 45603882977](https://github.com/SwapLabsInc/orca/actions/runs/45603882977)).
Upstream released 1.4.274 in this range, so the base moves to 1.4.275. No installation of it was
checked for these notes.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code. One
ratchet ([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails as before. End-to-end
tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/b574f0cf96bd...fcde69d4e6c7)

## 24 November 2026 upstream sync

**`1.4.274-swaplabs.202611241116` · Changes since `swaplabs-v1.4.271+202611221128` (`76f475867e3d`)**

Brings in 606 upstream commits through [fork PR #136](https://github.com/SwapLabsInc/orca/pull/136).
It covers two days: the 23 November run resolved its merge and then lost its connection before it
opened a pull request, so the 24 November run finished both. 17 files conflicted (15 and 2). Every
fork feature is kept, and no operator decision was needed for the merge.

- **Upstream:**
  - Updates: a team on Orca Cloud can manage its members' updates (a channel, a delay, a minimum
    version, required updates with a restart deadline). A downloaded macOS update installs on a
    normal quit, and when Orca cannot restart by itself Settings shows "Update ready to install"
    with a Quit Orca button.
  - Titlebar and tabs: with the sidebar collapsed, the titlebar controls fold into the pane's menu
    and tabs condense when the tab strip gets narrow. Pages opened from the app rail fill the
    whole window.
  - Orchestration: a worker's setup terminal, startup tabs and the terminals it created close with
    it. Agents on a paired server can message agents on this computer. Workers started from a
    persistent agent home start as chats.
  - Paired servers: a server's ports can be forwarded to this computer and opened in the default
    browser, a browser tab can move between this computer and a server, and downloads from a
    streamed page save to this computer.
  - Browser: extensions run on SSH and this-device pages, and cookies can be cleared for one
    profile.
  - Chat: Devin, Cline and CodeBuddy Code run in Chat, `/btw` and `/side` show as a Side chat
    pill, and the images in view can be stepped through.
  - Items and bots: a Waiting status for work that waits on something outside, all open questions
    answered with one Send, avatar outfits, and next run times in the bot panel.
  - Sidebar: project badges, and a reworked workspace cleanup with grouped cards and progress.
  - Phones: many screens simplified into plain lists.
  - Fixes: an automation run survives a quit or an update and is judged again at startup, an
    agent's own command-finished mark no longer ends its command, and terminal GPU memory is
    freed on Mac when the glyph cache grows large.
- **Fork:**
  - Updates still come only from the fork's own release source, including an update a team
    requires. Nothing changes for anyone without an Orca Cloud team. What a fork build should do
    with a team's update rules is open in
    [issue #135](https://github.com/SwapLabsInc/orca/issues/135).
  - Settings → Updates keeps the fork's layout and takes upstream's "Update ready to install"
    block with its Quit Orca button.
  - macOS self-update: the fork's own installer is kept apart from two new upstream rules written
    for Squirrel; with the first one applied, every fork macOS update would have ended in a
    staging timeout. Not tried on a Mac.
  - Titlebar: the "Forca … (SwapLabs/…)" name is the first control to fold when the collapsed
    titlebar runs out of room.

**Build:** [`swaplabs-v1.4.274+202611241116`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.274%2B202611241116)
from [`b574f0cf96bd`](https://github.com/SwapLabsInc/orca/commit/b574f0cf96bdf40ff714e20a76a44d69fbcdd7e7),
published for Linux and macOS, x64 and arm64
([run 45382577403](https://github.com/SwapLabsInc/orca/actions/runs/45382577403)).
Upstream released 1.4.271, 1.4.272 and 1.4.273 in this range, so the base moves to 1.4.274. No
installation of it was checked for these notes.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code, and a
render check of the new Settings state. One ratchet
([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails as before. End-to-end tests
were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/76f475867e3d...b574f0cf96bd)

## 22 November 2026 upstream sync

**`1.4.271-swaplabs.202611221128` · Changes since `swaplabs-v1.4.269+202611211126` (`291eb043411a`)**

Brings in 290 upstream commits through [fork PR #133](https://github.com/SwapLabsInc/orca/pull/133).
14 files conflicted, 8 of them tests that upstream deleted. Every fork feature is kept, and no
operator decision was needed for the merge.

- **Upstream:**
  - Tests: upstream deleted about 93% of its test files, with their helpers and the CI jobs that
    ran them, and now treats a committed test as the exception. Nothing in the app changes.
  - Orchestration: a coordinator is told when a worker's agent exits while its terminal stays
    open, when a worker's model retries or gives no reply for 10 minutes, and when a question
    will not be answered. `worker-read` serves a worker's newest messages.
  - Chat: chats can be deleted, a chat continues after a usage limit by default, sub-folder
    conversations open and resume in Chat, and the chips show Claude's current model and effort
    after `/model`.
  - Bots: `bot reply --choice` puts buttons on a Slack reply, other Slack apps can be added to
    "Who can ask", and each closed item is journaled in the bot's memory.
  - Phones: the iOS icon shows the unread workspace count, and an agent's connectors, memory,
    skills, automations and sharing can be managed from the phone.
  - Sidebar: nested child workspaces show lineage connectors.
  - Settings → Updates: the update texts are whole sentences, the buttons read "Download update"
    and "Restart to update" without the version, and the channel names are translated.
  - Fixes: GitHub loads all pull request checks, a changed `origin` is followed for every forge,
    cookies import into an SSH host's browser, and several WSL host moves.
- **Fork:**
  - Settings → Updates takes upstream's new wording. With two release sources the status line
    still names the source ("Version 1.4.198 (Orca upstream) is ready to install."), and the
    restart and local-build download buttons no longer show the version.
  - Agent resume on a paired computer: an agent you quit at its shell (Codex, or Claude with
    Ctrl-C) is no longer resumed when that computer later loses the terminal. It stays available
    for a manual resume, as it already did on the desktop. This comes from an upstream change and
    was not tried on a host ([issue #41](https://github.com/SwapLabsInc/orca/issues/41)).
  - Tests: 25 test helper files that upstream deleted are kept, because 15 fork test files use them.
    Whether the fork keeps its tests as they are is open in
    [issue #123](https://github.com/SwapLabsInc/orca/issues/123).

**Build:** [`swaplabs-v1.4.271+202611221128`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.271%2B202611221128)
from [`76f475867e3d`](https://github.com/SwapLabsInc/orca/commit/76f475867e3db803c8ce0726a34c8bed212a27b4),
published for Linux x64 and arm64. The macOS arm64 and x64 builds were still running when these
notes were written ([run 45017449901](https://github.com/SwapLabsInc/orca/actions/runs/45017449901)).
Upstream released 1.4.269 and 1.4.270 in this range, so the base moves to 1.4.271. No installation
of it was checked for these notes.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code. The lint
finding of [issue #111](https://github.com/SwapLabsInc/orca/issues/111) is gone; one ratchet
([issue #95](https://github.com/SwapLabsInc/orca/issues/95)) fails as before. End-to-end tests
were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/291eb043411a...76f475867e3d)

## 21 November 2026 upstream sync

**`1.4.269-swaplabs.202611211126` · Changes since `swaplabs-v1.4.267+202611202143` (`76097f157256`)**

Brings in 415 upstream commits through [fork PR #131](https://github.com/SwapLabsInc/orca/pull/131).
5 files conflicted, after upstream moved its startup sequence into one place and changed how the
sidebar reads host status. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Chat: Kiro, Auggie, Goose, Gemini CLI, Kilo Code, MiMo Code, Factory Droid and Qwen Code
    run in Chat. The @ mention menu lists folders, and Pi, Copilot and agents without a skill
    loader show visuals inline. Antigravity installs the real `agy`, and Google-account users
    can choose it.
  - Bots: bots can run on Kiro, Kimi Code, Auggie, Goose, Gemini CLI, Kilo Code, MiMo Code,
    Factory Droid and Qwen Code. One bot group can hold bots from paired computers, group chats
    take image attachments, and a managed agent's `@Name` reply hands the turn to that member.
    Each connector has its own page, and a remote computer whose Slack token expired is offered
    this Mac's token first.
  - Slack: `orca slack` can pin, list, write canvases and show scheduled posts. Images on a
    Slack request reach the agent as images, and an answer says how long its turn ran.
  - GitHub: more than one GitHub account can be linked.
  - Items: several waiting questions are answered one after another and posted as one comment.
  - Phones: hand a workspace or a History session to another agent, resume a chat in a new
    CLI, import an agent from another app, manage an agent's tools, webhooks and settings,
    answer item questions and Google setup in chat, and see tool approvals and access requests
    together under "Needs you". Waits are listed under Automations with Cancel.
  - Cursor terminals offer "Approve for me". Terminal file links honour `#L<line>` and line
    ranges.
  - Settings shows a paired server's own Orca account when that server is picked.
  - The experimental app rail gains Tasks, Automations, Artifacts, Skills and Orca Mobile.
  - Fixes: deleting the active workspace no longer wakes a sleeping sibling, Stage All works
    with shared `node_modules` links, and WhatsApp Web loads in the built-in browser.
- **Fork:**
  - No feature changed.
  - macOS self-update: the check that reports how the previous update went still runs once the
    first window can paint. Upstream rewrote the startup code around it, and this was not tried
    on a Mac.
  - Two files reached upstream's line limit, so the fork's code in them moved into fork-owned
    files with no change in behaviour.

**Build:** [`swaplabs-v1.4.269+202611211126`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.269%2B202611211126)
from [`291eb043411a`](https://github.com/SwapLabsInc/orca/commit/291eb043411a8429bad718639d77a3c684c5e05b),
published for Linux and macOS, x64 and arm64
([run 44899072020](https://github.com/SwapLabsInc/orca/actions/runs/44899072020)).
Upstream released 1.4.267 and 1.4.268 in this range, so the base moves to 1.4.269. No installation
of it was checked for these notes.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code; the
folders touched by a later file move were run again after it. One lint finding
([issue #111](https://github.com/SwapLabsInc/orca/issues/111)) fails as it did on the
20 November build. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/76097f157256...291eb043411a)

## 20 November 2026 upstream sync

**`1.4.267-swaplabs.202611202143` · Changes since `swaplabs-v1.4.264+202611191902` (`9873e0874b5c`)**

Brings in 842 upstream commits through [fork PR #129](https://github.com/SwapLabsInc/orca/pull/129).
20 files conflicted. The run stopped for one operator decision
([issue #127](https://github.com/SwapLabsInc/orca/issues/127)) and merged after it; every other
fork feature is kept as it was.

- **Upstream:**
  - Updates: an opt-in setting installs desktop updates automatically, and a delayed update
    that has aged out of the release feed is still offered. Orca no longer starts an update
    check while a download is running.
  - Agent sessions: each pane keeps its own agent conversation through sleep and wake, and a
    pane whose agent has exited opens a plain shell instead of resuming.
  - Chat: Orca installs its own Codex, OpenCode, Cursor, Copilot, Grok, Kimi Code and OMP on a
    host that has none, offers an update when a Claude Code or Codex CLI is behind, and says
    why a CLI update failed. Antigravity chats can sign in with a Gemini API key or Google
    Cloud credentials. Worker names in chat rows open the worker.
  - Bots and items: bots can run on Cursor, Copilot and Hermes. Waiting questions show as
    cards on the item page, and the comment box is a larger composer with quick replies.
  - Slack: `orca slack post --at` schedules a post, a thread says what its turn is doing, and
    long answers are sent whole.
  - Phones: answer workers' permission prompts in the coordinator chat, see a host's Orca
    version, pick the shell for a new terminal on a Windows host, mark workspaces read or
    unread, and use `/fork` and `/usage`. Workspace deletes say what they lose.
  - Settings: paired clients can read and change a server's notification switches, and
    Settings shows how much space Codex chat history takes.
  - Terminals: recent pasted and dropped images can be previewed, images stay visible after
    hidden-tab output, and a host can restart an agent pane in place.
  - Notices: Orca suggests cleaning up workspaces when the disk is almost full, and Memory
    Saver when inactive browser tabs stay loaded.
  - Git and GitHub: a merge is refused when the pull request's head moved past the one shown,
    and a workspace delete that fails partway keeps the branch and can be finished later.
  - Linux: relaunch works after a crash instead of failing on leftover processes.
  - An experimental app rail, off by default.
- **Fork:**
  - Host resume: an agent session is still resumed after its terminal is lost when only the
    agent's process showed the exit, which upstream's new rule would have turned into a plain
    shell. The operator chose to keep this
    ([issue #127](https://github.com/SwapLabsInc/orca/issues/127)).
  - Four other resume cases now follow upstream and are tracked on
    [issue #41](https://github.com/SwapLabsInc/orca/issues/41). On a local desktop, a pane
    forgets its saved resume when only the agent's process showed the exit.
  - Update sources: the SwapLabs and upstream buttons work with automatic updates and show
    upstream's shorter wording. Automatic updates were not tried with the fork's macOS
    installer. A SwapLabs build with an update delay still sees only the feed's newest
    entries ([issue #43](https://github.com/SwapLabsInc/orca/issues/43)).
  - Five files reached upstream's line limit, so the fork's code in them moved into
    fork-owned files with no change in behaviour.

**Build:** [`swaplabs-v1.4.267+202611202143`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.267%2B202611202143)
from [`76097f157256`](https://github.com/SwapLabsInc/orca/commit/76097f1572560b1753aac84dcd6ac5798dffacaa),
for macOS arm64 and x64 and Linux x64 and arm64. Upstream released 1.4.264, 1.4.265 and 1.4.266 in
this range, so the base moves to 1.4.267. No installation of it was checked for these notes.

**Checked before the merge:** typecheck and lint on the merged code; the full test suite on the
resolved merge before the decision, and every runtime and agent-hook test after it. A test
written for the decision showed the session resumes on the previous build, opens a plain shell
under upstream's rule, and resumes again on this merge. One lint finding
([issue #111](https://github.com/SwapLabsInc/orca/issues/111)) fails as it did on the
19 November build. The fork's end-to-end test for host resume could not be used: it fails on
the previous build too ([issue #128](https://github.com/SwapLabsInc/orca/issues/128)).

[Full changes](https://github.com/SwapLabsInc/orca/compare/9873e0874b5c...76097f157256)

## 19 November 2026 upstream sync

**`1.4.264-swaplabs.202611191902` · Changes since `swaplabs-v1.4.262+202611171134` (`7e7d365943f4`)**

Brings in 250 upstream commits through [fork PR #125](https://github.com/SwapLabsInc/orca/pull/125).
This is the 18 November sync: its run lost its connection after resolving the merge, and it was
finished a day later, so upstream's commits from 18 and 19 November are not in it yet. 10 files
conflicted, most of them on import lines, after upstream regrouped its end-to-end tests and
sidebar code by feature. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Chat: Hermes Agent runs in Chat, and its sessions show in Session History. Orca installs
    its own Claude on a host that has none and keeps it updated without asking; Claude and
    Codex can be installed on Windows hosts. Permission mode changes apply to the running chat,
    Claude's suggested next prompt shows in the empty composer, and the usage-limit notice is
    one compact row. A setting turns off spellcheck and autocorrect in the composer. On a Mac,
    supported chats and background agents run under "Orca Agents".
  - Usage: Stats & Usage counts SSH hosts and `orca serve` servers and shows the host picked
    in Settings. The status bar shows a paired server's Claude and Codex usage on its account
    rows.
  - Onboarding: new users start with Chat UI and the new workspace cards, and an empty sidebar
    section has a friendlier intro.
  - Orchestration: `/orchestration` and parallel branch work go to Orca workers, a paired
    server's worker reports are accepted, and a worker on another host nests under the
    workspace that started it.
  - Browser: Chrome extension side panels work in the built-in browser, the default browser
    identity is Native so Cloudflare checks pass, and pages on "This device" get the local
    toolbar. SSH host browser commands run on the desktop tab or refuse.
  - Ports: a Forward button on managed SSH ports, and other users' ports are hidden on shared
    hosts.
  - Terminals: a scroll-sync loop that ran out of memory is fixed, and WebGL glyphs are drawn
    at the terminal font size. Electron is updated to 43.8.10 for a Chromium security fix.
  - Sidebar and projects: a hidden project's workspaces stay under a shown folder workspace,
    Remove Project says how many workspaces it also removes, and slash-separated branch names
    are preserved.
  - WSL: projects saved under a mapped WSL drive letter can be moved to the WSL host.
  - CLI: `orca linear connect` connects Linear on any Orca host. `orca uninstall` is removed;
    uninstall lives in Settings → Advanced.
  - Settings: ⌘, opens Settings on macOS, and "Delete agent history when a workspace is
    deleted" moved to Settings → Agents.
  - Phones: choose Chat or CLI when starting an agent, quote a passage of an agent reply into
    the chat box, change text size from the session menu, search from the browser address bar,
    and see image diffs. Terminal pastes up to 16 MiB are accepted.
  - Performance: Codex transcripts are read off the main thread, chat views mount only once
    their tab is shown, and several repeated main-thread reads and saves are gone.
- **Fork:**
  - No feature changed.
  - The fork's three end-to-end tests moved to follow upstream's new test folders.
  - Upstream added a check that counts blocking file reads on the main thread. It also counts
    the fork's existing ones (the daemon handover at launch, the macOS self-updater, the build
    list), so they are recorded as existing
    ([issue #98](https://github.com/SwapLabsInc/orca/issues/98)). No code changed.

**Build:** [`swaplabs-v1.4.264+202611191902`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.264%2B202611191902)
from [`9873e0874b5c`](https://github.com/SwapLabsInc/orca/commit/9873e0874b5c3f884b5bff546265e9dce5262c57),
published for Linux x64 and arm64. The macOS arm64 and x64 builds were still running when these
notes were written ([run 44594015894](https://github.com/SwapLabsInc/orca/actions/runs/44594015894)).
Upstream released 1.4.262 and 1.4.263 in this range, so the base moves to 1.4.264. No installation
of it was checked for these notes.

**Checked before the merge:** typecheck and lint on the merged code, and the full test suite on
the resolved merge before two fork functions were moved between files; the fork's own tests and
the touched folders were run again after that. One lint finding
([issue #111](https://github.com/SwapLabsInc/orca/issues/111)) fails as it did on the
17 November build. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/7e7d365943f4...9873e0874b5c)

## 17 November 2026 upstream sync

**`1.4.262-swaplabs.202611171134` · Changes since `swaplabs-v1.4.262+202611161217` (`82d4773daa7a`)**

Brings in 233 upstream commits through [fork PR #122](https://github.com/SwapLabsInc/orca/pull/122).
18 files conflicted, most of them on import lines or in tests, after upstream regrouped more of
its code by owner and deleted a large part of its updater tests. Every fork feature is kept, and
no operator decision was needed.

- **Upstream:**
  - Agents: agents message each other through Orca mail instead of typing into each other's
    terminals. `orca agent list`, `show` and `read` find any agent by its Orca session ID, and
    `orca agent installed` lists the installed agent CLIs. Claude sessions restart on the new
    account as soon as you switch accounts. A queued Steer is sent once the agent can take it.
  - Agent picker: one card with agent tabs on top, open-as-chat and open-as-terminal buttons, a
    Default effort option, and models listed before the first chat.
  - Chat: a Codex chat archived in Codex reopens, and a used conversation is never silently
    replaced. Moved or copied Claude chats continue in Chat. Claude's permission requests show
    an approval card, and a Chat send no longer merges with text in the agent's input line.
  - Workspace cleanup: Manual and Automatic sections with clear rule checks, and settings to
    delete a deleted workspace's Claude Code, Codex and Orca chats with it.
  - Editor: git blame for the cursor line, an End of Line setting (new files use the owning
    host's line ending), and unsaved drafts reopen for workspaces that disappeared while Orca
    was closed.
  - Hooks: a repo's `orca.yaml` hooks are approved once, not for each version, on desktop and
    phone.
  - Terminals and links: remote file links have a "Download…" action, and the floating
    workspace can reset its position and size.
  - Dialogs and settings: confirmation dialogs share one layout, Enter in Settings search opens
    the first result, and split dividers are easier to grab.
  - Stats: the daily usage chart can toggle token types.
  - Plugins: plugin frames get the app's fonts, plugin workers can use saved git logins, and
    frame requests queue instead of being refused.
  - WSL and Windows: a WSL host is offered for folders on a drive mapped to a distro share,
    installs recover from a stuck lock, and `wsl.exe` is not launched when WSL is absent.
  - Uninstall: stops the terminal daemon and lists SSH hosts under the hooks row.
  - Phones: terminal and chat text settings (font, size, line spacing, weight), installs from
    GitHub update from GitHub, and an interrupted desktop page download resumes.
  - Performance: fewer repeated status, orchestration and session-history updates between the
    host and the desktop, and faster search indexing during a backlog.
- **Fork:**
  - No feature changed.
  - Upstream deleted the test helpers its updater tests were built on, and one used by the
    fork's resume tests. The fork keeps those helpers so its own update and resume tests still
    run ([issue #123](https://github.com/SwapLabsInc/orca/issues/123) asks whether to keep
    carrying them). Seventeen fork test cases moved out of test files upstream deleted or cut.
  - Five fork source files moved to follow upstream's folders.

**Build:** [`swaplabs-v1.4.262+202611171134`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.262%2B202611171134)
from [`7e7d365943f4`](https://github.com/SwapLabsInc/orca/commit/7e7d365943f4cd611d65e8de2f0d041a6fac9105),
for macOS arm64 and x64 and Linux x64 and arm64. Upstream cut no new release, so the base stays
1.4.262. No installation of it was checked for these notes.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code. One
lint finding ([issue #111](https://github.com/SwapLabsInc/orca/issues/111)) fails as it did on
the 16 November builds. The session-history test that failed on those builds
([issue #116](https://github.com/SwapLabsInc/orca/issues/116)) no longer fails, because upstream
removed that case; the question behind it is still open. One upstream chat test failed once
under load and passed when run alone. End-to-end tests were not run.

[Full changes](https://github.com/SwapLabsInc/orca/compare/82d4773daa7a...7e7d365943f4)

## 16 November 2026 upstream sync

**`1.4.262-swaplabs.202611161138` · Changes since `swaplabs-v1.4.260+202611151120` (`9f2d1e3bd432`)**

Brings in 215 upstream commits through [fork PR #118](https://github.com/SwapLabsInc/orca/pull/118).
30 files conflicted, 17 of them on import lines only, after upstream regrouped the rest of its
shared code by owner and changed how a sleeping pane keeps its agent's status. Every fork feature
is kept, and no operator decision was needed.

- **Upstream:**
  - Agents: a finished agent stays marked Done while its pane sleeps, a slept workspace stays
    asleep when Orca relaunches, and saved terminal sessions survive repeated sleeps. Saved
    Claude and Codex accounts can be named and show their observed plan.
  - Sidebar: new worktree cards, with a tip that explains the blue unread dot. Completion checks
    stay visible for unread agents.
  - Chat: hidden chats are paused so switching is faster, and chats use less memory. Cursor runs
    in Chat, Antigravity Chat works on Windows, `/mcp` manages MCP servers in Claude and Codex
    chats, an agent's sign-in request shows as a card, and Grok's `/goal` shows in the goal
    banner.
  - Notifications: notifications can be muted per worktree.
  - Tabs: the + menu has a customizable icon row.
  - Browser: sites stay signed in across restarts, each repo can pick a browser profile for its
    new tabs, "open another app" choices are remembered per site, and idle hidden pages are
    freed.
  - Terminals: panes restore in their last shell folder, links open on middle-click, and a
    rebindable shortcut copies the session ID.
  - Editor: a bindable shortcut toggles the Edit/Changes view, and PowerShell is a code block
    language.
  - Tasks: the Jira board's lanes reorder by dragging their headers, and GitHub tasks filter by
    several authors.
  - Settings: Advanced can remove Orca's hooks, CLI and services (also `orca uninstall`), and
    community language packs can be found in settings and onboarding. Japanese, Simplified
    Chinese and Turkish translations are more complete.
  - Plugins: update review is clearer, and an update can be approved from its toast.
  - Computer use: flags for smaller screenshots, and macOS apps without a Dock icon are listed
    while they show a window.
  - Phones: project groups show in the workspace list, a chat tab reopens where its transcript
    was left, `/mcp` works in chat, and one setting covers chat and terminal links.
- **Fork:**
  - No feature changed.
  - The fork's rule for a lost terminal (keep the agent's session so the pane can resume it) was
    rebuilt on upstream's new sleeping-pane code. A pane that is slept with a finished agent now
    follows upstream's rule; every other case follows the fork's, as before.
  - 13 fork source files moved to follow upstream's folders, and two fork test cases moved out
    of test files upstream deleted.

**Build:** [`swaplabs-v1.4.262+202611161138`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.262%2B202611161138)
from [`b2610cf43171`](https://github.com/SwapLabsInc/orca/commit/b2610cf43171c53d0f29de3130b6c9fa27f92496),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base moved to 1.4.262: upstream cut
v1.4.260 and v1.4.261, and both tags were copied to the fork. No installation of it was checked
for these notes.

**Checked before the merge:** typecheck, lint and the full test suite on the merged code. One
lint finding ([issue #111](https://github.com/SwapLabsInc/orca/issues/111)) and one upstream test
([issue #116](https://github.com/SwapLabsInc/orca/issues/116)) fail as they did on the
15 November build. The paired-host resume was not tested end to end.

**Found after the merge:** the sync added one small build-config file in a place the stricter CI
typecheck does not allow, so that check failed on this commit. The app's code is unaffected and
this build was made normally. [Fork PR #120](https://github.com/SwapLabsInc/orca/pull/120) moved
the file ([`82d4773daa7a`](https://github.com/SwapLabsInc/orca/commit/82d4773daa7a7e6a29a9759acd348895f87d8998));
a second build with it,
[`swaplabs-v1.4.262+202611161217`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.262%2B202611161217),
was published the same day for the same four platforms. It changes no behaviour. Background in
[issue #119](https://github.com/SwapLabsInc/orca/issues/119).

[Full changes](https://github.com/SwapLabsInc/orca/compare/9f2d1e3bd432...b2610cf43171)

## 15 November 2026 upstream sync

**`1.4.260-swaplabs.202611151120` · Changes since `swaplabs-v1.4.260+202611141119` (`b22ef64e30ba`)**

Brings in 179 upstream commits through [fork PR #115](https://github.com/SwapLabsInc/orca/pull/115).
12 files conflicted, 7 of them on import lines only, after upstream regrouped its shared code by
owner and removed more tests. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Agents: a finished agent's row is no longer kept after its pane is gone, and a sleeping
    agent's status stays with its pane. The close dialog drops the resume warning and tab title.
  - Chat: chats are stored in SQLite, with the original journals kept until a later update. A
    fork is marked with a Fork prefix and a "Forked from" pill, image files a reply links to get
    a preview, and the composer tooltip shows the current model and effort. Shift+Enter starts a
    new paragraph, and the answer stays visible when a Stop hook fails.
  - Tabs: opt-in shortcuts move the active tab left and right. Tab clicks are kept while an
    agent clicks in a browser page.
  - Notifications: a Silent sound option. Orca's own sounds are muted during macOS Focus and
    Windows Focus Assist.
  - Status bar: usage shows health colours and a Used/Left switch.
  - Themes: an app theme can set the code editor's selection colour, Match Terminal uses the
    terminal's selection colour in the editor, and pop-out windows follow the app theme.
  - GitHub: a setting caps how often pull requests and checks refresh in the background.
  - Terminals: the terminal error toast has a copy button, and the log says why a terminal
    session ended.
  - Updates: a macOS update installs while a remote server runs its browser helper.
  - Windows: reload, Force Reload and close wait until the window's state is saved.
  - Editor: an untitled file keeps its extension on first save, and VS Code-family editors open
    at the clicked line on macOS.
  - Browser: Clear default cookies stays available and asks first. Headless screenshots of
    served pages show the page.
  - Computer use: full macOS accessibility is turned on for Orca and Gecko apps, and the pointer
    returns after `--restore-window` actions. On Linux an unreachable accessibility bus is
    reported instead of crashing.
  - CLI: `orca fill` reads its value from stdin.
  - Plugins: `agents.list({ workspaceId })` lists any workspace's agents, validation checks host
    API calls against released Orca, and the plugin browser separates code languages from
    translations.
  - Phones: the Android app ships as `dev.orca.app` on Google Play and GitHub, and the old
    Android app sends its users to the new one.
- **Fork:**
  - No feature changed.
  - The fork's update-source test cases moved out of an upstream test file into a fork-owned one.

**Build:** [`swaplabs-v1.4.260+202611151120`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.260%2B202611151120)
from [`9f2d1e3bd432`](https://github.com/SwapLabsInc/orca/commit/9f2d1e3bd4321148f3e97279dabb56a9f1437403),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base is still 1.4.260: upstream has
cut no release since v1.4.259. No installation of it was checked for these notes.

**Known after the merge:** one upstream test added in this range fails on the fork, because the
fork keeps a pane's resume handle longer than upstream does. The session history can still point
an earlier session at a pane where a new conversation of the same agent has just started. The
build behaves as the 14 November build did here; the decision is in
[issue #116](https://github.com/SwapLabsInc/orca/issues/116).

[Full changes](https://github.com/SwapLabsInc/orca/compare/b22ef64e30ba...9f2d1e3bd432)

## 14 November 2026 upstream sync

**`1.4.260-swaplabs.202611141119` · Changes since `swaplabs-v1.4.259+202611131150` (`110847d3779a`)**

Brings in 227 upstream commits through [fork PR #113](https://github.com/SwapLabsInc/orca/pull/113).
5 files conflicted, all on import lines only, after upstream regrouped more of the app's code by
owner. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Workspace cleanup: a Settings page with the rules, "run now" and recent activity, plus
    per-project rules in project settings. Deleting a workspace works again on server hosts, and
    large repositories with submodules can be deleted.
  - Sidebar: improved workspace cards and activity status, a card style switch in the workspace
    options, and a notice explaining updates to the experimental cards.
  - Automations: the Automations pages are now one page. A run keeps its Started time after its
    terminal is cleared.
  - Chat: each subagent shows its model, current tool and result, and opens in its own view with
    its prompt, steps and reply. `/compact` runs while a background subagent works, and `/fork`
    during a reply forks from the newest finished response.
  - Browser: a server agent's new tab opens on the paired desktop. Tabs, popups, print dialogs
    and extension windows an agent sets off no longer take your focus. `orca cookie delete`
    removes only the named cookie.
  - Computer use: `launch-app` starts a desktop app without bringing it forward, and Windows,
    macOS and Linux actions stay in the background or are refused when they need the foreground.
    A locked screen is reported as locked.
  - Terminals: an agent splitting a terminal no longer moves your focus, and paste from the app
    menu goes to the pane that has focus. On macOS, Local Network access works in terminals.
  - Project-group folder workspaces run their setup and archive scripts.
  - Pi agents accept `--model` and `--effort` at launch and in `worker-start`.
  - Phones: opening a file from the phone no longer switches the desktop's view.
  - Linux x64 builds are made on Ubuntu 24.04.
- **Fork:**
  - No feature changed.
  - Three fork-only files moved to the directories upstream regrouped their neighbours into.

**Build:** [`swaplabs-v1.4.260+202611141119`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.260%2B202611141119)
from [`b22ef64e30ba`](https://github.com/SwapLabsInc/orca/commit/b22ef64e30ba2a3e524c2dcce5e5bffc14155895),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base is 1.4.260, the patch after
upstream's new release v1.4.259. No installation of it was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/110847d3779a...b22ef64e30ba)

## 13 November 2026 upstream sync

**`1.4.259-swaplabs.202611131150` · Changes since `swaplabs-v1.4.258+202611121122` (`7d8f703a2e68`)**

Brings in 269 upstream commits through [fork PR #110](https://github.com/SwapLabsInc/orca/pull/110).
24 files conflicted, 15 of them on import lines only, after upstream regrouped more of the app's
code by owner. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Workspace cleanup: rules now run on their own in the background on each host. They can remove
    the workspaces of finished automation runs and released orchestration workers, and they keep
    a workspace with unsaved edits from a paired desktop. `orca workspace cleanup` previews, runs
    and reports from the CLI.
  - Sidebar: a project can be hidden without stopping it. Settings search shows matches as a
    results list, and every Settings pane uses the same card layout.
  - Agents: each terminal agent gets a lasting Agent ID with Copy Agent ID. Kimi Code runs in
    Chat, Antigravity chat is set up from Chat UI settings, and OpenCode chat prompts carry
    @-mentioned files. A usage-limited chat continues on the account you switch to.
  - Orchestration: a pane with no run or dispatch is now told about mail sent straight to it.
  - Dictation: live text from streaming speech models, a new live English model, and optional AI
    cleanup of dictated text.
  - Computer use: `orca computer wait`, typing into a named field without focusing it, and
    checks before macOS clicks. Quit, log out and lock shortcuts are refused unless allowed.
  - Browser: pages a paired server runs show their dialogs, title and history on the desktop, and
    popups and new-tab links open from pages on this device.
  - Markdown: a clicked link opens in Orca, a middle click opens the system browser.
  - Plugins: host API 1.7 to 1.9 (workspaces, terminals, agent sessions, automations, hidden
    projects).
  - Phones: a floating answer card, HEIC photos convert to JPEG, and chat photos shrink before
    upload.
  - macOS: a fix for Local Network access, and a redesigned Full Disk Access notice.
- **Fork:**
  - No feature changed on purpose.
  - Mail pointers: the typing hold and the heartbeat-only filter also apply to upstream's new
    pointer for mail sent straight to a pane.
  - The empty-workspace "New Terminal" button is unchanged; its code moved out of an upstream file
    that reached its size limit.

**Build:** [`swaplabs-v1.4.259+202611131150`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.259%2B202611131150)
from [`110847d3779a`](https://github.com/SwapLabsInc/orca/commit/110847d3779a25b9e34d5ffe359e937ef2a79057),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base is 1.4.259, the patch after
upstream's new release v1.4.258. No installation of it was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/7d8f703a2e68...110847d3779a)

## 12 November 2026 upstream sync

**`1.4.258-swaplabs.202611121122` · Changes since `swaplabs-v1.4.257+202611111119` (`2469b3751483`)**

Brings in 236 upstream commits through [fork PR #107](https://github.com/SwapLabsInc/orca/pull/107).
6 files conflicted, 3 of them where upstream changed how a released worker's output is kept. Every
fork feature is kept, and no operator decision was needed to merge; one is open afterwards
([orca#105](https://github.com/SwapLabsInc/orca/issues/105)).

- **Upstream:**
  - Orchestration: a released worker's output is no longer saved as a copy. `worker-read` opens
    the worker's own transcript or chat history instead. A worker Orca cannot read a transcript
    for (an unsupported agent, an SSH-connected worktree, a session that never reported) now reads
    as "no longer available" after release, where it used to keep a terminal tail. Coordinators
    can approve their workers' permission prompts (opt-in), and are told when a worker is lost.
  - CLI: `orca chat list/read/send/wait`, added in the previous sync, was reverted upstream.
  - Workspace cleanup: scans and removes workspaces on paired and SSH hosts, warns before deleting
    ignored local files such as `.env`, shows merged and unchanged workspaces, and keeps its rules
    in Settings with per-project overrides.
  - Chat: GitHub Copilot runs in Chat. Images over 5 MB send to Claude and Pi, images up to 20 MB
    send inline to ACP agents, and SVG, BMP and ICO attach as files. An automatic continue waits
    until the chat's account has usage again.
  - Browser: links and popups an agent opens stay behind your current tab and no longer bring Orca
    to the front, agent clicks stop opening the system file picker, and agents are told when a
    page waits on a passkey.
  - WSL hosts are on by default. Computer use captures Wayland windows.
  - Phones: hosts can turn off push delivery, and Cmd+Enter sends chat from a desktop Mac browser.
  - Add project opens menu-first, Remove project moved to a confirmed row at the bottom of
    Project Settings, and the split pane landing is a command card.
  - Orca's feedback, plugin lists, update notes and share links moved to `orca.dev`; the old
    `onorca.dev` hosts still work.
  - Local usage services run in a supervised background process, and large usage caches stream
    instead of loading whole.
- **Fork:**
  - No feature changed on purpose. `worker-release` still waits up to 15 seconds for the worker's
    closing turn.
  - The "closing turn was cut off" warning now rides on upstream's new record: `worker-read` shows
    it for a worker with a transcript. A worker without one gets no released output from upstream,
    so no warning either. Whether to keep the warning is
    [orca#105](https://github.com/SwapLabsInc/orca/issues/105). Covered by tests, not exercised
    with a real agent.
  - Fork builds still bake the old `onorca.dev` diagnostics address
    ([orca#106](https://github.com/SwapLabsInc/orca/issues/106)).

**Build:** [`swaplabs-v1.4.258+202611121122`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.258%2B202611121122)
from [`7d8f703a2e68`](https://github.com/SwapLabsInc/orca/commit/7d8f703a2e68d703d22abb33d2210ca5b13f7860),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base is 1.4.258, the patch after
upstream's new release v1.4.257. No installation of it was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/2469b3751483...7d8f703a2e68)

## 11 November 2026 upstream sync

**`1.4.257-swaplabs.202611111119` · Changes since `swaplabs-v1.4.257+202611101129` (`9c8243b4a999`)**

Brings in 169 upstream commits through [fork PR #102](https://github.com/SwapLabsInc/orca/pull/102).
8 files conflicted, 7 of them on import lines only, after upstream regrouped the app's shared
renderer code by owner. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Orchestration: a coordinator can answer its workers' permission prompts, and `orchestration
    send` now says why a message is queued (an open prompt, an unsent draft, a terminal still
    restoring). A worker started with `--on` becomes the paired computer's own worker. A worker
    whose terminal or chat died with Orca can be reopened, stopped and followed up after a restart.
  - CLI: `orca chat list/read/send/wait` reads, messages and waits on agent chats, and
    `orca tab annotations` lets an agent read a tab's unsent notes.
  - Chat: Claude and Codex startup dialogs show as a card and lock Send while one is up, a Codex
    usage limit shows when it resets, usage-limit Hand Off passes the chat's full history, and
    folder links open.
  - Agents: Pi launches offer a thinking level and start on the picked model, Cursor lists your
    account's models, Kimi's Full access uses `--auto`, and a phone or CLI Claude account switch
    restarts sessions without asking on the desktop.
  - Browser: extensions moved out of Experimental into Settings → Browser and are on by default.
    Unsent page notes survive a restart, and closing a tab that has them asks first.
  - Editor: a file Orca can't display opens in the default app from its tab, and tabs reached
    through a symlinked folder update live.
  - Phones: only the open tab shows, with a tab count and a sheet of every tab. Diffs use
    GitHub-style rows and syntax colours, and PR icons show merged, closed and draft states.
  - The iOS Simulator pane streams as H.264 video, window moves and UI edits no longer re-save the
    whole profile, and the macOS logout watch stopped adding a login record every two minutes.
- **Fork:**
  - No feature changed.
  - Holding orchestration mail while you type now shows in upstream's new send receipt as an
    unsent draft. The wording is loose for the four seconds after any key, including the Enter that
    sent the text ([orca#77](https://github.com/SwapLabsInc/orca/issues/77)). Read from the code,
    not exercised.
  - The fork's agent-resume code moved to `lib/agent-session/resume`, beside upstream's, and 54
    imports followed upstream's moved modules; behaviour is unchanged.

**Build:** [`swaplabs-v1.4.257+202611111119`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.257%2B202611111119)
from [`2469b3751483`](https://github.com/SwapLabsInc/orca/commit/2469b3751483b82985f1d3d8323edd7081cacb95),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base stays 1.4.257: upstream made no
new release. No installation of it was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/9c8243b4a999...2469b3751483)

## 10 November 2026 upstream sync

**`1.4.257-swaplabs.202611101129` · Changes since `swaplabs-v1.4.256+202611091547` (`f5abe37f227f`)**

Brings in 203 upstream commits through [fork PR #100](https://github.com/SwapLabsInc/orca/pull/100).
8 files conflicted: upstream's new rule for which launch flags a restarted agent keeps, its
regrouping of Settings → General, and its move of the remote-worker code into two legacy folders.
Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Dictation: speech models moved to a new engine (old downloads are offered an update), with a
    Use GPU switch, any OpenAI-compatible transcription service as an alternative, and text
    committed at each pause. The pill shows committed and in-flight words. Voice settings were
    rebuilt around a setup card with a model suggested for your language, a microphone test, a
    silence timeout, and a personal and per-repo vocabulary for code terms.
  - Agents: a restarted agent keeps the launch flags it ran with. An agent Orca did not launch,
    such as a hand-typed `claude`, resumes with no settings flags unless its session reported
    bypass mode. New Claude launches are isolated from parent sessions, and Codex's mid-turn
    question shows as waiting for the user.
  - Orchestration: `send --on` mails an agent on a paired server and its reply comes back by
    itself. Worker worktrees follow the project's setup setting.
  - Phones: dictation continues after leaving a session and keeps a failed recording for Retry,
    the terminal key row gains Shift, Ctrl and Alt latches, Feed shows working agents in an
    Active section, and the page build is smaller and loads less up front.
  - Settings → General is regrouped, and its update row now sits under About with the version
    beside the Check for updates button.
  - Split pane landing has search, the browser toolbar has one Annotate button and one menu, and
    bell notifications no longer repeat while an agent waits.
  - Terminal parking is scoped to each workspace, an empty daemon pid file no longer blocks every
    start, and `orca serve` timestamps its diagnostics and logs client connections.
- **Fork:**
  - No feature changed. Settings → General → About keeps the fork's per-source download buttons;
    the running source now shows beside the version in the row (`Current version: … · SwapLabs`)
    instead of under the group title.
  - A resume handle the fork keeps for a pane no longer replays launch flags once Orca says that
    launch ended, matching upstream's new rule.
  - On a paired host, an automatic resume after a host restart now runs with the flags the host
    recorded for that pane, or none, instead of the desktop's settings defaults. This follows
    upstream's host code and was read from the code, not exercised
    ([orca#40](https://github.com/SwapLabsInc/orca/issues/40)).
  - Sidebar nesting of delegated workers and the worker closing-turn code follow upstream's moved
    modules; behaviour is unchanged.

**Build:** [`swaplabs-v1.4.257+202611101129`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.257%2B202611101129)
from [`9c8243b4a999`](https://github.com/SwapLabsInc/orca/commit/9c8243b4a9992f8d8a4c5f1a0ac38df862e601d0),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base moved to 1.4.257 because
upstream released v1.4.256. No installation of it was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/f5abe37f227f...9c8243b4a999)

## 9 November 2026 upstream sync

**`1.4.256-swaplabs.202611091547` · Changes since `swaplabs-v1.4.254+202611071134` (`d7d53986a5e1`)**

Brings in 564 upstream commits, two days' worth after the 8 November run lost its connection
mid-merge, through [fork PR #97](https://github.com/SwapLabsInc/orca/pull/97). 35 files conflicted,
most because upstream deleted thousands of low-value tests, including files the fork had added
cases to, and regrouped the runtime, agent hooks and renderer into folders by owner. Every fork
feature is kept, and no operator decision was needed.

- **Upstream:**
  - Phones: an Agents tab lists every agent across your desktops, with mark-read and clear.
    Chats open on their last messages. Drafts, attachments, unsent messages and unsaved file edits
    survive the app being killed, and chat sends queue while the desktop is offline.
  - Dictation: a fixed-size pill with cancel, timer and finish, and an error pill that keeps the
    recording and retries it. An Auto shortcut mode records while held or toggles on a tap. Filler
    words like "um" are removed, dictation can type into a focused field of a page in the browser
    pane, and Enter or Send while dictating sends once the words land.
  - Cloud VMs: lifecycle states in the sidebar with Suspend and Resume, a build checklist and
    failure card for VM creates, "Set up with an agent", optional per-step timeouts,
    `orca vm env doctor`, and workspaces created on environment recipes from the CLI.
  - Setup scripts can be imported from Conductor, dev container, Cursor, Copilot and Capy configs.
  - Chat: `/fork` forks a chat from its latest response, Claude Code's theme follows the Orca
    terminal theme, and Antigravity Full access chats run on the host's `agy`.
  - Appearance: settings groups show as titled cards, a custom app icon can be imported, plugins
    can play a looping video behind themes, and text follows a language switch without a restart.
  - Terminals: a pane held at another window's size says so and can be released. A dead terminal
    host kept from an older Orca now ends its panes as host loss instead of leaving them frozen.
    Recovery snapshots no longer pile up on slow links, and WebGL glyph memory is bounded.
  - `orca serve` also ships as a server-only Linux tarball, and PDF previews fit the pane width.
- **Fork:**
  - No feature changed. Upstream's regrouping moved 12 fork-only files to the folders of the code
    they belong to (the TeamClaude leaderboard client, the typed-prompt input module and several
    agent-hook and remote-update tests).
  - A daemon the fork drained for a newer bundle now gets upstream's host-loss handling: if it
    dies, its panes end as host loss and can cold-restore.
  - The fork's Settings → Updates components, titlebar label and remote-server help link now follow
    the UI language the way upstream's code does.
  - Where upstream deleted a test file the fork had added cases to, the fork's meaningful cases
    moved to fork-owned tests and duplicates were dropped.
  - Two new upstream checks flag older fork code; those files are recorded as exceptions for now
    ([orca#98](https://github.com/SwapLabsInc/orca/issues/98)).

**Build:** [`swaplabs-v1.4.256+202611091547`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.256%2B202611091547)
from [`f5abe37f227f`](https://github.com/SwapLabsInc/orca/commit/f5abe37f227fe51bd0d582b9c7c057fbfac2c3f5),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base moved to 1.4.256 because
upstream released v1.4.254 and v1.4.255. No installation of it was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/d7d53986a5e1...f5abe37f227f)

## 7 November 2026 upstream sync

**`1.4.254-swaplabs.202611071134` · Changes since `swaplabs-v1.4.252+202611061135` (`ed7813e8ad36`)**

Brings in 283 upstream commits through [fork PR #94](https://github.com/SwapLabsInc/orca/pull/94).
23 files conflicted, nearly all because upstream regrouped main's RPC and orchestration modules
and the terminal pane's code into folders by owner. Every fork feature is kept, and no operator
decision was needed.

- **Upstream:**
  - Dictation: iPhone and Android phones can transcribe on the device, the computer, phones and
    the web client can dictate at the same time, and the speech model loads ahead of the first
    dictation (with an unload setting). On-device dictation runs in its own process, so a speech
    engine crash or hang no longer takes Orca down. Dictation stops after a minute of silence and
    has a language setting. The Mac build now needs macOS 13.4; Homebrew keeps macOS 13.0–13.3
    Macs on the last build they can open.
  - Pairing and security: `orca pair` pairs a client with a running Orca, each client exchanges
    the pairing code for its own token, and unscanned codes expire (QR after 10 minutes, links
    after 60). Settings show which devices still sign in with their pairing code or older
    encryption. Desktop and CLI connections to remote runtimes use E2EE v2, as does the web
    client's pairing token on plain-http pages. `orca serve` refuses public source addresses
    unless allowed, and the local browser automation proxy needs a per-session token.
  - Chat: native Plan mode, a Turn activity group for turn diffs and opened pull requests, the
    machine, workspace and branch below the composer, and terminal sign-in recovery in native
    agent chats. Antigravity Chat runs on the host's `agy` when it is compatible and accepts
    Gemini Enterprise sign-in.
  - Workspaces and Git: folder workspaces show Source Control and their machine, existing
    worktrees can be attached to a folder workspace from the CLI, and fresh desktop profiles open
    in a `~` folder workspace. A Git Graph tab shows all branches with commit details and changed
    files.
  - Setup scripts run only when their content matches the approved script, and Orca remembers up
    to 20 approved scripts per repo.
  - Plugins can ship web fonts, and `orca plugin install`, `update`, `uninstall` and catalog
    commands manage them from the CLI.
  - Terminals keep per-pane zoom across remounts, paste copied files as full paths, and read
    lines that end in CR CR LF. The phone app is faster to open and reconnect, and keeps drafts
    across reconnects.
- **Fork:**
  - No feature changed. Upstream's regrouping moved 22 fork-only files to the folders of the code
    they belong to (the resume chooser and restore banner, the resume recovery and typing-hold
    modules, the TeamClaude RPC module). The fork's lines in three files upstream deleted moved
    into upstream's replacements.
  - The fork still nests a delegated remote worker under its coordinator. When one of upstream's
    new folder-workspace parents already nests a worker, the worker shows once, under the folder.
  - Two fork changes moved into fork-owned modules so upstream's files stay within their line
    limit.

**Build:** [`swaplabs-v1.4.254+202611071134`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.254%2B202611071134)
from [`d7d53986a5e1`](https://github.com/SwapLabsInc/orca/commit/d7d53986a5e1448df895b43ca992483755bd3f17),
for macOS arm64 and x64 and Linux x64 and arm64. Its upstream base moved to 1.4.254 because
upstream released v1.4.252 and v1.4.253. The Mac build now needs macOS 13.4. No installation of it
was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/ed7813e8ad36...d7d53986a5e1)

## 6 November 2026 upstream sync

**`1.4.252-swaplabs.202611061135` · Changes since `swaplabs-v1.4.251+202611051122` (`c4f9170bb854`)**

Brings in 288 upstream commits through [fork PR #91](https://github.com/SwapLabsInc/orca/pull/91).
12 files conflicted. Most came from upstream deleting test files the fork had edited, and from
upstream's new nesting of workspaces under parents on other machines, which meets the fork's own
nesting of delegated workers. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Workspaces: a workspace can nest under a parent on another machine, through Set Parent, drag
    and drop, `orca worktree create` against a server, and `orca orchestration worker-start --on
    <server> --worktree new-child`. Child worktrees can be created from the context menu, every
    project collapses or expands at once, and workers can start their own workers (up to 4 deep).
  - Chat: pull requests the agent opens show as cards, and link cards show details for any repo on
    a known host. A chat can fork from any finished response, be renamed with `orca chat rename`,
    open a subagent from the agents strip, and answer OpenCode and OMP questions in place. Holding
    Cmd/Ctrl in a busy chat shows what Cmd/Ctrl+Enter will do. Long chats stay responsive, and new
    users' working chats resume after a restart by default. Fork Agent Session left the Chat UI
    menu.
  - Orchestration: mail waits behind a draft typed before an Orca restart or into OpenCode, and
    stopping a worker stops its helpers.
  - Terminals: tabs show the agent session's name, a daemon reconnect re-attaches every terminal,
    a main-process freeze no longer drops the terminal daemon link, and Orca asks before closing a
    tab when it cannot tell whether an agent is running.
  - Updates and hosts: a Mac whose macOS is too old for the newest release stays on its last
    compatible build and says why. orcad no longer deletes the shared Node runtime when it prunes
    old builds, which stopped orcad from starting after some upgrades. A pairing link asks before
    it replaces a saved server, and Orca asks before running a committed `.orca/issue-command`.
  - Tasks and checks: GitHub pull requests filter by state and by who, GitLab merge requests by
    author or reviewer, and checks show when they ran and how long they took.
  - Mobile: Markdown, math and GitHub alerts render on the phone, and a chat can rewind, continue
    after a stop, set a goal, take pasted images and keep its draft across restarts.
- **Fork:**
  - No feature changed. The fork still nests a delegated remote worker under its coordinator, and a
    worker that upstream's new cross-machine nesting already places shows once, not twice. Whether
    the fork's version is still needed is an open question
    ([#92](https://github.com/SwapLabsInc/orca/issues/92)).
  - Settings → Updates shows upstream's new "requires macOS" status in the fork's update layouts
    too.
  - Upstream deleted four test files the fork had edited. The fork's own cases moved to fork-owned
    tests.

**Build:** [`swaplabs-v1.4.252+202611061135`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.252%2B202611061135)
from [`ed7813e8ad36`](https://github.com/SwapLabsInc/orca/commit/ed7813e8ad3671f4c767ea492be7aad6d22577ff),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/c4f9170bb854...ed7813e8ad36)

## 5 November 2026 upstream sync

**`1.4.251-swaplabs.202611051122` · Changes since `swaplabs-v1.4.249+202611041130` (`d0355dab26f8`)**

Brings in 164 upstream commits through [fork PR #88](https://github.com/SwapLabsInc/orca/pull/88).
14 files conflicted, mostly import lists, because upstream regrouped its daemon modules and build
scripts. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Chat: changed files show directly in a turn, and Add to chat now takes a file, Markdown preview
    or terminal selection. New settings choose when idle chat agents stop (or never) and whether
    sending scrolls to the latest message. Long turns stay alive past 128 timeline entries, Pi chats
    stay awake while background subagents run, Codex chats run `/goal pause`, `resume`, `clear` and
    `/usage`, and Claude chats get the Artifact tools. A new chat uses the agent's configured model
    when none is picked. "Allow for this session" no longer writes a permanent rule to the project's
    settings. Onboarding offers the Chat UI.
  - Orchestration: a finished worker can keep messaging its coordinator, `worker_done` settles when
    SQLite cannot write a temp file, and a dim prompt suggestion no longer holds mail as a draft.
    Worker briefs no longer read as a ban on pushing, and temporary worker banners stand out more.
  - Terminals: stray text such as `43B` no longer prints after switching workspaces, and a new WebGL
    canvas no longer flashes blank. A programmatic tab close no longer reaches a paired host as a
    user close, which killed its live terminal.
  - Hosts: agent tabs on a paired host use that host's permissions and arguments. A managed SSH
    server that keeps crashing stops restarting and says why, server setup names known causes and
    what to do about them, and orcad fits under a `ulimit -v` limit. Headless `orca serve` gets the
    services only the desktop path used to start. Claude hooks start 7 processes per event instead
    of 17.
  - Browser: saved passwords, off by default (Settings → Experimental → Saved passwords).
  - Workspaces and Source Control: workspace selection is faster, folder project groups can refresh,
    and the cleanup dialog shows each workspace's project with an undoable Ignore. A project cannot
    be removed while one of its workspaces is being created. Automations, Quick Commands and Source
    Control share the searchable agent picker, and Run Now no longer checks the GitHub source tool.
    Combined diffs load up to three sections at once and colour visible lines on layout. PR comments
    render Mermaid diagrams.
  - Mobile: Home splits into Feed, Usage, Automations and Settings tabs, Accounts shows usage for
    every tracked agent, and Cmd/Ctrl+Enter sends a chat.
- **Fork:**
  - No feature changed. The stale-daemon drain's files moved with upstream's daemon modules, and
    fork code in two upstream files moved into fork-owned files, because upstream's growth pushed
    those files over the line limit.
  - The fork build follows a build script upstream moved. Without this every fork build would fail.
  - Upstream deleted three test files the fork had edited. The one fork case among them, which skips
    the changelog for a build from another release source, moved to a fork-owned test.

**Build:** [`swaplabs-v1.4.251+202611051122`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.251%2B202611051122)
from [`c4f9170bb854`](https://github.com/SwapLabsInc/orca/commit/c4f9170bb854ff879496848de4a0cc96e04dc6bb),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/d0355dab26f8...c4f9170bb854)

## 4 November 2026 upstream sync

**`1.4.249-swaplabs.202611041130` · Changes since `swaplabs-v1.4.248+202611031656` (`c093320f0753`)**

Brings in 134 upstream commits through [fork PR #86](https://github.com/SwapLabsInc/orca/pull/86).
27 files conflicted, nearly all in import lists, because upstream regrouped its shared and settings
modules. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Chat: a message whose delivery is unconfirmed now offers recovery actions, question answers
    stay visible until delivered, and links in questions are clickable. Claude chats gain an
    Ultracode effort, pane headers gain chat width settings, a configured effort applies when the
    chat has not chosen one, and a final startup refusal is no longer retried.
  - Orchestration: mail reaches native chat agents during a turn, notices collapse to one-line
    expandable cards, and messages show without the agent envelope. The Orchestration panel is
    suspended and its setting removed. A worktree a paired client starts on a remote server now
    counts as that client's.
  - Terminals: a new Scroll to Bottom on Input setting (on by default), and a file link opens in the
    workspace it was clicked in, locally and on paired servers. A restored agent keeps its resume
    identity across daemon deaths until it is replaced or confirmed exited.
  - Editor and Source Control: Markdown files can open in Source by default (Settings → General →
    Editor, or right-click the view switcher), Insert Final Newline on save, Model and Effort
    choices for Source Control text actions, and cancelled PR checks that no longer read as
    failures.
  - Workspaces: manual workspace order holds around primary checkouts, the new-workspace agent
    picker has type-to-search again, and the sidebar's resize handle no longer covers the list's
    scrollbar.
  - Automations: Pi model and thinking arguments are accepted, lists refresh when projects change,
    and an interrupted terminal run is recorded as failed.
  - Mobile: the terminal key row and one live input are back, HTML files preview, native chat shows
    failure Details, and desktop-hosted server browser tabs stream.
  - Security: Electron 43.8.6, minimatch, glob and deepmerge fixes, and forked keys are revoked with
    their pairing.
- **Fork:**
  - No feature changed. Fork files beside the update settings moved with upstream's modules, and
    fork code in three upstream files moved into fork-owned files, because upstream's growth pushed
    those files over the line limit.

**Build:** [`swaplabs-v1.4.249+202611041130`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.249%2B202611041130)
from [`d0355dab26f8`](https://github.com/SwapLabsInc/orca/commit/d0355dab26f8461bfb90135e6dee52d857cbe259),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/c093320f0753...d0355dab26f8)

## 3 November 2026 fork build

**`1.4.248-swaplabs.202611031656` · Changes since `swaplabs-v1.4.214+202611031141` (`fd0ff8b1d0de`)**

One fork PR, [#83](https://github.com/SwapLabsInc/orca/pull/83), and no upstream changes.

- **Fork:**
  - Version numbers follow upstream again. Upstream stopped raising the version on `main` after
    v1.4.214, so every fork build since late September read `1.4.214-swaplabs.<stamp>` while
    carrying newer code. A build now takes its version from upstream's highest release tag, the
    way upstream's own hourly builds do: `1.4.248` while v1.4.247 is current. Installed fork
    builds are offered it as usual, and manual builds (`orca-fork-ops build-version`) use the same
    rule ([SwapLabs#291](https://github.com/SwapLabsInc/SwapLabs/pull/291)).
  - Switching back to a `1.4.214-swaplabs.*` build from inside the app is now refused: Orca's
    profile-storage check reads those versions as older than SQLite profile storage. Install one
    from its release page instead.
  - The version does not prove what a build contains. A sync that stops for a decision has already
    copied upstream's new tags, so a build in that window can carry the next version without all
    of that release's code.
  - Pending: [#84](https://github.com/SwapLabsInc/orca/pull/84) also stops a build whose tag list
    holds no release version.

**Build:** [`swaplabs-v1.4.248+202611031656`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.248%2B202611031656)
from [`c093320f0753`](https://github.com/SwapLabsInc/orca/commit/c093320f07533e1c7582779a31dc227b000f3e24),
for macOS arm64 and x64 and Linux x64 and arm64. The devvms pin moved to it in
[SwapLabs#292](https://github.com/SwapLabsInc/SwapLabs/pull/292); no installation of it was
checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/fd0ff8b1d0de...c093320f0753)

## 3 November 2026 upstream sync

**`1.4.214-swaplabs.202611031141` · Changes since `swaplabs-v1.4.214+202611021537` (`a3e06d3bbbeb`)**

Brings in 156 upstream commits through [fork PR #82](https://github.com/SwapLabsInc/orca/pull/82).
36 files conflicted, almost all because upstream moved the updater's files. Every fork feature is
kept, and no operator decision was needed.

- **Upstream:**
  - Updates: Settings → Updates gains an Update Delay (none, 1, 3, 7, 14 or 30 days). A release is
    offered only once it has been public that long, Settings shows the held release with a
    countdown, and Skip Delay Once installs it now. A Windows install moved to another folder now
    updates in place.
  - Agent status: Orca records a Claude terminal's process even when it saw Claude before its first
    hook, by checking the hook's process belongs to the pane's own job; nested or background
    Claudes no longer take over a pane.
  - Chat: pasted text opens in structured chats, Claude shows when it is compacting, chat tabs get
    the terminal's right-click actions, queued follow-ups wait after a failed turn, and streaming
    replies stay after their prompts.
  - Orchestration: a closed terminal worker reopens from its card, workers are told when to message
    the coordinator, and native chats get each message whole. The Orchestration panel is an
    experimental opt-in again.
  - Editor and terminals: opt-in format on save, searchable theme pickers, a 300-pixel tab width
    cap, Enter held until a Windows Codex pane reads the message, and remote terminals whose output
    still flows are no longer torn down.
  - Mobile: refreshed terminal settings, branch and PR, bundles reused across paired hosts, and
    slow Automation reads allowed to finish.
- **Fork:**
  - Update Delay works on SwapLabs builds too: the delay applies to SwapLabs releases, and the hint
    beside the source buttons says when a newer one is on hold. A source button still installs a
    held release on request, as Skip Delay Once does.
  - A routine check that finds nothing newer no longer clears an update that is already available
    or downloaded (upstream's rule, now shared).
  - Resume: quitting Claude (`/exit`, logout) still ends its session for good, now also when Orca
    has not yet proved which process owns the pane, such as a Claude inside a tmux session.
    [#41](https://github.com/SwapLabsInc/orca/issues/41) asks whether that should wait for
    upstream's process proof.
  - No feature changed otherwise. Fork code in four upstream files moved into fork-owned files,
    because upstream's growth pushed those files over the line limit.

**Builds:** [`swaplabs-v1.4.214+202611031141`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202611031141)
from [`fd0ff8b1d0de`](https://github.com/SwapLabsInc/orca/commit/fd0ff8b1d0dec6dee79dc13853467d3303445965),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/a3e06d3bbbeb...fd0ff8b1d0de)

## 2 November 2026 second upstream sync

**`1.4.214-swaplabs.202611021537` · Changes since `swaplabs-v1.4.214+202611021503` (`a19f8d9e9dd6`)**

Brings in 470 upstream commits through [fork PR #80](https://github.com/SwapLabsInc/orca/pull/80).
9 files conflicted. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Orchestration: a panel on each agent's chat or terminal shows who it works with (manager,
    workers and peers), an agent can be mentioned from the Orchestration panel with one click, and
    running workers stay in the Agents list after their coordinator finishes.
  - Chat: Chat settings are renamed Chat UI, full-access Claude chats stop asking for approval,
    chats continue on their own when a usage limit resets, and the chat composer shows a terminal's
    unsent input.
  - Plugins: hooks can change or block terminal sends, workspace creation, agent launches, prompts
    and agent tool calls; plugin workers can open files and workspaces, create terminals and launch
    agents; plugins get live status bar items and editor save hooks.
  - Appearance: import Kitty configs and Ghostty themes (light and dark pairs included), GitHub and
    VS Code themes ship with Orca, and font pickers preview each font in its own typeface.
  - Mobile: the PR tab is rebuilt around what blocks the merge, with review threads and line
    comments; the Changes tab and diff screen are redesigned; Tasks and Automations get their own
    sections on Home.
  - Terminals: Claude drafts in labelled input boxes or with the default hidden cursor are
    recognised, so automatic mail waits for them, and stray escape tails such as `2C` no longer
    print after returning to a busy pane.
  - Emulators and WSL: Android typing, paste and device detection are fixed; a stopped WSL distro
    keeps listing its projects after a restart.
- **Fork:**
  - No feature changed. Fork code in three upstream files moved into fork-owned files, because
    upstream's growth pushed those files over the line limit.
  - Typing hold: after a draft is cleared without Enter or a clear key (Ctrl+C, Ctrl+U, Ctrl+K),
    mail can still wait up to 2 minutes after the last key, as before. Upstream alone sends it once
    the draft leaves the screen ([#77](https://github.com/SwapLabsInc/orca/issues/77) asks whether the fork still needs
    that wait).

**Builds:** [`swaplabs-v1.4.214+202611021537`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202611021537)
from [`a3e06d3bbbeb`](https://github.com/SwapLabsInc/orca/commit/a3e06d3bbbeb4f3dd50a909cc21a8d3408a6adf4),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/a19f8d9e9dd6...a3e06d3bbbeb)

## 2 November 2026 upstream sync

**`1.4.214-swaplabs.202611021503` · Changes since `swaplabs-v1.4.214+202610301022` (`0d270950b70c`)**

Brings in 187 upstream commits through [fork PR #78](https://github.com/SwapLabsInc/orca/pull/78).
15 files conflicted. One operator decision
([#76](https://github.com/SwapLabsInc/orca/issues/76)) changes how the fork's resume rows behave;
every other fork feature is kept.

- **Upstream:**
  - Orchestration: coordinators end their turn and Orca wakes them. A worker's terminal is released
    2 minutes after it reports done unless it is kept open, `send` can reopen a closed worker for
    follow-up work, and the CLI prints short output for agents, with `--full` for the whole record.
  - Chat: Chat leaves Experimental, and each agent's Chat or CLI choice decides what opens. Messages
    sent while the agent works are queued, automations can run in Chat, and Settings picks default
    models and effort per agent.
  - Plugins: Orca asks you to trust the publisher before installing a non-official plugin, and the
    catalog shows public install counts.
  - Mobile: Home is rebuilt around what needs you, sheets, pickers and list screens are redesigned,
    automations work on the phone, and iPhone Duo gets a key rail and split terminal panes.
  - Browser: agents can drive sign-in and payment popups, upload through file pickers in any frame,
    and see what their actions caused.
  - WSL: a `\\wsl.localhost` project offers its distro as a host, and uninstalling stops each WSL
    host's server so its distro can stop.
  - Agents and terminals: Copilot, Hermes and Antigravity helper IDs stay out of terminal recovery,
    Claude no longer shows as Working after a hook blocks the prompt, and a macOS terminal daemon
    descriptor leak is fixed.
- **Fork:**
  - Agent status and resume: after an agent's process exits, the next hook event in its pane builds
    on the row it left, as upstream does. A helper hook without a session keeps the pane's main
    session, so the pane resumes the right conversation.
  - Known limit from that decision, also true of upstream: if an agent dies mid-turn, or its row is
    dismissed while it works, a different agent started in that pane shows no status until the old
    row is 30 minutes old. A lost terminal's row stays hidden, as before.
  - Worker release: `worker-release` still waits for the worker's closing turn, now on upstream's
    new release code. Automatic release does not wait, and a retained terminal owes no release in
    the fleet view.
  - Typing: Orca still never submits a mailbox pointer you typed behind, and the typing hold sits
    beside upstream's composer-draft hold.
  - No other feature changed. Fork code in `federation-control.ts` moved to a fork-owned file and
    `server-lifecycle.ts` lost a guard, because upstream's growth pushed both over the line limit.

**Builds:** [`swaplabs-v1.4.214+202611021503`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202611021503)
from [`a19f8d9e9dd6`](https://github.com/SwapLabsInc/orca/commit/a19f8d9e9dd6cc39722033709fe8b0b8770ab252),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/0d270950b70c...a19f8d9e9dd6)

## 30 October 2026 upstream sync

**`1.4.214-swaplabs.202610301022` · Changes since `swaplabs-v1.4.214+202610291028` (`291d584bcb06`)**

Brings in 326 upstream commits through [fork PR #74](https://github.com/SwapLabsInc/orca/pull/74).
2 files conflicted. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Links: web links in Orca's own buttons and pages, such as release notes and PR links, open
    per the open-links-in-Orca setting. Sign-in, installer and similar pages still open in the
    system browser.
  - WSL: a terminal or chat on a stopped distro waits on a Start card instead of starting the
    distro in the background, and an idle WSL host's server exits after 5 minutes.
  - Agents: resumed sessions are quoted for the OS and shell of the host that runs them, Codex
    starts without its paste-burst guess outside Windows, and Settings has a per-host limit on
    running terminals.
  - Chat: messages between agents show as cards, GitHub PR and issue links get hover cards, web
    links get previews, and Settings picks Chat or CLI in each agent's row.
  - Plugins: one Plugins list with install filters, and `orca plugin` commands to create,
    validate and develop plugins.
  - Source control: merge conflicts can be resolved and merges completed from the panel and from
    the phone.
- **Fork:**
  - Settings → Updates: the fork's "Release notes" links follow the link setting like upstream's.
    The fork's installer download and a managed server's "How to update" link still open in the
    system browser.
  - No other feature changed. Fork code in two upstream files moved into fork-owned files,
    because upstream's growth pushed those files over the line limit.

**Builds:** [`swaplabs-v1.4.214+202610301022`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610301022)
from [`0d270950b70c`](https://github.com/SwapLabsInc/orca/commit/0d270950b70c11e833b2a0625f0a53c7efba7107),
for macOS arm64 and x64 and Linux x64 and arm64.

**Host rollout, 30 October:** installed on **minidev-tolie1 (Linux x64)** using the
Orca role at [SwapLabs PR #278](https://github.com/SwapLabsInc/SwapLabs/pull/278)
(`b607ea85576a`). The running server reports `1.4.214-swaplabs.202610301022`,
the AppImage matches the pinned SHA-512, and the hourly updater is enabled and reports current.
All 16 existing Claude processes survived the install and a second service restart. A test
terminal also survived the second restart and returned command output afterward; cleanup succeeded.
The existing terminal daemon remains on its prior `0.1.0+033018f7660d` bundle in a separate
user scope, so this does not verify the new build's daemon-side fixes. Matching Mac installation
and desktop pairing were not checked. See the [verification record](Building-and-running-the-SwapLabs-Orca-fork#verification-record).

**Mac installation, 30 October:** the signed arm64 DMG is installed on
**Anatolies-MacBook-Pro (macOS arm64)**, replacing stock Orca `1.4.245`. The signature, pinned
certificate, signed update manifest, version, commit and update feed were verified before the
swap. Orca was quit normally; the terminal daemon and an open Claude session kept running, and the
new build reattached that terminal. The new CLI reaches the saved minidev-tolie1 runtime.
Permission prompts and in-app updates were not checked. See the
[verification record](Building-and-running-the-SwapLabs-Orca-fork#verification-record).

[Full changes](https://github.com/SwapLabsInc/orca/compare/291d584bcb06...0d270950b70c)

## 29 October 2026 upstream sync

**`1.4.214-swaplabs.202610291028` · Changes since `swaplabs-v1.4.214+202610281545` (`a1597a19aee6`)**

Brings in 511 upstream commits through [fork PR #72](https://github.com/SwapLabsInc/orca/pull/72).
10 files conflicted. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - Languages: German. Updater errors, Agent Session History scan issues and browser
    cookie-import failures are now translated.
  - Mobile: the app is translated, dictation shows the words as you speak with a voice meter, and
    chats lay out code, tables and quotes more clearly and show images that live on the desktop.
  - WSL: background work no longer starts a stopped distro (session history, Codex hooks, commit
    history), WSL shells report their folder so restores follow `cd`, and a WSL project on a
    Windows drive can use Git for Windows.
  - Files: a remote server's large folders load page by page, remote images, PDFs, audio and video
    preview, and large remote text files save.
  - Terminal: keys typed before a remote terminal connected, and therefore not sent, are reported.
  - Plugins: app and terminal themes share one Theme list.
- **Fork:**
  - Update errors in Settings → Updates are translated like upstream's, in the fork's
    release-source layout too. The fork's own update-source messages are still English in every
    language ([SwapLabsInc/orca#43](https://github.com/SwapLabsInc/orca/issues/43)).
  - The titlebar keeps the fork name, version and revision in German.
  - No other feature changed. Fork code in two upstream files moved into fork-owned files,
    because upstream's growth pushed those files over the line limit.

**Builds:** [`swaplabs-v1.4.214+202610291028`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610291028)
from [`291d584bcb06`](https://github.com/SwapLabsInc/orca/commit/291d584bcb06497c72b84320c6cc9fce2ae3c3a6),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/a1597a19aee6...291d584bcb06)

## 28 October 2026 fork builds

**`1.4.214-swaplabs.202610281545` · Changes since `swaplabs-v1.4.214+202610281022` (`34f36fd477d0`)**

Four fork PRs merged after the 28 October sync, built three times. These builds had no entry and
are recorded with the 29 October sync.

- **Fork:**
  - Sidebar: dragging the left sidebar narrower no longer leaves a black strip beside the
    terminal. At a far-out UI zoom, the sidebar stops shrinking before its titlebar buttons
    overlap ([#66](https://github.com/SwapLabsInc/orca/pull/66)).
  - TeamClaude: on machines that run TeamClaude, a row at the bottom of the left sidebar shows
    where you stand in the team's token use today. Clicking it opens the full board
    ([#67](https://github.com/SwapLabsInc/orca/pull/67),
    [#68](https://github.com/SwapLabsInc/orca/pull/68)).
  - Orchestration: a coordinator's "orchestration message" notice waits until you stop typing in
    its terminal, and a batch of heartbeats alone types nothing
    ([#69](https://github.com/SwapLabsInc/orca/pull/69)).

**Builds:**
- [`swaplabs-v1.4.214+202610281503`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610281503)
  from [`e9b0323381b9`](https://github.com/SwapLabsInc/orca/commit/e9b0323381b9ed59df85772470c938093d5740a5)
  (#66), for macOS arm64 and x64 and Linux x64 and arm64.
- [`swaplabs-v1.4.214+202610281524`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610281524)
  from [`0e89e5c6d942`](https://github.com/SwapLabsInc/orca/commit/0e89e5c6d9429c63a2e54998fb396eb209c657bf)
  (adds #67 and #69), for macOS arm64 and Linux x64 and arm64; it has no macOS x64 assets.
- [`swaplabs-v1.4.214+202610281545`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610281545)
  from [`a1597a19aee6`](https://github.com/SwapLabsInc/orca/commit/a1597a19aee6e9e0e33f5ac498eecdf921a0e9b6)
  (adds #68), for macOS arm64 and x64 and Linux x64 and arm64.

No installation of them was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/34f36fd477d0...a1597a19aee6)

## 28 October 2026 upstream sync

**`1.4.214-swaplabs.202610281022` · Changes since `swaplabs-v1.4.214+202610271435` (`7d5ebba0c239`)**

Brings in 335 upstream commits through [fork PR #64](https://github.com/SwapLabsInc/orca/pull/64).
12 files conflicted. Every fork feature is kept, and no operator decision was needed.

- **Upstream:**
  - App: **Quit and Stop All Sessions** in the app menu and tray. The terminal daemon moves to
    protocol v53 with the terminal fixes since v1.4.241: the new build starts a fresh daemon, and
    terminals of the running one keep running until they end.
  - Native chat: queued messages can be edited inline, a chat can hand off work from its header
    or right-click menu, and closing an active chat asks first.
  - WSL: the WSL project mover is merged but turned off; a chat on a stopped distro says so and
    offers Start.
  - Languages: Russian, Turkish and Traditional Chinese; counts follow each language's plural
    rules.
  - Browser: Chrome extensions install from the Web Store into Orca's browser.
- **Fork:**
  - The titlebar keeps the fork name, version and revision in the three new languages.
  - The resume chooser and the managed-server update help are not translated into Portuguese,
    Russian, Turkish or Traditional Chinese yet, so those languages show them in English
    ([SwapLabsInc/orca#65](https://github.com/SwapLabsInc/orca/issues/65)).
  - Manage Sessions' **Kill All** still reaches sessions on a drained daemon (opt-in
    `ORCA_DAEMON_DRAIN_STALE_BUNDLE=1`), now on top of upstream's handling of a daemon that does
    not answer.
  - No other feature changed. Fork code in one upstream file moved into a fork-owned file,
    because upstream's growth pushed that file over the line limit.

**Builds:** [`swaplabs-v1.4.214+202610281022`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610281022)
from [`34f36fd477d0`](https://github.com/SwapLabsInc/orca/commit/34f36fd477d0d8768491d90706c99d3c065b6b9c),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/7d5ebba0c239...34f36fd477d0)

## 27 October 2026 upstream sync

**`1.4.214-swaplabs.202610271435` · Changes since `swaplabs-v1.4.214+202610261042` (`4997ffc04157`)**

Brings in 359 upstream commits through [fork PR #62](https://github.com/SwapLabsInc/orca/pull/62).
21 files conflicted. Two fork features overlapped with new upstream work, and the operator decided
both ([SwapLabsInc/orca#61](https://github.com/SwapLabsInc/orca/issues/61)).

- **Upstream:**
  - Connectors: agents can be started from Slack or Discord and reply in their thread, and the
    owner can answer an agent's approvals and questions from Slack.
  - WSL: an idle distro can stop once its Orca server idles out, and background work no longer
    starts a stopped distro.
  - Mobile: terminals, pull requests, chat cards and source control follow desktop's rules.
  - Resume: a host whose terminal daemon restarted resumes each pane's agent from its hook
    records instead of replaying the pane's launch. A slept pane wakes in its own folder.
  - Projects: a project on a paired server can be removed while that server is unreachable; the
    server removes it too once it reconnects.
  - Updates: the stable fallback pins the newest stable release, the app's proxy reaches the
    updater, and no update message goes to a closed window.
  - SSH: SSH workspaces open in Cursor and Zed, and each host can turn off reconnecting at launch.
- **Fork:**
  - Removing a project whose server is offline now uses upstream's flow, so the project no
    longer comes back when the server reconnects. The fork's **Remove from Orca** dialog for an
    unreachable host is gone.
  - Agent resume after a lost terminal now runs through upstream's new resume, with the fork's
    rules kept: a session the user ended is not resumed automatically, resumes use the agent's
    default flags from Settings, and a resume that fails to start opens a plain shell.
  - A few resume cases now follow upstream. An agent tab with nothing to resume launches its
    agent fresh instead of opening a plain shell. A conversation an open native chat holds is not
    resumed in a terminal, and Claude and Codex resume in the folder they ran in. Auto-resume after
    a host restart still starts in the pane's folder
    ([SwapLabsInc/orca#41](https://github.com/SwapLabsInc/orca/issues/41)).
  - No other feature changed. Fork code in four upstream files moved into fork-owned files,
    because upstream's growth pushed those files over the line limit.

**Builds:** [`swaplabs-v1.4.214+202610271435`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610271435)
from [`7d5ebba0c239`](https://github.com/SwapLabsInc/orca/commit/7d5ebba0c239c425f099cc5f7a67492a368f1561),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/4997ffc04157...7d5ebba0c239)

## 26 October 2026 upstream sync

**`1.4.214-swaplabs.202610261042` · Changes since `swaplabs-v1.4.214+202610251026` (`48d48683c3d2`)**

Brings in 210 upstream commits through [fork PR #58](https://github.com/SwapLabsInc/orca/pull/58).
31 files conflicted, 20 of them because upstream shortened comments next to fork lines. Every
fork feature is kept.

- **Upstream:**
  - Chats and terminals: a native chat never starts writing a conversation that a terminal is
    still writing, and panes restored after a restart leave alone a conversation an open chat
    continues.
  - Resume: Claude and Codex come back in the folder they ran in, and Claude at the effort level
    it last used. Hermes panes resume their own session, and a resumed background launch keeps
    its flags.
  - Claude: the sidebar opens and follows a Claude subagent's view.
  - Updates on Linux arm64 check the arm64 update file.
  - Lighter on memory: the terminal daemon, bundled scripts, Monaco's TypeScript worker and idle
    process checks all use less.
  - On macOS, `orca serve` no longer shows in the Dock; on Linux it can use the GPU.
  - A repository-wide comment cleanup and test pruning, with no behaviour change.
- **Fork:**
  - Auto-resume after a host restart now goes through upstream's new chat check: the host refuses
    to resume a conversation that an open native chat holds, instead of starting a second writer.
  - The fork's own resumes still start in the pane's folder, not the agent's
    ([SwapLabsInc/orca#41](https://github.com/SwapLabsInc/orca/issues/41)).
  - No other feature changed. Fork code in four upstream files moved into fork-owned files,
    because upstream's growth pushed those files over the line limit.

**Builds:** [`swaplabs-v1.4.214+202610261042`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610261042)
from [`4997ffc04157`](https://github.com/SwapLabsInc/orca/commit/4997ffc04157c7741e42ab692137376655254a4f),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/48d48683c3d2...4997ffc04157)

## 25 October 2026 upstream sync

**`1.4.214-swaplabs.202610251026` · Changes since `swaplabs-v1.4.214+202610241027` (`a1c9ba1fd4a0`)**

Brings in 213 upstream commits through [fork PR #56](https://github.com/SwapLabsInc/orca/pull/56).
11 files conflicted, each in one small spot, and every fork feature is kept.

- **Upstream:**
  - A remote server this desktop installed over SSH offers **Update** on its row in Remote Orca
    Servers when this desktop carries a newer build. **Update anyway** restarts it while
    terminals run there, and the terminals survive the restart.
  - Keys typed into an agent pane before the agent has started are kept as a draft and pasted
    once it is ready. Keys typed before a pane's terminal exists are no longer lost.
  - Resume: Orca no longer resumes an agent whose terminal is still running. A cold-restored
    terminal keeps its agent session, and a resumed Kimi pane stays resumable after the next
    restart.
  - SSH: saved port forwards come back after a restart that reconnects through the host's Orca
    server. A forward that could not start says why and can be removed.
  - Browser: a hovered link shows its address at the bottom of the page, tabs that play sound
    can be muted, and the new tab page has bigger tiles.
  - Terminals: input to a terminal that stopped accepting it is refused instead of reported as
    delivered. On macOS and Linux, closing a plain shell from a phone, a headless tab or a
    worktree stop now ends the processes it started, as closing a desktop tab already did; its
    `nohup` and `disown` jobs are spared. Several Windows and WSL fixes.
  - Developer tooling: component fixtures with screenshots, new lint rules for flaky test
    patterns, and `pnpm check:changed` as the one check to run before handing off.
- **Fork:** no feature changed.
  - On a server this desktop updates over SSH, the update help is upstream's new text. A host
    that publishes an update-help link, such as the devvms hosts, still says its deployment
    manages updates and shows the **How to update** link.
  - Fork tests now follow upstream's new lint rules. One test helper was renamed, and the
    fork's existing test patterns are recorded in the new flaky-test baseline.

**Builds:** [`swaplabs-v1.4.214+202610251026`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610251026)
from [`48d48683c3d2`](https://github.com/SwapLabsInc/orca/commit/48d48683c3d2bb58a0ad825aab71fadd309b7f91),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/a1c9ba1fd4a0...48d48683c3d2)

## 24 October 2026 upstream sync

**`1.4.214-swaplabs.202610241027` · Changes since `swaplabs-v1.4.214+202610231401` (`7d33e616aea9`)**

Brings in 236 upstream commits through [fork PR #53](https://github.com/SwapLabsInc/orca/pull/53).
21 files conflicted, 17 of them because upstream shortened comments next to fork lines. Every
fork feature is kept.

- **Upstream:**
  - Remote terminals: a terminal opened before SSH sign-in waits and starts once you sign in,
    and a restored SSH terminal recovers after a password sign-in. A remote pane whose host
    process ended re-attaches when the host starts a new one. A split made right after a
    paired-server tab opens starts on the server.
  - Each agent's permission setting is stored on its own, and terminals and new chats read it.
    Agent startup failures are explained in plain words.
  - Worktrees: Orca no longer prunes worktrees that the other Git (Windows or WSL) created, and
    it reclaims stale dependencies and build output across worktrees.
  - Browser: history controls with a history view, a browser profile per repo or workspace,
    links that open beside their pane, and pages that say why they failed to load.
  - Chat: a Claude chat shows the turns made outside it, and kept messages show after a
    reconnect without reopening the chat.
  - New `orca ports` command lists a workspace's detected ports.
  - A large comment cleanup and test consolidation, with no behaviour change.
- **Fork:** no feature changed.
  - Auto-resume after a host restart now starts the resumed agent with the permission setting
    you chose, like every other launch.
  - The check that resets a replaced terminal's input modes now reads upstream's own process
    id for the pane instead of the fork's copy of it.

**Builds:** [`swaplabs-v1.4.214+202610241027`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610241027)
from [`a1c9ba1fd4a0`](https://github.com/SwapLabsInc/orca/commit/a1c9ba1fd4a0e23e0c62a4620955a5a57b75a4eb),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/7d33e616aea9...a1c9ba1fd4a0)

## 23 October 2026 upstream sync

**`1.4.214-swaplabs.202610231401` · Changes since `swaplabs-v1.4.214+202610221844` (`412ee3374a97`)**

Brings in 138 upstream commits through [fork PR #50](https://github.com/SwapLabsInc/orca/pull/50).
Three small conflicts kept the fork's lines as they were; no fork feature changed.

- **Upstream:**
  - File watching is lighter and steadier. Orca watches only the files it needs in its settings
    folder and `.git`, and rides out a slow system instead of restarting. Every view of a shared
    file stays current after undo or discard, and a non-UTF-8 file asks before it is converted.
  - Orca installs and updates its own skills, with one click on every setup screen, including
    on paired servers and SSH hosts.
  - Git: **Resolve with AI** for a paused merge, rebase or cherry-pick. A PR comment's
    `file:line` opens in the editor.
  - Native chat: a refused queued message can no longer be skipped, right-click offers spelling
    suggestions, and every image in a multi-image drop is kept. A missing Claude or Codex CLI no
    longer stalls the model picker.
  - Browser tabs have a Chrome-style page context menu and DevTools shortcuts.
  - Agent status: a nested `claude -p` no longer takes over its parent pane's status, and Codex
    subagents show their task names.
  - Mobile: terminal copies (OSC 52) reach the phone's clipboard, and a multi-line chat message
    is sent as one paste.
- **Fork:** no behaviour change. The fork's update-source and host-resume lines sit on top of
  upstream's rewritten code.

**Builds:** [`swaplabs-v1.4.214+202610231401`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610231401)
from [`7d33e616aea9`](https://github.com/SwapLabsInc/orca/commit/7d33e616aea90fd8c440138980565cba160d2baa),
for macOS arm64 and x64 and Linux x64 and arm64. No installation of it was checked for these
notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/412ee3374a97...7d33e616aea9)

## 22 October 2026 evening upstream sync

**`1.4.214-swaplabs.202610221844` · Changes since `swaplabs-v1.4.214+202610221817` (`cfe8685da9a7`)**

Brings in 10 upstream commits through [fork PR #47](https://github.com/SwapLabsInc/orca/pull/47).
They merged cleanly; no fork feature changed.

- **Upstream:**
  - A long paste is attached as a text file, and a message that is too large is flagged before
    it is sent.
  - Session History shows each agent's reading progress.
  - A Pi chat shows the turns made outside it.
  - Phone and paired-desktop layout changes, active only in layout-owner builds.
  - Refactors with no visible change: one start path for terminals, and moved modules.

**Builds:** [`swaplabs-v1.4.214+202610221844`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610221844)
from [`412ee3374a97`](https://github.com/SwapLabsInc/orca/commit/412ee3374a97d8dece113406d10a15e81ea7e54f). No installation of it
was checked for these notes.

[Full changes](https://github.com/SwapLabsInc/orca/compare/cfe8685da9a7...412ee3374a97)

## 22 October 2026 upstream sync

**`1.4.214-swaplabs.202610221735` · Changes since `swaplabs-v1.4.214+202610021733` (`9e364c6cd451`)**

Brings in 3,484 upstream commits (1–22 October) through
[fork PR #38](https://github.com/SwapLabsInc/orca/pull/38). Every fork feature is kept.

The two builds before this sync have no entries of their own here:
- `…202609302055`: the Forca title (#31) and host resume after terminal loss (#30);
- `…202610021733`: the worker-release fix (#34) and the 1 October upstream sync (#35).

- **Upstream:**
  - SSH hosts now run a managed Orca server (orcad) instead of the old relay.
  - Upstream added its own agent resume after restarts and sleeps.
  - Native chat gains many features.
  - Remote Orca Servers in Settings is a single list.
  - Portuguese is a new language.
- **Agent resume (fork):** where upstream saved a record for a pane, upstream's resume now runs
  first. The fork's host resume after terminal loss covers panes that have no record, which is
  the usual case on a headless host. The rule is unchanged that a session you ended yourself
  resumes only by hand.
- **Daemon drain (fork, opt-in):** a stale daemon whose AppImage files are gone now drains
  instead of running degraded. The drain is off on the macOS desktop, whose daemon is now a
  launchd job.
- **Sidebar (fork):** delegated remote workers still nest under their coordinator. Pinned
  coordinators now bring their workers along.

**Known limits after this sync:**
- Fork desktop builds don't yet bundle the orcad deployment template, so they can't set up a
  managed SSH host ([#39](https://github.com/SwapLabsInc/orca/issues/39)).
- The fork's automatic resumes still use your default agent flags rather than the flags the
  session was started with ([#40](https://github.com/SwapLabsInc/orca/issues/40)).
- The other follow-ups are tracked in [#41](https://github.com/SwapLabsInc/orca/issues/41) to
  [#45](https://github.com/SwapLabsInc/orca/issues/45).

**Builds:** [`swaplabs-v1.4.214+202610221735`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202610221735)
is the first build of this sync for every platform: macOS arm64 and x64, Linux x64 and arm64.
Its source is [`66ee345e87a7`](https://github.com/SwapLabsInc/orca/commit/66ee345e87a7fb7062e4559f8ccdd309895fb9a8).
No installation of it was checked for these notes.
- `…202610221710`, the sync's first build, has **Linux assets only**. Its macOS jobs failed a new
  upstream packaging check that starts the bundled terminal host: the x64 slice ran under Rosetta
  on an Apple-silicon runner and missed the check's 20-second limit. Since
  [fork PR #46](https://github.com/SwapLabsInc/orca/pull/46), each Mac slice builds on a runner
  of its own architecture.
- `…202610221817` is the same app. It only adds a Slack note to the build workflow
  ([fork PR #48](https://github.com/SwapLabsInc/orca/pull/48)).

[Full changes](https://github.com/SwapLabsInc/orca/compare/9e364c6cd451...66ee345e87a7)

## 30 September 2026 signed release

**`1.4.214-swaplabs.202609301707` · Changes since rev 6 (`35567ddd7089`)**

- **Signed macOS releases:** CI now signs macOS builds with the self-signed **SwapLabs Orca**
  certificate and publishes a zip and an Ed25519-signed update manifest next to each DMG.
  Signing is on from the first build after 28 September 2026's secrets setup; earlier releases
  have unsigned DMGs only. ([Fork PR #15](https://github.com/SwapLabsInc/orca/pull/15))
- **macOS self-update:** a signed Mac build now installs later SwapLabs releases in-app, with
  verification and rollback ([fork PR #16](https://github.com/SwapLabsInc/orca/pull/16)). Builds
  before `swaplabs-v1.4.214+202609291918` asked GitHub for a double-encoded file name and never
  found their updates, on macOS and Linux alike ([fork PR #27](https://github.com/SwapLabsInc/orca/pull/27)).
  Each desktop therefore needs one manual install of `…202609291918` or newer first; see
  [Install on macOS from a release](Building-and-running-the-SwapLabs-Orca-fork#install-on-macos-from-a-release-recommended),
  which now includes an agent prompt. This manual install was verified on a real Mac; in-app
  installation and rollback were not exercised.
- **Codex terminals (upstream):** launches default to running without Codex's shared background
  server, with a setting to opt back in.
- **Native chat (upstream):** messages sent during a turn wait in editable cards above the
  composer. Subagents have their own conversation sections.
- **SSH workspaces (upstream):** a failed remote config read no longer overwrites the agent's
  config, and typing is preserved while a remote terminal reattaches.

Installed on **kiwiM5, macOS arm64**, replacing stock Orca `1.4.217`, from
[`swaplabs-v1.4.214+202609301707`](https://github.com/SwapLabsInc/orca/releases/tag/swaplabs-v1.4.214%2B202609301707).
The source is `0727f8ed9d7fe760660b4896f5ae103728aa9496`, including upstream through
`d2dbe2c385c30fb02be12dceb71fc5f19a560ecc`. The app and saved state were backed up;
the installed app was verified and left closed. See the
[installation checks and limits](Building-and-running-the-SwapLabs-Orca-fork#verification-record).

[Full changes since rev 6](https://github.com/SwapLabsInc/orca/compare/35567ddd7089...0727f8ed9d7fe760660b4896f5ae103728aa9496)

## Rev 6

**25 September 2026 · Changes since rev 5**

- **Agent status (upstream):** Claude subagents now report through the host's agent-status store.
- **Mobile terminals (upstream):** Fixed terminal input when reopening a worktree.
- **Host rollout:** minidev-alex1 now runs the same fork commit as the Mac. Its daemon and a test
  terminal survived a subsequent Orca service restart, and terminal input/output still worked.
  The first upgrade stopped the old sessions after coordinators saved their work.

macOS updates still require manual installation. PRs #15 and #16 are not included in this build.

[Full changes from rev 5 to rev 6](https://github.com/SwapLabsInc/orca/compare/30875b577ddf...35567ddd7089)
· [All changes from rev 2 to rev 6](https://github.com/SwapLabsInc/orca/compare/683b94227b88...35567ddd7089)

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

- **Host terminal cleanup:** Closing the test pane after the successful restart test returned
  `terminal_stop_unverifiable`; the daemon exited and Orca respawned it. The host is running again,
  but the cause of that cleanup failure is not established.
- **“Session snapshot could not be saved” is not confirmed fixed.** The rev 6 installation
  still needed the approved force-quit fallback after backing up saved state.
- Current signed macOS fork builds support in-app SwapLabs updates; older or ad-hoc builds need
  a manual install. Switching between upstream and the fork remains manual because the signers
  differ. In-app update/restart/rollback was not tested during the September 30 installation.
  See [update behavior](Building-and-running-the-SwapLabs-Orca-fork#update-behavior).
- Rev 6 passed the local build/install checks and the host service-restart test. Full desktop/mobile
  flows, automatic agent recovery and a full VM reboot were not tested. Rev 5's 61 targeted tests
  were not rerun for rev 6. See the [verification record](Building-and-running-the-SwapLabs-Orca-fork#verification-record).

For exact versions, commits and installation steps, see the
[build guide](Building-and-running-the-SwapLabs-Orca-fork#installed-builds).
