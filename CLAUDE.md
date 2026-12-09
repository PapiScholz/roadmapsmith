# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo layout (post v1.3.0 pivot)

roadmapsmith shipped as a Node CLI through v0.14.x. v1.3.0 pivoted to a **skills-only distribution**: the npm package is now a thin shim (`install.js`) that delegates to `skills.sh`, and the actual product is the SKILL.md bundle under `skills/` and `plugins/roadmapsmith/skills/`.

- **Current shipping surface** — `install.js` + `skills/roadmap-init/SKILL.md` + `skills/roadmap-update/SKILL.md`. Root `package.json` `files:` limits the published tarball to four files: `install.js`, the two SKILL.md files and `references/legacy.md`, all under the plugins/ mirror except `install.js`. Sync between `skills/` and `plugins/roadmapsmith/skills/` is enforced by `scripts/sync-skills.js` (called from `version` and `prepublishOnly` lifecycle scripts) and `.github/workflows/mirror-check.yml`.
- **Archived CLI** — the pre-pivot Node CLI is no longer in `main`; it lives in the tag `v1.4.0` (see "Archived CLI" below).

## Archived CLI

The pre-pivot Node CLI (parser, generator, validator, sync, tests) was removed from `main`. It is preserved in the tag `v1.4.0`: https://github.com/PapiScholz/roadmapsmith/tree/v1.4.0/legacy. To use it, check out that tag; its architecture, invariants and config notes are no longer maintained here.

## Publishing

Release is fully automated. Two commands:

```bash
npm version patch          # or minor / major
git push --follow-tags
```

What happens under the hood:

1. `npm version` bumps `package.json`.
2. npm fires the `version` lifecycle script → `scripts/sync-skills.js --fix` propagates the new version to the 4 mirrored manifests (`.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `plugins/roadmapsmith/.codex-plugin/plugin.json`, `skills.json`) → `git add -A` stages them.
3. `npm version` creates the commit + tag with all mirrors inside.
4. `git push --follow-tags` uploads commit and tag.
5. `.github/workflows/release.yml` triggers on `package.json` change in `main`, compares local vs. published version, runs `npm publish --access public`, and creates the GitHub release with auto-generated notes.
6. On the publish itself, `prepublishOnly` runs `sync-skills.js --check` as the last safety net — publish aborts if any mirror is out of sync.

Never run `npm publish` locally. Never edit a mirrored manifest's `version` field by hand — the source of truth is `package.json` and drift will fail CI (`.github/workflows/mirror-check.yml`) and `prepublishOnly`.

## Lessons Learned

- **source-of-truth discovery en repos con mirrors** (v1.3): antes de planear cambios en un repo con multi-mirror (npm+plugin bundle, root skills/+plugins/roadmapsmith/skills/, .agents/+.claude/+.codex/), leer PRIMERO los sync/build scripts (`scripts/sync-skills.js`, `package.json` `files:`, `.github/workflows/mirror-check.yml`) para identificar cuál path es source y cuáles son mirrors derivados. El CLAUDE.md del repo puede estar stale en paths tras un pivote. Editar el mirror en vez del source → sync automático lo pisa en el próximo release.

- **LLM skill verification: dry-run el SKILL.md nuevo contra un repo real que exhiba el fallo** (v1.3): para cambios de SKILL.md (prompts LLM-driven, no código), `npm test` / `check-skills` sólo validan sintaxis y sync — no verifican output distinto contra el mismo input problemático. Protocolo post-edit: (1) identificar 1 repo real que reproducía el fallo, (2) actuar como agente ejecutando el skill nuevo step-by-step contra ese repo, (3) generar el reporte estructurado sin modificar el target, (4) confirmar que cada capacidad nueva dispara. Modo full-scan + modo short-circuit son verificaciones distintas.
