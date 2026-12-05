# 08 — Roadmap

## Released

- **0.1** (2026-10-29): 16 agents, 22 skills, 6 rules, 4 presets, docs skeleton, lint hook; Python
  and Node CLIs with byte-identical output for six assistants; Claude Code and Agent Plugins
  manifests.
- **0.2** (2026-10-31): `/crew-patterns`, `/crew-refactor` and the `quality-engineer` agent;
  interactive `init`; the Claude Code plugin as a generated root; the lifecycle eval suite.
- **0.3** (2026-10-31): `init` asks the architecture style and seeds ADR-001; the skills eval
  suite; the interactive-init test; plugin validation in CI.

Details in [CHANGELOG.md](../CHANGELOG.md).

## Next: 0.4 — `anycrew upgrade`, a three-way merge for generated files

Today `sync` decides ownership per file. A generated file that still has the marker is rewritten,
so an edit inside it is lost; a file without the marker is never touched again, so it gets no
further updates; and the files of an excluded agent or skill, and the hook entries of a disabled
hook, stay behind. 0.4 replaces that with one merge engine that `sync` and a new `upgrade` command
share:

- `.anycrew/lock.json` (path, ownership mode, hash, pack version) and committed base snapshots of
  exactly what anycrew last wrote.
- A per-file merge of base, disk and new output: a pinned line-level diff3 for Markdown and TOML
  bodies, front matter by key, JSON only in the entries anycrew owns, keeping the user's
  formatting.
- Project-level cases: a file renamed in the pack carries the user's edits to its new path;
  modify/delete and add/add; deletions respected on both sides; leftover files and hook entries
  removed when the user never edited them.
- Conflicts never destroy text: markers in Markdown, a `.rej` file where markers would break
  parsing. `upgrade --check` writes nothing, and applying is all-or-nothing (staged writes and a
  journal).
- Both CLIs produce byte-identical merges, so the diff algorithm and its tie-breaks are pinned.

Done means: no user line is lost across seeded edit scenarios and the real tag-to-tag upgrades
(v0.1.0 → v0.3.0); both CLIs give byte-identical results; every conflict-free merge equals
`git merge-file`'s; an upgrade interrupted at any write leaves the project exactly as before or
exactly as after.

## Later

- A declarative target spec (`targets/*.json`) with named writers and ownership modes (owned,
  merged, seeded), so a new assistant needs no generator code.
- An MCP server list in the config, rendered into every assistant's MCP file as merged entries.
- More targets: Gemini CLI extension (`gemini-extension.json`, `.gemini/agents`), Windsurf/Devin,
  Cline, Kiro, Amp and Augment.
- Exercise the generated files in Codex, Cursor, OpenCode and Copilot and move them from
  *documented* to *verified* in the tool matrix; fix the hook payload keys where they differ.
- An example project built with the crew end to end, with its docs and status page, as a
  reference.
- Presets contributed by the community; a `presets/README.md` catalogue.

## Deliberately out

- A runtime, daemon or swarm orchestration.
- Memory databases and learning loops beyond what the assistant provides.
- Non-engineering agents (marketing, sales). Other packs cover those.
