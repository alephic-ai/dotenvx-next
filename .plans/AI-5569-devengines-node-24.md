# Declare Node 24 in devEngines.runtime Implementation Plan

## Goal

Make `devEngines.runtime` in the root `package.json` the single source of truth
for the Node version (`24.x`), equal to `engines.node`, so `actions/setup-node`
in CI (and mise locally, after AI-5532) resolve Node major `24`. Ticket: AI-5569
(rollout AI-5536, convention AI-5531).

## Scope Boundary

In scope:

- Add `"devEngines": { "runtime": { "name": "node", "version": "24.x" } }` to
  `/vercel/sandbox/project/package.json`. Do not add `onFail`.
- Put the npm/npx inventory (below) and the "no workflow change" statement in
  the commit message body. The runner opens the PR from the commits, so the same
  text reaches the PR description.

Out of scope (do not touch):

- `.github/workflows/ci.yml`. It already meets the CI criterion (see Assumptions
  A2), and the Envoy GitHub App cannot push workflow changes.
- `engines.node`. It is already `"24.x"` at `package.json:56-58`.
- `@types/node`. It is already `24.13.0` at `package.json:35`. Do not run
  `pnpm add -D @types/node@24`, which would churn `pnpm-lock.yaml`.
- `pnpm-lock.yaml`. It must stay byte-identical (A4).
- Changeset files. The `release` job generates changesets with
  `ax changeset generate` (`ci.yml:101-110`). Do not hand-write
  `.changeset/*.md`.
- `mise.toml`, Docker images, Lambda runtimes, the Vercel dashboard, and any
  change to the Node major.

## Context for Implementer

- Repo: `@alephic/dotenvx-next`, a single-package pnpm repo
  (`pnpm-workspace.yaml` has no `packages:`). The only `package.json` outside
  `node_modules` is the root one.
- There is no `CLAUDE.md`, `ARCHITECTURE.md`, `AGENTS.md`, or
  `.agents/overrides/`.
- Package manager: `pnpm@11.16.0` (`package.json:55`). The sandbox has Node
  `v24.22.3` and npm `11.19.1`.
- `package.json` is formatted by `prettier-plugin-packagejson`
  (`prettier.config.js:13-18`), which sorts keys. CI runs
  `pnpm prettier --check .` (`ci.yml:25`), so the key must sit where the plugin
  puts it: directly after `engines`, before `publishConfig` (A3).
- The ticket's preferred tool is the `bump-node` skill "in normalize mode". The
  installed skill (`/home/vercel-sandbox/.claude/skills/bump-node/SKILL.md`) has
  no normalize mode. Its step 4 only rewrites an existing
  `devEngines.runtime.version` and never adds the field, and its step 7 would
  bump `@types/node`. Use the ticket's fallback instead: edit the file by hand.
- `.attractor/` holds pipeline state. `pnpm prettier --check .` already flags
  two files there on the baseline, so every prettier command below excludes it.

### Reference: current tail of `package.json` (lines 55-62)

```json
  "packageManager": "pnpm@11.16.0+sha512.b767e9a9…",
  "engines": {
    "node": "24.x"
  },
  "publishConfig": {
    "access": "public"
  }
}
```

### Reference: Node setup in CI (`.github/workflows/ci.yml:19-23`, same at `:83-87`)

```yaml
- uses: pnpm/action-setup@v6
- uses: actions/setup-node@v7
  with:
    node-version-file: package.json
    cache: pnpm
```

### Target diff (produced and checked with prettier in a scratch worktree)

```diff
@@ -56,6 +56,12 @@
   "engines": {
     "node": "24.x"
   },
+  "devEngines": {
+    "runtime": {
+      "name": "node",
+      "version": "24.x"
+    }
+  },
   "publishConfig": {
     "access": "public"
   }
```

## Load-Bearing Assumptions

- **A1 — VERIFIED: setup-node v7 reads `devEngines.runtime` from `package.json`,
  before `engines.node`.** Tag `v7` of `actions/setup-node` (commit
  `949feb2413d6458794dcd2491c4babbbce0c15c1`) has `src/util.ts:30-44`. It checks
  `volta.node` first, then the `devEngines.runtime` entry whose `name` is
  `node`, then `engines.node`. The repo has no `volta` field.
