# Changelog

All notable changes to TDMCPSkills are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this
project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Released
versions are tracked in `VERSION` and the Claude plugin manifests.

## [Unreleased]

### Added
- **`td-pop-family`: a long Neighbor POP search closes TouchDesigner on macOS**
  (build 2025.33550, linked to the forum report).
- **`td-pop-family`: copied locked POPs are empty, `dimension` after a Delete
  POP, and the Thin block's Enabled and Invert defaults** (build 2025.33550).
  Reference: `points()`, `prims()` and `verts()` need keyword `startIndex` and
  `count`, what Proximity POP's Max Lines per Point doesn't guarantee, and a
  link to the request about the Convert and Triangulate POP warnings.
- **`td-pop-family`: Proximity POP's Remove Unused Points needs two inputs**
  (build 2025.33550, linked to the forum thread); with one, a Primitive POP
  removes the unused points.
- **`td-pop-family`: Proximity POP outputs some lines twice** (build
  2025.33550, linked to the forum report): which Duplicate Lines settings
  remove them, and a GLSL way to remove them with two inputs.
- **`td-pop-family`: Delaunay POP leaves points out of the triangulation at
  many point counts** (build 2025.33550, linked to the forum report), and pass
  settings that avoid Automatic Number of Passes. Reference: `delaunayPOP`.
- **`td-pop-family`: Delete POP on input with primitives** keeps only points a
  primitive uses, and its Keep operation keeps every primitive touching a kept
  point (build 2025.33550, linked to the forum docs request); how to select
  points exactly.
- **`td-pop-family`: an index pattern with an empty result selects everything**
  in Group POP and Delete POP (build 2025.33550, linked to the forum report);
  use an Attribute block when a selection can be empty.
- **`td-pop-family` reference:** Neighbor POP's Closest lists (exact nearest
  within Max Distance, nearest first, padding value, GLSL access); holding a
  result with a locked Null POP; which Convert and Triangulate POP modes warn
  when there is nothing to convert; `numPrims(max=True, primType=...)` and
  array attribute values in Python.

### Fixed
- **`td-pop-family` reference: `proximityPOP`** connects points within a
  distance range; it was described as finding the closest point on input 2.

## [1.4.5] - 2026-12-10

### Changed
- **`td-top-family` asks before deleting leftover GLSL companion DATs.** Its
  post-build sweep lists the `_pixel`, `_compute` and `_info` DATs that are not
  docked and deletes them only on the user's yes. Its description says so. It
  used to delete them unasked.
- **`td-review-network`, `td-working-mode` and `td-lister-ui` name
  TouchDesigner in their descriptions.**

## [1.4.4] - 2026-12-03

### Changed
- **`td-network-cleanup` asks before deleting annotations.** It lists the
  existing annotations and deletes only those the user says to replace;
  otherwise it keeps them and refits them to the new layout. Its description
  says so. It used to delete every existing annotation before reorganizing.

## [1.4.3] - 2026-11-15

### Changed
- **The release archive is `tdmcp_skills_<version>.zip`**, lower case with
  underscores, matching TDMCP's `tdmcp.tox` and `derivative_tdmcp.plugin`.
  The skills themselves are unchanged from 1.4.2.
  Releases up to 1.4.2 keep `TDMCP-Skills-<version>.zip`. The TDMCP plugin build
  downloads the archive by name, so its pin and the name change together.

## [1.4.2] - 2026-11-11

### Changed
- **Claude Desktop install.** The README now points Desktop users at
  `Derivative-TDMCP.plugin` from the TDMCP release, which has carried these skills
  and the bridge as one plugin since TDMCP 1.1.57, and says to remove the separate
  **TDMCP Skills** plugin so skills are not listed twice. `TDMCP-Skills-<version>.zip`
  stays attached to releases as the input the TDMCP build reads.
- **Contents lines** head the three reference files longer than 100 lines
  (`td-pop-family`, `td-glsl-shaders`, `td-lister-ui`), so an agent reading part of
  one can see what else it holds.

