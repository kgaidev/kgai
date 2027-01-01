# Changelog

All notable changes to the kgai plugin are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions match the
git tags (`vX.Y.Z`) and `.claude-plugin/plugin.json`.

## [Unreleased]

### Removed
- **VS Code extension discontinued.** The kgai extension for VS Code (`editors/vscode`,
  published as `kgaidev.kgai`) is no longer developed and is withdrawn from the VS Code
  Marketplace and Open VSX, which also takes it out of Cursor and Windsurf. Its source,
  its build-and-publish workflow and its documentation leave the repository. The plugin
  and `kg` are unaffected: the extension only read the store, so nothing it did has to
  be migrated, and an installed copy keeps working until it is uninstalled. The
  `kgread` reader and `internal/view` stay in the source tree.

## [1.8.8] - 2026-12-31

### Security
- **Bump minimatch in the VS Code extension's build tools.** minimatch 11.0.25
  (GHSA-p9q2-3w37-w9wr, slow pattern compilation) in
  `editors/vscode/package-lock.json`, pinned by an override; brace-expansion 5.1.6 comes
  with it. minimatch is a build and test tool only, pulled in by the packaging and test
  tools; it ships neither in the extension nor in `kg`, so nothing changes for users.

## [1.8.7] - 2026-12-24

### Security
- **Drop domutils from the VS Code extension's build tools.** domutils 3.2.2
  (GHSA-qx47-vpjg-465w) came into `editors/vscode/package-lock.json` through the Open VSX
  publishing tool. `ovsx` 1.5.0 no longer depends on cheerio, so domutils, cheerio,
  css-select and css-what leave the lockfile and the css-what override of 1.8.6 goes
  with them. These are build tools only; they ship neither in the extension nor in
  `kg`, so nothing changes for users.

### Changed
- **VS Code extension 0.2.2.** The bundled reader (`kgread`) is built with Go 1.26.12
  instead of 1.25.13. Nothing in how the extension looks or behaves changed.

## [1.8.6] - 2026-12-13

### Security
- **Bump css-what in the VS Code extension.** css-what 8.1.0 (GHSA-4x64-245j-54h4) in
  `editors/vscode/package-lock.json`, forced by an override because no fixed 6.x
  exists. It is a build tool only, pulled in by the publishing tools; it ships neither
  in the extension nor in `kg`, so nothing changes for users.

## [1.8.5] - 2026-12-11

### Security
- **Build with Go 1.26.12 (net/http security fixes).** `kg` is now built with Go
  1.26.12, which fixes GO-2026-7049, GO-2026-7051 and GO-2026-7052 in `net/http`.
  govulncheck reported all three as reachable from `kg` through the HTTP client on the
  sync paths (S3 and kgai cloud).

## [1.8.4] - 2026-12-01

### Fixed
- **The installer no longer writes its PATH block twice on Ubuntu 26.04.** When several
  sessions started together, each could add the same two lines to the shell profile.
  The lock that prevents this relied on `mkdir` letting exactly one of several racing
  callers succeed; the `mkdir` of uutils coreutils 0.10.0, the default on Ubuntu 26.04,
  lets more than one through. The lock is now taken by creating a file exclusively from
  the shell itself, which depends on no external tool. A duplicate block already in a
  profile is harmless and can be deleted by hand.

### Security
- **Bump minimatch, cross-spawn, glob and diff in the VS Code extension.** minimatch
  11.0.10 (GHSA-cf2h-pxjq-68xw), cross-spawn 7.1.2 (GHSA-ghv9-86vm-4v8m), glob 14.0.7
  (GHSA-3g3m-2fjr-6pw4, GHSA-qxr8-q827-836c) and diff 9.0.0 (GHSA-73rr-hh4g-fpgx) in
  `editors/vscode/package-lock.json`, with mocha 12 and vsce 4 to allow them. All are
  build and test tools only; none ships in the extension or in `kg`, so nothing changes
  for users.

## [1.8.3] - 2026-11-13

### Security
- **Go 1.26.11.** `kg` is now built with Go 1.26.11, which fixes GO-2026-6859 in
  `net/http`: an HTTP/1 server crash caused by a header race in `MaxBytesReader`.
  govulncheck reports it as reachable from `kg` through the HTTP client on the sync
  paths (S3 and kgai cloud). Nothing changes for macOS: Go 1.26 still runs on macOS 12.

## [1.8.2] - 2026-10-30

### Security
- **Bump @azure/msal-node and undici in the VS Code extension.** @azure/msal-node
  7.1.4 (via @azure/identity 4.14.1) and undici 7.30.1 in
  `editors/vscode/package-lock.json`, plus qs, fast-uri and serialize-javascript.
  All are build tools only (vsce, which packages and publishes the extension); none
  ships in the extension or in `kg`, so nothing changes for users.

## [1.8.1] - 2026-10-23

### Security
- **Bump markdown-it and follow-redirects in the VS Code extension.** markdown-it
  14.3.3 (GHSA-gfr2-rv44-r23c) and follow-redirects 1.16.1 in
  `editors/vscode/package-lock.json`. Both are build tools only (vsce and ovsx, which
  package and publish the extension); neither ships in the extension or in `kg`, so
  nothing changes for users.

## [1.8.0] - 2026-10-22

### Added
- **`bench/sde-bench/`: kgai on SDE-bench.** The coding-agent benchmark of the Agent
  Memory Benchmark: 61 bug fixes whose obvious fix fails a hidden test that encodes an
  earlier team decision. With kgai, Claude Code (Sonnet 5) fixed 47, 48 and 51 of 61 on
  the first try over three runs; the harness authors' published runs without memory fix
  21-25. Method, scripts and the raw results are in the directory.

### Changed
- **`kg context` answers are about half the tokens on a busy graph.** The answer is
  read by the agent on every task, so it now carries content, not bookkeeping: one
  line of JSON instead of indented JSON (also `kg search`), links grouped per direction
  and kind (`"out:PART_OF": ["Billing"]`), the day a decision was recorded instead of
  a full timestamp, and no ranking score or always-true `is_head`. Links are capped at
  10 per element, links to other elements of the same answer first; a capped item
  says how many it left out (`links_omitted`) and gives the command for all of them
  (`links_more`). On real stores the answer shrank by 15-44%.
- **`kg context --element "kind:name"`** returns one element with every link.