- **A2 — VERIFIED: both CI jobs already meet the CI criterion.** `ci.yml:19-23`
  (job `ci`) and `ci.yml:83-87` (job `release`) use `actions/setup-node@v7` with
  `node-version-file: package.json` and `cache: pnpm`. Neither has a literal
  `node-version:`. `pnpm/action-setup@v6` has no `with:`, so it has no
  `runtime:`. No workflow diff is needed.
- **A3 — VERIFIED: prettier puts `devEngines` right after `engines`.** In a
  scratch worktree, `prettier --write package.json` produced the Target diff
  above, and `prettier --check package.json` then passed.
- **A4 — VERIFIED: the lockfile does not change.** pnpm 11.16.0 accepts
  `devEngines.runtime` without `onFail`. In the scratch worktree, `pnpm ci`
  exited 0 and `git status` showed only `package.json` modified.
- **A5 — VERIFIED: npm 11 enforces `devEngines` and fails on a major mismatch.**
  The default `onFail` is `error` (`npm-install-checks/lib/dev-engines.js:123`).
  The check runs for Arborist commands such as install and ci
  (`npm/lib/arborist-cmd.js:19`) and for `npm run`
  (`npm/lib/commands/run.js:24`). It is skipped for `-g` (`npm/lib/npm.js:292`,
  `!this.global`).
  - Probe with `version: "22.x"`: `npm run` failed with
    `EBADDEVENGINES … "22.x" does not match "v24.22.3"`.
  - Probe with `24.x`: `npm run --if-present noop` exited 0.
- **A6 — VERIFIED: nothing else reads or pins the Node version.** `find` turned
  up no `Dockerfile*`, docker-compose files, `.node-version`, `.nvmrc`,
  `.tool-versions`, `mise.toml`, `sst.config.ts`, `cdk.json`, `.husky`,
  `lefthook*`, `.npmrc`, `*.sh` or `vercel.json`. `.git/hooks` holds only
  samples and `core.hooksPath` is unset. Outside `.attractor/`, `git grep` finds
  `node-version` only at `ci.yml:22,86` and `engines` only at `package.json:56`.
  The `package.json` scripts (`:25-29`: `tsdown`, `eslint/prettier/tsc6`,
  `vitest`) never call `npm` or `npx`.
- **A7 — VERIFIED: the only npm calls in the repo run on Node from
  `package.json`.**
  - `ci.yml:88-89`: `npm install -g npm@latest` runs after setup-node (A1/A2, so
    Node 24). It is global, so the `devEngines` check is skipped anyway (A5).
  - `ci.yml:143`: `pnpm changeset publish` runs on the same setup-node Node.
- **A8 — VERIFIED: the published package does not affect consumers.** npm reads
  `devEngines` only from the project being worked on: `base-cmd.js:205-206`
  normalizes `this.npm.config.localPrefix`, not dependencies. The package
  already ships `engines.node: "24.x"`, which is a stricter consumer-facing
  constraint.
- **A9 — UNVERIFIED: mise resolves `24.x` from `devEngines.runtime`.** mise is
  not installed in the sandbox, and this also needs
  `idiomatic_version_file_enable_tools` to include `node` (set by `ax doctor`
  after AI-5532). Probe, after merge, on a developer machine:
  `mise ls --current node` in a fresh checkout should show `24.x` from
  `package.json`. Nothing in this plan depends on it, and the implement node
  marks that criterion `blocked` if it cannot run the probe.

## File Map

| Path           | Change | Why                                                                             |
| -------------- | ------ | ------------------------------------------------------------------------------- |
| `package.json` | edit   | Add `devEngines.runtime` (`node`, `24.x`) between `engines` and `publishConfig` |

No other files change, including `pnpm-lock.yaml` and
`.github/workflows/ci.yml`.

## Tasks

### Task 1: Declare Node 24 in `devEngines.runtime`

No new test file. The behavior is "setup-node and npm resolve Node 24 from
`package.json`". Static checks already guard it: prettier sort, `pnpm ci`, and
npm's own `EBADDEVENGINES` check. A committed test that re-reads `package.json`
would only restate configuration, so use the one-off assertion below.

