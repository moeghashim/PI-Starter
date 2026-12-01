# pi-starter

Monorepo starter for solo maintainers shipping both deployable apps and publishable packages:
- TanStack Start app in `apps/web` with Nitro and Cloudflare Workers builds
- Shared package workspace in `packages/core`
- Append-only `progress.md` learning log for solo task memory
- Node 26 LTS, pinned by major in `.nvmrc`
- ESM TypeScript with strict checking, compiled by the native TypeScript 7 compiler in every workspace
- Biome formatting/linting (tabs, indentWidth 3, lineWidth 120)
- `pnpm run check` gates formatting, linting, and incremental type checking in parallel
- `pnpm run fix` explicitly applies formatting and lint fixes for review
- Fallow changed-code auditing for dead code, duplication, circular dependencies, and complexity regressions
- Optional max-lines-per-file check
- Harness-native agent skills in `.agents/skills/` (also exposed as `.claude/skills`) with vendored guardrail scripts
- Curated vendored Vercel agent skills for React and UI work
- Curated vendored Addy Osmani agent skills for context, testing, review, security, and ADR workflows
- Curated vendored Matt Pocock skills for architecture review and domain vocabulary
- Vendored Chrome DevTools memory-leak debugging skill
- Portable PStack skills for development and TStack skills for PR review and handoff
- Weekly grouped Dependabot updates for npm and GitHub Actions

