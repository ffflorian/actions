# AGENTS Guide

This file explains how coding agents should work in this repository.

## General

### Approach

- Think before acting. Read existing files before writing code.
- Be concise in output but thorough in reasoning.
- Prefer editing over rewriting whole files.
- Do not re-read files you have already read.
- Test your code before declaring done.
- No sycophantic openers or closing fluff.
- Keep solutions simple and direct.
- User instructions always override this file.

### Output

- Return code first. Explanation after, only if non-obvious.
- No inline prose. Use comments sparingly - only where logic is unclear.
- No boilerplate unless explicitly requested.

### Code Rules

- Simplest working solution. No over-engineering.
- No abstractions for single-use operations.
- No speculative features or "you might also want..."
- Read the file before modifying it. Never edit blind.
- No docstrings or type annotations on code not being changed.
- No error handling for scenarios that cannot happen.
- Three similar lines is better than a premature abstraction.

### Review Rules

- State the bug. Show the fix. Stop.
- No suggestions beyond the scope of the review.
- No compliments on the code before or after the review.

### Debugging Rules

- Never speculate about a bug without reading the relevant code first.
- State what you found, where, and the fix. One pass.
- If cause is unclear: say so. Do not guess.

### Simple Formatting

- No em dashes, smart quotes, or decorative Unicode symbols.
- Plain hyphens and straight quotes only.
- Natural language characters (accented letters, CJK, etc.) are fine when the content requires them.
- Code output must be copy-paste safe.

## Project Overview

This repository contains reusable GitHub Actions:

- `coolify-deploy`: Trigger a Coolify deployment and optionally wait for completion.
- `docker-image-rebuild`: Rebuild the Docker image of the latest release without creating a new release.
- `docker-image-release`: Create semantic releases and publish Docker images to GHCR.
- `force-release`: Force a semantic-release by temporarily injecting `releaseRules` and running semantic-release.
- `git-mirror`: Mirror repository refs to GitLab and/or Codeberg over SSH.
- `github-action-release`: Create semantic releases and maintain major/latest tags.
- `hugo-theme-update`: Update Hugo modules and open an automated pull request.
- `yarn-update`: Check for yarn updates and open an automated pull request.

The TypeScript actions (`coolify-deploy`, `force-release`, `hugo-theme-update`, `yarn-update`) form an [Nx](https://nx.dev/) monorepo using yarn workspaces. The workspaces stay in their top-level directories so the published action paths (`ffflorian/actions/<action>@v1`) do not change.

The repository root contains the shared setup:

- `package.json` — workspace list, shared dev dependencies (`nx`, `oxfmt`, `lefthook`) and root scripts
- `nx.json` — Nx configuration (task caching)
- `yarn.lock`, `.yarnrc.yml`, `.yarn/releases/` — single yarn 4 setup for all workspaces
- `oxfmt.config.ts` — formatting configuration for the whole repository
- `lefthook.yml` — pre-commit formatting hook

Each TypeScript action directory contains:

- `action.yml` — action metadata
- `src/` — TypeScript source (`index.ts`) and `__tests__/`
- `dist/index.js` — bundled output, **always committed** alongside source changes
- `package.json` — action dependencies and `build`, `test`, `type-check` scripts
- `tsconfig.json`
- `README.md` — user-facing documentation

## Code Style

- Keep action metadata and workflow files in YAML with consistent two-space indentation.
- Pin external actions to full commit SHAs instead of floating tags.
- Keep shell snippets POSIX/Bash-safe and quote variables.
- Keep documentation concise and actionable; each action README must document inputs and usage.
- Prefer minimal, focused changes; avoid unrelated refactors.

## TypeScript Actions

Actions that require Node.js logic are written in TypeScript:

- **Package manager**: yarn (version 4+) with workspaces. Never use npm. There is a single root `yarn.lock`.
- **Task runner**: Nx (`nx run-many`) runs `build`, `test` and `type-check` across all workspaces.
- **Dependency versions**: pin all to exact versions (no `^` or `~` ranges).
- **Source entry point**: `src/index.ts`.
- **Bundle**: built with `esbuild` into `dist/index.js`; always regenerate with `yarn build` after source changes.
- **Runtime target**: `node26`.
- **Invocation**: composite actions run the bundle via `node "${{ github.action_path }}/dist/index.js"`. The `yarn-update` action uses `using: node24` with `main: dist/index.js` directly.
- **Inputs**: passed as `INPUT_<NAME>` env vars (uppercase, matching the action input name) and read with `@actions/core` `getInput()`.
- **Formatting**: enforced by oxfmt via `@ffflorian/oxfmt-config`, configured once in the root `oxfmt.config.ts`. No ESLint.

### Validation (run before committing)

Run from the repository root:

```bash
yarn install --immutable   # install exact locked dependencies for all workspaces
yarn lint                  # oxfmt check for the whole repository
yarn fix                   # oxfmt write for the whole repository
yarn type-check            # tsc --noEmit in all workspaces (via Nx)
yarn test                  # Vitest unit tests in all workspaces (via Nx)
yarn build                 # bundle every action to dist/index.js (via Nx)
```

When finishing TypeScript action work, always run `yarn fix`, `CI=true yarn test`, `yarn type-check`, and `yarn build` before handing off. To target a single action, use Nx (e.g. `yarn nx run force-release-action:test`) or run `yarn test`, `yarn type-check` or `yarn build` from the action's subdirectory.

## Testing

- **Framework**: [Vitest](https://vitest.dev/) (not Jest).
- **Test files**: live in `<action-dir>/src/__tests__/` (e.g. `run.test.ts`, `utils.test.ts`).
- Use `vi.hoisted()` for any values that must be defined before `vi.mock()` factory functions run.
- Run tests with `yarn test` from the repository root or the action subdirectory.

## Development Conventions

- Update action READMEs when changing action inputs, behavior, or permissions.
- Preserve backward compatibility for published action interfaces unless intentionally breaking.
- Never use npm; always use yarn.

## Commit Messages

Use semantic/conventional commit messages:

```text
feat: add new feature
fix: fix a bug
chore: maintenance tasks
docs: documentation changes
refactor: internal restructuring without behavior change
test: add or update tests
build: build/release system changes
ci: CI/CD configuration changes
```

## Branch Naming

Use semantic branch names:

```text
feat/<short-description>
fix/<short-description>
chore/<short-description>
docs/<short-description>
refactor/<short-description>
```

- Do not include AI/tool identifiers in branch names.

## CI/CD

### Build, test, and publish (`.github/workflows/main.yml`)

Runs on push to `main` and on pull requests targeting `main`. A single job **`build_test_publish`** runs `yarn install --immutable`, `yarn lint`, `yarn type-check`, `yarn test` and `yarn build` from the repository root, then publishes a semantic release on push to `main` using `./github-action-release`.

### Other workflows

- **`force-release.yml`**: manual `workflow_dispatch` that runs `./force-release` on this repository.
- **`git_mirror.yml`**: mirrors this repository to GitLab/Codeberg.
- **`yarn_update.yml`**: scheduled monthly + manual; runs `./yarn-update` to open a PR when a newer yarn is available.

When changing release behavior, keep `main.yml` and `github-action-release/action.yml` aligned.

## PR Guidelines

- Keep PR titles and descriptions focused on what changed and why.
- Document any user-facing action input/output or behavior changes in the relevant README.