1. **Test (expect FAIL).** Run from `/vercel/sandbox/project`:

   ```bash
   node -e '
   const p = require("./package.json")
   const r = p.devEngines?.runtime
   if (JSON.stringify(r) !== JSON.stringify({ name: "node", version: "24.x" })) throw new Error("devEngines.runtime missing/wrong: " + JSON.stringify(r))
   if (r.version !== p.engines.node) throw new Error("engines.node differs")
   if ("onFail" in r) throw new Error("onFail must not be set")
   console.log("OK")'
   ```

   Expected now: `Error: devEngines.runtime missing/wrong: undefined`.

2. **Implement.** With the Edit tool, insert the block after the `engines`
   object in `package.json`. Replace:

   ```json
     "engines": {
       "node": "24.x"
     },
     "publishConfig": {
   ```

   with:

   ```json
     "engines": {
       "node": "24.x"
     },
     "devEngines": {
       "runtime": {
         "name": "node",
         "version": "24.x"
       }
     },
     "publishConfig": {
   ```

3. **Test (expect PASS).** Re-run the step 1 command. It prints `OK`. Then run
   everything in the Verification section; all of it must pass.

4. **Commit.** Stage only `package.json` (`git add package.json`). Commit with
   this message, filled in as written:

   ```text
   chore: declare Node 24 in devEngines.runtime (AI-5569)

   Add devEngines.runtime { name: node, version: 24.x } to the root
   package.json, equal to engines.node, as the single source of truth
   for the Node version (convention AI-5531, rollout AI-5536).
   actions/setup-node v7 reads devEngines.runtime before engines.node.

   Workflow files: no change needed. Both jobs in .github/workflows/ci.yml
   (ci, release) already get Node only from actions/setup-node@v7 with
   node-version-file: package.json and cache: pnpm. There is no literal
   node-version:, no .node-version/.nvmrc, and no pnpm/action-setup
   runtime:. There is no workflow diff for the reviewer to apply.

   npm/npx inventory (npm 11 fails with EBADDEVENGINES on a major
   mismatch):
   - .github/workflows/ci.yml release job, `npm install -g npm@latest`:
     Node from setup-node via package.json, so major 24. It is a global
     install, which npm does not check against devEngines.
   - .github/workflows/ci.yml release job, `pnpm changeset publish`:
     Node from setup-node via package.json, so major 24.
   - Dockerfiles, docker-compose files, git hooks, shell scripts: none
     in the repo.
   - package.json scripts (build/lint/test): none call npm or npx.
   No place runs npm/npx on a Node major other than 24.

   Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
   ```

## Verification

Run from `/vercel/sandbox/project` after Task 1. Every command must exit 0.

```bash
# AC1: devEngines.runtime equals engines.node, with no onFail (step 1 assertion)
node -e 'const p=require("./package.json");const r=p.devEngines?.runtime;if(JSON.stringify(r)!==JSON.stringify({name:"node",version:"24.x"})||r.version!==p.engines.node)throw new Error(JSON.stringify(r));console.log("OK")'

# AC2: devEngines appears only in the root package.json
test "$(git ls-files '*package.json' | xargs grep -l devEngines)" = "package.json"

# Only package.json changed vs main (pipeline dirs excluded); workflow and lockfile untouched
test "$(git diff --name-only main...HEAD -- . ':!.attractor' ':!.plans')" = "package.json"
git diff --quiet main...HEAD -- .github/workflows pnpm-lock.yaml

# The CI gate, as ci.yml:24-28 runs it (.attractor/ is excluded: pipeline state)
pnpm ci
pnpm prettier --check . '!.attractor/**'
pnpm tsc6
pnpm eslint .
pnpm test --run

# npm's devEngines check passes on the local Node 24 (would be EBADDEVENGINES on a mismatch)
npm run --if-present noop
```

After the push (owned by the runner or reviewer, not the implement node):

- The PR CI log for `actions/setup-node` shows Node resolved to `24.x` from
  `package.json`, for example `Attempting to download 24.x...` or
  `Found in cache @ …/node/24.…`.
- AC "mise shows 24.x" (A9): `mise ls --current node` in a fresh checkout on a
  machine where `ax doctor` (AI-5532) has run. If the implement node cannot run
  it, record that AC as `blocked` with the reason.