### Fixed
- **Line endings in the plugin zip.** The 1.4.1 zip was built from a Windows
  checkout and carried every skill with CRLF line endings, although the repository
  stores LF. `build_plugin.py` now packs text files with LF whatever the checkout
  holds, and a `.gitattributes` keeps checkouts LF on every OS.

## [1.4.1] - 2026-10-20

### Added
- **Claude Desktop plugin.** Each release now carries `TDMCP-Skills-<version>.zip`,
  the skills packaged as a Claude plugin. In Claude Desktop, open **Settings >
  Plugins > Add > Upload a plugin** and drop the file in; the 19 skills install
  as one plugin, **TDMCP Skills**, and uploading a newer release replaces it.
  `python build_plugin.py` writes the archive to `dist/`. The plugin manifest
  gains `displayName`, which is what Desktop shows; `name` stays `tdmcp-skills`
  so updates match the installed plugin.

Skills are unchanged from 1.4.0.

## [1.4.0] - 2026-09-19

This is the release where TDMCPSkills becomes skills content and nothing else.
Installation and the agent-host registry now live in the TDMCP component, which
ships them inside `TDMCP.tox`. Entries below that describe `--target` flags
document the installer as it was when the change landed; the equivalent controls
are now the component's `Install For` and `Install Scope` parameters.

### Removed
- **`install.py` and `hosts.py`.** This repo is skills content now; installation lives in the
  TDMCP component, which ships the host registry inside `TDMCP.tox`. That removes the split
  where two installers drifted — the CLI had a conflict guard the component lacked, the
  component had multi-host fan-out and per-host status the CLI lacked — and it fixes the case
  where a user with only the `.tox` had no working client-command table, because the registry
  lived across a repo boundary.
  **Migrating:** an existing `~/.claude/skills/` install keeps working. Set `Install For:
  Claude Code only`, `Install Scope: user`, and pulse `Install Agent Skills` to bring it under
  the component's management.

### Changed
- `smoketest/setup.py` copies the repo's `td-*` skills directly instead of shelling out to
  `install.py`, so the harness still works without TouchDesigner running. Its host table drops
  the retired Gemini CLI for Antigravity (`agy`), and its MCP URL uses IPv4 loopback — the
  server binds `127.0.0.1`, and `localhost` resolves to `::1` first on many hosts.
- `/td-skills-local` drives the component's Skills page rather than the deleted script.


### Added
- **Install presets.** `all` (claude + codex + agy) and `others` (everything except Claude Code). With Gemini gone there are two project roots — `.claude/skills/` and
  `.agents/skills/` — so these are the choices that actually differ, and the in-TD Skills page
  now offers them as one pick instead of a per-host menu.
- **`hosts.py`** — shared agent-host registry: one `Host` record per agent CLI holding
  its skills strategy (`copy_dir` / `cli` / `none`), discovery paths, scope vocabulary,
  MCP add/remove/login command templates, and a `verified` stamp naming the CLI version
  its claims were last tested against. `install.py` and TDMCP's in-component installer
  both read it, so supporting a new agent is a one-record change.
- Host records for `gemini` (0.46.0 — `~/.gemini/skills/`, scopes `user|workspace`),
  `codex` (0.155.0 — no skills mechanism; global-only MCP config, `mcp login` for auth), and
  `agy` (Antigravity CLI 1.2.7 — global MCP config, `agy mcp add <name> <url>` with the
  scheme auto-detected; no skills mechanism located, so skill installs refuse rather than
  guess a path).
- Gemini is **not** deprecated — only its Homebrew formula is, which is why `brew upgrade`
  stalls at 0.46.0. npm `@google/gemini-cli` is actively released (0.60.0 stable, nightlies
  current). Install it from npm, not brew.
- `--target gemini`. A directory copied straight into `~/.gemini/skills/` is discovered with
  no CLI step, so the existing copy installer serves Gemini unchanged; `gemini skills link`
  is an alternative that symlinks a checkout into that same directory.