### Fixed
- **`kg context` carries the whole rationale of a head decision** (up to 1,000
  characters). The rationale is where the rule lives ("retry 5xx plus exactly 429 and
  408, at most 4 attempts"); the old 160-character cut dropped those details from
  73-98% of decisions on real stores. `kg search` keeps its short list line.
- **`kg context --about` keeps every element a long task names.** Words no element or
  decision ever used no longer dilute a real hit below the relevance threshold.
- A cut rationale no longer splits a multi-byte character (invalid UTF-8 in JSON).
- **A store without its graph projection is built from its log on first use.** A
  copied or freshly cloned store, or one whose `graph.kuzu` was deleted, opened an
  empty projection: reads answered "nothing recorded" and the next write projected only
  itself. `kg rebuild` was the only way back.

## [1.7.6] - 2026-10-21

### Security
- **Go 1.26.10.** `kg` is now built with Go 1.26.10, which fixes GO-2026-6809 in
  `crypto/x509`: certificate verification now distrusts compromised intermediate
  certificates. `kg` reaches it through TLS on the sync paths (S3 and kgai cloud).
  Nothing changes for macOS: Go 1.26 still runs on macOS 12.

## [1.7.5] - 2026-10-18

### Security
- **Go 1.26.9.** `kg` is now built with Go 1.26.9, which fixes nine standard-library
  vulnerabilities in code `kg` actually reaches (`net/http` including HTTP/2,
  `crypto/tls`, `mime/multipart`; GO-2026-6603 to GO-2026-6617). They sit on the sync
  paths (S3 and kgai cloud). Go 1.25 is out of support, so no 1.25 fix exists. Nothing
  changes for macOS: Go 1.26 still runs on macOS 12.

## [1.7.4] - 2026-10-05

### Fixed
- **`kg` starts on macOS 12 and 13 again.** The v1.7.3 darwin binaries were built on a
  macOS 14 runner and inherited its minimum version, so they refused to start on older
  macOS. The darwin builds now target macOS 12 (Go's own floor), and CI checks the
  minimum macOS of every darwin binary, so this cannot regress unnoticed. CI also moves
  off the macos-14 runners, which GitHub retires on 2 November 2026.

### Added
- **kgai-mod 0.1.0 (experimental, opt-in):** a second plugin in the marketplace for
  Claude Code builds with function hooks (Claude Code Mods). It runs the end-of-turn
  capture check on the side. The check is a tool-less fork of the session that proposes
  a `kg ingest` payload or `NONE`, so the turn no longer ends with a visible "nothing to
  record" line. A recorded decision shows as a short status line, and `capture: confirm`
  asks with **Record** / **Skip** above the prompt instead. The mod also draws kgai's
  own tool calls (`kg search`, `kg ingest`, the kgai skills) as one dim line each, such
  as `kgai: recorded "…"`, instead of the command and its JSON; the `compact` option
  turns that off. While the mod is active, it takes the kgai `Stop` hook's capture
  instruction out of the hook result, and team sync still runs. It requires the `kgai`
  plugin. The `kgai` plugin and its hooks are unchanged, and `tests/hooks-contract.sh`
  now checks that the mod still recognizes the nudge text.
- **Help for quieter chat output:** a README FAQ entry and a note in the
  knowledge-graph skill answer "how do I hide kgai's output above and below the reply"
  by pointing to kgai-mod. The note is text only and changes no behavior.

## [1.7.3] - 2026-09-25

### Changed
- **The end-of-turn capture nudge no longer shows up as an error in Claude Code.**
  Claude Code labels a Stop hook `decision: block` as a red "Stop hook error", so the
  nudge looked like kgai crashing. On Claude Code it is now sent as
  `hookSpecificOutput.additionalContext`, which continues the turn exactly the same
  way and is shown as "Stop hook feedback". Codex (whose Stop schema rejects that
  key) and Gemini keep `decision: block`.

## [1.7.2] - 2026-09-18

### Fixed
- **The Stop hook parses on stock macOS again.** bash 3.2 (`/bin/bash` on every Mac)
  scans a here-doc nested in `$(...)` for quotes, so a single apostrophe in a comment
  of the embedded Python made `hooks/auto-capture-stop.sh` a syntax error — on 1.7.1
  the hook died on every turn for every macOS user and the end-of-turn capture nudge
  never fired. The comment is reworded (and the program must stay apostrophe-free —
  a note in the file says why), and a new `tests/hooks-parse.sh` runs `bash -n` over
  every shipped bash script in the macOS CI leg and the bash 3.2 container job, the
  one place this class of failure is visible. The suite also fails loudly if its
  globs ever stop matching any scripts, so the guard cannot silently evaporate.
  Thanks to @vitslavicek for the report, the fix, and the test (#1).

## [1.7.1] - 2026-09-14

### Fixed
- **Codex CLI now actually fires the lifecycle hooks.** 1.7.0 shipped a root
  Agent-Plugins `plugin.json` alongside `.claude-plugin/`; Codex 0.154 responds to
  that by loading **no** hooks at all for the plugin — so on Codex the skill worked
  but auto-capture never ran. Confirmed against a real Codex session: a
  `.claude-plugin`-only package fires correctly. The root manifest and `hosts/codex/`
  are gone; Codex installs this repository directly, exactly like Claude Code, from
  one shared `hooks/hooks.json`. A test fails if a root `plugin.json` reappears.
- **The end-of-turn nudge reaches Codex edits.** Codex's tools are named
  `apply_patch` (edit) and `exec` (shell); the `PostToolUse` matcher named neither,
  so it never fired. The unified matcher names every host's tools and the engine's
  turn classifier knows `exec`.

## [1.7.0] - 2026-09-14

### Added
- **kgai now runs on Codex CLI and Gemini CLI, not only Claude Code.** The engine
  was always just a CLI that prints JSON; what was Claude-specific was the wiring
  around it — how the skill is discovered, what the slash commands look like, and
  which lifecycle events fire in what shape. That wiring now exists for three hosts.
  The hook scripts and installer are one source of truth shared verbatim;
  `hosts/<host>/` carries only each host's manifest and event names, and
  `scripts/build-host-pkg.sh` assembles a self-contained package per host
  (`codex plugin marketplace add …`, `gemini extensions install …`). See
  `hosts/README.md`.
- **Auto-capture observes the turn as it happens, through the engine.** Whether a
  turn edited code and whether the model already recorded a decision used to be
  read out of Claude Code's transcript JSONL at end of turn — unportable, since
  Codex writes an unrelated rollout format and Gemini's end-of-turn event carries
  no transcript at all. A new engine command pair, `kg turn mark` (per tool call)
  and `kg turn take` (at end of turn), records this in a small per-session file the
  end-of-turn hook reads back. It also catches edits made through the shell
  (`sed -i`, a heredoc, `git apply`), which the transcript parser never saw.
  Claude's transcript parse remains as a fallback. Logic and tests live in
  `internal/turn`.

### Fixed
- **Hooks no longer depend on the launching shell's environment.** Codex does not
  pass its hooks the parent environment, so `HOME` — which `KGAI_HOME` defaults
  through — could be unset: the hook then failed to locate the engine and silently
  recorded nothing, and `install.sh` would stand down so the engine never installed
  at all. Hooks and the installer now derive `HOME` from the passwd database when it
  is unset, and fall back to the `kg` launcher on `PATH`.
- **The "nothing to report" hook reply is `{}`, not `{"suppressOutput": true}`.**
  Claude and Gemini honor `suppressOutput`; Codex rejects the key and marks the hook
  failed. An empty object is accepted everywhere.

## [1.6.0] - 2026-09-03

### Added
- **The engine now guards element identity against silent forks.** Writing an
  existing name under a contradicting kind (`service:Chat` next to `feature:Chat`)
  used to quietly mint a twin element whose decisions `kg context`/`history`/`as-of`
  could never reach; `kg ingest` now refuses it and names both the existing element
  and the escape hatch — `"new_element": true` on the `upsert_element` mutation, the
  explicit way to found a same-named facet (`concept:LakeFS` vs `service:LakeFS`).
  A bare name binds to the element already carrying it (kind `concept` only when the
  name is brand new) and is refused as ambiguous when several elements carry it.
  Everything is write-time input validation: the event format, stored ids and replay
  are untouched.
- **`kg history` makes same-named elements visible and merges declared aliases.**
  A resolved element lists same-named elements of other kinds in `same_name` (with
  their decision counts); a bare ambiguous name returns `candidates` to pick from
  instead of guessing; elements joined by an `ALIAS_OF` link — the repair for one
  thing founded twice — share one merged timeline, each decision tagged `on` with
  the element it landed on. `kg resolve` reports `same_name` too, and warns when an
  ingest of that ref would be refused.
- **A VS Code extension — the project's decisions in the editor's sidebar**
  (`editors/vscode`; it installs into VS Code and the editors built on it, Cursor and
  Windsurf among them). Decisions newest first with type-ahead search and exact filters
  (state, recorded by, credited to, element kind, element name, install, dates, regular
  expressions), elements grouped by kind with their properties, links and the same
  history `kg history` gives, contested elements with the competing decisions side by
  side, people — how much of their work still stands, whom they replaced, activity by
  month — an overview with charts, and the live graph on a canvas (elements coloured by
  kind and sized by their decisions, links as arrows, the decisions as a layer; a click
  opens the node); a detail panel with Back for every jump, a status
  bar item, and a Help page defining every word (head / superseded / note, recorded by,
  credited to, install, sequence). It finds the store exactly as `kg` does, reports a
  pending `.kgairc` without approving it, and follows the log as `kg`, a sync or a rebuild
  change it. Read-only by construction and self-contained: it ships **`kgread`**, a small
  pure-Go reader (`src/cmd/kgread`) that replays the log in memory and answers over
  stdio — it never opens `graph.kuzu`, never takes the lock, never syncs, and builds for
  every platform an editor runs on, Windows included, so nothing else is installed.
  Not published to a marketplace yet: the `vscode extension` workflow packages one
  VSIX per platform as a build artifact.
- **`examples/acme-shop` — a demo project.** A fictional shop's checkout and billing as
  three people shaped it between February and August 2026: 61 decisions, vendors
  replaced, a cart moved between stores, two dead ends recorded, one conflict resolved
  and one still open — a store the engine accepts (`kg rebuild` applies all 61) and the
  editor extension shows. Generated from `src/internal/view/viewtest/demo.go`, which a
  test keeps valid (hashes, hash chains, the story's shape); the screenshots in the
  extension's README are of it.
- **`internal/view` — the store as a read model.** Every list, detail and tally a
  viewer shows, as plain data in the reader's words, so any front end renders the same
  answers; `internal/replay` — the log's projection with no database behind it — now
  also carries the reads (heads, conflicts, history, statistics, people).

### Changed
- **The bulk rebuild's in-memory projection is now `internal/replay`,** shared with the
  readers — one implementation of the projection semantics (MERGE / ON CREATE, authority
  per Targets, the sorted props blob, canonical order) instead of two. `internal/engine`
  tests it against a real Kuzu projection.
- **Store resolution can be anchored at a directory** (`ResolveRootIn`, `LoadLayersIn`),
  and the advisory lock moved behind build tags (flock on Unix, `LockFileEx` on Windows),
  so `internal/store` compiles on Windows for the reader. `kg` itself is still
  Linux/macOS: it needs the Kuzu library.

## [1.5.2] - 2026-08-16

### Security
- **Go 1.25.13 — five reachable standard-library vulnerabilities closed.** The daily
  govulncheck run flagged `net/url` (quadratic `resolvePath`), `crypto/tls` (unbounded
  post-handshake messages), `encoding/xml` and `encoding/asn1` (no recursion depth limit)
  and `net/http` (Punycode label handling), all present in the go1.25.12 toolchain the
  engine was built with. Every call path govulncheck reported ran through the remote
  layer — `s3Store.Get`, and the cloud broker's `Get`/`Put` — so what could reach the
  vulnerable code was data returned by whatever S3 endpoint or broker a store is pointed
  at; a store that never syncs never calls them. Nothing else changed: no dependency
  moved, no behavior differs, and the fix is the `go` directive in `src/go.mod`, which CI
  single-sources through `go-version-file`. govulncheck is clean on the built toolchain.

## [1.5.1] - 2026-08-07

### Added
- **`kg trust --dismiss` — dismiss a committed `.kgairc` you don't want, and stop being
  prompted.** A repo cloned with a committed config prompts for approval every session
  until you decide. If you do not want its store and rules, dismissing records that
  decision: the config still takes effect on nothing (the project keeps its own local
  store), but the reminder stops. It is bound to the file's fingerprint exactly as approval
  is, so a later change asks again, dismissing one repo's config quiets every other repo
  asking for the same thing, and `kg trust --revoke` re-arms the prompt. `kg config` still
  reports the dismissal (so "why isn't the repo's config in effect" has an answer), and
  `kg trust --list` reports approved and dismissed configurations separately (a dismissed
  one is never counted as approved); the always-on session status line stays silent. The
  agent offers it only when you say you do not want the config — never on its own
  initiative, the same rule as approval.

### Changed
- **A pending `.kgairc` no longer gets a local store created underneath it.** The
  SessionStart installer used to run `kg init` regardless, so a repo whose committed
  config points at a team store got a local `<repo>/.kgai/store` built at the first
  session — a stray the moment you approved the team store instead. Store creation is now
  deferred while the approval is pending: it is made by the approval (the team store) or
  lazily by the first recorded decision if you work without approving (or after
  `kg trust --dismiss`, which keeps the local store). Read commands still create nothing.
- **The installer surfaces a pending approval in its own status line, every session.** The
  reminder no longer depends solely on the agent reading the SessionStart prompt hook: the
  installer itself says a `.kgairc` is awaiting approval on this machine (on both the fast
  path and a fresh install), so a user who does not know they have anything to approve is
  told plainly rather than left with a repo whose store and rules never take effect. Paired
  with the deferral above so the quieter store behaviour can never become a silent no-op.
  It covers any `.kgairc` you have not approved here, including one you wrote yourself, so
  it no longer describes the file as having arrived with the repo. Enrolling a repo in a
  shared store therefore takes a `kg trust` on the author's machine as well — the step the
  README recipe was missing, and now shows.
- **Approving a config that moved the store says where the earlier decisions went.** If you
  recorded decisions while a `.kgairc` was pending (they went to the local store) and then
  `kg trust` switches to the team store it asks for, the approval now reports the previous
  store and how to carry its log over — the same note `kg config set store` already gives
  for the same move, so the earlier decisions are not silently left unread.
- **Session start reads the engine's config once.** The pending-approval work needed it in
  three places (store check, status note, sync warning); they share one read, so surfacing
  the approval costs a session nothing extra. A repo with an approval waiting is now
  cheaper to start than before, because the store it does not need is no longer built.

### Tests
- Go: `kg trust --dismiss` across the store package — a dismissed config is not trusted and
  not pending, approving one promotes it, a stray dismiss never downgrades an approval, an
  edit or `--revoke` re-arms the prompt; `DecidedConfigs` keeps approved and dismissed
  apart; approving a config that relocates the store meets the stranded-log condition.
  Installer suite: a pending `.kgairc` defers `kg init` and is surfaced in the status line,
  while a normal repo still initialises; a dismissed one does neither — no prompt, and the
  local store the user kept by dismissing is created as for any ordinary repo.
  The suite now drives the installer against the answers the real engine actually returns,
  so those cases exercise the reading the installer does rather than a simplified
  stand-in.
- Reverting any fix above turns exactly one case red. Two smaller guarantees still have no
  test that would notice if they broke: that approving clears an earlier dismissal, and
  that a stray `--dismiss` cannot downgrade an approval. Both hold. Green on bash 5.2 and
  bash 3.2.

## [1.5.0] - 2026-08-07

### Added
- **Three-layer configuration, with a custom capture prompt as one of its keys.**
  Settings resolve session (`<store>/kg.config.json`) → project (`<repo>/.kgairc`,
  committed) → global (`~/.kgai/config.json`), most specific wins, same shape in every
  file. The new `prompt` key holds capture rules — what counts as a decision in this
  repo, how elements are named — and a SessionStart hook hands them to the agent in
  front of the knowledge-graph skill, so a repo's conventions arrive with a clone
  instead of living in someone's head. Every key overrides rather than merges, so
  `kg config` always names the single layer a value came from. Identity and the cloud
  token deliberately do not layer. New `kg config` (get/set/unset, `--session` /
  `--project` / `--global`, values from stdin or `--from-file`) and `kg prompt`;
  `kg remote` is now a narrower view of the same resolution and reports every layer.
- **A committed `.kgairc` is approved before it takes effect (`kg trust`).** It is the
  one config layer nobody on the machine wrote — it arrives with `git clone`, from
  whoever made that repository — and two of its keys used to act on that authority
  alone. Reproduced before this landed: a committed `store` path overwrote a *different*
  repository's `.gitignore` and scattered the log through its working tree, and with a
  committed `remote` the SessionStart hooks pushed the developer's decisions (and, with
  the store pointed at `$HOME`, their `.ssh` and `.env`) to a remote the repo's author
  chose, then pulled that author's fabricated "team decisions" back into the log where
  `kg search` returns them as genuine history. Now: the file decides nothing until
  `kg trust`, the approval is bound to what the file asks for so a later commit that
  changes it asks again,
  `kg trust --show` prints what it asks for, and a pending file is reported by
  `kg config`, `kg prompt` and the session hook rather than silently ignored. Approving
  happens in the session — Claude shows the store path and the rules and waits for an
  answer (`/kgai:kg-trust`), and never approves on its own initiative — so nobody has to
  leave the conversation for a terminal. Approvals are stored per machine in
  `~/.kgai/trusted.json`, never in the repo, where one person's approval would travel to
  everyone who clones it. What is approved is the SETTINGS the file asks for, not its
  bytes — reformatting asks nothing new, a changed rule asks again, and one approval
  covers every repo asking for the same thing, so a company standard is accepted once per
  machine (inherited approvals are announced once). The whole model is documented in
  [docs/CONFIGURATION.md](docs/CONFIGURATION.md).
- **`remote` and `cloud_url` cannot be set in a committed file at all.** Syncing belongs
  to the store, not to one repository — several repos can share one store, and one log
  cannot push to two places depending on which repo the session started in — and
  `cloud_url` is the address the install-local cloud token authenticates against. Both
  are refused on write and ignored on read, and `kg config` lists them under
  `ignored_keys` so the reason is visible.
- **A `store` value that would damage something is refused, not obeyed.** An unset
  `${VAR}` used to expand to `""`, resolve to the repository root, and let store init
  overwrite that repo's own `.gitignore`/`.gitattributes`. Now an unresolved variable is
  an error naming the variable; the repository root, the home directory, and any
  directory already holding someone else's files are refused; symlinks are resolved
  before the checks so a link cannot point them at one directory while writes land in
  another; and the store's scaffold refuses to overwrite a `.gitignore` it did not write.
- **A broken store setting stops the command instead of quietly moving the graph.**
  A corrupt or conflicted `.kgairc` (a routine state for a committed file) used to be
  swallowed, and decisions were recorded into a freshly minted per-project store that
  nobody reads. `kg config` still answers — it is the command you run to find out what is
  wrong — and reports `store_error`.
- **Capture rules reach the model inside a delimiter the file cannot forge.** The fence
  around injected rules was a fixed string, so rules text containing that string put the
  rest of itself outside the data block, next to the instructions. The delimiter now
  carries a per-session random tag, the boundary is restated after the data, and the
  8,000-byte cap is enforced where the cost is actually paid — on read, since a
  hand-written `.kgairc` never goes through `kg config set` (a 40 KB value was being
  injected verbatim into every session).
- **Several repositories can share one knowledge graph, without per-repo setup.** The
  store location became a layered key too: committing `store` in a repo's `.kgairc`
  enrolls it in a shared decision log, and every clone follows without per-developer
  setup — previously only `KGAI_STORE`, which each developer had to export in every
  shell, could do this. Repos that are not enrolled keep their own log, so a side
  project never lands in the company graph; the global layer can still redirect every
  repo on a machine, which suits a managed dev box and little else. Values take `~`,
  `${VARS}` and repo-relative paths (anchored to the repository root), so one committed
  value resolves on every machine. `store` is refused in the session layer, which lives
  inside the store it would point at.
  `kg config` reports the resolved `store_root` alongside the layer that decided it, and
  the session-start installer now asks the engine whether a store exists instead of
  guessing the per-project path. Worktrees keep sharing one graph AND one configuration:
  the `.kgairc` that governs is the main worktree's, so a branch editing it cannot
  repoint its worktree at another store. See [docs/SHARED-STORE.md](docs/SHARED-STORE.md).
- **`kg help` explains the model, not just the verbs** — what elements, decisions,
  supersession and conflicts are, the read-before/record-after flow, what belongs in the
  log and what does not, where files live, and the JSON output contract. An agent that
  runs `kg help` without the skill loaded now gets enough to use the tool correctly.
- **127 tests for the installer, run on Linux and macOS — and on bash 3.2.**
  `bash tests/run.sh`, and in CI on every push. Three suites, none of which touches the
  network, the real `$HOME` or the real `/etc`:
  - `tests/install-flow.sh` (31) — the whole script, run the way the SessionStart hook
    runs it, installing from a fake release served over `file://`: a fresh install lands
    the engine, the lib, the launcher and the PATH line and then `kg version` answers in a
    new terminal; a checksum mismatch, a corrupted asset, an unreachable release and an
    engine that will not execute are each refused and reported rather than announced as
    ready; a plugin bump reinstalls; `curl | bash` works with no plugin root at all; the
    macOS, Linux-arm and Windows/Git-Bash paths are exercised with a shadowed `uname`.
  - `tests/install-path.sh` (68) — what counts as a profile mention, which file the line
    goes into per shell and platform, telling our own leftovers (including a relative or
    dangling symlink into `~/.kgai`) from a stranger's `kg`, that a stamped verdict does
    not outlive the coverage that earned it, and end to end that a real shell resolves `kg`.
  - `tests/install-rc-safety.sh` (28) — the profile is a file the user's shell executes:
    that existing bytes are never modified, that the block is removable, that permissions
    and symlinks into a dotfiles repo survive, that 16 hostile directory names stay inert,
    and that concurrent sessions — even against a stale lock — write exactly one block.

  A dedicated CI job runs all three under **bash 3.2**, the shell macOS ships, because its
  `${var//…}` and here-doc behaviour differ from bash 5 in ways that had already broken the
  quoting code and a whole suite silently. Every bug fixed below has a case that fails
  without the fix — verified by reverting each fix in isolation and watching its test go
  red. The engine's own `go test ./...` now runs in CI too, on every push rather than only
  at a tag.

### Changed
- **A flag written after a positional argument is now refused.** `kg remote
  s3://bucket/kg --global` and `kg config set remote --project s3://x/y` used to be
  accepted, silently storing the flag as the value or writing the wrong layer while
  reporting success. Flags go first: `kg remote --global <url>`. This changes the
  contract of `kg remote`, which has been in every release.
- **`remote_source` and `kg remote` report layer names.** `kg status` now answers
  `session | global | disabled` where it used to answer `local | global | disabled`, and
  `kg remote`'s output carries `session`/`project`/`global` instead of a single `local`
  key. Both are part of the stable JSON agents and scripts read, so the rename is called
  out here rather than buried in the layering work that caused it.

### Fixed
- **`kg` reaches your own terminal on the machines where v1.4.0 gave up.** v1.4.0 wrote
  the launcher and the PATH line, then decided whether they were needed from evidence
  that could not answer the question — and got it wrong in four independent ways, each of
  them silently, behind a status line that said `engine ready`:
  - It asked **the hook process's own PATH**. That is Claude Code's environment, not your
    Terminal's — and it already carries `~/.local/bin`, because that is where the Claude
    Code CLI installs itself. The installer concluded there was nothing to do; a fresh
    Terminal, which builds its PATH from the login files, still answered
    `command not found: kg`.
  - It also read the shell profile **as plain text**, so a **commented-out** mention of
    `~/.local/bin` counted as "already on PATH". uv, pipx and pip all leave one behind
    (`# WARNING: … is not on PATH` is pip's own wording), so the PATH line was never
    written and never would be — the same wrong conclusion was reached at every
    subsequent session start.
  - A mention that is real but never takes effect — inside a branch that does not fire, or
    overwritten by a later `export PATH=…` — reads the same as a working one on paper.
  - An **existing `kg` in `~/.local/bin` cancelled the PATH wiring entirely**, because one
    early `return` covered two unrelated decisions. Worse, "existing" included our own
    leftovers: the symlink a pre-1.4.0 by-hand install leaves behind points at our engine,
    but a search for the string `kgai launcher` inside a 14 MB binary does not match it, so
    every upgraded machine was treated as having a stranger's tool and backed away from
    permanently.

  Now the question goes to the one place that can answer it: the login shell itself is run
  and asked what PATH a real terminal ends up with (sentinel-delimited, timeout-capped,
  and the confirmed verdict is cached so later sessions cost nothing). The file scan —
  system PATH configuration plus the login shell's own profiles, matching `~/…`, `$HOME/…`
  and the expanded spelling — remains as a cheap pre-filter and the fallback, and counts
  only uncommented text. The launcher and the PATH line are decided independently, and
  our own symlinks and engine copies are recognised and replaced while a genuinely foreign
  `kg` is still left alone.
- **The PATH line is written as a quoted literal, so a directory name cannot become
  code.** The line used to interpolate the directory bare into the user's shell profile.
  A path containing a space produced two broken PATH entries — silently, under fish, where
  a space is a list separator — and one containing a quote closed the installer's own
  quote and turned the rest of the name into commands the shell then ran at every login;
  both reproduced before the fix, the second confirmed by the injected command actually
  executing. The path is now single-quoted with embedded quotes escaped, per shell dialect,
  and a directory name containing a newline (which cannot be expressed on one line at all)
  is refused rather than written as something else. The quoting is built one character at a
  time on purpose: the obvious `${s//…}` form expands its backslashes differently on bash
  3.2 — which is `/bin/bash` on every Mac — and there produced a *syntax error* that broke
  the very login it was meant to protect; the character loop is byte-identical on 3.2 and
  5.x. `$USER_BIN` comes from `$HOME` or `KGAI_USER_BIN`, so this is about not mangling odd
  but legal directory names rather than a remote attacker — a login profile is the last
  file in which to take that chance.
- **Two sessions starting together no longer append two blocks.** This script runs at every
  SessionStart, and nothing serialised the profile write: eight Claude Code windows opening
  at once put eight copies of the same two lines in `.bashrc`, and nothing ever removed
  them. The write now happens under a `mkdir` lock. Reclaiming a lock left behind by a
  killed session is the subtle part — the naive "if it's stale, remove it and take it" lets
  two sessions each rebuild and hold the lock (each judged staleness on the old lock but
  acted on whatever sat there next), so both still appended; reproduced, then closed by
  serialising the reclaimers through a separate break-lock so exactly one removes the stale
  lock and everyone converges on the single atomic `mkdir` again. Losing the race is not a
  failure — the winner is doing the same work. The launcher likewise writes through a
  unique `mktemp` file, not a predictable one a racing session or a planted symlink could
  interfere with.
- **The installer recognises its own leftovers instead of backing off from them.** A
  pre-1.4.0 by-hand install leaves `~/.local/bin/kg` as a *relative* symlink into `~/.kgai`
  (`../../.kgai/bin/kg`). The check for "is this ours" compared that target against
  `~/.kgai` without collapsing the `..`, so it never matched — the whole symlink branch was
  dead, and every upgraded machine's own link was treated as a stranger's tool and refused
  forever. The target is now canonicalised (a textual collapse that also works for a
  dangling link, which `realpath -e` cannot and macOS has no portable flag for), which
  additionally stops a crafted `~/.kgai/../outside` link from being misread as ours.
- **A stamped "PATH is fine" verdict no longer outlives the line that earned it.** When
  coverage came from an external line (a uv/pipx entry, the user's own `export`), the
  installer recorded that it had confirmed reachability and skipped the probe on later
  sessions. But it checked that record *before* re-scanning, so if the external line was
  later removed, the installer short-circuited, never re-added the line, and reported
  success while `kg` was once again unreachable — the very silent failure this release
  exists to kill, reintroduced by the optimisation. The record now only ever skips the
  probe *while the coverage is still present*, and is dropped the moment it is gone.
- **Windows is refused accurately: "use WSL", up front.** Claude Code runs these hooks
  through Git Bash, where `uname` reports `MINGW64_NT-…` and no native engine exists. The
  refusal used to sit after the Go and C-compiler checks and the native-lib fetch, so a
  real Windows user hit "install Go (https://go.dev/dl)" or "github.com unreachable" —
  never the accurate message, which was dead code. The refusal now comes first, before
  any install attempt, and points at WSL. It is covered by the test suite on the
  Linux/macOS runners with a shadowed `uname` (there is no windows-latest CI job —
  Windows is not a supported target).
- **Executing the installer with `KGAI_INSTALL_LIB` set exits cleanly.** The test-only
  library guard used a bare `return`, which errors when the script is run rather than
  sourced; it now exits cleanly in both cases (no effect on the SessionStart hook, which
  never sets the variable).
- **The conflict count in the status line comes from the project, not from wherever the
  hook started.** `kg conflicts` was the one engine call the installer made without first
  entering the project root, so a session in one repository could be warned about another
  repository's unresolved conflicts — observed while testing this release. It now runs in
  the project root like the store check and the sync warning.
- **"Ready" now means verified — twice.** The installer used to announce `engine ready`
  for a binary it had never executed, so a Mac whose engine could not load
  `libkuzu.dylib` — or was refused by the OS — looked healthy while every `kg` command
  failed silently behind the hooks. Each install now runs `kg version` (the cheapest
  command that still loads the native library) before saying it is ready: a prebuilt that
  will not run falls back to a source build, and an engine that stops running between
  sessions is reported loudly, once per session, with the one-line repair. And after
  wiring PATH, the installer asks a real shell whether `kg` is actually reachable — when
  it is not, the status line is a warning with the exact line to paste, and not being able
  to check (an unusual shell, no `mktemp`) is reported as neither success nor failure.
- **The PATH line lands in the file your terminals read.** Two separate mistakes hid
  here. The shell was taken from `$SHELL`, which is merely whatever started Claude Code —
  on a Mac whose Terminal windows are zsh it is often `/bin/bash`, and the line went to
  `.bash_profile`, which zsh never reads; the login shell now comes from the account
  record (`dscl` on macOS, the passwd entry elsewhere), overridable with
  `KGAI_LOGIN_SHELL`. And for bash the target was always `.bash_profile`, although a
  login shell reads exactly one of `.bash_profile`, `.bash_login`, `.profile` — the first
  that exists — so on a machine that had only `.profile`, creating `.bash_profile`
  stopped `.profile` from being read at all. The line now goes to the file the shell
  already reads (`.bashrc` on Linux, where a terminal window is not a login shell), and a
  new one is created only when none exists.
- **Sync cannot commit the cloud token, even when the store's ignore file is wrong.**
  **Upgrading with a git remote: check for a leaked token.** Every version whose config
  holds a cloud token — v0.1.4, where `cloud_token` was introduced, through v1.4.0 —
  could commit `kg.config.json` when the store's own `.gitignore` was wrong at sync time. What counts as "wrong", and how rare it is, depends
  on the era:

  - **v0.1.4–v1.1.0** — sync never rewrote that file, so ANY wrong ignore file leaked:
    deleted, replaced, or mangled by a merge. No disk or permission problem needed. Both
    variants reproduced on a build of v1.1.0 with the store directory fully writable, and
    the missing-file variant independently on v1.0.0. The releases between share that code
    path — no scaffold refresh anywhere in open or sync — but were not built individually.
  - **v1.2.0–v1.4.0** — sync rewrote the file every run, so a deleted or replaced one was
    restored before staging. Exposure required that rewrite to FAIL: an unwritable store
    directory (read-only mount, full disk, permissions), whose error was discarded.
    Reproduced on builds of v1.2.0 and of the v1.4.0 base: on both, a replaced or deleted
    ignore file is restored and nothing leaks; only the read-only store directory does.
  - Before v0.1.4 there is no cloud token to leak. Those releases could already push (the
    git path lived in `Store.PullPush` before it was extracted into `internal/remote`), so
    a wrong ignore file could commit `kg.config.json` — but that file then held install
    identity only, not a credential.

  Silent in every case: sync reported success. Check the team repository with
  `git log --all --name-only | grep kg.config.json`; if it appears, rotate the token —
  untracking does not remove it from history.

  This release briefly widened the v1.2.0-era exposure before closing it: the scaffold
  learned to refuse overwriting a `.gitignore` kgai did not write, which is right, while
  sync still discarded the error — so a replaced file survived to the commit even on a
  healthy disk. That window never shipped. Both halves are closed now: sync fails with the
  reason rather than proceeding, and the git transport unstages `kg.config.json` and
  everything else the scaffold excludes after `add -A`, so the token is never staged
  whatever the ignore rules say.
- **Changing a setting takes the store's write lock.** `kg config set` (and the older
  `kg remote <url>`) rewrote the whole config file from what the process had loaded, with
  no lock and no re-read. Racing an identity rotation restored the old `install_id` and
  dropped `retired_installs`, leaving the rotated shard neither current nor retired: sync
  never reconciled it, its decisions never reached the team, and `kg doctor` still
  reported a healthy store because the local replay reads every shard regardless. Writes
  now go through the same locked path as the rest of the engine, which re-reads the
  config and re-applies the machine binding first.
- **`kg export` carries the decision→element edges again.** The `shapes` query aliased
  `d.id AS d` over its own node variable, so Kuzu refused the ORDER BY and the query
  failed silently: every export said `"shapes": null`. That is the part of the dump
  recording which decision shaped which element, so the canonical digest — the
  replay-determinism check — could not detect a divergence in the relationship the whole
  graph is built on.
- **Two sessions downloading the engine together can no longer corrupt it.** The download
  landed in one fixed temp file (`kg.new`), so two session starts racing each other
  interleaved their writes into it — and either could publish bytes the other was still
  writing, after the checksum had passed on an earlier state of the file. Each download
  now gets its own unique temp, verified and renamed into place atomically.
- **A wedged engine no longer stalls session start.** Every `kg` call the SessionStart
  hook makes (the smoke test, store init, the conflict count, the sync warning) is now
  time-boxed the way the login-shell probe always was. One hung engine — a locked store,
  a wedged filesystem, a binary that loops — used to hold the session for the hook's
  whole 180-second budget; now it is reported as "not running", with the timeout named.
- **Failures the installer used to swallow are said out loud.** A read-only shell profile,
  a `$KGAI_HOME` the lock cannot be created in, and a fingerprint that cannot be recorded
  (which re-downloads the engine at every session start) each get a ⚠ status note naming
  the failure and the one-line fix — previously all three folded into "nothing to do" and
  the session said nothing at all. With HOME unset, the hook now explains itself instead
  of dying with a bare `HOME: unbound variable`.
- **Launcher ownership is claimed by its header line, not a substring.** Any file in the
  user bin that merely *mentioned* "kgai launcher" was adopted as ours and overwritten
  (since v1.4.0); ownership now requires the launcher's own opening line. Pointing
  `KGAI_USER_BIN` at the engine's own directory is also survivable now — the launcher
  used to overwrite the engine with a script that execs itself forever.
- **A refused platform is not left with an empty `~/.kgai`.** The skeleton used to be
  created before the Windows refusal (and before the library-mode guard), so machines
  that were just told the engine cannot exist here still got an install home.

## [1.4.0] - 2026-08-04

### Fixed
- **`kg` now works in your own terminal, not only inside Claude Code.** The plugin's
  `bin/kg` shim is only on the PATH Claude Code hands its Bash tool, so every `kg init` /
  `kg sync` / `kg context` the README asks you to run was `command not found` outside a
  session — on every platform. The installer now writes a launcher to `~/.local/bin/kg`
  (a script, not a symlink: the macOS rpath is `@loader_path/../lib` and resolves against
  the running binary's own directory) and, only when that directory is missing from
  `PATH`, appends one marked line to the shell profile the login shell actually reads.
  An unrelated `kg` already there is left alone. `KGAI_USER_BIN` overrides the location.
- **The engine updates again on macOS.** The install fingerprint was hashed with
  `sha256sum`, which does not exist on macOS — it came out empty, matched the empty file
  the previous run had written, and the "already current" fast path then skipped every
  reinstall forever. Macs kept running whatever engine they first downloaded, so plugin
  updates never reached them. Hashing now falls back to `shasum`/`openssl`, and the
  fingerprint always carries the plugin version, so it can never be empty again. Stuck
  installations repair themselves on the next session start.
- **Source builds on macOS produce a loadable engine.** The build passed
  `-rpath,$ORIGIN/../lib` on every platform; dyld has no `$ORIGIN`, so a Mac that fell
  back to building from source (prebuilt download blocked or unavailable) got a binary
  that could not load `libkuzu.dylib` at all. macOS now builds with `@loader_path`.
- **Automatic team sync runs on macOS.** The Stop/SessionStart hook spawned the sync via
  `setsid`, which is util-linux only; on a Mac the spawn failed silently and background
  sync never happened. Falls back to `nohup` where `setsid` is absent.

### Added
- **By-hand install for the CLI**, documented in the README and on kgai.dev:
  `curl -fsSL https://raw.githubusercontent.com/kgaidev/kgai/main/scripts/install.sh | bash`
  installs the same engine and launcher without Claude Code.

## [1.3.0] - 2026-08-03

### Changed
- **Analyses and reports are not decisions.** The skill's DON'T list — and the Stop
  hook — now explicitly exclude analyses, research findings, cost/status reports and
  recommendations nobody has acted on. When an analysis produces a real choice, the
  model records THE CHOICE with a short why, not the analysis; volatile figures
  (prices, counts, billing) stay out of the immutable log. The capture rules stay
  topic-agnostic: they describe kinds of change, and a decision about any kind of
  element (a feature, a service, a business object) was and remains in scope.
- **`kg ingest` rejects unknown fields instead of silently dropping them.** A model
  that invents an input field — typically mirroring the ingest OUTPUT shape, e.g.
  `"elements": [...]` — used to record a decision with no mutations and never learn
  why it was unfindable. Unknown fields anywhere in the payload now fail with a
  message listing the valid fields and showing how elements are attached (via
  `mutations`), so the model corrects itself on the spot.

## [1.2.0] - 2026-08-03

### Added
- **Automatic background team sync.** With a remote configured, a plugin hook now
  fires `kg sync --auto` at session start and after every turn — detached and
  fire-and-forget (~1 ms in the hook), so neither the user nor the model ever waits
  on the network. The auto mode is engineered to be a safe no-op everywhere else:
  no store or no remote → silent exit in a few milliseconds (never creates a store);
  a sync attempted less than 60 s ago → skipped (`--cooldown` to tune); the store
  lock held by another write → skipped via a new non-blocking `TryLock`, never
  queued. Real attempts record their outcome in `<store>/last-autosync.json`
  (including soft failures like expired SSO, which the S3 transport reports as
  `ok:true` + detail); a sync that isn't actually syncing surfaces once per session
  in the install status line — never louder. The store's `.gitignore` learns the new
  stamp/result files, and sync re-writes the scaffold so stores created by older
  engines pick that up before the git transport's `add -A` could commit them.

## [1.1.0] - 2026-08-03

### Added
- **`ok` in every successful JSON output.** `ingest`, `context`, `history`, `as-of`,
  `resolve` and `export` now carry `"ok": true` like the other commands, so an agent
  can uniformly check one field (the skill teaches exactly that).
- **Release checksums.** The build workflow publishes a `<asset>.sha256` next to every
  release asset, and `install.sh` verifies downloads against it — a mismatch discards
  the download and falls back to the source build. Releases without checksums (and
  machines without a sha256 tool) skip verification with a note.
- **Ingest warning for element-less decisions.** A decision whose mutations attach no
  element is recorded and searchable, but invisible to `kg context`/`kg history`
  (element-centric recall); ingest now says so. `kg search` additionally indexes ALL
  decisions — previously a decision with no shaped element was unfindable by every
  read command.

### Fixed
- **`kg context --paths` matches nested files and overlapping globs.** A stored
  `paths` prop ending in `/*` (the convention the skill itself teaches) was compared
  with the `*` as a literal byte in the prefix fallback, so `src/billing/invoice/*`
  missed `src/billing/invoice/sub/x.ts` and never overlapped `src/billing/*`. A
  trailing `/*` or `/**` now compares as its directory prefix.
- **Recording a note on an existing element no longer mints a false conflict.** The
  projection granted a targets-less decision authority over everything it shaped (a
  legacy-compatibility rule), while ingest computed supersession only from explicit
  targets — so a bare `upsert_element` of an existing element (the recorded-dead-end
  pattern) created a second head and a phantom branch. Authority now follows intent:
  an explicit upsert takes authority when it **creates** the element (its first head)
  or carries `props`; a bare upsert of an existing element is provenance-only —
  visible in search and history, supersedes nothing, cannot conflict. New events
  carry `provenance_only` so replay distinguishes them from legacy events; existing
  logs verify and replay unchanged. `kg context --about` now also matches the
  vocabulary of provenance-only decisions (a dead end is often exactly what the
  question is about).
- **`kg as-of <YYYY-MM-DD>` now means the END of that day.** A bare date was parsed as
  midnight UTC, so asking about today silently dropped everything recorded today.
- **`kg history` orders by real time.** The timeline is ordered by `recorded_at`
  (lamport breaks ties), so decisions imported with a back-dated `date` appear where
  they belong instead of at their import position.
- **`set_prop` values and `props` accept any JSON scalar.** `"value": 3` or
  `"visible": true` no longer fail with a Go unmarshal error; numbers, booleans and
  null are stored in canonical string form.
- **`kg query` refuses file/database I/O.** The projection was already opened
  read-only (graph writes fail), but Kuzu's `COPY … TO` could still write arbitrary
  files. COPY/LOAD/EXPORT/IMPORT/ATTACH/DETACH/INSTALL statements are now rejected;
  string literals are ignored by the check, so querying *about* those words works.
- **One rename rule everywhere.** The skill's description said "renaming" records a
  decision while its DON'T list said renames don't — and the Stop hook contradicted
  itself within one paragraph. Now uniformly: renaming a *domain element* (its
  canonical name changes) records; code-level renames (files, functions, variables)
  don't. The skill also states precisely which mutations take authority (and thus
  supersede/conflict): `set_prop`, an upsert that creates the element or carries
  `props`, and the `from` side of links — bare upserts of existing elements and link
  targets are provenance only.

### Changed
- **Read commands no longer create a store.** Previously any `kg` command lazily
  initialized `<cwd>/.kgai/store` when none existed — so a read run in the wrong
  directory (outside any git project) silently minted a new empty graph there and
  answered "no record", forking the project's memory. Reads (`search`, `context`,
  `history`, `as-of`, `conflicts`, `resolve`, `query`, `export`, `status`, `doctor`,
  `rebuild`, `rotate`, and `kg remote` without a URL) now return their empty result
  shape with `"ok": true` and a `note` explaining that nothing is recorded there yet.
  Nothing changes for plugin users: the store is still created automatically — at
  session start, by the first recorded decision (`kg ingest`), by `kg sync`, by
  setting a remote, or by an explicit `kg init`. A corrupt store still fails loudly
  rather than reading as empty.

## [1.0.0] - 2026-07-29

kgai is **stable**. The jump from 0.1.x is deliberate: the plugin has been running in
real daily use — recording and recalling decisions on active projects, including this
repository itself, whose own knowledge graph is maintained with kgai — and the core has
held up in practice: the event model, the deterministic projection, S3 team sync
(exercised up to 1,000,000-decision stores), conflict detection and the Claude Code
integration all work as designed. A 0.x version signals "expect breakage"; that no
longer describes this software, so the version now says what the usage already shows.

Stability promise from here on: the on-disk log format, the `kg` CLI surface and the
JSON output shapes follow semver — breaking changes to any of them mean a major
version bump. (Schema/log compatibility was already guaranteed before; now the version
number carries that promise too.)

### Added
- **Global default sync remote** — `kg remote --global "s3://bucket/kg/{project}"` sets a
  machine-wide default in `~/.kgai/config.json`, used by every project that has no remote
  of its own; `{project}` expands to the project directory's name so each project keeps
  its own prefix (omit it deliberately to share one graph). A project's local remote
  always wins, and the local sentinel `kg remote none` opts a project out entirely. New
  `kg remote` command shows/sets/unsets both levels; `kg status` reports the effective
  remote and its source (`remote_source: local | global | disabled`).

## [0.1.12] - 2026-07-29

### Fixed
- **`git worktree` no longer starts an empty graph** (#4). A linked worktree resolved to
  itself as the project, so `git worktree add ../feature-x` produced a second, empty
  store in that directory: `/kgai:kg-ask` returned nothing and decisions recorded there
  were stranded, reachable only through `kg sync`. Worktrees now resolve to the main
  worktree, so every worktree of a project reads and writes one graph — matching the
  design, where the KG is per project and deliberately branch-agnostic. Submodules are
  unaffected: they remain their own project. `scripts/install.sh` resolves the root the
  same way, so it no longer re-initializes the store on every run inside a worktree.

  *Upgrading:* if you already recorded decisions while working inside a worktree, they
  are in `<worktree>/.kgai/store` and the plugin will now look in the main worktree
  instead. Point `KGAI_STORE` at the old path to read it, or `kg sync` both stores
  against one remote to merge them.

## [0.1.11] - 2026-07-28

### Added
- **`kg context --about` reads the decision texts, not just element names.** A question
  phrased in the words of what was decided — "should I hide drafts from the list?" —
  now surfaces the element that decision shaped (superseded dead ends included), even
  when it shares no word with the element's name. Same deterministic lexical scorer as
  `kg search`, no embeddings; naming the element directly remains the strongest signal.
  Costs one scan of the decision texts, paid only by `--about` queries (+56 ms at 10k
  decisions, ~+0.6 s at 100k).
- `warmbench` dev tool — times the individual Cypher reads behind `context`/`search`
  with the graph held open, separating query cost from CLI startup cost.

### Changed
- **`kg context` is ~2× faster at scale.** Head decisions are resolved after ranking,
  for the returned elements only, instead of graph-wide on every read (the head query
  alone: 633 ms → 43 ms at 1,000,000 decisions; cold `kg context` 1.7 s → 0.9 s).
  Output is byte-identical.
- The skill now tells the model it is the semantic layer: matching is word overlap by
  design, so rephrase with the recorded vocabulary before concluding "no record".

### Fixed
- **`kg conflicts` output is deterministically ordered** — competing heads newest-first,
  elements by id. Previously the order was whatever the scan produced, so the same store
  could describe a branch two ways on consecutive reads. (Canonical export was never
  affected.)

## [0.1.10] - 2026-07-24

### Added
- **`kg status` command** (alias `kg info`) — a fast, at-a-glance snapshot of the
  store: identity, whether a sync remote / cloud token is configured
  (`remote_configured`, `sync_transport`, `cloud_configured`), and live graph counts.
  Distinct from `kg doctor`, which stays the integrity/health check (it verifies hash
  chains); `status` skips that work so it's cheap on large stores.
- **AWS/SSO profile per S3 remote** — the `s3://` remote URL now accepts
  `?profile=NAME&region=REGION`. `profile` pins a named shared-config profile (including
  an SSO profile — run `aws sso login --profile NAME` first) to *this* store instead of a
  global `AWS_PROFILE`; `region` overrides the profile/env region. An empty profile keeps
  the full standard AWS credential chain. No new dependency.

### Changed
- **`kg version` reports the release version.** The plugin version from
  `.claude-plugin/plugin.json` is stamped into the binary at build time (`-ldflags -X
  main.version`) and shown alongside `schema_version`. CI now fails a release if the
  pushed tag does not match `plugin.json`, so binaries can never ship with a stale version.
- Sync documentation converged on verified behavior (S3 supported, git experimental).

[0.1.11]: https://github.com/kgaidev/kgai/releases/tag/v0.1.11
[0.1.10]: https://github.com/kgaidev/kgai/releases/tag/v0.1.10
