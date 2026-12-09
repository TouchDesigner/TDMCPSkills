# TDMCPSkills

Skills for the TouchDesigner MCP server. Each skill teaches Claude how to work with a specific TouchDesigner domain.

## Structure

- `skills/` — skill directories (all prefixed `td-`), each with `SKILL.md` + optional `reference.md`, `examples.md`
- `SKILLS.md` — master index of all skills

## Workflow

1. **Scout** — `project_info`, find the right comp/path
2. **Plan** — load `td-build-planning` skill, decide operators, positions, builder skills
3. **Build** — execute using builder skills (td-top-family, td-chop-family, td-glsl-shaders, etc.)
4. **Review** — load `td-review-network` skill, check errors, verify wiring
5. **Cleanup** — always run `td-network-cleanup` skill after builds, align layout, annotate

## Guidelines

- Keep skills under ~80 lines / ~4,000 tokens
- Terse bullets, no prose — state the rule, not the rationale
- One concept per line
- No tables — use bullet lists
- Procedures over declarations — teach *how to approach*, not *what to produce*
- All skill directories must use `td-` prefix for namespace isolation
- Don't restate what `get_help` / `get_docs` return (parameter names, menus, Python API) — point to the tool; skills hold only what the docs don't say (pitfalls, tested behavior)
- Mark a claim found by testing with the build it was checked on: `(verified 2025.33230)`

## New TouchDesigner builds

- When a new build ships, read the [Release Notes](https://docs.derivative.ca/Release_Notes) from the build the skills were last checked on up to it
- Recheck every claim those notes touch and every `(verified …)` claim in the skills; update the build or fix the claim
- One pass per build, by a maintainer — agents in user sessions never do this
- `get_help` answers from a catalog extracted from one build (`menuDataVersion`), not the running build — check parameter-name claims against a live operator (`get_parameters` with `include_defaults=true`), not against `get_help`

## Changelog

- Every change to distributed content (skills, `validate.py`, docs, `VERSION`) → add an entry under `[Unreleased]` in `CHANGELOG.md` before committing. Keep a Changelog format: Added / Changed / Fixed / Removed.
- Adding/removing a skill → also update its row in `td-general`'s Skill Map (`validate.py` enforces map↔skills sync).