### Changed
- **`agy` gained its skills paths**: `~/.gemini/antigravity-cli/skills/` globally and
  `<workspace>/.agents/skills/` per project, both plain directory copies. The project path is
  confirmed — skills installed there mount in the interactive TUI, checked in a folder where
  `.agents` was the only agent root. The global path is documented only; `agy -p` cannot
  enumerate skills, so a control marker in its own `builtin/skills/` came back empty too.
  Skills in `.gemini/skills/` are NOT mounted by agy, which is why gemini and agy stay
  separate records despite sharing the `~/.gemini` root.
- **`codex` is a skills host after all.** The record previously said Codex had no skills
  mechanism, because `codex --help` has no `skills` subcommand. A probe disproved it: an
  identical marker skill placed in `~/.codex/skills/` **and** in `<project>/.agents/skills/`
  was named back by `codex exec` from both. Note the project path is the cross-agent
  `.agents/skills/`, not `.codex/skills/`.
- **`codex-legacy` retired into `codex`.** It claimed the same `~/.codex/skills/` path,
  unverified, and two records on one directory make `status` report an install twice and let
  one host's prune sweep delete the other's skills. Anyone who installed with
  `codex-legacy` can uninstall with `codex` — same directory, same manifest.
- `install.py` no longer defines its own target table; `--target` choices are now the
  registry's directory-copying hosts.
- **`--target all` installs to `claude` only** (was `agents` + `claude`). `~/.agents/skills/`
  has not been confirmed as any host's discovery path, so `all` no longer creates it.
  `--target agents` still works explicitly.

### Removed
- **Gemini CLI support.** Google retired the standalone CLI on 2026-06-18 and replaced it with
  Antigravity (`agy`), which inherits the `~/.gemini` root; only enterprise licences and paid
  API keys retain legacy access. The `gemini` target is gone. Skills already installed to
  `~/.gemini/skills/` or `<project>/.gemini/skills/` should be uninstalled before upgrading,
  since nothing will manage them afterwards.
- **The `agents` target.** `~/.agents/skills/` was recorded as a portable location shared by
  Codex, Gemini CLI and OpenCode. Probed: Claude Code reads neither `~/.agents/skills/` nor
  `<project>/.agents/skills/` (confirmed against a control skill in `.claude/skills/`), Gemini
  reads its own `~/.gemini/skills/`, and the only host found reading `.agents/skills/` is Codex
  — project-scope only, which the `codex` record now covers. The record also collided with
  `codex` on `<project>/.agents/skills/`, so skill status reported one host's install under the
  other's name. The `agents` target is gone; use `codex` or `agy`.

### Fixed
- `status` crashed with a `TypeError` when the registry contained a host without a
  global skills path.

## [1.3.0] - 2026-09-18

Supersedes the 1.2.3 stamp that sat in `VERSION` and the plugin manifests without
ever being released: `td-working-mode` is a whole new skill, and under SemVer a new
feature is a minor bump, not a patch.

### Added
- **`td-working-mode`** — new cross-cutting posture skill: capability routing
  (text/code-on-disk + empirical verification vs. blind spatial node-building), the
  code-on-disk mechanic, "close every loop by looking", and a drift trigger with a
  `/td-working-mode` re-entry line. Sibling to `td-colab`.
- `td-general` — a **Working Posture** stub (ambient capability-routing guidance),
  plus a Skill Map row and `SKILLS.md` listing for `td-working-mode`.
