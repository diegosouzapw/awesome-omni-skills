# Awesome Omni Skills agent guide

> This is the source of project rules for every AI assistant. Keep assistant-specific operation in the corresponding assistant file.

## Quick Start

Use Node.js 22 or later (`engines.node` in `package.json`). `.nvmrc` selects 22. The catalog build also invokes `python3`. The minimum Python version is not verified. From the repository root, use the install step in `CONTRIBUTING.md` and the root package scripts below.

```bash
npm install
npm run validate
npm run build
npm test
npm run smoke
```

`validate` regenerates skill metadata. `build` also produces catalog artifacts and renders project docs, the repository source registry and translations. Review the resulting diff against the task after either command.

## Project at a glance

Awesome Omni Skills is a public catalog of reusable `SKILL.md` playbooks. npm workspaces provide a CLI installer, read-only HTTP catalog API, MCP tooling and an A2A task runtime. They share the same catalog artifacts.

Native skills enter `skills/` through direct contributions and reviewed repository imports. The private enhancement pipeline proposes English-language derivatives in `skills_omni/` on a separate path. Treat publication of a curated derivative as a one-way flow.

## Repository map

| Path | What to change there |
| --- | --- |
| `skills/` | Native skill source and per-skill metadata |
| `skills_omni/` | Curated English derivatives proposed through the enhancement pipeline |
| `packages/cli/` | CLI, installer and related runtime behavior |
| `packages/catalog-core/`, `packages/install-targets/`, `packages/i18n-runtime/` | Shared catalog, client support and translation code |
| `packages/server-api/`, `packages/server-mcp/`, `packages/server-a2a/` | Runtime services and their protocol interfaces |
| `tools/scripts/` | Python validation and generation tools, Node.js catalog tooling and test scripts |
| `data/` | Source-controlled bundle definitions, project identity and generated project status |
| `docs/contributors/`, `docs/i18n/` | Contributor guidance and rendered translations |
| `SOURCES.txt`, `REPOSITORY-SOURCES.md` | Public proposals and registry for repository-based intake |
| `.githooks/`, `.github/workflows/` | Repository hook and validation, review and release automation |

Read [the architecture overview](docs/ARCHITECTURE.md) before changing how clients share catalog data. Read [the skill PR workflow](docs/contributors/SKILL-PR-WORKFLOW.md) before proposing a native skill or external import.

## Conventions

- Write or update native skill instructions in `skills/<skill-name>/SKILL.md`. Use the template in `docs/contributors/SKILL-TEMPLATE.md`, keep frontmatter accurate and link supporting material from the step that needs it. Native contributions may use any language.
- For an external repository proposal, follow the `SOURCES.txt` format in `CONTRIBUTING.md`. Review provenance, ownership and license evidence before using imported content. Native imports use the same validator as direct contributions.
- Submit public skill contributions through `skills/`. Keep `skills_omni/` for derivatives proposed by the curated pipeline, and keep curated output out of native intake.
- Follow the module and test style in the workspace you change. Put shared catalog behavior in the shared package so CLI, API, MCP and A2A consumers get consistent results.
- Treat generated metadata, archives and rendered docs as build output. Update the source inputs and verify the regenerated diff. Read current counts from the generated data when documenting catalog size.
- If you change project branding or package identity, start from `data/project_identity.json` and run `npm run identity:check` and `npm run repo:metadata:print`.

## Testing

| Change | Check |
| --- | --- |
| Skill or taxonomy | `npm run validate` and `npm run taxonomy:report`. Review metadata warnings and generated changes. |
| JavaScript runtime | `npm run test:unit` for Vitest. `npm test` runs legacy, unit and CLI end-to-end suites. |
| CLI installer or terminal UI | `npm run test:e2e`, `npm run test:tui` for terminal behavior, and `npm run smoke` for the CLI. |
| Catalog search behavior | `npm run eval:search` to check the search baseline. |
| Docs, translations or registry generation | `npm run docs:render:check`, `npm run i18n:check` or `npm run registry:check` for the affected output. |

Run the focused check first. Before a PR, follow the validation sequence in `CONTRIBUTING.md`. `npm run pr:preflight` runs the build and test suite. Scanner availability depends on local configuration. Required CI job names are not verified.

## Security and publication

- Never commit `.env`, tokens, private keys, signing credentials or local assistant state. Keep the private enhancer checkout and its workspace out of the public repository.
- Review instructions, bundled scripts and assets from external sources as untrusted content. Use the catalog validation and review flow before installing or promoting a candidate.
- Preserve attribution and license information in native contributions and curated output. Keep scanner findings visible during review.
- Check the staged diff for secrets, unrelated regenerated files and changes to release or publication settings.

## Git and worktrees

- Use a dedicated branch in an isolated Git worktree for each development task. Confirm the base ref before creating the worktree. Keep the shared checkout and other sessions' branches and worktrees intact.
- Never run `git stash`, `git stash pop`, `git reset --hard` or `git push --force`. Compare against the base ref to review differences. Keep hooks enabled when installed.
- Before opening a PR, confirm the intended base tip passes the applicable CI checks and run the required local validation. If the base is red, report the failing check and keep the PR pending.
- Write commit messages without AI `Co-Authored-By` trailers or `Generated with ...` footers.
- At completion, commit all task changes and push the task branch to its remote. Confirm the remote branch contains the final commit, then remove your clean worktree with `git worktree remove`. If publication is outside the authorized scope or fails, preserve the worktree and report what is pending.
