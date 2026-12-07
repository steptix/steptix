# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) loosely. Versions
follow [Semantic Versioning](https://semver.org/) as plain
`major.minor.patch` numbers, with no `-beta` suffix, because the Marketplace
accepts nothing else. The `steptix` package and the VS Code extension share
`major.minor` and each keeps its own patch
([SPEC-install.md](docs/specs/SPEC-install.md) §4.2). Until 1.0.0 the package
carried a `-beta.N` suffix.

## Unreleased

### Changed — skills are macros

Steptix's own reusable step files are called **macros** now, so the word
"skills" is left to Agent Skills (`SKILL.md`), a different feature with its
own standard. The old names are gone, not deprecated:

| Was | Is |
|---|---|
| `[skill: name arg="…"]`, `[skill name]` | `[macro: name arg="…"]`, `[macro name]` |
| `type: skill` | `type: macro` |
| `tests.skillsDir`, default `./skills` | `tests.macrosDir`, default `./macros` |
| the report's `skill:` chip | `macro:` |
| `skillsDir` in a Sessions API step request | `macrosDir` |
| `steptix.runSkillStepsOnStoppedSession` | `steptix.runMacroStepsOnStoppedSession` |
| MCP's `frameKind: 'skill'` | `frameKind: 'macro'` |

A step that still says `[skill: …]` is no longer a call: on its own it is
refused as an unknown bracket, whose message lists `[macro: name]`, and after
other text it is prose for the model. To move a project:
rename the folder, the config key, `type: skill` and every `[skill:` (see
[SPEC-macros.md](docs/specs/SPEC-macros.md) §4).

The VS Code extension now finds the default `macros/` and `tools/src`
folders beside `steptix.config.json` when the config doesn't name them, as
the CLI and MCP already did. Before, a project relying on the defaults sent
no folder from the editor. On the page surface its `[macro:]` lines went to
the model as prose, and completion and Go to Definition found nothing
(SPEC-macros.md §6).

A `[macro: …]` line nothing expanded, or a `[tool: …]` line with no tools
loaded, now fails unrun on the page surface too, as it already did in
computer mode. It used to go to the model as prose, so the step could pass
without the macro or tool ever running. The message says which folder
Steptix was not given and how to supply it (SPEC-macros.md §7). The
computer-mode message is reworded the same way.

### Changed — `@steptix/aigateway` 1.6.0-beta.2

The AI client library moves from `1.5.0-beta.1` to `1.6.0-beta.2`. The new
version sends `openai/` requests that carry OpenAI's computer tool to the
Responses API, and it carries images inside tool results. Steptix sends
neither: its calls are JSON-mode messages with no tools, and those go out as
before. The library's own dependencies are unchanged.

### Added — accessibility snapshots are the default

- **The model is shown an accessibility snapshot, and names the element by
  its ref.** `eN` is the page, `f<seq>eN` a frame, `sN` a control the
  accessibility tree omits. The framework resolves the ref, and a wait
  written as "wait until this changes" polls the snapshot locally instead of
  asking the model again on every tick. Run & Compile records the element
  that was used and writes an ordinary Playwright locator; a snapshot ref is
  not left in the `.steps.ts`. Test steps stay plain English.
- **`dom` is the escape hatch.** Set `browser.snapshotMode` to `dom` in
  `steptix.config.json`, or start the server with `STEPTIX_SNAPSHOT_MODE=dom`,
  to keep the cleaned HTML snapshot. On the 7-file live comparison the aria
  run passed 20/20, used 31.5% fewer step input tokens, and replayed 42/42
  compiled steps with no ref left in the code
  ([SPEC-aria-ref-snapshots.md](docs/specs/SPEC-aria-ref-snapshots.md) §9.5).

### Fixed — a change to the machine-wide AI settings takes effect on the next run

- **The server reads the machine-wide settings file at every run.** That
  file is `%LOCALAPPDATA%\steptix\.env` on Windows and `~/.steptix/.env`
  elsewhere. Before, a change there to `AI_MODEL`, `AI_API_KEY` or
  `AI_GATEWAY_URL` was ignored until the server restarted. That included the
  change Copilot setup makes from the welcome page (#128). The server's
  settings report (`GET /config`, and `get_run_settings` over MCP) shows the
  new values too. A project or server that names its own model still uses
  it, as before.
- **Each run says which AI model it uses and where it came from**, in one
  line in the run log and the Output panel. The source is the session, the
  project's `.env`, the server's own settings, the machine-wide file (by
  path), or Steptix's built-in default.

### Changed — the extension wears the Steptix brand

- **The listing icon and the sidebar glyph are the approved Steptix identity**:
  the green passed-step tick with the two-riser staircase, from the brand kit's
  `vscode/` folder. `icons/steptix.png` (256×256, the Marketplace and Extensions
  panel) replaces the blue play-button tile, and `icons/steptix.svg` (24×24,
  `currentColor`, the Activity Bar and Test Runner view) replaces the outlined
  play box. The manifest names them as before.
- **The Marketplace page header is ink `#142331` with the dark theme**
  (`galleryBanner`), the brand's ink, so the green tile sits on the colour the
  brand board shows it on.

### Changed — the extension ID is `steptix.steptix`

The extension's `name` in `steptix-vscode/package.json` is `steptix`
instead of `steptix-vscode`, so with the `steptix` publisher its
Marketplace ID is `steptix.steptix` (it was going to be
`steptix.steptix-vscode`). Nothing is published yet, so no install has to
move; the ID cannot change after the first publish. The `.vsix` is now
`steptix-<version>.vsix`, and VS Code installs it in
`steptix.steptix-<version>/`. Command and setting names (`steptix.*`) are
unchanged, so settings and keybindings carry over. The folder is still
`steptix-vscode/`.

The integration tests used to spell the ID out in 65 places. They now read it
from `tests/integration/extension-id.cjs`, which builds it from the manifest's
`publisher` and `name`, so a rename needs no change to the tests.

### Fixed — installing the server from VS Code on Linux and macOS

- **The extension downloads the server into `<Steptix folder>/downloads/`,
  not `runtimes/`.** The launcher, before it copies a package into
  `runtimes/`, removes every unfinished copy there as abandoned, and that
  included the extension's npm download it was copying from. Windows refused
  to remove it (it was the launcher's working folder), so installs worked
  there; on Linux and macOS the copy would have found nothing
  ([#117](https://github.com/steptix/steptix/issues/117) finding 29). The
  extension removes what a cut-off download left in `downloads/` at its next
  download, and **Steptix: Uninstall Server** removes the folder.

### Added — the release test checks most of §10.1

- **The extension's install test runs scenarios**, each on a machine of its
  own, with one or more VS Code launches:
  - Node.js on PATH, where only the server is downloaded and runs on it;
  - npm's copy set up with nothing downloaded;
  - the offline file and the `.vsix` with no registry at all;
  - the install question asked once and not again when the extension starts
    again, and a Run asking again;
  - `serverAutoStart.command` and `useInstalledRuntime` off;
  - the §6.8 notice once, and not for a patch;
  - a server patch and an extension minor update fetched without asking, and
    which server each extension patch and minor runs;
  - the welcome page's AI step with a stand-in Copilot and provider while the
    server downloads.
- **New terminal checks:** a test run in Firefox after `steptix browsers
  install firefox`, two first commands at once, and a first command stopped
  partway and run again.
- **Fixed: Steptix could not run a test in Firefox.** Every browser context
  was asked for clipboard permissions that only Chromium has, and Firefox
  refused the context. Only Chromium is asked now.
- **Fixed: Stop did nothing while a Run waited on the install question.**
  The Run kept waiting for an answer, or for an install in progress, and
  Stop did not end it. Stop now ends it at once; the question stays, and a
  yes still installs. A Run pressed while the question is showing waits for
  it instead of asking a second time.
- **The Test Runner says when no server is installed.** A banner at the top
  of the panel, *"The Steptix server is not installed. Tests need it to
  run."*, with **Set up Steptix…** to open the welcome page, and the
  install's progress while it installs. The panel's title bar has a Welcome
  button. The panel looks again each time it comes into view.
- **A Run that needs the server asks in a dialog**, which cannot slide out of
  sight while the Run waits. The question when the extension first starts
  stays a notification, and answering it late does nothing if a server is
  installed or installing by then
  ([#117](https://github.com/steptix/steptix/issues/117)).
- **A Test Explorer run of several tests asks once.** After Cancel, or an
  install that fails, the rest are skipped with one line in Test Results.
- **An install can be cancelled** from its notification, the welcome page and
  the Test Runner's banner. Nothing half-installed is left, and Install works
  again at once. A step that stalls for 3 minutes says to check the company
  proxy or npm registry.
- **An install carries on after a reload.** Create a sample project and Open
  a folder reopen the window, which used to stop an install in progress; the
  install now carries on by itself, and the welcome page comes back on the
  first undone step. Reload Window brings the page back too.
- **The welcome page's AI step is one list:** GitHub Copilot, OpenAI,
  Anthropic and OpenRouter, always in that order, each opening its own form
  in its own box. Copilot is always listed; when this VS Code has none it is
  greyed, saying whether Copilot is missing or installed but offering no
  models, and the step notices it appearing without being reopened.
- **The page says where every key is.** It saves keys only to the file for
  all projects and names that file before Save. Settings already in a
  `.env` show the file that holds the key, git's view of a project `.env`,
  Open file and Remove key, and a working provider key's model can be
  changed without pasting the key again.
- **AI settings already in a `.env` are checked before they show as
  working.** The step reads *Checking…*, then the AI's name in green once
  the key passes, or *Set up AI* while nothing works. A gateway it cannot
  check stays grey.
- **A registry with no matching release says so.** An install that finds no
  Steptix release of the version needed names the npm registry it asked and
  says a company registry may not have the version yet, instead of advising
  a network check.
- The release test's not-yet list has eight rows, each saying why it is not
  checked yet.

### Added — releases, tested end to end; the Windows runtime installer is retired

The last part of [SPEC-install.md](docs/specs/SPEC-install.md) (§10, §10.1).

- **`node scripts/build-release.mjs`** builds what a release publishes into
  `dist-release/`: the npm package, the offline file for the machine it runs
  on (`steptix-<version>-<platform>-<arch>.tgz`, its dependencies inside it,
  refused by npm on another platform), and the `.vsix`.
- **`node scripts/release-test.mjs`** installs and runs exactly those files
  the way a user would, from a private test registry, with no AI:
  `npm i -g` and the first command's copy, the sample passing as code with
  Node's network shut off, `steptix init` and **Create a sample project**
  writing the same files, a project's own tool and compiled steps with and
  without a local `steptix`, steps a newer version compiled, updating while a
  server runs, which versions are kept, `server use`, `steptix uninstall`,
  the offline file with no registry at all, and the extension's install test
  on the `.vsix`. It ends by listing the §10.1 rows it does not check yet.
- **`.github/workflows/release.yml`**, started by a `v<version>` tag, builds,
  runs the release test and only then publishes: npm's `latest` tag with
  provenance, the Marketplace, and a GitHub release with the `.vsix` and the
  offline files. Windows x64 first (§3.2).
- **Version numbers change only at release.** The bump-on-every-change rule
  is gone from CLAUDE.md and CONTRIBUTING.md; an installed build is told
  apart by the commit in the status bar. The package and the extension are
  both `1.0.0`, the first release.
- **Retired:** the Windows runtime installer (`packaging/runtime/`,
  `scripts/build-runtime.mjs`, `scripts/verify-runtime.mjs`) and the
  extension's support for the runtimes it laid out. Its beta has no installs
  to support.
- The extension has a PNG icon for the Marketplace.

### Added — files say which version wrote them

The fourth part of [SPEC-install.md](docs/specs/SPEC-install.md) (§4.13).
VS Code's server and a `steptix run` in a terminal can be different
major.minor versions working on the same project, so the files Steptix writes
there to read back now say which version wrote them, and an older version
leaves a newer one's alone.

- **Compiled steps** carry `// Compiled by Steptix 1.0.0.` once, in the
  opening comments of the `.steps.ts`. A version older than the one that
  compiled them does not run them: their steps run with the AI, the file is
  left as it is, and the output and the report say so, with the two ways out:
  *"4 steps were compiled by Steptix 1.1 and ran with the AI instead. Update
  with npm i -g steptix to use them, or recompile them with this version:
  steptix compile tests/first-test.md."* VS Code says *Update the Steptix
  extension* and names **Steptix: Compile Code-behind**. On a run with no
  AI those steps fail, as any step without an AI does, and the failure names
  the update too.
- **Recompiling is the user's choice.** A compile over a newer version's file
  starts it afresh and says so; the newer version still reads what it writes.
- **The last-run file, a compile's recording and a browser profile's marker**
  carry `"steptixVersion"`. A newer version's last-run file is neither read
  nor written over; a compile records afresh rather than adding to a newer
  recording; a newer marker's launch flags are not trusted.
- The spec lists what is stamped and what is not, and why.
- **Reports** have a notices list above the steps, where these notices go.

### Added — the welcome page, choosing the AI, and a sample project that runs as it is

The third part of [SPEC-install.md](docs/specs/SPEC-install.md): from
installing the extension to a first passing test, with nothing to read.

- **The welcome page** opens the first time the extension starts, and
  **Steptix: Welcome** opens it again. Four steps, in any order: the server
  (install it, with or without `steptix` on PATH), the AI, the browser
  (whether Google Chrome was found), and a first test (**Create a sample
  project** or **Open a folder**). The AI and the sample need no server, so
  they can be done while it downloads.
- **Choosing the AI.** GitHub Copilot comes first when it offers GPT 6 Luna,
  Steptix's recommended model; otherwise an AI provider does, with Copilot
  still offered. **Use Copilot** asks VS Code's own permission and writes the
  lines **Steptix: Use Copilot for AI** writes. A provider (OpenAI, Anthropic
  or OpenRouter) takes your key, checks it by asking for its models before
  anything is saved, and lists them with the recommended one first (GPT 6
  Luna; Claude Sonnet 5.5 for Anthropic). The choice is saved for all your
  projects (the machine `.env`) or only this one, with an offer to keep a
  project's `.env` out of git; a `.env` git already tracks is refused, since
  `.gitignore` cannot keep the key out of the next commit. The key is checked
  again when it is saved, and the file is readable by you alone. A status-bar item shows what is in use, for
  example *AI: Copilot · GPT 6 Luna*; clicking it, or **Steptix: Choose AI**,
  opens the AI step. When Copilot runs out of requests, loses its permission
  or stops offering the model, the run says so with a **Choose AI** button.
- **`steptix ai`** asks the same from a terminal and writes the same files.
  Saving for all projects says so when this project's `.env` sets its own
  AI, which it would go on using.
  A terminal run whose AI is Copilot says *Copilot works only inside VS
  Code…* when VS Code's bridge is not there.
- **A sample project** in `templates/sample/`: `tests/first-test.md`, the
  page it tests in `pages/`, its steps already compiled, a `context/app.md`
  about the page, and the config. `steptix init` creates it, replacing the
  `localhost:3000` login example that could not run, and **Create a sample
  project** creates the same files, then opens the folder and the test. Its
  first run needs no AI and no network.
- **A baseUrl beginning `./` or `../`** is a page beside the test, opened as
  its `file://` URL. The parser resolves it, so a run, a compile, a report
  and the MCP server all get the same URL, and VS Code resolves it the same way.
- **The first `steptix` command** after `npm i -g steptix` says whether
  Google Chrome was found and, if no AI is chosen, to run `steptix ai`.
- **The config `steptix init` writes names no AI model**, so the AI chosen
  for all projects reaches a new project; the built-in default is the same
  model.

### Added — the VS Code extension installs and updates the server

The second part of [SPEC-install.md](docs/specs/SPEC-install.md). The
extension no longer needs a server installed some other way first.

- **It asks once.** Right after it is installed: *Steptix needs its local
  server to run tests. About 70 MB to download.* **Install**, **Install and
  add steptix to PATH**, or **Not now**. After Not now it asks again only when
  a Run needs the server. **Steptix: Install Server** asks nothing.
- **It finds what is already there first**: a server in `runtimes/`, else
  npm's own `steptix` (*Using Steptix 1.0.0 installed with npm.*), and
  downloads only when neither matches. It never touches npm's own install.
- **It installs through npm**, so a company registry and proxy in `~/.npmrc`
  apply, into the Steptix folder. With no Node.js 22.21 or later on the
  machine it downloads one from nodejs.org, checked against the fingerprint
  nodejs.org publishes, into `<Steptix folder>/node/`, and uses it for Steptix
  alone. One window installs; another waits for it.
- **Updates do not ask.** An extension that needs a newer server fetches it
  straight away, and a new server patch arrives at start and once a day.
- **A running server that does not match is replaced** when VS Code started
  it: at once when idle, after its test when one is running. One you started
  yourself is never stopped without asking (**Stop it**). `/health` now says
  who started a server (`startedBy`: `vscode`, `mcp` or `person`).
- **`steptix` in terminals.** VS Code's own terminals get `steptix` from the
  server the extension installed; **Steptix: Add steptix to PATH** puts it in
  every terminal (the user `Path` on Windows; a link in `~/.local/bin` or a
  line in `~/.zshrc` or `~/.bashrc` elsewhere).
- **Steptix: Uninstall Server** removes the servers, the Node.js it
  downloaded, the `steptix` command and the PATH change.
- **Notices**: when npm's `steptix` is on another major.minor than the
  extension, once per version; when a platform is not supported yet
  (Windows x64 for now); and §8's messages for a failed download, each with
  the button that fixes it. New run errors: STX034 (no server could be had)
  and STX035 (a server that does not match and is not the extension's to
  replace).
- The status bar's tooltip and the Output panel show the build, for example
  *Steptix 1.0.1 · 3f9a1c2*.
- The extension is published by `steptix` now, as `steptix.steptix`,
  marked **Preview**, and packaged for the normal channel. VS Code treats it
  as a different extension from `pkent.steptix-vscode`: uninstall that one by
  hand once.

The developer settings switch all of this off: with
`steptix.serverAutoStart.command` set, or `useInstalledRuntime` off, the
extension installs, updates and replaces nothing, as before.

### Added — `npm i -g steptix`, and the launcher that sets it up

The first part of [SPEC-install.md](docs/specs/SPEC-install.md): the
`steptix` npm package is now something to install, and its command picks the
server it runs.

- **The first `steptix` command sets Steptix up.** It copies its own package
  from npm's folder into `runtimes/<version>/` in the Steptix folder
  (`%LOCALAPPDATA%\steptix`, `~/.steptix`), printing *Setting up Steptix
  1.0.0 (first run only)…*, and runs every command from there. An update with
  npm goes in beside the old version, so a running server is not touched.
  A copy is made under a temporary name and renamed when complete, and one
  install happens at a time across windows and terminals.
- **The newest server of its own major.minor runs**, or the one chosen with
  `steptix server use <version>` (`newest` undoes it). `steptix server list`
  shows what is installed and where each came from, `steptix server remove`
  removes one, and `steptix server install` sets up npm's copy without running
  anything else. Versions nothing needs are removed once nothing runs from
  them: each client records which major.minor it needs, the VS Code extension
  included, and the newest, the one before it and a chosen one always stay.
- **`steptix --version`** now also names the server it runs, its folder, and
  whether it was chosen. The first line is unchanged.
- **`steptix uninstall`** removes the servers after asking, warns first when
  the VS Code extension uses them, refuses while one runs, and ends by naming
  `npm rm -g steptix`.
- **An older Node.js is refused up front**: *Steptix needs Node.js 22.21 or
  later. You have 20.11. …*
- **A checkout runs itself.** `node dist/index.js` in this repository, or an
  `npm link` of it, sets nothing up and touches nothing in the Steptix folder.

The package leaves out the Electron desktop app and what only it needs
(Electron, Vite, React, CodeMirror); `steptix ui` says to use the VS Code
extension. It ships its tested dependency versions in `npm-shrinkwrap.json`,
which replaces `package-lock.json` at the root, and only the
`templates/init` files `steptix init` copies.

The package and the extension are both 1.0.0, which is newer than the
package's 1.0.0-beta.1 and the extension's 0.5.x. The extension cannot yet
start a server from a runtime set up this way; that comes with the next part
of the spec.

### Added — `steptix browsers` downloads Firefox, WebKit and Chromium

`steptix browsers install firefox` (or `webkit`, `chromium`) downloads the
browser build Steptix's Playwright launches, and `steptix browsers
install-deps` installs the system packages those builds need on Linux. It was
only in the Windows runtime installer's launcher before; now it is a CLI
command, listed in `steptix --help`, wherever Steptix is installed. Google
Chrome, the default, is the copy you installed and needs neither.

So that everything after `browsers` reaches Playwright, `-V`/`--version`
now count as Steptix's own only before the command name: `steptix --version`
works as before, and `steptix run --version` is an unknown option.

When a Firefox or WebKit launch fails because the build is not downloaded —
on a new install, or after an update moved Playwright to a newer build — the
error now says so and names the command, instead of Playwright's advice to run
`npx playwright install`:

```text
Steptix needs a Firefox build that is not downloaded yet. Run: steptix browsers install firefox
```

Downloading the new builds by itself during an update is still to come
(issue #109).

### Added — the server says which build started, and from where

`steptix serve` now opens its console output with the version and the folder
it runs from, before it binds the port:

```text
[INFO]  Steptix 1.0.0-beta.1 (fcda88c) starting from C:\Projects\steptix
[INFO]  Sessions API server listening on http://127.0.0.1:3111
```

The version reads as `steptix --version` does — with the commit, and
`, modified` when the build held uncommitted changes. With several
checkouts or an installed runtime on one machine, this is how to tell which
one a console belongs to. A start that dies on a taken port prints it too.

### Fixed — a drag the browser gives up no longer hangs the run

When a page's own `dragstart` handler moves, hides or removes the element
being dragged, Chromium gives the drag up at once. Playwright's drag
interception then waits for a drag that never comes, with no timeout, so
the `drag` action never returned and the run stopped there
(microsoft/playwright#43256, closed upstream without a fix). Found with a
fixture page written to do it, not on a site.

- **Every move with the button down is raced** against the page hearing
  the browser give up (a `dragend` in the same task as the `dragstart`)
  and against the action's remaining budget. On either, the drag lets go
  of the button.
- **It fails saying so**: "The drag never got going: the browser started a
  drag from … and gave it up at once". Nothing was dropped, so it drags once
  more from where the page put the element first, as for a drag that
  reached nothing (SPEC-web-survey-fixes.md §2.52).

### Changed — `@pkent/aigateway` is now `@steptix/aigateway`

The AI client library moved with the rest of the project: its repository is
`steptix/aigateway` and it publishes as `@steptix/aigateway`. npm cannot
rename a package, so none of the old versions exist under the new name and
moving the specifier is necessarily also a version move — `1.4.0-beta.7` to
`1.5.0-beta.1`. The old name is deprecated and frozen at `1.4.0-beta.7`:
installing it warns, and it will get no further release.

Nothing changes about what Steptix sends to a model. The step between those
two versions is purely additive — an optional `serviceTier` call option, and
a `service_tier` field that appears on a response only when the provider
reports one. Steptix sets neither, and the library writes the key only when
the option is present, so a request body is byte-for-byte what it was
before. No call site adapted, and the hand-maintained declaration in
`src/types/aigateway.d.ts` stays as narrow as it was: it declares only the
surface the AI client consumes, which is neither of the new fields.

It is an internal dependency, so there is nothing to rename in a project's
configuration, `.env` or test files. In your own checkout, `npm install`
picks the new tree up from the committed lockfile.

### Fixed — a drag that dropped nothing no longer passes

On the web survey's c58, `Drag "Draggable 1" onto the drop zone` reported
success and moved nothing, and only the next Verify failed
(steptix/steptix#92). The page moves its content 1280px to the right, off
screen, when a chat widget arrives, and under a drag that happened while
the drag ran. Depending on when, the drop zone was gone from where the
pointer went, the drag never started, or the press landed beside the item.
In every case the drop zone got no `dragover`, so the browser had nowhere
to drop, and the `drag` action could not tell
(SPEC-web-survey-fixes.md §2.52).

- **The drag is watched in the page**: the press, `dragstart`, and the
  target's `dragover`. The release waits for that `dragover` (1 s
  ceiling), and moves to where the target is now if it has moved.
- **An HTML5 drag that could not drop fails**, saying which of the three
  happened and where the pointer and the target were. Pointer-event drags,
  pages that run their own drag, and frame targets pass as before.
- **When the page moved the source or target during the drag**, and nothing
  in the page took the drag, nothing was dropped or done, so it drags once
  more from where they are now before failing.
- **The run log and the report's drag row name the route**: `(via stepped
  mouse moves)` or `(via dragTo)`.
- A drag whose two ends do not fit on one screen falls back to `dragTo`,
  which scrolls after the press, and Chromium then starts no drag. That used
  to pass with nothing moved; it now fails saying so.

Measured 2026-10-19 with a script that drives `executeAction` on the c58
page the way the CLI runner does, 30 drags each: before, 1 of 30 dropped
headless and 0 of 30 headed (plain `dragTo`: 3 and 1). After, 30 of 30 both ways, 29 of them
on the second drag.

### Fixed — a check's code is written from the part of the page it checks

A Verify check is planned by one AI request and its code written by a second
(SPEC-verify-checks.md §2). The second is sent the page's whole markup, hidden
elements included, so its code can name what is there. That markup was cut
off at a fixed 100,000 characters, whatever `browser.domSnapshotCharLimit`
said (default 300,000). On a page whose hidden menus come first, the cut fell
inside the menu, and the code AI never saw the part of the page the check was
about. It guessed, and the check passed or failed on the guess. On the web
survey's c45, the markup was 295,691 characters and the results the check
read began after character 283,000. `Verify the results page shows … the
comment "Steptix survey"` read the empty form's comment box instead, and
failed at both attempts.

- **The cut is `browser.domSnapshotCharLimit`**, as for every other snapshot.
- **A page over that limit is sent with hidden elements left out**, as the
  step AI's snapshot leaves them out, and the code AI is told so. Hidden
  elements are sent whenever the page fits, so a check such as
  `Verify "Draft saved" is not shown` can still find the element.

Measured on c45, 2026-10-19 (UTC), with the step as first written: at the
default limit the page fits, and step 5 passed at the first check in 3 of 3
runs. With the limit set to 150,000, every check's code was written from the
snapshot with hidden elements left out, and step 5 passed at the first check
in 3 of 3 runs. A page between 100,000 characters and the limit now sends
more to the code AI: c45's whole run used about 1.7 M tokens, against about
1.5 M with hidden elements left out.

### Fixed — a retried check asks the same question

The whole design, with examples and the evidence behind it, is in
[docs/specs/SPEC-verify-checks.md](docs/specs/SPEC-verify-checks.md).

When a Verify step's check came back false, its retry asked the AI to plan the
step again, and the AI wrote a new check (#97). In the live suite that new
check made a check that must fail pass in two ways: by changing the page
(typing a filter's text again, key by key, until the list filtered), and by
asking an easier question ("the Northside Dental option's text" for "Northside
Dental and no other payee"). The general risk: `Verify the total is $42.00`
fails on $40.00, and the retry checks something that does say $42.00.

- **The retry runs the same check again.** The step AI is not asked for a new
  check: the failed check's question (its condition) and expected value are
  reused, so the retry cannot change what is checked, nor plan an action to
  make the check pass. That also stops a retry changing the value it looks
  for (#66). Values the step stored since an action last changed the page
  are read again first, so a check against a value read before the page had
  finished updating does not fail on the stale value twice. The retry runs
  whatever check failed; the step prompt tells the AI to write a check only
  when the step asks for one.
- **The retry runs the same code again, too.** Writing new code for the
  retry, told what the old code read, let a check that must fail pass. On
  `verify-scope-courier.md`, `Verify the page says "Collect in branch"` names
  an option of a dropdown that has another option chosen. Its first check
  failed in 9 of 9 runs; in 3 of them the retry's new code read the whole
  page's `innerText`, which in Chrome holds every option of a dropdown, and
  passed. Now the failed check's code runs again as it is, on the page as it
  is then, and no AI is asked. New code is written only when the old code
  found nothing (a wrong selector), breaks when it runs again, was written
  for a value that has since been read again as something else, or would
  change the page. That code is told what the old code read and why it
  failed, to check everything the condition says, letter case included, and
  to read the part of the page the condition names. A re-check of an API
  check is told instead to take the value its condition names from the API
  responses; one of a check that may read either, to read the part of the
  page or take the value from the API responses that its condition names;
  and a predicate's, to evaluate its condition as written, reading nothing.
  The cost: a first check whose code read the right part but compared it
  wrongly fails again, where new code once fixed it. `Verify the payee list
  shows Northside Dental and no other payee`, which must pass, was rescued so
  in 2 of its 16 runs on this branch (in one, its first code compared the
  payee's name exactly with a space in front of it), so `typing.test.cjs` can
  be expected to go red about one run in eight.
- **A failed predicate says its condition was false.** Its failure read
  `expected "undefined"`, as a predicate has no expected value; it now says
  `predicate "…" was false: …`, as the report does.
- **Check code that fails is written again, told why.** When a check's code
  throws, or returns something other than `{ pass, actual }`, the request for
  new code quotes that code and the first line of its error. Before, the same
  request was sent again, and the same code tended to come back and fail the
  same way. This holds for every check, first ones included. A result in the
  wrong shape is no longer kept either: before, `{ pass: "false" }` from one
  code attempt was returned as the verdict when the next code failed too, and
  passed the check.
- **A re-check's code may only read the page.** Code that would click,
  type, focus, scroll, dispatch events or change the DOM, as far as a scan of
  it can tell, is not run but written anew: new code for a re-check, and the
  failed check's own code before it runs again (a first check's code is not
  scanned). The prompt that writes any check's code now asks for code that
  only reads. The same scan checks the
  page functions of compiled `If …` conditions, and in both it now also
  catches `scroll()`, a method called through `call`, `apply` or `bind`
  (`HTMLElement.prototype.click.call(el)`), and one named in brackets
  (`el['click']()`). It does not catch every form: among others, it misses
  `Object.assign` onto an element, which it cannot tell from merging plain
  objects, an optional call (`el.click?.()`), and a method called through
  `Reflect.apply`.
- **A re-check is not told where the expected text is (§2.25).** The part of
  the page it reads is the one the condition names, and a retry told where
  else the text shows can read there instead. In #97's live run of
  2026-10-16 (`typing.test.cjs`, step
  `Verify the payee list shows Northside Dental and no other payee`), after
  the hint named `fieldset#payee-list > label:nth-of-type(2)`, the retry
  checked that single label instead of "no other payee", and passed. Say a
  re-check of "order 12 is Shipped" were told that "Shipped" shows in another
  order's row: it could read that row and pass the same way. The step's
  failure still says where the text is, for the person reading it and a
  retry that plans the step again — but only for a check that may read the
  page (not an API check, nor a predicate), and only when the check read the
  wrong place: when what it read does not contain the expected text, even in
  another letter case (compared in lower case and in upper case, so
  "HAUPTSTRASSE 5" holds "Hauptstraße 5"). A read that differs only in case
  most likely read the right place, and pointing elsewhere could invite an
  easier check. The search itself now matches letter case (#67), in the case
  the text is shown in or in its markup's case, and never points at text
  hidden by `display: none` or `visibility: hidden`, nor at a closed select's
  options.
  For the markup of what an element shows, it leaves out the text inside a
  `textarea`, `canvas`, `video`, `audio`, `iframe`, `object`, `progress` or
  `meter` — a textarea's default value, the text between an iframe's tags and
  the others' fallback content, which the page does not show as text. An
  `object` that embeds nothing does show its fallback content: the search
  finds that text in the case it is shown in, but not in its markup's case.
  It compares the text shown with whitespace collapsed, as a check does, so
  `Total:&nbsp;$42.00` and `Out for<br>delivery` are found as "Total: $42.00"
  and "Out for delivery". The check-code prompt now asks for a check's
  `actual` to be what its code read, as it read it.
- **After the check passes, the step goes on** when the AI's answer had more
  to do after the check — an action after it, or a request for another turn
  ("Verify the total, then click Pay") — and the AI does the rest, told what
  the failed attempt already did. The turn that re-checks asks the AI for
  nothing, so it does not count against `execution.maxTurns`: with
  `maxTurns: 1`, the AI still has its one turn for the rest. When the check
  fails again, the step fails with its result; with `execution.retries` above
  1, each further attempt checks the same question again — as it does when
  the re-check came to no verdict (its code failed or was refused on both
  tries, a value it read again could not be read, or the attempt failed
  before the check had a result).
- **Letter case counts, unless the step says otherwise.** Both prompts now
  tell the AI that a check compares text in the case it is written, unless
  the step says to ignore it ("ignoring letter case", "case-insensitive", "in
  any letter case"); before, it was left to the code the AI wrote. The
  check-code prompt adds that ignoring case means comparing both sides in
  lower case and in upper case, either matching ("ß" upper-cases to "SS"),
  and that text CSS shows in another case than its markup has
  (`text-transform`) matches in either of those two cases and in no other.
  That is what the AI is told; it could still get it wrong. In live run
  r-20261016-120220-a606 (`verify-letter-case.md` step 5, "EXPRESS
  COURIER"), the check's code lower-cased the markup as well as the text
  shown, so it would have passed "Express Courier" too on markup written
  "Express courier". The prompt's `text-transform` clause now says to
  compare the markup with letter case kept. The new live test
  `verify-letter-case.test.cjs` checks on a fixture page that text passes in
  the case it is shown, in another case when the step says "ignoring letter
  case" or "in any letter case", and in either case when CSS changes it; and
  that a wrong capital fails when the step says nothing about case, as does a
  third case of text CSS shows in capitals.
- **A check adds no way of comparing the step does not use.** The step AI
  turned `Verify the page says "$25.00 to Northside Dental on 14/03/2027"`
  into a check that "the page says exactly" that text, and its code compared
  the whole page's text with it for equality: a check that must pass failed
  on both attempts in live runs r-20261016-234632-a571,
  r-20261017-002140-b2b7 and, after the first fix, r-20261017-022629-b7c0.
  The step prompt now says to add no such word the step does not use, that
  a part that "says" or "shows" a value holds it rather than holds only it,
  and shows the condition for an invented step without "exactly".
- **A check reads only the part of the page its step names, and only what a
  person sees there.** For a value inside a sentence, the check-code prompt
  said to take the innermost element that holds all of the expected text, and
  gave as its example a search of every element on the page by
  `textContent`, which holds script code and hidden text. In survey run
  r-20261008-001709-c04b, `Verify the page says the button was clicked`
  passed on the page's JavaScript source that way. The prompt now says to
  read the part the condition names and nothing beyond it (the whole document
  only when the condition is about the whole page), and to count only what a
  person sees there: not script code or hidden text, which an element's
  `textContent` holds, as does the `innerText` of an element that is itself
  hidden (`display: none`); and not a dropdown's options other than the
  chosen one, which a dropdown's `innerText` and each option's own `text` and
  `label` hold. Each of these reads has passed a check that must fail in a
  real run. It says what to leave out, not how: the AI works out how to
  read each page. The sentence search is now given in words, inside the
  named part only. The prompt's examples use an invented name where one used
  a name from the test site, and compare a table cell exactly.

  Steptix has no code of its own that decides what a person sees. A function
  that did, `window.__steptixShownText`, put in every page and used by check
  code and the log of pop-up messages, was built over eight versions on this
  branch and removed: each fix for one kind of page broke another, and pages
  combine elements in more ways than such code can follow
  (SPEC-verify-checks.md, section 12). So was a refusal of retry code that
  read text another way than with it.
- **A check keeps to the part its step names.** In one live run, the step AI
  turned `Verify the page says "Collect in branch"` into a check of the one
  dropdown option holding those words, which nobody had chosen. The check
  read the option and correctly failed; its retry read the option's own
  label, which is there whether the option is chosen or not, and passed. Now
  the step AI is told that when a step names a part of the page and what it
  says, it names that part in the step's words, never an element it found
  the expected text in. The new live test `verify-scope.test.cjs` runs on a
  fixture page of card orders. A check there must fail when the expected text
  is only in another row, only in a script, only in a hidden element or only
  in a dropdown option nobody chose. It must pass on a row, a sentence, a
  typed text box, a dropdown, SVG text and the chosen option on the page.
- **Steptix's log of pop-up messages keeps only messages that were shown.** A
  check about a message that closes by itself may read
  `window.__steptixNotices`. The page snapshot sent to the AI with most
  requests lists the messages that have closed. The log recorded the text of
  any message the page marks for screen readers to announce (a live region),
  hidden or not. On the SecureBank sign-in page, whose error message is
  hidden until a sign-in fails, the snapshot told the AI that
  "Invalid email or password. Please try again." had appeared and closed
  while it was hidden. That happened in 122 of the 498 requests of one
  live-suite run, across 31 of its 68 reports. A check could also have passed
  on such a message. The log now records a message only while the browser
  says it is shown (`checkVisibility`), with the text it shows (`innerText`):
  when it is added, when its text changes, or when a change to a class, a
  style, `hidden` or `open` shows it. A message whose styles keep changing
  while it stays on screen is recorded once. While a page is loading, the
  stylesheet that hides a message may not have arrived, so the log looks at
  the page's messages once the page has loaded.
- **The report shows everything a check's code AI was sent:** the note on
  how the check failed before, and the reminders after a reply that could not
  be used, as well as the prompt (#70).
- **Unchanged:** a first check whose code failed — it threw, returned the
  wrong shape or never parsed — has no verdict and is retried as before, as
  is every failure that is not a check. So are `If …, then return /
  stop / fail` lines, whose check may be the condition or something the line
  verifies after acting. On those retries the AI plans the step again, told
  the failures recorded before, and the code of each check it writes is told
  how the step's checks failed (§2.25), as it was — except that a check a
  re-check has since passed is no longer mentioned. (A check whose code
  failed records no failure, so a retry after one is told nothing of it, as
  before.) Checks in `[use computer]` mode, which the model judges itself
  without code, are retried as before too.

### Changed — Built with TypeScript 7

All five packages now compile with TypeScript 7.0.2, the native compiler.
The root was on 6.0.3 and `runner-core`, `flick-vscode`, `steptix-vscode`
and `fixtures/tools` on 5.9.3. The root typecheck takes about 0.6 s, down
from about 6 s. The root's emitted JavaScript is byte-for-byte the same.

- **`types` is listed where a package needs Node's globals.** TypeScript 7
  no longer loads every `@types` package by default, so the root,
  `flick-vscode` and `steptix-vscode` tsconfigs now say `"types": ["node"]`.
- **The compiler API comes from `@typescript/typescript6`.** TypeScript 7
  ships no JavaScript API, and `tests/docs-handbook-examples.test.ts` parses
  handbook excerpts with it, so that test imports the 6.0 compatibility
  package instead.
- **The `tools/package.json` example in the README** recommends
  `typescript@^7.0.2`.

### Fixed — a compile writes code that knows the test's `## Context`

A test's `## Context` (the notes for the AI on every step, such as "the grid
is inside the iframe `#host`") reached every run, but compiling through
`POST /codebehind/compile` or `steptix compile` left it out in places (#36):

- **`POST /codebehind/compile`** recorded the steps without it, so the
  recording could go to the wrong frame or row, and the code written from that
  recording kept the mistake. It also generated the code without it. The
  recording run now sends the test's context from the file it compiles, as a
  Run sends it, and code generation sees it after the project's context.
- **`steptix compile`** recorded with it already, but generated the code
  without it. Generation and repair prompts now see it too.

Compiling from VS Code (Run & Compile, Compile This Step, and Continue after a
breakpoint) already sent it on every request. New tests now pin that. A test
without `## Context` compiles as before. Steptix 0.5.202 adds only these
tests, with no change to the extension's behaviour.

### Fixed — Record Steps keeps a parameter's value while a step still uses it

Record Steps drafts the steps with the AI in several calls as you work, and
each answer carries a parameter list. That list replaced the draft's whole
list every time, so a call that only added a step and listed no parameters
dropped every value before it (#84). You typed an email, the draft said
`Type {{email}} into the Email field`, and a moment later the
`- email: …` line it had written under `## Parameters` was gone again. The
only sign was a note in the Record panel that no parameter defined
`{{email}}`, and a run of the test then failed on it.

- **A parameter the AI was shown and left out of its answer is kept** for as
  long as some step still uses its `{{name}}`, under the name the draft
  already gave it (`email_2` when the file has `email` with another value).
  This holds for every kind of call: one that adds steps, a redraft of the
  steps between two of yours, and one that fills in what a failed update
  left out.
- **An answer that names the parameter with a value still wins,** so the AI
  can correct a value. An empty or blank value for one the AI was shown with
  a value counts as left out, since VS Code leaves a line without a value out
  of the file.
- **A rename never takes a name the draft already uses.** When the file has
  `email` with another value and the draft already has `email_2`, the next
  value becomes `email_3`. If the draft already holds the same value under
  `email_2`, that name is reused.
- **A rename changes only the steps from the same answer.** An earlier step,
  locked or not, keeps its `{{email}}`. Before, a later answer that renamed
  `email` rewrote every step in the draft, so an earlier step that typed the
  file's value then typed the new one.
- **A deleted or reworded step still takes its parameter with it,** as
  before: nothing is kept once no step uses it.
- **A redraft from nothing is unchanged.** It is shown no parameters and
  starts over, so its answer is still the whole list, and a `{{name}}` it
  writes without a value still gets the note.

### Fixed — typing presses no key the step did not ask for

A `type` pressed End after every fill, so that a filter listening for keyup
would see the text (SPEC-web-survey-fixes.md §2.3). End is also the key that
sets a spinbutton to its maximum. On a date entered in three spinbutton
segments, a date of birth typed as 01, 01 and 1982 went in as 31/12/9999, and
every step passed (#90).

- **A plain `Type X into Y` fills again**, as it did before End was added:
  the value goes in whole and no key follows it.
- **Typing key by key happens when the step asks for it.** Write "one
  character at a time", "key by key" or the like, and the model marks the
  `type` with `"sequential": true`. Steptix clears the field and presses each
  character's key, which a page that reacts as you type sees. The step's
  words decide, not how live the page looks. A date, time, colour or range
  input is filled even then. The report says which way such a field was
  typed.
- **A step that typed into a field that reacts to keys may need those
  words now.** A filter, an autocomplete or a date picker that listens only
  for keys does not see `Type "lamp" into the Search field`. Add "one
  character at a time". Three survey steps relied on End, in c46, c58 and
  c62, and they say so now; c46 also checks its date stayed.
- **Code-behind types the same way.** A compiled `type` is `.fill(…)`, or
  `clear()` then `pressSequentially(…)` where the step asked for key by key.
  Generation and repair are told never to add a key press the step or the
  recording does not have.
- **A `type` aimed at a field's `<label>` is judged by the field.** A colour
  typed through its label is normalised and a range value clamped, as when
  the input itself is the target.
- Two keys are still pressed without being asked, each left for its own
  decision: Playwright's `clear()` before the fill presses Delete, and the
  §2.27 fallback for an element `fill` cannot reach presses Ctrl+A.

### Changed — Compile This Step takes body steps from two sections, and one repeat of a step

Compile This Step refused two selections inside `### Section` bodies: steps
from more than one section, and one occurrence of a step the body says more
than once, such as the second `Press Enter`. Both now compile. Each step's
entry lands under its own section, in the slot its place in the body gives
it, so recompiling the second `Press Enter` after a ⚠ replaces the second
entry and leaves the first alone.

A later repeat needs a slot: the earlier repeats must already have entries,
or be in the same selection. When they don't, Compile This Step refuses
instead of filing the entry in the first repeat's place.

- **The main flow is unchanged.** A partial pick of a repeated main-flow
  step is still refused, and so is a selection mixing the main flow and a
  section body.
- **The Sessions API's `compileScope` field is gone.** It named one section
  for a whole Compile This Step request. `detachedBody`, which names each
  step's section and its place in the body, replaces it. The extension and
  the server need to be from this version or later.

### Fixed — steps of a compiled section replay as code when you run them on their own

Select lines inside a `### Section` body and press Run, or use Run Step Here
on one, and the steps used to run under AI every time, even when the section
was compiled (#81). Its code-behind was only used when the section ran
through the step that calls it. A step whose text matched a compiled
main-flow step ran that step's code instead.

- **Each step uses its own section's entry.** VS Code now tells the server
  which section each selected step came from and where it sits in the body.
  The steps still run on their own, outside any section call. A selection
  across two sections, or one that skips a repeated step, gets the entry
  for the place each step holds in its body.
- **A step that reads a looped section's row still runs under AI.** A
  section with a table runs once per row, and its entries read the row's
  values. A step run on its own has no row, so a step whose text names a
  column, such as `Type {{account}}`, runs under AI, and the Output says
  why. The section's other steps replay their entries.
- **Editing a picked section body while the run is going stops it.** Each
  step's place in its body is read when the run starts. If that body changes
  before the next request goes out (an `[input:]` prompt, the next data
  row), the run stops with "Run stopped: … Re-run to pick again." rather
  than run a step under another one's code.
- **Compile This Step files entries from a body's section calls and
  `[skill:]` calls correctly.** When a body step called another section or a
  skill, those steps' entries were filed under the body's section in the
  test's `.steps.ts`. They now land where the run looks for them, as a
  whole-test Run & Compile files them.

### Fixed — the AI is told when a page opened an alert, confirm or prompt

Steptix answers a browser dialog the moment it opens, and the AI was meant
to learn about it from a note at the end of its next page snapshot:
`[alert] "Hello Ada" — dismissed by default`. It never did in a normal run.
Straight after every action Steptix captures the page for the report, and
that capture marked every dialog as shown, so the AI's next turn had no note
(#31). A `get_page_content` or `peek_tab` read during a run did the same.

- **Only the AI's own snapshot uses up the note,** and only once the AI has
  replied to it. A turn whose AI call fails, or whose reply can't be read,
  leaves the note for the retry. The report's capture
  after an action, checks, the step-end page and a failure diagnosis show
  the same note and mark nothing, so the AI's next turn still gets it.
- **API readers get their own note.** `get_page_content` and `peek_tab`
  show each dialog once to API callers, and reading never takes it away
  from a running test's AI.

Checks could already find dialogs through `window.__steptixDialogs`; that
is unchanged.

### Fixed — an indented step runs, from VS Code and from the CLI, on the line you see it on

A numbered step that started with a space or a tab, such as `  1. Click
Save`, was treated three ways (#49). The editor marked it as a step and gave
it a status cell. A Run from VS Code never sent it, so the run started at the
first unindented step further down and the indented ones never happened. The
CLI ran it but cited the wrong line, `0` for most of them, in its reports and
errors. Pasting steps from a nested list is an easy way to get the indent.

- **One rule, Markdown's.** A numbered item indented by up to three spaces is
  a step, just as the CLI's Markdown parser has always read it. An item
  indented far enough to sit inside the item above it (`   1.` under
  `1. Fill the form`) is part of that step, not a step of its own. A tab, or
  four spaces, at the top level is indented code. Steps at the left margin
  are read exactly as before.
- **The editor, a Run, the CLI and the Variables panel give the same
  answer.** The VS Code extension used to carry its own copies of the rule,
  in the extension and in the panel's webview. They now take it from
  `steptix-runner-core`. The server keeps its mirror, held to the same answers
  by a test that also asks the Markdown parser.
- **Renumber Steps renumbers an indented step in place**, keeping its indent,
  instead of rewriting the steps around it and skipping it. While recording,
  an indented step after the new ones keeps its number; Renumber Steps fixes
  it.
- **A file whose frontmatter contains a `## Steps` line shows its steps.**
  Before, its sections were found but none of their lines got a status cell,
  a breakpoint or a Run button.
- **An indented step under a `### Section` is a body step.** Before, a file
  with one was refused by the CLI with a step/line mismatch.

### Fixed — an unattended `steptix run` no longer passes without testing, or waits forever, when it needs an answer

`steptix run` asks at the terminal in four places: a parameter with no
value, an `[input: …]` step, the AI's clarification question, and the
failure REPL. None checked whether anyone could answer. With stdin not a
terminal (CI, a script, a scheduled job), a parameter prompt ended the
process with exit code 0 before any step ran, so a missing secret in CI
looked like a passing test (#46). A clarification question or an
`[input: …]` step mid-test waited forever, past the test's own `timeout:`
(#47).

- **No terminal, no question.** A parameter Steptix can't fill in — an unset
  `$VAR`, an empty value, a `{{name}}` placeholder that points at itself —
  fails the run with exit code 1 and names every one that is missing:
  `Parameter "password" needs $TEST_PASSWORD, which is not set, and there is
  no terminal to ask`. Like a data file that won't load, it stops the run
  before the test starts. An AI clarification question fails its step with
  the question as the error, as it already did on the server, and
  `otherwise continue` still applies. An `[input: …]` step fails naming its
  prompt, `[interactive]` is skipped, and the failure REPL doesn't open.
- **Input that ends is an answer of its own.** On a terminal, Ctrl+D at a
  prompt fails that prompt instead of leaving it waiting; at a REPL prompt it
  leaves the REPL as `/exit` does. Ctrl+C at any prompt stops the run, as it
  does anywhere else in it.
- **`timeout:` is a deadline.** A step that blocks — a question nobody
  answers, a model call that hangs, a guard or watch group that never
  returns — ends at the test's timeout with `Test timeout after …ms at step
  N`: a failed test, never a Stop. Time a person spends answering an
  `[input: …]` step or working in `/repl` still doesn't count. The plain
  answer to a clarification question counts, as it always did, and is now
  cut off when the budget runs out. A `[tool: …]` call, the browser launch,
  and code-behind that awaits something other than `step.*` still run to
  their end before the timeout is noticed.
- **No unfinished run exits 0.** If `steptix run` is about to exit before its
  tests have finished, it exits 1 and says so.
- **`--timeout` takes a whole number of milliseconds** and refuses anything
  else with a usage error. An `execution.timeout` in a config file that isn't
  a non-negative number means no timeout, as a non-numeric one did before.

"A terminal" means stdin is a TTY. A pipe is not one, so
`echo secret | steptix run …` no longer answers a prompt, and neither does
typing into Git Bash's mintty without `winpty`.

### Fixed — a step that reads a list no longer passes on a read that went wrong

"Read the name of every account [store as: accounts]" stored whatever the
model's selector matched. A selector that matched nothing stored an empty
list, so the `For each` after it checked nothing. One that also caught the
card numbers beside the names stored six values, so it checked those too.
Both runs passed, and since a step that only reads is compiled from the
run's read, the code-behind kept the wrong list.

- **The model sees a list read that came back empty or mixed before the step
  ends.** That means a read of every match, or a count, that stored nothing,
  or whose values came from more than one kind of element (tag plus class
  names without a digit; for a count, every element it counted). The next
  turn shows the selector as the model wrote it, placeholders and all, and
  what it matched, kind by kind, with the first few values the read stored of
  each — whole, or as their length when too long to show whole; a count shows
  kinds and numbers only. The model reads again with a better selector, which
  replaces the read, or keeps it: with `noop` in a turn added only to show
  the list, or by going on with the step in a turn it asked for anyway. An
  empty list can be the right answer. A read that finds one kind of element
  costs nothing extra.
- **A list never fails the step.** A read the model changes is shown again,
  for as long as the step has turns left, and so is a list it left alone while
  it read another one again. A list that changes each time the model reads it
  again the same way is shown once more, then the step ends on it as read. With no turn left — the step's last
  turn, or a `return` — the step ends on the list as it came back and
  passes, and the report marks it **⚠ list not checked**. So does a read the
  same turn then changed the page under (a click, a navigation, a wait for
  something to go, a dialog answered): a read again would read a different
  page. Taking a value off the page, or an API request that only fetches,
  leaves it as it was. A turn added only to show the model its list runs
  nothing but a keep or a read again of that list. Any other answer, no
  answer at all, a read again that fails, or a model call that fails there
  ends the step where it stood, passed and marked the same way, instead of
  failing a step that was done.
- **Only a read that proves its selector is compiled.** A read the model
  replaced is left out of what Run & Compile writes. A step that ended on a
  list that came back empty, or a count of 0, is not compiled at all, even
  when the model kept it: on a page with no items every selector matches
  nothing, so the read says nothing about its own. Nor is a step that ended on
  a list the model never saw. Such a step gets no entry and is named as not
  attempted, with the reason, and the next compile takes it again — after a
  run where the list has items, it compiles. A loop body compiles from the
  first pass that read something, and steps that share one entry (the rows of
  a `### Section` table) from the row that did — as does a section or skill
  called twice whose first call returned early, which now compiles from the
  call that ran rather than being left not attempted. A repair after a check
  run fails on another of those steps is held to that run's selector, and is
  told what the step it failed on captured. A step whose
  list is always empty stays under AI. When such a step already had an entry that broke, the
  entry is left as it is and the compile's replay runs the step under AI, so
  the steps after it are still proven. The compile names these steps apart
  from steps a stop, an end or a return kept from running (`unprovenReads`
  in the summary, `Not compiled:` in `steptix compile`'s output, the
  reason itself in Steptix's result line, which said the run had stopped). A
  step whose working entry is left as it was, under `--all`, is counted as
  kept, not as one still owed an entry, and the compile is partial, since not
  all it was asked to compile was. A data-driven test compiles from its
  first data row, so the reason says to put a row whose list has items first.
  A dry run that left steps uncompiled says which, instead of only that it
  wrote nothing. The report says, under each reviewed read, what became of
  it: kept, replaced (and whether the model had been shown it), never shown,
  and why — no turn left, a page change, a `return`, or a list that kept
  changing — or discarded with an answer whose read again failed. Entries compiled before this change from a list read that
  came back empty keep passing on `[]`: compile that step again (Compile This
  Step, or `steptix compile --steps N`) after a run where the list has items
  (extension 0.5.192).

### Fixed — a compile no longer deletes the other entries in a code-behind file

A compile whose first entry for a `.steps.ts` file was written from the
recording — a step that only reads, which asks no model — proposed a file
holding that entry alone. Writing it deleted every other entry the author had
in the file, and the compile still said green. Both `steptix compile` and
Run & Compile did this. The entry is now spliced into the file as it stands,
and an empty file is written as new.

### Fixed — a test closed and reopened, or renamed, runs the text it has now

A test file closed, changed and opened again could run the steps it had when
its tab closed, and paint the running dot on those steps' old line numbers in
the editor that showed the new text (#50). The same happened in the Test
Explorer. Renames made it worse: run `ABC1.md` and `ABC2.md`, rename `ABC2.md`
to `ABC3.md` and `ABC1.md` to `ABC2.md`, and running `ABC2.md` ran the old
ABC2's steps, inside the old ABC2's browser session.

The extension kept one run controller per file name, and that controller
kept the document it was created with. VS Code keeps a closed document
readable with its last text and opens a new one for the same file next time.
(extension 0.5.189)

- **The same file, closed and reopened, carries on.** A run reads the
  document the editor shows. A run in flight keeps running after its tab
  closes, a run paused at a breakpoint survives the tab closing, and
  Continue resumes it in the same session. This includes the file being
  changed on disk while it was closed.
- **A different file at the same name starts fresh.** A file renamed onto
  another's name runs its own text in a new session, whether the rename was
  done in VS Code or outside it (Explorer, terminal, git). The extension
  tells the two apart by the file's identity on disk, which a rename keeps.
  A tool that saves by replacing the file gives it a new identity, as does a
  `git checkout` or a `steptix run` that appends its "Latest runs" line. The
  next editor run of that file then starts in a new session too. A run in
  flight when another file lands at its name keeps the steps it started
  with and starts fresh after it ends; a paused run is ended rather than
  continued into the other file.
- **A test renamed or deleted in VS Code lets go of its session.** Its
  browser session is closed instead of staying open with nothing left to
  reach it. A run of it in flight is stopped, and a paused run is ended: the
  session is named after the old file, so neither can carry on under the
  new name. The output channel says which happened. Renaming a folder does
  this for every test in it. A recording follows a rename as before.
- **Test Explorer runs** read the file as it is now. Two runs of one file
  still get two sessions.

### Fixed — compiled code-behind holds up on replay

Run & Compile's code could pass under AI and fail only on a later replay: an
entry raced what its own click had started, or read with a different selector
from the one the AI run read with. See
[docs/specs/SPEC-codebehind-robustness.md](docs/specs/SPEC-codebehind-robustness.md).

- **A compiled `If … then return` (or `then stop`, `then fail`) waits for the
  page before it reads it**, as the AI judgement and compiled conditions
  already did: up to 10 s for 1 s of quiet. A line the run's values already
  decide does not wait. The wait now also follows a navigation that lands
  during it, for compiled lines and compiled conditions, instead of ending
  the moment the old page goes away. A compiled sign-in followed by such a
  line used to read the title of a page that was still loading.
- **A compiled step that acts waits for what its action started.** After an
  entry that clicks, fills, navigates or calls a helper, the runtime waits for
  the requests the action began on the page's own site — a login request and
  the navigation it triggers included — and then for the page to hold still,
  up to 10 s. A read-only entry does not wait; one that starts no request
  waits only until the page has held still for 250 ms, and an entry that
  ends with its own `step.settle()` is not waited for twice. Polls, WebSockets, analytics and third-party requests
  are not waited for; a wait that reaches its limit says in the log what was
  still pending and the run carries on. Before, a compiled sign-in passed
  57 ms after its click, and the next step judged a page that had not
  changed yet.
- **New `step.settle()`** for code-behind entries: the same wait, inside the
  entry — `await page.click(…); await step.settle();` and then read or
  assert. It names no URL, so it suits a data row whose click navigates and
  one whose click shows an error. Compile now writes it after an action that
  changes the page, and its wait check accepts it.
- **New `step.check(condition, message)`: a compiled read's own self-check
  falls back to AI instead of failing the run.** A capture step's code checks
  what it read ("one name per account row"). When that check fails, the code
  is wrong, not the app — so in an entry that only reads, a failed
  `step.check` is treated like code that threw: the step re-runs under AI,
  shows ⚠ with "Self-check failed: …", and the next compile repairs it. In an
  entry that acts it fails the step, as `step.expect` does, because a re-run
  after a click would click twice. `step.expect` is unchanged, and strict
  replays and runs with no AI still never fall back. Compile writes
  `step.check` for steps that only read, and refuses it in an entry that acts.
- **Compile's wait check fires only on a read after an action.** An entry that
  only reads is no longer re-asked to wait, which had led to captures losing
  the selector the run read with. The check now also knows `title()`,
  `url()`, `isVisible()`, `count()` and the other one-shot reads, and its
  advice covers an action that leads to another page.
- **A compiled read keeps the selector the AI run read with.** Compile checks
  every generated, repaired and reviewed entry against the run's recorded
  reads and counts. An entry that reads with a different selector is asked
  once to fix it; if it still differs, **the step is left without code**: it
  runs on AI, which reads what the run read, and the next compile tries again.
  Run & Compile counts it among the steps that "could not be generated; they
  stay AI", and `steptix compile` lists it as not compiled instead of failing.
  A Review revision that changes such a selector is rejected, and the log
  names any selector Review changes. Before, one rewrite dropped a
  `:first-child`, and a replay read six values where the run had read three.
- **A step that only reads or counts is compiled from the recording, with no
  model call.** When the AI ran such a step it wrote no code: it chose a
  `read` or `count` action and Steptix carried it out. Compile now writes that
  action into the entry as `step.read({ selector, multiple, as, … })` or
  `step.count({ … })`, marked `fromRecording: true`, and these run the same
  path the AI's action took and store the result the same way — on the same
  page they store exactly what the run stored. A step that also clicks, asserts
  or uses a parameter's value in its selector still goes to the model, which
  is told to do its read with `step.read`.
- **New `step.read(options)` and `step.count(options)`** for code-behind
  entries. A count or a read of every match first waits until the number of
  matches stops changing for 300 ms. Given `kinds` — the kinds of element the
  run read, such as `span.account-name` — a read that matches another kind
  fails its self-check, so the step falls back to AI and is written again;
  an empty result passes, as under AI. Review leaves an entry written from the
  recording alone. One that fails a `steptix compile` replay is left without
  code rather than marked `ai: true`, so the next compile writes it again from
  a fresh run.
- **Compile is told which actions led to another page.** The recording now
  keeps, per action, where the page's URL went (`navigated: { from, to }`,
  secrets masked), the generator is told to wait for that page with
  `step.settle()` rather than a URL a data row may not reach, and an entry
  that does not wait after its last action is asked once to fix it.
- **A ⚠ says when the page moved under the entry.** When compiled code fails
  and the page's URL changed while it ran, the error adds "The page navigated
  from … to … while this entry ran. The previous step may not wait for its
  navigation." Before, the ⚠ pointed at the step that ran into another step's
  navigation, with nothing to say so.
- **A compile run waits for a slow request an AI action started.** During
  Run & Compile and `steptix compile`'s recording, an AI action that changes
  the page is followed, after the usual settle, by a wait for any request to
  the page's own site still in flight — so the page the generator is shown
  after the step is the one the request produced. Each action's requests
  (method, path, status, time) go into the recording and are shown to the
  generator as what was observed on that run. Ordinary runs are unchanged.
- **The server log says what a compile did and what it cost.** One line per
  compile model call gives the model and its input (cached) and output
  tokens. Further lines say when compile asked a model again about an entry,
  and what Review did to a file. A run's own model calls get no such line.
- **Compiled code that reads the base URL as a variable is caught.** Compile
  had sometimes written `step.getVar('baseUrl')`, which is always undefined.
  The base URL is the context's `baseUrl`, so such a step fell back to AI on
  every replay. Compile now asks once more, and so does Review.
- **Compiled code that chains a matcher onto an assertion is caught.** An entry
  had written `step.expect(page.url()).toBe(…)`, Jest's style; `step.expect`
  takes the condition and returns nothing, so every replay threw. Compile now
  asks once more for the comparison as the condition, and Review rejects a
  revision that brings the chain in. A bare `expect(…).toBe(…)` is caught the
  same way.
- **Compiled code closes or switches to a tab by the name the run used.** An
  entry had closed "Account Summary", the new tab's heading, where the run
  closed `page:2`; `tabs.close` finds a tab by its label, URL or title, so
  every replay found nothing. Compile is now told to use the run's identifier,
  asks once more when an entry names a tab the run did not, and Review rejects
  a revision that renames one.

### Added — copy a variable, or export them all as CSV, from the Variables view and panel

Right-click a variable in Steptix's Variables view, or in the Test Runner
panel's Variables section, for **Copy Value**, **Copy Name** and **Copy as
{{placeholder}}**. Hovering a row shows a copy button for its value, and
**Ctrl+C** (**⌘C**) copies the selected row in the Variables view.

**Export as CSV** writes every variable the view lists to a file you choose.
Both Variables headers have the same button, a download icon with the
tooltip *Export variables as CSV…*, shown while you hover the section as VS
Code shows a view's title-bar buttons. A panel row's menu has it too. The
file has a `name,value` header, and the dialog suggests
`<test>-variables.csv` beside the test.

- **A copy shows what it copied.** In the panel the part that went to the
  clipboard, the value or the name, glows green, and a copied value also turns
  the copy button into a green tick; both fade back after a moment.
  In the Variables view the row's icon turns into a tick for the same moment.
  A copy that is refused, such as a name no `{{placeholder}}` can reference,
  shows neither.
- **A masked value copies unmasked, and exports masked.** The menu item on a
  masked row reads **Copy Unmasked Value**, and the status bar says the same
  after the copy. The CSV is a file, so it keeps the stars, as the report does.
- **The placeholder is the one you would write.** Inside a skill it drops the
  expander's prefix (`{{query}}`, not `{{__skill2_query}}`). A name that no
  placeholder can reference, such as a column with a space in it, is refused
  rather than copied.
- **Copy part of a value** in the panel by selecting it, then Ctrl+C, or
  right-click the selection for VS Code's own **Copy**.
- **A long value stays on one line** in the panel, cut with an ellipsis as in
  the Variables view. A whole JSON table used to fill the section and push the
  variable's name out of sight. Hover for more of it; Copy Value copies all of
  it.

Two fixes found while testing this against a real run:

- **The Variables view shows the run while it is paused at a breakpoint.** A
  breakpoint ends the run's request, and the view only read a running test, so
  it said *No active run* for the whole pause. It now shows the paused run and
  clears when the run ends.
- **The panel lists `[store as: x]` and `[as: x]` captures.** Its rows come
  from the test text, which knew `[output:]` but not these. So a table read
  into `{{payments}}`, or a value read into `{{order_id}}`, had no row.

Steptix extension 0.5.185.

### Changed — a run shows the Test Runner, and its error banner follows the latest run

A run's errors land in the Steptix **Test Runner** view, which was easy to
miss with the view closed. See
[steptix/steptix#13](https://github.com/steptix/steptix/issues/13).

- **A run started from the editor shows the Test Runner** when it is not
  visible: Run, F5, Run All, Run This Row, Run Step Here, Run and Compile,
  Continue. It opens wherever you put the view, and keyboard focus stays in the
  editor, so F5 still pauses. A visible detached runner (*Open in Editor*)
  counts as visible. Test Explorer batch runs still point at Test Results.
- **A runner that opens late is told what it missed.** A Test Runner opened
  by a run, or by you mid-run, used to start blank: no error banner when the
  server was down, and Run on its toolbar while a run was going. It now gets
  the run state and the last run's error when it opens.
- **A new run closes the previous run's error banner** as it starts. Before, the
  banner stayed up through the next run, even one that passed. A run that fails
  shows its own.
- **Dismissing the banner closes it everywhere.** Its ✕ and **Steptix: Dismiss
  Error** (which used to do nothing) close it in the sidebar and in a detached
  runner alike, and a runner opened later does not bring it back.

Steptix extension 0.5.177.

### Changed — one default server per machine: `serve`, MCP and the CLI agree

Steptix already runs a test with no `.env`: it uses `STEPTIX_SERVER_URL`
from the machine `.env` (`%LOCALAPPDATA%\steptix\.env`, `~/.steptix/.env`
elsewhere), else `http://127.0.0.1:3100`. The rest of Steptix now uses the
same server, so nothing has to say which one. See
[stories/machine-server-url.md](stories/machine-server-url.md).

- **`steptix serve`** listens on `-p`, else that machine
  `STEPTIX_SERVER_URL`'s port, else 3100. A project's files no longer decide
  the port: `server.port` in `steptix.config.json` is ignored with a warning
  (delete it), and the schema flags it. A taken port now exits naming the port
  and where it came from. A machine `STEPTIX_SERVER_URL` with no port stops
  `serve` before it binds.
- **Auto-start** no longer starts a server on a port the run will not connect
  to. When `steptix.serverAutoStart.command` would listen elsewhere, Run fails
  with the new **STX033**, naming both ports. Before, it timed out with STX028
  and left a stray server behind. The installed runtime is not affected: it is
  always started on the run's port. Nor is a command that does not show its
  port (a script, or `--port $PORT`): it is started as before.
- **MCP**: a project-less call defaults to `http://127.0.0.1:3100` instead of
  3141. A project `.env` without `STEPTIX_SERVER_URL` now falls back the same
  way instead of being refused.
- **`steptix status` / `steptix stop`** look at `--url`, else the machine
  `STEPTIX_SERVER_URL`, else port 3100 on the config's `server.host`.
- **Linux and macOS:** the machine folder (`$XDG_CONFIG_HOME/steptix` or
  `~/.steptix`) is now private, as `%LOCALAPPDATA%` already is on Windows:
  - It is created `0700` and the key file `0600`.
  - An existing `.env` is set `0600` before the key is added to it.
  - Reading a `.env` other users can read warns once with the `chmod 600`
    command: from the CLI, the server and MCP, and in Steptix's run log.
- **STX002 is retired.** Nothing raised it any more: a project `.env` without
  `STEPTIX_SERVER_URL` falls back instead of failing. Its number stays unused.

Steptix extension 0.5.175.

### Changed — `SERVER_URL` is now `STEPTIX_SERVER_URL`

The variable that names the Steptix server is now `STEPTIX_SERVER_URL`, so it
cannot be mistaken for some other server's address. It matches
`STEPTIX_SERVER_API_KEY` beside it. It is read from the same places as before:
the project's `.env` or `.env.<name>`, the environment, and the machine `.env`
(`%LOCALAPPDATA%\steptix\.env`, `~/.steptix/.env` elsewhere). Error messages,
the MCP server's usage text and the runtime's readme use the new name too
(extension 0.5.170).

There is no fallback to the old name. A `SERVER_URL` line is ignored: the VS
Code extension and the MCP server then use the default,
`http://127.0.0.1:3100`. Rename the line in
each `.env`, `.env.<name>` and the machine `.env`, and rename a `SERVER_URL`
environment variable if you set one.

For the same reason, the live integration tests' `LIVE_SERVER_URL` is now
`LIVE_STEPTIX_SERVER_URL`. Set the new name when you point a live run at a
server yourself; the old one is ignored and the tests check against `:3100`.

### Fixed — a fresh clone can run every test suite

On a fresh clone, each suite failed before it tested anything:
- **Unit suites:** the README's one `npm install` left four of the five
  projects uninstalled, so 25 root tests could not load their packages.
- **`test:integration`:** 374 of 516 tests failed with STX003. Their fixture
  project's `.env` was gitignored.
- **`test:live`:** the runner exited because `templates/.env` was missing. The
  two `data-rows` tests that call the server got 401, because they looked for
  the server key in `templates/.env`, and that key now lives in the machine
  file.

Now:
- **`npm run setup`** installs all five projects and Playwright's Chromium.
- **The integration fixture's `.env` is tracked.** It holds only fake values.
- **The live tests find the server key the way the extension does.**
- **The live runner needs only a model key.** Put `AI_API_KEY` in the machine
  `.env`. If the key is missing, the runner says so before it starts anything.

### Changed — the default model is openai/gpt-6-luna

The built-in default model, the one `steptix init` writes into a new
project's config, and the template project's model all moved from
`openai/gpt-5.6-luna` to `openai/gpt-6-luna`. An `openai/` model goes
straight to OpenAI, so it needs an OpenAI key in `AI_API_KEY`. A project
that already names a model in its `steptix.config.json` keeps that one.

### Changed — no built-in AI gateway

Steptix no longer has a default gateway URL. Before, `ai.gatewayUrl` defaulted
to a hosted broker, and `aibroker/` models used it without being told to. Now
`aibroker/` models refuse to run until `AI_GATEWAY_URL` is set, as `gateway/`
models already did, and nothing is sent. To keep using a gateway, set its URL
in the project `.env`, or once in the machine `.env`
(`%LOCALAPPDATA%\steptix\.env`, `~/.steptix/.env` elsewhere):

```
AI_GATEWAY_URL=https://llm.corp.example
```

Direct models (`openai/…`, `anthropic/…`, `bedrock/…`) are unaffected. They
never used the gateway URL, and the default model is one of them. A session
whose `.env` stops setting `AI_GATEWAY_URL` now drops it rather than keeping
the last one. The request log names a direct model's provider
(`POST openai (direct)`) rather than a gateway address the request never went
to.

### Changed — runtime upgrades remove older versions, and wait while Steptix runs

Installing a version of the Windows runtime now removes every installed
version older than it, each with its own uninstaller, so its Installed Apps
entry goes too. Before, every version stayed installed, at about 170 MB each,
although only the newest ever ran. Installing an older version again, as a
rollback, leaves newer ones in place.

The installer and uninstaller also refuse to change a runtime folder that
Steptix is running from. Removing a running server's files did not fail: the
server broke later, the next time it loaded one. An interactive install asks
you to stop it (Steptix: Stop Server, or `steptix stop`) and press Retry. A
silent one exits with code 3 and changes nothing. If Windows PowerShell cannot
run the check, the install goes ahead as before but removes no older version.
See [packaging/runtime/README.md](packaging/runtime/README.md#upgrades).

### Fixed — Add check outlines what the pointer already rests on

Turning on Add check while the pointer was resting on an element drew no
outline or label until the pointer moved. Pick mode reaches the page a moment
after it is armed, and the page only drew the outline on a pointer move that
arrived after that. Now the element under the last pointer position is
outlined as soon as pick mode comes on. This was also why the root test *the
pick outline and label are never in the crop of what was picked* sometimes
timed out on CI with `last seen: 0` (#194).

### Fixed — unit tests that failed for no reason, and four things they found

A review of all four unit suites (9,338 tests) cut them to 8,945 and made
them hold under load and in any order (extension 0.5.169).
- **Gone:** duplicates and tests of code nothing calls.
- **Fixed:** the 17 tests the review found could never fail now check what
  they claim, or are gone. Sleeps and elapsed-time checks became injected
  clocks and event gates, and ports are picked by the server.
- **No sharing:** each run gets its own scratch directory, and no state
  carries from one test to the next or comes from the developer's machine.

A weekly CI job now runs the root suite in a shuffled order. CLAUDE.md
states the rules.

Fixed along the way:

- **STX020's catalogue entry no longer offers a "Reopen as Text" button.** It
  named `steptix.reopenAsText`, a command the extension never registered.
  Nothing raises STX020 today, so the button was never shown.
- **A run's "Latest runs" line is written whole.** The test file is written
  beside itself and renamed over, so an editor or another reader never sees
  it half-written. A symlinked test file is still updated at its target, a
  read-only one is still refused, and the file keeps its permissions.
- **Flick's saves of one file land in the order they were made.** Flick
  already wrote a temp file and renamed it. Now each save gets its own temp
  name, a save waits for the one before it to the same file, and on Windows
  the rename is retried while another process briefly holds the file.
- **An HTML report's token counts read the same on every machine.** They now
  use the `en-AU` format the report's date already used.

### Added — `steptix` on PATH from the runtime installer

The Windows runtime installer has a new option, "Add steptix to PATH", ticked
by default. It adds `%LOCALAPPDATA%\steptix\bin` to the user's own `Path`,
which needs no administrator rights, so `steptix` works in any new terminal.
That folder serves every installed version. It runs the newest runtime under
`%LOCALAPPDATA%\steptix\runtimes`, the same one the VS Code extension starts.
Other `Path` entries stay as written, including unexpanded `%VARIABLE%`
entries. A `Path` too long to change safely is left alone, and the installer
says how to add the folder by hand. Uninstalling the last runtime removes the
folder and its `Path` entry. See
[packaging/runtime/README.md](packaging/runtime/README.md#on-path).

A silent install (`/S`) takes the option too. Pass `/NOPATH` to leave `PATH`
alone. Silent installs and uninstalls also no longer wait on a dialog nobody
can see: the 64-bit check and the uninstaller's marker checks used to show
theirs even under `/S`. Now they stop without one: the installer exits with
code 2, and the uninstaller removes nothing. See
[Silent install](packaging/runtime/README.md#silent-install).

### Security — no high or critical `npm audit` findings, dev tooling included

`npm audit` is clean of high and critical findings in all five projects.
Every fix is a patch or minor release inside the existing ranges, except
`vitest` and `@vitest/coverage-v8`, whose floor moves from `^4.1.4` to
`^4.1.11` (GHSA-82fw-gwwq-j7x9).

- **Framework runtime:** `electron` 41.10.7 (three sandbox and cross-origin
  advisories), `undici` 7.30.0 (via `openai` and `@electron/get`), `qs`
  6.16.0 (via `express`), and `hono` 4.13.12, `fast-uri` 3.1.8 and
  `ip-address` 10.7.2 (via `@modelcontextprotocol/sdk`). Also `js-yaml`
  3.15.2 (via `gray-matter`) and `brace-expansion` 5.0.12 (via `glob`).
- **Dev tooling:** `electron-builder`'s `@xmldom/xmldom`, `js-yaml`,
  `brace-expansion` and `node-gyp`'s `undici`; in `steptix-vscode` and
  `flick-vscode`, the `@vscode/vsce`, `mocha` and `@vscode/test-electron`
  trees. Neither extension's bundle changes: their production audit was
  already clean.
- **Still open, moderate:** `file-type` 16 (GHSA-5v7r-6r5c-r473, an infinite
  loop on malformed ASF input), reached through `jimp` 0.22 and
  `@nut-tree-fork/nut-js`, which pins `jimp` exactly. Steptix only hands
  `jimp` PNGs it captured itself, so the ASF parser never sees outside input.
  Clearing it needs `jimp` 1.x and a `nut-js` release that drops 0.22.

### Changed — Steptix runs a test with nothing configured

Running a test used to need two things set up by hand: a `.env` in the
project naming `STEPTIX_SERVER_URL`, and the `steptix.serverAutoStart.command` and
`.cwd` User settings pointing at a server to start. Neither is needed now
(extension 0.5.168).

- **The server address has a machine-level home.** `STEPTIX_SERVER_URL` comes from
  the project's `.env` (and the active `.env.<name>`) as before, then the
  `STEPTIX_SERVER_URL` environment variable, then `STEPTIX_SERVER_URL` in
  `%LOCALAPPDATA%\steptix\.env` (`~/.steptix/.env` elsewhere) — the file that
  already holds the machine key — and finally `http://127.0.0.1:3100`, where
  `steptix serve` listens by default. The run log says which one it used.
- **A project needs no `.env`.** One without a `.env` now runs instead of
  failing with STX001. STX001 remains only for a `steptix.defaultEnvFile` that
  names a missing file, and a project `.env` without `STEPTIX_SERVER_URL` no longer
  fails with STX002.
- **The installed runtime starts itself.** With
  `steptix.serverAutoStart.command` empty, a run that finds no server on a
  localhost `STEPTIX_SERVER_URL` starts the newest runtime under
  `%LOCALAPPDATA%\steptix\runtimes` (`~/.steptix/runtimes` elsewhere) as
  `serve --port <STEPTIX_SERVER_URL's port> --idle-timeout 60`, in the runtime's own
  folder. The new `steptix.serverAutoStart.useInstalledRuntime` User setting
  (on by default) turns this off. A command setting, when set, still wins.
- Start Server, Stop Server, Server Status and the Copilot setup's
  "server is not on this machine" check resolve the server the same way. The
  status-bar item shows in a folder whose own env names a server or that has
  a `steptix.config.json`.
- STX003, STX010 and STX028 name the installed runtime in their fixes. STX028
  for a runtime that would not start names its folder and says it needs
  Node.js.
- **A started server gets 60 seconds to come up, not 20.** The
  `steptix.serverAutoStart.readyTimeoutSeconds` default rises to 60. A first
  start is the slow one, and on a busy machine it could exceed 20 seconds and
  fail with STX028. A server that comes up sooner is used as soon as it
  answers; only one that never does waits out the full 60 seconds.

The runtime installer's end-to-end test now proves this: a fresh profile with
no Steptix settings at all and a project with no `.env` runs a test, and the
server is started from the installed runtime on the port the machine `.env`
names.

### Added — the version names the build: commit, and whether it was modified

Between betas every build reports the same version, so the version alone no
longer says which code is answering. `npm run build` now stamps
`dist/build-info.json` with the commit it was built from and whether the
working tree had uncommitted changes (tracked or untracked), and that is
reported beside the version:

- `steptix --version` and `steptix status`: `1.0.0-beta.1 (02d968b)`, or
  `1.0.0-beta.1 (02d968b, modified)`.
- `GET /health` and the MCP `server_status` tool: new `commit` and `modified`
  fields; `version` is unchanged.
- The Steptix status bar keeps the short version; its tooltip, the "server
  started" message and the run log show the commit.
- The scoreboard's `fw` takes its commit from the stamp, so it names the code
  that ran rather than whatever the checkout had moved on to since start-up.
- `npm pack` and `npm publish` build first (`prepack`), so a package carries
  a stamp of the commit it was packed from, not whatever `dist/` was last
  built. Commit before packing and the stamp names exactly that commit.

Both are `null` (and the version is shown alone) when unknown: built without
git, outside a checkout, or running from `src/` (`npm run dev`), where the
stamp would describe some other build. A server predating the fields omits
them, and every client reads that as unknown.

### Changed — Steptix is beta software: version `1.0.0-beta.1`

The framework claimed `1.0.0`, which under semver promises a stable surface.
It is not one yet, so the version is now `1.0.0-beta.1`. Test-file syntax,
configuration keys, CLI options and the Sessions API can still change between
betas without a deprecation period. `steptix --version`, the server's
`/health`, the MCP server, the Steptix status bar and the scoreboard's `fw`
field all report the new version. Nothing compares versions, so no behaviour
changes.

Later betas count up (`-beta.2`, …), then `-rc.N`, then `1.0.0`. A tools
project that depends on the package needs `"steptix": "^1.0.0-beta.1"`: a
plain `^1.0.0` range does not match a pre-release.

The Steptix extension says so too. The Extensions panel lists it as
"Steptix (Beta)", and `npm run package` in `steptix-vscode/` passes
`--pre-release`, so every `.vsix` is marked as a pre-release build — which is
how the Marketplace publishes a beta. Its version stays `0.5.x`: an odd minor
number is the Marketplace's convention for a pre-release, and the first
release takes the next even one or `1.0.0`. The "Steptix" output channel and
the status bar keep their names.

### Changed — the product is now Steptix

AI UI Automation and its VS Code extension, TestBench, are one product now,
called Steptix. Every name a user types or a file carries changed with it, in
one go and with no fallback to the old names:

| Was | Now |
|---|---|
| package `ai-ui-automation`, CLI `aiui` | package `steptix`, CLI `steptix` |
| `aiui.config.json`, `.aiui/`, `.aiui-codebehind-cache/` | `steptix.config.json`, `.steptix/`, `.steptix-codebehind-cache/` |
| `AIUI_*` environment variables | `STEPTIX_*` |
| `%LOCALAPPDATA%\aiui\` | `%LOCALAPPDATA%\steptix\` |
| MCP server `aiui` | MCP server `steptix` |
| extension `pkent.testbench-native`, "TestBench (Native)" | extension `pkent.steptix-vscode`, "Steptix" |
| settings and commands `testbench-native.*` / `testbench.*` | `steptix.*` |
| error codes `TB001`–`TB032` | `STX001`–`STX032`, same numbers |
| folder `testbench-native/` | `steptix-vscode/` |

The new extension ID is a different extension to VS Code: uninstall the old
one, and move settings across. The Copilot bridge token lives in the old
extension's secret storage, so run "Steptix: Use Copilot for AI" once more.

Entries below this one, and resolved issues, keep the names they were written
with.

### Fixed — an upload step can name an absolute path on Linux and macOS

A leading `/` in an upload path was always read as "relative to the test
file", because that is how a Windows author writes `\attachments\logo.png`.
On Linux and macOS that made a real absolute path such as
`/srv/files/x.png` impossible to upload from, where on Windows a
`C:\files\x.png` always worked. A rooted path is now looked for beside the
test file first, on every platform, so existing tests behave exactly as
before. On Linux and macOS, if nothing is there, the path is used as
written. When neither place has the file, the error names both. The
project fence applies as before.

### Fixed — the unit tests build first, and pass on Linux

`npm test` (root and `steptix-vscode/`) now runs `npm run build` first.
Several suites run the compiled `dist/` on purpose, and a stale one made
them test old code with no warning. On one Linux checkout that accounted
for 67 failures. Two test fixtures hard-coded Windows paths
(`api-server-cdp`, 77 failures; `stats-aggregate`, 1) and now use paths
native to the platform.

### Fixed — a Run on a machine with no key starts the server instead of refusing

On a machine with no `STEPTIX_SERVER_API_KEY` anywhere (not in the project's
`.env`, not in the environment, and no `%LOCALAPPDATA%\steptix\.env`), Steptix
refused every Run with STX003. It asked for the key before the server check.
So the auto-start, whose `steptix serve` is what generates the machine key,
never got to run. Steptix now reads the key once the server is ready: a
configured auto-start brings the server up, the server writes the key, and
the Run goes ahead with it. With a server already running and still no key,
STX003 stands, because Steptix cannot learn that server's key, and its fix
text now says so. Record Steps behaves the same way.
stories/machine-key.md records the case as verification rule (10).

### Fixed — an unreadable machine key file no longer leaves a test stuck "running"

Moving the key lookup after the server check (above) also moved it after the
Run is marked active. So a `%LOCALAPPDATA%\steptix\.env` that exists but
cannot be read (permission denied, a folder by that name, a lock held by
another program) threw past the cleanup that clears that. The file stayed
"running" with no message, Run did nothing, Stop could not clear it, and
only a window reload did. That read now fails the Run with the new
**STX007**, which names the file and the read error.

### Added — an Apache-2.0 licence

Steptix is licensed under the Apache License, Version 2.0, as Playwright is.
`LICENSE` and `NOTICE` sit at the repo root, both extensions carry a copy of
`LICENSE` so it ships inside each `.vsix`, and every `package.json` declares
`"license": "Apache-2.0"`.

The Steptix extension's bundles carry copies of third-party code (today
React, React DOM, scheduler and jsonc-parser, all MIT), and their licences
require the notices to travel with it. `npm run build` now ends by writing
`dist/THIRD-PARTY-NOTICES.txt`, which ships in the `.vsix`. The list is read
from the bundles' source maps, so it is exactly what was bundled. The build
stops on a bundled package with no licence file, on a licence outside MIT,
ISC, BSD, 0BSD and Apache-2.0 (an `OR` with one of those passes), and on any
file in `dist/` no source map accounts for, such as a font or stylesheet
copied from a package; an `OVERRIDES` table in the script settles the rare
package the rules cannot. Vite's modulepreload polyfill is switched off: it
is injected from a virtual module, so no map names it.

### Added — a first-try scoreboard: `aiui stats`

Every run now keeps a short record, on this machine only, of each AI action
and step: the kind of selector the model chose, whether it worked the first
time, the model, the site, and each step's model calls and tokens. The lines go
to `%LOCALAPPDATA%\aiui\stats\actions-YYYY-MM.jsonl` (one file a month, kept six
months), are never sent anywhere, and are masked with the same secret set as
the report. `aiui stats` adds them up: first-try success by selector form,
site, model, rules version or test; `--failures` and `--costly` list the steps
behind the numbers, each with a `file:///…#step-N` link that opens the report
at that step; `--json` gives the same to other tools. Recording costs about
0.65 ms a step and no extra model or page calls. Steps that asked no model are
not counted, a step you stop is not counted as a failure, and test-suite and
compile runs are tagged so they stay out of the default view. `AIUI_STATS=off`
turns it off for the machine, `"stats": { "enabled": false }` for one project.
See [the spec](docs/specs/SPEC-scoreboard.md).

Along the way: every model call now records its token usage on the report's
interaction, including regenerated assertion code and the calls of failed
attempts, which were dropped before; report step cards carry anchors
(`id="step-11"`); and the Electron runner masks section-row and skill-argument
secrets in its report, panel and prompt history, as the CLI and Sessions API
now do.

### Fixed — an action the framework does not have fails the step instead of passing it

A model that answered "Tick the I agree box" with `{"action": "check"}` used to
pass the step green with the box unticked: the parser kept the unknown type
with a warning, and the executor's fallback reported success. The next step
then failed on the wrong line, or the test passed having done nothing. It had
only ever been patched one near-miss at a time (`goBack` → `back`,
`refresh` → `reload`).

Now a reply holding an unknown action type is refused as a whole, before any of
its actions touches the page, so a retry never starts from a half-changed page.
The step's error is one short sentence (`Unknown action type "check" — the
framework has no such action, so nothing was done on the page`), and the
model's reply stays in the report with the ✗ on that action. The retry lists
the actions that act on the page, leaving out the ones that can end a step
having done nothing (`noop`, `prompt` and the like), keeps the selector in its
account of what failed without telling the model to pick another one, and gives
it an honest way out: when no action does what the step asks, it reports the
step unachievable with an `assert` whose `holds` is false, rather than typing
or clicking something the step never asked for. The page loop now honours that
`holds: false`, which rule 24 already described but the parser used to reject,
by failing the step with the model's evidence and no retry. Measured with the
real model: `check` recovered as `click` 5 times out of 5, and a misplaced
`[use ai]` line (which the model turns into an `ai` action) went from passing on
an invented name typed into a field 4 times out of 5 to failing honestly 5 times
out of 5 with the page untouched.

Action names are also matched regardless of case and separators (`Click`,
`SWITCH_PAGE`, `read_table`). The action types the step loop handles itself are
refused as a framework bug if they ever reach the page executor, and its
`switch` is now checked for completeness at compile time, so a new action type
cannot be added unwired.

### Fixed — a `[use ai]` step that needs a secret fails instead of storing `***`

A `[use ai]` step's text reaches the model with secret-named values masked as
`***`, but the model was not told what that meant. "Repeat {{password}} back
and store it in echo" stored the literal `***` and passed, and every later step
used three asterisks. When a step's text had a value masked, the model is now
told `***` is a value hidden from it and to reply with an error if it needs it.
A value that still contains the mask is refused rather than stored, in the
spellings an echo takes too (`* * *`, `\*\*\*`, `＊＊＊`, `*-*-*`). Whether the
model refuses or answers, the error names what was hidden (never its value),
and a variable hidden only by its name is said to be: `{{keyword}}` contains
"key", and renaming it lifts the mask. A step that masked nothing is unchanged,
so an answer that legitimately contains asterisks still passes.

Inside a skill or a looped `### Section`, the step never got that far: a skill
argument or a row value is written into the step's text before the step runs,
so no placeholder was left to mask, and a `password` column reached the model
in clear. The step's own words are now masked with the run's secret set, the
same set the report is masked with. See
[issue 060](issues/resolved/060-use-ai-step-stores-a-masked-secret-and-passes.md).

### Fixed — skill arguments and looped-section rows stay masked in the run's output

The CLI never counted a skill call's arguments or a looped section's row values
as secrets, so a `password` column printed in clear on the console, in the
report and in the run log. The Sessions API did count them, but merged them
with the test's variables into one map, which keeps one value per name. The
second row's `password` evicted the first row's from the mask set, and
`[skill: login password="{{password}}"]`, the usual way to hand a login skill
the test's password, evicted the real password in favour of the placeholder
text, so it printed in clear for the whole run. Both now pool each call's and
each row's values into the secret set instead. The Electron app does the same
for a `[use ai]` step's text; its other output still leaves them out.

### Added — Record Steps: write a test by using the app (TestBench)

Press **Record** in TestBench (or run **Record New Test**), use the application
in the test's own browser, and the numbered steps appear in the file at the
cursor as you work, in the handbook's style — the model drafts them a moment
after each action and the recorded lines are highlighted while it does. Press
**Stop** for the final version; one Ctrl+Z after Stop takes the whole recording
back, and **Cancel** removes it. Each draft call is sent
the page's own description of what you clicked plus a cropped screenshot around
it. An action is a click or a drag, Enter or Tab, or the browser's Back,
Forward or Refresh; typing, selecting and ticking ride with the next action.
Every typed value becomes a `{{parameter}}` with its value under
`## Parameters`; a password never leaves the browser — its step reads
`{{password}}` and its value comes from `.env` — and secret fields are painted
out of every screenshot. **Add check** turns your next click into a
`Verify …` step instead of a click. A ✕ drops a misclick. See
docs/specs/SPEC-record-steps.md.

The recording also has **controls in the browser**: a small bar docked in the
page (bottom-centre by default; drag it to any corner or edge, or minimise it
to a pill — it remembers) with the time and action count, **Pause** (browse
anywhere, nothing is recorded; resume where you left off), **Add check**,
**Add step** (type any step — a `Verify …` or anything else — and it goes in
exactly as written, locked in with everything recorded before it), **Undo**,
**Stop** and **Cancel**, a status line with the last step, and a Steps so far
drawer. Shortcuts: Alt+Shift+P/C/S/Z/M/R. It works on strict-CSP pages, is
painted out of every screenshot the model sees, and its own clicks and keys are
never recorded. A step you **type in the test file** during a recording joins
it the same way: it is kept exactly as you wrote it, the recording numbers
around it, and the next steps go after it. Pause, Resume and Add Step to
Recording are also commands; `testbench-native.recordSteps.browserToolbar`
turns the bar off. See stories/testbench-record-toolbar.md.

You can also **change what has been recorded** while you record, and no step
is ever locked against you. In the bar's Steps so far drawer, click a step to
reword it, press ✕ to delete it, or `+` between two steps to add one there;
in the test file, just edit or delete the line. A reworded step keeps your
wording through every later draft and the model writes no second step for
what it describes; deleting a step the model wrote also drops the recorded
actions behind it, so no redraft brings it back, and Restore (or Ctrl+Z in the
file) puts both back. See stories/testbench-record-edit-steps.md. Server:
rebuild and restart; TestBench 0.5.159.

### Added — `drag` and `reload` steps

A step can now drag one element onto another and reload the page:
`Drag the Invoice 1043 card onto the Paid column` and `Reload the page` run like
any other step. The model has two new actions for them — `drag` (the element
dragged and the element it is dropped on, both by selector; it drives HTML5
drag-and-drop and pointer-event sortables alike) and `reload` (the browser's
reload button, waiting for the page as a navigation does). Both compile to
code-behind (`dragTo`, `page.reload()`), and a report row for a drag says which
element went onto which. Before this, a drag had no action at all, and a
reload — deferred when back and forward were added — could only be written as a
navigation to the same address, which is not the same thing. Added because
Record Steps records both (docs/specs/SPEC-record-steps.md §4), and a recorded
step has to be able to run.

### Fixed — the selector rules no longer steer the model into selectors that match nothing

Rule 3 of the step prompt recommended `tag:text-is("label")` for short labels
and `[role="button"][name="..."]` as "accessible role + name". The first
matches nothing when the label sits in a child element, which is how component
libraries write buttons (`<a role="button"><span>Join</span></a>`). The second
is plain CSS, looks for an HTML `name` attribute, and matches nothing on most
buttons. On 17 runs against a real site, all 19 failed actions used one of the
two. Each one waited out a 10-second timeout before a retry, and a dropdown
option whose text sat three elements deep never passed at all.

The rule now recommends Playwright's `role=button[name="..."]` form, which
matches the name a screen reader announces however deeply the text is
wrapped. It says which elements have a role (an `<a>` without `href` or a
clickable `<div>` has none), that `aria-labelledby` or `aria-label` replaces
the text as the name, to copy the name from the DOM snapshot rather than the
screenshot, and to scope with ` >> `. When a name matches nothing because it
holds something the snapshot cannot show (an icon glyph, a CSS-drawn arrow or
asterisk), the model falls back to `:has-text`. `:text-is` stays for elements
item 3 does not cover whose text sits directly inside.

The rest of the framework now takes that form everywhere a model-written
selector goes. `expand`, `find`'s scope, the readTable structure question and
the `count` and `attribute` waits used to run the selector through
`document.querySelector`, which throws on `role=` and ` >> `; they resolve it
through Playwright now, and the two waits honour `frame` as well. A `role=`
condition on a wait with no `waitType` is recognised as a selector instead of
waiting out its timeout as text. And an iframe written into the selector with
` >> ` (`#pay-frame >> role=button[name="Pay now"]`) is moved into `frame`
correctly; it used to leave the selector as `>> role=…`, which Playwright
rejects. See
[issue 062](issues/062-selector-rules-steer-the-model-into-selectors-that-match-nothing.md).

### Added — files that loop and decide now compile, conditions included

`aiui compile` refused any file with a `While`, `Repeat … until` or `For each`,
and Run & Compile refused whenever the steps it would compile touched one. Both
now compile it: each line of a loop body gets one code-behind entry, generated
from the first pass that ran it and replayed on every pass, with anything that
changes per pass (a `For each` item) read through `step.getVar`.

The conditions compile too. An `If`, `Else if`, `While` or `Repeat … until`
line whose condition looks at the page gets an entry with a `condition`
function that answers true or false, so a compiled test makes no model call to
decide — before, every such line asked the model on every visit, and a project
with `ai.allowInRuns: false` could not run one at all. A condition is decided
from its values first, then by its entry, then by the model; a chain is
decided in code only when every member can be. An entry that throws paints ⚠
and the model decides for the rest of the run; a compiled loop that reaches
its cap asks the model once whether it should really carry on. `aiui compile`'s
replay also checks the compiled conditions against the recorded run, visit by
visit, and warns — naming the step that captured the list — when a loop ran a
different number of passes than it did on the recording (a warning, because
the list may really have changed between the two runs). `Otherwise` and `For
each` have nothing to compile. The Electron app
runs no code-behind and is unchanged.

Also fixed on the way:

- Run & Compile now names the steps a decision skipped — an untaken branch, a
  loop that ran no passes — as not attempted, instead of saying nothing
  (issue 053).
- `POST /codebehind/compile` on a file with a chain failed its recording run,
  and on a file with a loop ran the tail twice; both now compile.
- TestBench no longer paints a refused compile as "✓ Nothing to compile", and
  keeps a condition's code mark on its line after the section it ran finishes.
- `step.getVar('order.id')` inside a skill body reads the `For each` item's
  field (it answered `undefined`).

TestBench 0.5.150. Server: rebuild and restart.

### Removed — the step cache; code-behind is now the one way a step replays

The step cache is gone. With `cache.enabled` on in `aiui.config.json`, or
`## Config: cache: on` in a test, a passing step's AI actions — its CSS
selectors — and the JavaScript generated for its assertions were saved under
`<project>/.cache/<env>/<test>/` and replayed on the next run without a model
call, painted ⚡ in the report and in TestBench. What it replayed was a recorded
transcript nobody reviewed, and several of its known bugs replayed the wrong
action without saying so. Code-behind does the same job with code you can
read: `aiui compile` writes a `.steps.ts` beside the test, and a compiled step
runs as code, marked `</>`. It is now the only replay mechanism.

In a project that used the cache, delete the `cache` block from
`aiui.config.json` — a leftover one is ignored, with a warning when the config
is loaded. Delete any `## Config: cache:` lines from your tests; `cache` is now
an unrecognised key, which is ignored. And delete the project's `.cache/`
directory, which nothing reads any more. The "TestBench: Clear Cache for This
Test" command and the ⚡ status are gone with it.

What changes for a run: every step without a code-behind entry calls the model
on every run, and that includes the code for its assertions, which was cached
too. A test that relied on cache hits will now take longer and cost more per
run until you compile it. A table read whose structure the model had to name
(`readTable`'s structure question) is still asked at most once per structure
per run, and later reads in the same run reuse the answer, but the answer is no
longer kept between runs, and code-behind does not compile a table read yet.
`aiui compile` always records from a live AI run now; before, a step it recorded
could be a replay from the cache.

### Added — a step can fail in the author's words, and fail without stopping the run

A step failed when the model or the code-behind could not do what the line said,
the message on it was whatever the framework produced, and every failure took
the run down. So there was no way to say *if this value is wrong, fail, and put
my sentence in the report*, no way to make a red `Verify` say what the author
meant rather than what the model compared, and a step that may legitimately
fail — a banner that is sometimes there, an informational check — had to be
rewritten as a conditional or it ended the run.

Three forms now. A step ending `then fail the test with error "…"` is the third
verb of the `return` / `stop` grammar: the model judges the condition against
the live page and, when it holds, the step fails with that message and the run
stops. A step ending `otherwise fail the test with message "…"` is an ordinary
step whose final failure is renamed. A step ending `otherwise continue` — or
`otherwise continue with warning "…"` — is an ordinary step whose failure the
run survives. A line that is nothing but `Fail the test with error "…"` fails
the run with no model call at all, which is what makes it the natural tail of an
`Otherwise` at the end of a decision.

```markdown
6. Verify the page title contains "Dashboard" otherwise fail the test with message "Sign in did not reach the dashboard"
7. Verify the footer shows the build number otherwise continue with warning "Build number missing"
9. If {{a}} is "peanuts" then fail the test with error "The variable value was peanuts. Expected apples"
```

A deliberate failure is not retried: the author asked for it, and a retry would
hand the model *this failed, try something else*, which is the one nudge that
could turn it into a false pass. The AI failure diagnosis is skipped for the
same reason — the cause is already written. The message is interpolated like any
other step text — in a `fail` condition's `with error "…"` and in an `otherwise`
tail's message alike — and masked on its way out, so a `{{password}}` inside one
cannot leak through the report, the wire or the log. A tolerated failure keeps
`status: failed` — it did not do what it said — paints amber rather than red,
and is counted apart: *7 passed, 1 tolerated*. The run's status excludes it, so
a run whose only failures were tolerated passes, and neither the pass count nor
the fail count absorbs it. Inside a `While`, a `Repeat`, a `For each` or a
looped section the loop keeps looping, because the pass did not end.

The model never sees an `otherwise` tail. It is handed the body alone —
otherwise a model told "otherwise continue" reasons that the step is optional
and does nothing, and one told "otherwise fail with message" judges the check
itself — while the report's instruction line, the console line and the run log
all keep the line as written. A `fail` condition is different: the model reads
that whole line, because judging the condition is the job.

Code-behind gains `step.fail(message)`, which throws what a failed
`step.expect` throws, so the existing rule applies unchanged — a real failure,
never healed under AI. A conditional `fail` compiles into an entry that reads
its condition and calls `step.fail` with the authored message, and a step with
an `otherwise fail … with message` tail compiles with that message as its
`step.expect` message, so a replay fails in the author's words for no tokens:

```ts
{
  source: 'If {{a}} is "peanuts" then fail the test with error "The variable value was peanuts. Expected apples"',
  async run({ step }) {
    if (step.getVar('a') === 'peanuts') step.fail('The variable value was peanuts. Expected apples');
  },
}
```

On the wire, `step:fail` gains `deliberate`, `tolerated` and `warning`, all
optional: a client that does not know them paints the ✗ it always did, which is
the safe direction for all three. `results[]` rows carry `tolerated` — and
`warning` beside it — with `status` staying `"failed"`, the shape a user-stopped
step already had. A warning you wrote leads every surface that shows the
failure: the first line of the TestBench hover, the run log's `⚠ step 7 failed —
continuing: Build number missing (the footer had no build number)`, the Electron
panel's amber line, and an MCP agent's row and summary. What actually went wrong
is never dropped — it keeps its place underneath.

A tail is read on prose steps only, and each line that does not take one says so
in its own way. A `[tool:]` or `[skill:]` step carrying a tail is refused by
name at parse time — both have a grammar of their own the tail is not threaded
through, and a tail parsed and then ignored is worse than a refusal — and a
`Set` is refused by the `Set` parser, as a malformed `Set` whose message names
what is wrong with the line. A `### Section` call is the one to watch: a section
is matched by the exact text of the calling line, so `Sign in otherwise continue`
no longer calls `### Sign in` at all — it becomes an ordinary prose step with a
tail on it. Write the tail on a step inside the section instead — which is also
why a tool call has no wrapper to hide behind, and why its refusal points at a
step after the call instead. A line that asks for two endings at once, `If x then
return otherwise continue`, is refused by name rather than resolved.

Two smaller things a client gets right that it did not have to think about
before. Stepping (F10 / F11) pauses after a tolerated step, as it does after a
pass — both are outcomes the run continues past, and only a stopping failure
skips the pause. And a *compiled* deliberate failure is reported in the author's
words rather than as broken code: `step.fail()` throws what a failed
`step.expect` throws, so it arrives flagged as coming from the code-behind, and
every surface used to frame the author's own sentence as an entry defect.

### Added — a step can leave the flow it is in

A test ran top to bottom and the only way out early was to fail. There was no
way to say "if we are already signed in, skip the rest of this section", so
authors wrote a conditional on every line that might not apply, or wrote a
tool.

A step ending `then return` — or `then stop`, `stop here`, `stop running the
remaining steps` — now ends the flow it is in, as a pass: the rest of a
`### Section` body, the rest of a skill body, or the rest of the test when the
step is in the main flow. The condition is judged against the live page the way
an `If …` step is. Both verbs also take a tail — `here`, `running the steps`,
`running the rest of the steps`, `running the remaining steps`, `running the
below steps`, `running the following steps` — and a step whose *whole text* is
one of those, with no `If`/`When` in front of it, is unconditional and costs no
model call at all. `Return` is one of those; so is `Stop running the remaining
steps`.

The steps a return leaves behind are reported `skipped` with a reason —
*Not run: step 7 returned from "Sign in" — If the page title contains
"Dashboard" then return* — rather than passed, and the report header counts
them separately, so a run that returned reads as a pass with N skipped rather
than as a green run that did the work. The number is the expanded step index,
which is what the report rows and the run log count by; the text after the dash
is the returning step as authored, clipped to 80 characters, which is what you
can find in the editor. It is not read as a timeout either: the runner's
step-count inference has been replaced with an explicit flag set where the
timeout actually fires.

The MCP one-liner says it too — `PASSED — 3 passed, 4 skipped (a step returned
early) of 7` instead of `3/7 steps passed`, which read as four failures on a
green run. A step the server declined to run unattended (`[input:]`,
`[interactive]`) is also skipped, and is counted and worded apart —
`2 skipped (need a human)` — because the two want opposite reactions.

The HTML report's new Skipped tile counts **every** skipped row, which includes
one that predates this feature: the unmatched branches of a conditional group
have always been recorded `skipped`, and were simply never counted. So a test
with `If …` groups in it now shows a Skipped tile where it showed none. Nothing
about those runs changed; the header stopped leaving them out.

Only a line that opens `If`/`When`, or a line that is nothing but the tail, is
flow control. `Click the details link then return` stays an ordinary step —
after an action, "then return" reads as *navigate back* — and a typo in the
verb stays prose. The grammar errs towards missing a return, because a missed
one fails loudly downstream while a spurious one would pass a run that did no
work. A hook may not return, and the line is refused in `## Hooks` at parse and
in `execution.defaultHooks` at config load.

Code-behind can return too. `step.exit()` is new on the step API, the code form
of `return` / `stop`: it ends the entry wherever it is called from — a nested
helper, the middle of an `if` — and the step passes and the flow it is in ends,
exactly as the AI step's return does. A conditional flow-control step therefore
compiles like any other, into an entry that reads the condition off the page and
calls `step.exit()` when it holds, so a replay returns for no tokens:

```ts
{
  source: 'If the page title contains "Dashboard" then return',
  async run({ page, step }) {
    if ((await page.title()).includes('Dashboard')) step.exit();
  },
}
```

The unconditional form is not compiled at all — it already runs without a model,
so an entry could only make it slower, the same exemption `Set` has.

`step.exit()` from an entry whose step does **not** say it returns fails that
step, and does not heal it under AI: the entry is not broken, and the rule it
broke is one no re-planning can satisfy. The markdown is what a reader of the
test sees, so it has to say what the code does. The fix is one line of markdown,
which is what the failure says.

### Added — "Capture the current page URL" can now be said

No element carries the page's address as an attribute, so a step asking for the
current URL had no expression in the action vocabulary at all. The model reached
for `@url` regardless — the only shape available to it — `getAttribute('url')`
returned null, and the read stored the empty string. Nothing failed at the
capture; the run fell over later, on a step navigating to nothing, wearing the
breakpoint machinery's name in its error message.

`attribute: "url"` is now real: the address of the element's own document, so a
read inside a frame reports that frame. A page that genuinely carries a `url`
attribute still wins, following the same attribute-first precedent as `href` and
`src`, so nothing that was readable before has become unreadable.

### Fixed — one stale compile proposal answered the next compile's question

TestBench holds a single pending code-behind proposal for the whole window,
cleared only by Apply or Discard. A compile that did neither left its proposal
standing, and the next compile's "is there a proposal yet?" — the context key
that gates Apply, and the live tests' waits — was answered by the previous run's
files before the new run had produced any. Six live tests failed as one cascade.

A compile now parks any pending proposal before it starts, and puts it back if
it produces none of its own, so a compile that fails no longer costs the author
the proposal they were still deciding about.


### Fixed — a compiled post-condition that cannot go red

A post-condition that always passes is the same as having none, only harder to
notice. On a capture step the instruction names no expectation — "Count the
rows [as: n]" says nothing about what n should be — so the model reached for
the only value to hand and compared it to itself:
`step.expect((await rows.count()) === rowCount)`, which re-reads what it has
already stored and passes just as happily on an empty page.

The generation rule now says a post-condition has to be able to fail, and what
to assert when the step states no expectation: that the thing you read from was
really there and really populated, rather than that a number equals itself. The
same step now waits for the first row and asserts the count is non-zero.

### Added — Upload steps now work end to end

The `upload` action has been in the parser, the executor and the step cache for
a while, but nothing ever told the model it existed, so a step naming a file was
guessed at as a `type` or a `click`. The prompt now carries an upload rule, and
a path written in a step — `\attachments\logo.png`, backslashes or forward
slashes — is resolved against the folder the test file is in, so a test moved
along with its `attachments/` folder keeps working. Paths are fenced to the
project root, and the file has to be readable by the server process, which is
where the bytes are actually read.

The uploader most real sites use is a styled button with its
`<input type="file">` at `display:none`, and both ways of driving it now work:
targeting the input directly (Playwright sets files on a hidden input quite
happily), or clicking the button and answering the file chooser it opens. The
DOM snapshot keeps a hidden file input's `id`, `name`, `type`, `accept` and
`multiple`, so the model can name it in the first place, and `filePaths` sends
several files in one action.

A missing file now fails the step immediately, before any selector is evaluated,
with a message naming the absolute path that was tried and the folder it was
resolved from. It costs no AI retries — nothing the model does can make a file
appear — and it neither invalidates a cached plan nor throws away a compiled
code-behind entry, since the plan was fine and only the file was missing.
Compiled entries resolve their paths through `step.filePath(...)` rather than
freezing an absolute one. All of it is tested against the Documents page added
to the SecureBank fixture app earlier.

### Fixed — a compiled post-condition now waits for the state it asserts

Compiling the upload acceptance test left three steps needing AI, and the
reason was not uploads at all. The post-condition the model wrote read the
status message once and compared it — and the page that message lands in is a
single element that keeps the PREVIOUS step's text until the new one arrives.
Compiled code gets there a millisecond after the click, with the request still
in flight, so it read the old message and the assertion failed. A bare
`waitFor()` did not save it: its default state is `visible`, which that element
already was. Under AI it never showed, because the runner settles the page after
each action and the next model turn costs seconds of think time, so the text has
always arrived by the time the AI looks. Only compiled code is fast enough to
lose the race.

The post-condition rule now says to wait for the new state and then assert, and
names the waiting forms a code-behind entry actually has — a text-filtered
locator, or `page.waitForFunction` — since with no imports, Playwright's
`expect(locator).toHaveText(...)` is not among them. A static check backs it up
on the one re-ask the other backstops share, catching a one-shot read fed into
`step.expect` with nothing waiting in front of it. Nothing here is
upload-specific: any step shaped "click something, then assert on text the
server updates" had the same race, and the same generated file had it a second
time on a table filled by a later fetch.

The upload acceptance test now compiles all 14 of its steps as code and replays
them with no model calls at all.

### Fixed — a failed step no longer claims retries it never spent

The failure a step reports was built from `execution.retries` rather than from
what actually happened, so it always read "Failed to execute step after 2
attempts" even when only one was made. That was harmless while every failure
burned every retry; it stopped being harmless now that an upload naming a
missing file deliberately ends after the first attempt. The count now comes
from the attempts made, the `retried` flag is only set when a retry really
happened, and the console line drops "after retry" when there wasn't one.

### Added — Live coverage for verify steps, including two that must go red

Verification had almost no live coverage. Two steps existed —
`cache-replay.md`'s "Verify the page URL is exactly about:blank" and
`sections-live.md`'s DOM-free "Confirm the browser is showing a page" — and
neither suite asserted anything about the verification itself: one asserts the
⚡ cache glyph, the other asserts section expansion. Nothing read a real value
off a real page, and nothing proved a verify could fail.

`testbench-native/tests/integration/live/verify-assertions.test.cjs` now drives
three fixtures against the portfolio page in `fixtures/test-app`:

- **`verify-assertions.md`** — one step per common verification shape, all
  expected green: text equality, exact currency, negation, threshold, sign,
  substring/row lookup, count, cross-element sum, ordering, field value,
  disabled and enabled control, absence, per-row status badge, empty state,
  and an async value read after the action that changes it.
- **`verify-near-miss.md`** — expects `$148,320.51` against a rendered
  `$148,320.50` and **must fail**.
- **`verify-false-negation.md`** — asserts the Cash & Savings card is NOT
  `$24,582.90` when it is exactly that, and **must fail**.

The two red fixtures are the load-bearing half. The model both writes the
assertion code and grades the result, so a file of passing verifies cannot
distinguish "verification works" from "verification is a no-op that returns
true". Both are near misses rather than absurd values on purpose: one cent is
only caught by an assertion that actually compares the numbers, and the false
negation is only caught by one that evaluates the "NOT" rather than dropping
it — which is what the passing `NOT $60.00` step in the first fixture pairs
with to pin the direction.

Neither red case relies on the retry loop behaving: a failed assertion throws
`StepFailureError`, so with the default `execution.retries: 1` each must-fail
step is attempted twice before settling. Both attempts fail because the page
value genuinely differs. Two existing behaviours keep that retry from becoming
a "try until green" loop, and this suite is what would notice if either
regressed — `evaluateAssertion` regenerates assertion code only when the code
*throws*, never on a structured `pass: false`; and assertion failures never
reach `collectedFailures`, so the retry prompt carries no hint about what the
assertion expected or what it got. (Superseded: since #27, SPEC-web-survey-fixes.md
§2.25, the retry is told both; since #97 the retry runs the same check again,
with only its code written anew. Of the ways a retry could pass a check that
should fail, this suite would catch an easier question, which could turn a
must-fail step green, but not a retry acting on the page: the values its
checks read are static, so no action changes them. `typing.test.cjs` is the
live suite that would notice that, and `verify-letter-case.test.cjs` a retry
changing the text a check expects.)

`fixtures/test-app/assertions.html` grew the targets those shapes needed and
previously had nowhere to read: a Transfer panel (a field holding `50.20`, a
disabled Transfer button, an enabled Cancel beside it, and deliberately no
error node, so "verify no error is shown" has something real to be right
about), a Scheduled Payments table that finally renders the `.badge.pending`
and `.badge.closed` styles the stylesheet had always defined but never used, a
Closed Accounts table with a header and an explicit empty state, and a
settlement figure that resolves 2s after Refresh. Existing expectations are
untouched — 10 holdings, 5 alerts, 50 transaction rows, and the holdings sum
still matching `$52,150.00`.

### Added — SecureBank fixture: a Documents page for file-upload steps

`fixtures/test-app` gains `/documents`, the page the upcoming file-upload
step support ([stories/file-upload-steps.md](stories/file-upload-steps.md))
will be tested against: three upload controls (a plain `<input type="file">`,
a styled "Choose file" button whose input is hidden, and a multi-file field),
an "Uploaded documents" table fed by a real multipart `POST /api/documents`,
and server-side rejection of disallowed extensions (400) and files over 1 MB
(413). `GET`/`DELETE /api/documents` list and clear the in-memory store so
concurrent runs can isolate themselves. Sample files live beside the tests
that use them (`fixtures/tests/attachments/`,
`templates/init/tests/attachments/`), and
`templates/init/tests/securebank-upload.md` is the markdown test part 2 of the
story has to make pass — today the model is never told the `upload` action
exists, so it is expected to fail.

### Fixed — TestBench: a failed code-behind step now says what failed, where you're looking

When a code-behind step failed in TestBench, the error was one line in the
scrolling Output log — and in the worst case (the entry threw, the step fell
through to AI, and the AI attempt failed too) the code-behind crash was
dropped before it ever reached the client. Now the failure text is pinned to
the step line everywhere the marks are:

- **Editor hovers** — hovering a ✗ shows the step's error (labelled
  "code-behind failed" when it came from the entry); hovering a ⚠ now leads
  with the actual crash and the `.steps.ts` file instead of only the static
  Repair hint. Hovers survive window reloads with the rest of the run state.
- **TestBench panel** — the error renders inline under the failed step's row
  in the Steps list (red for ✗, yellow for ⚠), so no log-scrolling. The ⚠
  log line is now warning-coloured, and a failed heal logs both errors.
- **Failed heals keep their story** — a step whose entry threw and whose AI
  retry also failed now carries `codeBehindStale` on the `step:fail` wire
  event, in the report (the ⚠ block renders alongside the failure), in the
  last-run sidecar (so `--only-stale` / Repair see the broken entry), in
  Test Explorer failure messages, and in the MCP run summary. `step:fail`
  also carries `fromCodeBehind` so a failed `step.expect` / strict replay is
  distinguishable from an AI failure.
- **"Stale" no longer implies "recovered".** `codeBehindStale` used to reach
  only passing steps, so several surfaces read it as "healed". Now that a
  failed step can carry it, anything meaning *healed* asks `isHealedStep`
  (flag **and** `status === 'passed'`): the run-complete `healed` summary,
  the report's ⚠ badge — a failed step reads "⚠ code-behind failed" rather
  than claiming it "ran under AI" next to its own ✗ Step Failed block — and
  the report's "Stale" stat, which counts a failed step as AI, not stale.
- One phrasing for the whole failure vocabulary: `describeStepFailure` in
  runner-core (mirrored for the webview bundle and pinned by a copy-parity
  test) replaces five hand-written variants that had already drifted apart —
  the same event rendered "(code-behind) X" on one surface and "Code-behind
  failed: X" on another.
- Pinned failure text is clipped at capture, so the per-line detail held in
  `.testbench/run-state.json` and re-posted on every snapshot stays bounded
  no matter how long a Playwright call log runs.
- **Test Explorer anchors an in-skill failure at the skill file.** A run that
  descends into a `[skill: ...]` reports its body steps with lines in the
  skill's file, but every failure was anchored on the test file's URI — so
  clicking the failure jumped to that line number in the test, which could be
  prose, an unrelated step, or past the end of a shorter file. The streamed
  output names the file too (`✗ step on line 7 of login.md failed — …`),
  since Test Explorer shows no gutter to disambiguate a bare line number.
  `FrameInfo.uri`'s doc comment claimed "file:// URI form"; it has always
  been a plain absolute filesystem path, and now says so.

### Added — TestBench: parameter completion inside a skill call

With the cursor in the argument position of a skill call — `1. [skill
login │` — the dropdown now lists that skill's declared parameters, read
from its own `## Parameters` section, each with the bullet's text as
documentation. Accepting `username` inserts `username="│"` with the
caret between the quotes (Tab jumps past them), parameters the call
already passes drop out of the list — on either side of the cursor — and
the skill's outputs ride along as `out.<name>` items. Inside the quotes
the existing `{{` and `${` completions take over, so
`username="{{username}}"` composes out of three completions without
hand-typing a name. Value positions (inside quotes, arrays, after `=`)
stay quiet.

### Added — TestBench: skill-name completion inside `[skill …`

Typing `[skill ` (or `[skill: `) in a step now completes the skill
*names* right there — every skill under the project's `skills/`
directory, subfolder skills path-qualified (`auth/login`) — replacing
exactly what you've typed, so `1. Log in [skill: au` accepts to
`1. Log in [skill: auth/login`. The list keeps completing across `/`
for subfolder names, stays quiet inside bracketed prose (`[skillful]`)
and after a closed call, and the existing whole-call snippets offered
after a step number now replace the typed token — accepting at
`1. [sk` no longer pastes a second bracket.

### Changed — the colon in `[skill: ...]` / `[tool: ...]` is now optional

`[skill login]` is the same call as `[skill: login]`, and `[tool seed_cart
items=2]` the same as `[tool: seed_cart items=2]` — every arg form, output
alias, path-qualified name, and prose label works identically under both
spellings. This applies to `[skill:` and `[tool:` only; `[input:`,
`[output:]` and `[interactive]` still require their colon.

Bracketed prose is left alone: the keyword must be followed by the colon
or whitespace (so `[skills]` and `[skillful]` are prose), a markdown link
such as `[skill guide](./guide.md)` is never an invocation, and a
colon-less token that doesn't parse is treated as prose rather than
erroring — `Verify the [skill level: expert] badge` is a sentence, and
failing it would have failed the whole file. The explicit `[skill: ...]`
spelling keeps the strict reading: a malformed one is still a parse error
pointing at the problem.

Everything that keys off the token moved with it. The MCP errand/prose
scan and code-behind's never-generate rule now call the parser instead of
matching a look-alike regex, so they cannot disagree with the runner about
what a call is; TestBench's F12 targets, tool-line detection and
root-frame step filter share one matcher.

### Added — TestBench: Renumber Steps

Right-click the line-number gutter in a test file and pick **TestBench:
Renumber Steps** to fix the ordinals after inserting a step in the middle.
With step lines selected, only those are renumbered, each continuing from the
step above it; with nothing selected, the whole file goes sequential — the
main flow 1..N, every `### Section` body restarting at 1. Only the leading
digits change, so the instruction text, its spacing, and any code-behind
binding are byte-identical afterwards. What counts as a step is runner-core's
classifier, so numbered items that never run — those under a `####` heading,
inside a ``` fence, or outside the `## Steps` span — are left alone rather
than being claimed as steps; fenced example lines don't shift real steps'
numbers either. A selection that ends at column 0 of a line (the shape
gutter drags, Shift+Down and Ctrl+L produce) doesn't renumber that trailing
line — only what you visibly selected changes.

### Added — per-test viewport

A test file can now declare the page size it runs at:

```markdown
## Config
- viewport: mobile
```

`mobile` (390×844), `tablet` (768×1024), `desktop` (1440×900), or an explicit
`<width>x<height>` such as `390x844`. The size applies to that test only —
other tests on the same server keep the default — and it is exact in both
headed and headless modes, unlike `browser.viewport`, which headed runs
ignore. Aimed at sites that branch on CSS breakpoints; it is not device
emulation (no touch, mobile user agent, or devicePixelRatio change).

TestBench restarts the browser session automatically when the value changes
between runs, so an edited size takes effect on the next Run. Combining
`viewport:` with `cdp:` is refused — a viewport cannot be imposed on an
attached browser. A whole project can be pinned with `browser.fixedViewport`
in `aiui.config.json`; a test's own key overrides it. See
stories/per-test-viewport.md.

### Added — inline sections

A `### Name` heading inside `## Steps` now defines a named block of steps,
invoked by writing the bare name as a whole step:

```markdown
## Steps
1. Login
2. Buy something

### Login
1. Go to the login page
2. Type "{{username}}"
3. Click Sign in
```

A section is a macro, not a function: it shares the scope of whatever defines
it, declares no parameters or outputs, and expands inline at parse time — the
runner sees a flat step list, exactly as it does for skills. Sections may
invoke other sections and skills; skill files may define and invoke their own.
Reports badge section-expanded steps with a `section:` chip, alongside the
skill chip rather than instead of it.

Matching is on the raw text as authored, case-insensitively: `1. **Login**`
does *not* invoke `### Login`, and neither does `Login.`. Names that are
reserved H2 keywords, begin with `[`, contain `{{`, are empty, or duplicate an
earlier name are refused at parse time. A section that is never invoked
produces a warning — the tripwire for a call site left behind by a rename.

Sections work everywhere a test runs:

- **CLI** (`aiui run`) — expands and reports them, badging section-expanded
  steps with a `section:` chip alongside the skill chip.
- **Server** — expands sectioned files sent by TestBench over HTTP, with
  section frames, breakpoints on body lines, and re-run anchoring.
- **TestBench (Native)** — full debug parity: gutter status on body lines,
  breakpoints inside a body, step-into a section, a call stack that names it,
  and re-run-with-variables. Plus authoring affordances: go-to-definition and
  document links between a call and its `### Name` heading, section-name
  completion after a step number, and diagnostics for duplicates, dead
  sections, and near-miss typos ("Did you mean section X?").
- **TestBench (Monaco)**, the legacy variant, has no sections support and
  **refuses** to run a sectioned file (error `TB026`) rather than mis-run it —
  use TestBench (Native) or the CLI.

Documented in [SPEC.md](docs/specs/SPEC.md#inline-sections) and the README; a runnable
example ships in new projects at `tests/sections-demo.md` (`aiui init`).

### Changed — `[no-hooks]` on a skill invocation now covers the whole body

`parseTestFile` padded the `skipHooks` array to the expanded step count
instead of remapping it through expansion origins, so `[no-hooks] [skill:
multi_step]` applied to roughly the first expanded step and left the rest
hook-wrapped. It now covers every step the invocation expands to — the
behaviour the hooks story always described. Sections made this the common case
rather than an edge one.

### Changed — expansion now runs for files that define sections

`parseTestFile` expanded only when `skillsDir` was set. It now also expands
when the file defines sections, so a project with no skills directory still
resolves bare-name calls. Consequence for direct `parseTestFile` consumers: in
a **sectioned** file parsed without `skillsDir`, a `[skill: ...]` step that
previously shipped to the AI as raw text now raises a clear error naming the
missing configuration. Sectionless files without `skillsDir` are unchanged,
and the CLI always passes its `./skills` default.

### Fixed — skill frame ids and internal variable namespaces could collide

`expandSkills` minted duplicate instance ids whenever a **nested** skill call
was followed by a **sibling** call at the same level (e.g. a test invoking
`[skill: outer]`, whose body invokes `[skill: inner]`, then invoking
`[skill: sibling]`). The recursion passes nested levels a spread copy of its
context, and the `seq` counter was a bare `number` — copied by value — so
increments inside a nested body never reached the parent, and the next sibling
re-minted an id the nested frame already held.

Two things went wrong as a result:

- **Frames were overwritten.** The nested skill's frame was replaced in the
  shared map by the sibling's, so its steps reported an unrelated skill —
  wrong `sourceSkill` chip in reports, wrong rows in TestBench's call stack,
  and colliding per-step cache keys (`frameScopedStepKey`).
- **Skill isolation broke.** The same id drives the `__skill<N>_` prefix used
  to namespace a skill's internal variables, so two unrelated instances shared
  one namespace and a `[store as:]` in one clobbered the other's value in
  session scope.

The counter is now boxed so every recursion level shares it, matching how the
`frames` map was already shared. Regression coverage in
`tests/skill-expander-frame-id-uniqueness.test.ts`.

Instance numbering changes for tests that nest skills, so `__skill<N>_` names
differ from before. These are internal, per-run names that never appear in
test files or reports — but a snapshot asserting on the literal text will need
updating.

### Breaking — config is now JSON-only (`aiui.config.json`)

`aiui.config.json` is now the **only** config format the framework reads. All
TypeScript/JavaScript config support — `aiui.config.ts`, `aiui.config.js`,
`aiui.config.mjs`, the legacy `ai-ui-auto.config.*` names — and the
`defineConfig` helper have been **removed**. Both consumers (the CLI/server
loader and TestBench-native) now read the same file via `JSON.parse`.

A project that still ships only an `aiui.config.ts` is treated as
**unconfigured**: the CLI silently falls back to defaults and TestBench reports
"no config found" (no skills/tools, F12 warns). There is no shim or
auto-migration.

**Migration — one step.** Rename your config to `aiui.config.json` and reshape
the exported object to a plain JSON object: drop the `import { defineConfig }`
line and the `export default defineConfig(...)` wrapper, quote every key,
replace numeric separators (`1_000_000` → `1000000`), and remove any
`process.env.*` references — secrets such as `AI_API_KEY` belong in `.env` and
are injected at load time, never in the committed config.

While reshaping, **nest `skillsDir` / `toolsDir` under `tests`** — the
canonical location is `tests.skillsDir` / `tests.toolsDir`. Older configs (and
some older docs) placed these at the top level or under a `tools` key; those
are no longer recognized.

| Before (`aiui.config.ts`)                                  | After (`aiui.config.json`)                                  |
| ---------------------------------------------------------- | ----------------------------------------------------------- |
| `import { defineConfig } from 'ai-ui-automation';`         | _(removed)_                                                 |
| `export default defineConfig({ ... });`                    | `{ ... }`                                                   |
| `skillsDir: './skills'` / top-level or under `tools`       | `"tests": { "skillsDir": "./skills" }`                      |
| `toolsDir: './tools/src'` / `tools.dir`                    | `"tests": { "toolsDir": "./tools/src" }`                    |
| `maxInputTokens: 1_000_000`                                | `"maxInputTokens": 1000000`                                 |
| `apiKey: process.env.AI_API_KEY`                           | _(removed — set `AI_API_KEY` in `.env`)_                    |

Example:

```json
{
  "ai": { "gatewayUrl": "https://aiapi.example.com", "model": "gpt-5.4-mini" },
  "browser": { "headed": true },
  "tests": {
    "dir": "./tests",
    "contextDir": "./context",
    "skillsDir": "./skills",
    "toolsDir": "./tools/src"
  },
  "reports": { "outputDir": "./reports" }
}
```

Two behavior notes:

- **Deep merge of nested objects.** Config now merges over the defaults with a
  recursive deep merge, so a partial nested object inherits its sibling
  defaults — `"browser": { "viewport": { "width": 800 } }` now keeps the
  default `height` instead of dropping it. Arrays still replace wholesale.
- **Editor autocomplete + validation.** The TestBench VS Code extension ships
  the JSON schema and binds it to `aiui.config.json`, so editing the file in
  VS Code gives autocomplete, enum-checking, and hover docs with no setup.
  Outside the extension, add an optional top-level `"$schema"` key pointing at
  `./node_modules/ai-ui-automation/schema/aiui.config.schema.json`. The loader
  strips `"$schema"` before merging, so it never affects the resolved config.
  Malformed JSON is now a hard error (fails loudly with the file path); a
  *missing* file still falls back to defaults silently.

### Breaking — `BrowserConfig` shape

The seven DOM-snapshot noise-reduction toggles have been grouped under a new
`browser.domNoiseReduction` sub-object instead of living flat on
`BrowserConfig`. This consolidates a related family of flags and leaves room
for further reductions to land alongside them.

**Migration.** If your project's `defineConfig({ browser: { ... } })` was
setting any of the flags below, move them inside a `domNoiseReduction: { ... }`
block:

| Before                                          | After                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| `browser.collapseRepetitiveDom`                 | `browser.domNoiseReduction.collapseRepetitiveDom`                  |
| `browser.compactSvg`                            | `browser.domNoiseReduction.compactSvg`                             |
| `browser.hideHiddenInputs`                      | `browser.domNoiseReduction.hideHiddenInputs`                       |
| `browser.hideDisplayNoneElements`               | `browser.domNoiseReduction.hideDisplayNoneElements`                |
| `browser.hideAriaHiddenElements`                | `browser.domNoiseReduction.hideAriaHiddenElements`                 |
| `browser.useDomAttributeAllowlist`              | `browser.domNoiseReduction.useDomAttributeAllowlist`               |
| `browser.dropUnstableIds`                       | `browser.domNoiseReduction.dropUnstableIds`                        |

`browser.maxIframeDepth`, `browser.domSnapshotCharLimit`, and
`browser.captureScreenshotsPerAction` stay flat — they're hard caps / capture
controls rather than noise filters.

The programmatic `CaptureDomOptions` shape passed to `captureDomSnapshot()`
is unchanged: it still accepts the flags flat. Only the user-facing
`BrowserConfig` shape changed.

TypeScript will flag any missed migration as a type error on the old field
names.

### Added

- `browser.domNoiseReduction.useDomAttributeAllowlist` (default `true`):
  emit only a curated set of DOM attributes (`id`, `data-testid`, `name`,
  `type`, `role`, `aria-*`, `alt`, `label`, `placeholder`, `href`, `src`,
  `value`, `checked`, `selected`, `disabled`, `readonly`, `for`, `action`,
  `method`, `title`) — drops framework noise like `data-react-*`,
  `data-emotion`, `data-v-*`, long Tailwind/Bootstrap class strings, verbose
  inline `style`. Significant token reduction on framework-heavy pages.
- `browser.domNoiseReduction.dropUnstableIds` (default `false`, opt-in):
  strip `id` attributes matching React 18 useId, Radix UI, Headless UI, MUI,
  and React server-streaming patterns so the AI can't propose a selector
  that won't survive the next render. Element is still emitted; only the
  unstable `id` attribute is removed.
- `browser.captureScreenshotsPerAction` (default `false`): gate screenshot
  capture across the per-turn / post-action / polling-loop / end-of-step
  sites. On-failure and diagnose captures are unaffected. Per-site precise
  gating: pre-turn and polling-loop sites OR-couple with `ai.sendScreenshots`
  since the AI consumes those frames; the post-action site gates only on
  this flag (it's report-only).
- `browser.maxIframeDepth` (default `5`): previously hard-coded to `3`.
- `browser.domSnapshotCharLimit` (default `300_000`): previously hard-coded
  to `100_000`.
- `browser.domNoiseReduction.hideHiddenInputs` (default `true`): drop
  `<input type="hidden">` elements.
- `browser.domNoiseReduction.hideDisplayNoneElements` (default `true`): drop
  elements (and subtrees) whose computed `display` is `none`. Uses
  `getComputedStyle` so class-based hiding is caught, not just inline style.
- `browser.domNoiseReduction.hideAriaHiddenElements` (default `true`): drop
  elements (and subtrees) marked `aria-hidden="true"`.
- Hidden elements are emitted as a tag-only placeholder
  (`<div><!-- hidden: display:none --></div>`) so DOM structure (and
  `nth-of-type` / `nth-child` positions) remains intact for selector
  generation.
- HTML report renders a placeholder for missing per-action screenshots
  naming `browser.captureScreenshotsPerAction` so users know which flag
  controls it.
- `expandDomSubtree` now walks all `aria-*` and all `data-*` attributes (in
  addition to the curated list) for full fidelity in the targeted view.
- New test-app fixture page `/dom-noise` (`fixtures/test-app/dom-noise.html`)
  exercising every DOM-cleaner flag in one place: hidden-input,
  `display:none`, `aria-hidden`, framework attribute noise, the five
  unstable-id patterns alongside stable IDs, a 60-row table for collapse,
  and a decorative SVG for compaction.

### Changed

- The curated DOM-attribute list is now a single shared
  `ALLOWED_DOM_ATTRIBUTES` constant in `src/browser/dom-cleaner.ts` reused
  by both `captureDomSnapshot` and `expandDomSubtree` so the two paths
  can't drift.
- `expandDomSubtree`'s curated list now includes `alt` and `label` in
  addition to the existing primitives.
- `ai.sendScreenshots` default flipped to `false` in `DEFAULT_CONFIG` to
  match the lower-cost default profile.

### Fixed

- Hard timeouts on page/frame `evaluate` so a stuck-JS page can't hang the
  whole runner during DOM capture.