- `td-glsl-shaders` — document the glslTOP/glslMAT **Colors** page (`color0name` +
  `color0rgbr/g/b` + `color0alpha`) for `vec4` color uniforms, distinct from the
  Vectors page; note the **Samplers**/**Arrays** pages alongside it.
- `td-pop-family` — two live-verified pitfalls: forceradialPOP `globforcemult`
  defaults to 0 (Global Force silently inert), and mathmixPOP `combN` scope/result
  pars stay disabled until that block's oper is set.
- `td-general` — a **Get Docs** section: when to reach for `get_docs` (TD Python
  API, concept articles) vs `get_help` (live parameter names/menus), plus `section`
  drill-down so class pages don't arrive whole (~10K tokens with inlined inheritance).

### Changed
- `td-colab` — added a **Sibling** section cross-linking `td-working-mode` as the
  capability self-awareness beneath the collaboration ethic.

## [1.2.2] - 2026-06-16

Merges the `darien` 1.2.0/1.2.1 release work with the `td-chill` → `td-colab`
rename and code-on-disk skill expansions that landed on `main` (internal `1.1.2`).

### Changed
- **Renamed `td-chill` → `td-colab`** (collaborative thinking-partner mode). The
  skill directory, its `name`/description, the `td-general` Skill Map row, and all
  doc references now use `td-colab`. The `/td-colab` command resets the
  collaborative frame.
- Expanded code-on-disk mechanics — DAT↔file sync flow, Content Language, and the
  extension recipe — in `td-dat-family`, `td-glsl-shaders`, and
  `td-python-extension`.

### Fixed
- Reconciled the rename with the new `validate_skill_map()` check introduced in
  1.2.0: with the skill renamed to `td-colab`, the Skill Map's stale `td-chill`
  row would have failed validation (`no row for distributed skill 'td-colab'` /
  `lists 'td-chill' which is not a distributed skill`). The map now lists
  `td-colab`; `validate.py` is green.

## [1.2.1] - 2026-06-14

### Removed
- `td-learn` contributor skill (`.claude/skills/td-learn/` + `skill_stats.py`) and
  all references (README, SKILLS.md, CLAUDE.md workflow, `validate.py` guard) —
  out of scope for the public distribution; it was contributor-only tooling.
  Skill-size budgeting stays a manual `CLAUDE.md` guideline.

### Fixed
- Ignore tool-created `skills/.claude/` analytics logs so the canonical skills
  source stays adapter-free (`.gitignore`).

## [1.2.0] - 2026-06-13

### Added
- **Skill Map** in `td-general` — an intent → skill routing list (one bullet per
  skill) with phase tags (`pre`/`during`/`post-build`/`anytime`) covering all 18
  skills, making `td-general` the explicit routing anchor.
- `validate.py` — Skill Map sync check: every distributed skill must have a map
  entry and every entry must point to a real skill (the build fails on drift).
- Universal TouchDesigner gotchas back-ported into existing skills:
  - `td-top-family` — phantom glslTOP companion DATs, sibling-path silent-fail,
    constantTOP/noiseTOP 3D-mode trap, alpha-corrupts-framebuffer
  - `td-pop-family` — render color attr is `Color` (not `Cd`); `cullface=neither`
    for filled geometry
  - `td-dat-family` — empty `pars` silently inert; parameterexecuteDAT fires next cook
  - `td-mat-family` — `lineMAT` material type + per-line color and width pitfalls
  - `td-geometry-instancing` — direct-POP instancing path (avoids GPU→CPU)
  - `td-python-extension` — State & Persistence (`TDF.createProperty`,
    `StorageManager`, dependable state)
  - `td-build-planning` — `build_network` baseCOMP connection-order `IndexError`
  - `td-network-cleanup` — Titletext vs Bodytext annotation split
- `CHANGELOG.md` — this file.

### Changed
- `td-general` — description strengthened as the always-first anchor and now
  references the Skill Map; Workflow builder list de-duplicated to defer to it.
- Skill descriptions tightened for discovery triggering: `td-performance-check`
  (added a "use when" trigger), `td-glsl-shaders` (+POP), `td-mat-family`
  (+lineMAT), `td-python-extension` (+state/persistence).
- `README.md` — corrected the distributed skill count from 17 to 18 (counts
  `td-colab`, renamed from `td-chill` in 1.2.2).

### Fixed
- `validate.py` — the stray-directory check no longer fails on hidden/dot
  directories under `skills/` (e.g. a tool-created `.claude/`).