Inspired by [badlogic/pi-mono](https://github.com/badlogic/pi-mono), [steipete/agent-scripts](https://github.com/steipete/agent-scripts), [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills), [mattpocock/skills](https://github.com/mattpocock/skills), [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp), [Fallow](https://github.com/fallow-rs/fallow), [TStack](https://github.com/t3dotgg/tstack), and [PStack](https://github.com/cursor/plugins/tree/main/pstack).

## Agent Rules

- Canonical source of agent instructions: `AGENTS.md` at repo root.
- Compatibility alias: `CLAUDE.md` is a tracked symlink to `AGENTS.md`; do not duplicate agent instructions across files.
- Keep tool-specific agent config optional and manual.
- Do not depend on symlink managers for this starter by default.
- Treat `progress.md` as solo operational memory for commits, releases, and deploys.
- Forks inherit `progress.md`; keep it tracked and continue appending project learnings in the fork instead of replacing the file.
- In `apps/web`, do not import `useEffect` directly. Prefer render-time derivation, event handlers, framework data loading, or `useMountEffect`.

## Setup

```bash
nvm install
nvm use
pnpm run doctor
pnpm install
pnpm run check
pnpm run test:app
pnpm test
pnpm run fallow:audit
pnpm run agent:check
```

If you switch between `arm64` and `x64`, or between Rosetta and native Node, run `pnpm run reinstall:clean` to refresh native dependencies.

This starter is used across `darwin-x64`, `darwin-arm64`, and Linux environments. Keep `node_modules` machine-local and rerun `pnpm install` or `pnpm run reinstall:clean` whenever native dependencies stop matching the current OS or CPU architecture.

Use `/pstack-work` to build and verify a change. Use TStack `full-stop` for PR review and handoff. Authenticate GitHub CLI with `gh auth login`. The TStack watcher uses Python 3. See [the agent workflow](./docs/agent-workflow.md) for publishing and checking pull requests.

## Host The Web App

`apps/web` is the default app target. Choose one default host for a fork and keep provider settings separate.

- Vercel: use `apps/web` as the Vercel root directory and `pnpm run build` as the build command. No custom `vercel.json` is required.
- Cloudflare: use the repository root in Workers Builds and `pnpm run deploy:cloudflare` as the deploy command. Cloudflare configuration lives in `apps/web/wrangler.jsonc`.
- Other hosts: choose a Nitro preset and follow [the other hosts guide](./docs/deploying-to-other-hosts.md).

GitHub Actions runs the required `Required checks` gate for pull requests and pushes to `main`. `Validation` runs checks, tests, agent guardrails, inline pull-request Fallow auditing, and path-gated upstream skill verification. `Web builds` builds both Nitro and Cloudflare outputs when app or package inputs change; hosting providers remain responsible for deployment packaging only.

`Required checks` is the status used by branch protection. It requires Ubuntu validation and web builds (when applicable). The committed route tree lets `pnpm run check` run on a fresh checkout.

In branch protection for `main`, require `Required checks` and `DCO`. Commits must carry a `Signed-off-by` trailer, and DCO only blocks merges once it is a required check.

```bash
pnpm run dev
```

See `docs/deploying-to-vercel.md` and `docs/deploying-to-cloudflare.md` for provider-specific setup.

## Publish A Package

Shared package code lives in `packages/core`. Release scripts still default to build, validate, and log a learning entry before any publish step.

## Fork Workflow

When you fork or create a repo from this template, run `pnpm run init:project --name <your-slug>` to rename the workspace packages, Worker name, and starter title, refresh `pnpm-lock.yaml`, and append a fork-boundary entry to `progress.md`. Keep `progress.md` tracked and continue appending project learnings instead of rewriting earlier entries.

## Agent Layer

- `agent/manifest.json` pins upstream source and vendored scripts.
- `agent/skills-manifest*.json` pin one curated upstream skill pack each: Vercel, Addy Osmani, Matt Pocock, and Chrome DevTools. Each vendors into `.agents/skills/`.
- `scripts/agent-sync.mjs` syncs allowlisted upstream files, verifies them against the pinned upstream commit, or verifies them offline against the manifest hashes (`verify-local`). See `docs/agent-skills.md` for how `agent:check` and `agent:verify-upstream` use these modes.
- `scripts/committer` provides safe path-scoped commits. It started from steipete/agent-scripts, which has since removed it, so it is now maintained here.
- `scripts/commit-with-progress.mjs` wraps path-scoped commits and appends a required learning entry to `progress.md`.
- `scripts/progress-log.mjs` appends structured learning entries to `progress.md`, one line per entry so `.gitattributes` can union-merge entries from parallel branches. See `docs/adrs/2026-11-21-merge-append-only-progress.md`.
- `scripts/progress-append-only-check.mjs` enforces append-only `progress.md` changes in pre-commit.
- `scripts/docs-list.mjs` validates docs front matter (`summary`, `read_when`) and prints a docs index without depending on `tsx`.
- `scripts/native-deps.mjs` and `scripts/preflight-native-deps.mjs` fail fast when native dependencies do not match the current machine.
- `scripts/test/*.test.mjs` are root regression tests (`pnpm run test:repo`) that `pnpm test` runs alongside workspace app tests (`pnpm run test:app`); they cover the pre-commit hook, version bumps, release safeguards, fork initialization, Cloudflare binding type generation, the CI gate configuration, and repository automation (the `progress.md` append-only check and parallel-branch merge, `scripts/sync-versions.js`, docs front-matter validation, `scripts/committer`, and the offline vendored-file verifier).
- `apps/web/scripts/cloudflare-typegen.mjs` regenerates `apps/web/cloudflare-env.d.ts` from `apps/web/wrangler.jsonc` through `pnpm run typegen:cloudflare`.
- `.agents/skills/` is the single skill directory that agent harnesses discover; `.claude/skills` is a tracked symlink to it. It holds the vendored packs plus the local workflow skills `/pickup`, `/handoff`, `/build-feature`, `/fix`, `/pstack-work`, and `/ship`.
- `.mcp.json` configures the `chrome-devtools` MCP server with memory debugging enabled for heap-snapshot capture.
- `scripts/pr-size.mjs` warns when a pull request changes more than 1,500 authored lines.
- `.fallowrc.json` declares intentional indirect entry points and keeps pull-request auditing scoped to new findings.
- `progress.md` is an append-only learning log for solo commits, releases, and deploys.
- `docs/agent-skills.md` explains which upstream skills are vendored and how to update them.
- `docs/architecture-decisions.md` defines the local ADR convention used when architectural choices should outlive the current session.

Use `/build-feature` for tracer-bullet feature delivery, `/fix` for end-to-end issue repair, and `/ship` for solo validation plus release/deploy handoff.

### Skill Packs

- Vercel (`react-best-practices`, `composition-patterns`, `react-view-transitions`, `web-design-guidelines`): UI-focused guidance for React, composition, interaction design, and transitions.
- Addy Osmani (`context-engineering`, `test-driven-development`, `code-review-and-quality`, `documentation-and-adrs`, `security-and-hardening`, `debugging-and-error-recovery`, `performance-optimization`, `observability-and-instrumentation`, `constraint-driven-development`, `browser-testing-with-devtools`): process-focused guidance for context setup, test discipline, review rigor, security, ADRs, debugging, performance, and observability.
- Matt Pocock (`improve-codebase-architecture`, `codebase-design`, `domain-modeling`, `grilling`): architecture-review guidance for module depth, seams, domain language, and testable interfaces.
- Chrome DevTools (`memory-leak-debugging`): memory-leak debugging guidance using the Chrome DevTools MCP heap snapshot tools.

PI Starter vendors only a small subset from each upstream source. The goal is to keep repo-local guidance pinned and stable without adopting an entire external workflow wholesale.

### Agent Commands

```bash
pnpm run doctor
pnpm run docs:list
pnpm run agent:check
pnpm run skills:verify
pnpm run skills:sync
pnpm run skills:sync --manifest agent/skills-manifest.mattpocock.json
pnpm run agent:verify-upstream
pnpm run fallow:audit
pnpm run reinstall:clean
pnpm run init:project --name my-app
pnpm run preview:cloudflare
pnpm run build:cloudflare
pnpm run deploy:cloudflare
pnpm run typegen:cloudflare
pnpm run commit:selective "chore: message" "path/to/file"
pnpm run commit:with-progress "chore: message" --learning "What changed and why it matters." -- "path/to/file"
pnpm run release:patch --learning "What we learned from this release."
pnpm run release:tag
pnpm run release:tag --publish
```

`agent:check` and `skills:verify` work offline. `agent:check` validates the agent symlinks, checks that the pnpm scripts referenced in `AGENTS.md` exist, and verifies vendored files against the manifest hashes. `agent:verify-upstream` also checks those hashes against the pinned GitHub commits. `skills:sync` and `agent:verify-upstream` cover every manifest by default. Pass `--manifest <path>` to target one.

Releases go through a pull request like any other change. On clean `main` matching `origin/main`, `pnpm run release:<patch|minor|major> --learning "..."` bumps versions on a `release/vX.Y.Z` branch, refuses a version whose tag already exists, validates the bumped tree, and makes one signed `chore(release): vX.Y.Z` commit. Push that branch to `origin` and open a pull request. After the pull request merges, run `pnpm run release:tag` from any clean checkout: it fetches `origin/main`, tags the merged `chore(release)` commit found there, and pushes only the tag. Rerunning it is safe. Add `--publish` to publish packages; that requires the checkout to be at the release commit. Nothing pushes `main` directly, so releases pass the same CI and DCO checks as every other change.

## Resources

Tooling and vendored skills this starter builds on:

- [TStack](https://github.com/t3dotgg/tstack) provides PR review and monitoring skills.
- [PStack](https://github.com/cursor/plugins/tree/main/pstack) provides engineering guidance for implementation and verification.
- [Fallow](https://github.com/fallow-rs/fallow) - pinned Rust-native analysis for unused code, circular dependencies, duplication, and complexity. `pnpm run fallow:audit` gates only findings introduced relative to `origin/main`; GitHub Actions runs the equivalent pull-request-aware audit inline inside `Validation`.
- [TanStack Start hosting](https://tanstack.com/start/latest/docs/framework/react/guide/hosting) describes deployment options for the app.
- [memory-leak-debugging skill](https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/main/skills/memory-leak-debugging) from the Chrome DevTools team - vendored agent skill for diagnosing frontend and Node.js memory leaks with heap snapshots. It requires the [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) server configured in [`.mcp.json`](./.mcp.json).

## Workspaces

- `@pi-starter/web`
- `@pi-starter/core`
