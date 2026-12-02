# Review Context Packet

## Acceptance criteria (review basis)

Ticket AI-5569: dotenvx-next: declare Node 24 in devEngines.runtime

- AC1: The root `package.json` declares `"devEngines": { "runtime": { "name": "node", "version": "24.x" } }` (no `onFail`) and `engines.node` `"24.x"`, the same string.
- AC2: Only the root `package.json` has `devEngines`. If another `package.json` has `engines.node` (none on 2026-11-16; re-check), set it to `"24.x"` too.
- AC3: In each CI file listed above, Node comes only from `actions/setup-node` v7 (v6.3 or later reads `devEngines.runtime`) with `node-version-file: 'package.json'`: no literal `node-version:`, no `.node-version` file, and no `pnpm/setup` `runtime:`. Keep the job's pnpm store cache and the repo's action-pinning style.
- AC4: Invariant: the Node major stays `24` in local dev and in CI. No build, deploy, or script path that read a changed or removed file or field breaks: before you change anything, check the Dockerfiles, `sst.config.ts`, CDK code and scripts for reads of `.node-version` or `engines.node`.
- AC5: Rollout step: list every place that runs `npm` or `npx` on a Node that does not come from `package.json` (Dockerfile base images, `docker-compose` files, git hooks, `package.json` scripts, shell scripts, CI jobs), with its Node major, in the PR description. npm 11 fails `npm install`, `npm run` and `npx` with `EBADDEVENGINES` when the major differs from `devEngines.runtime`, in pnpm repos too. If one differs from `24`, stop and ask the repo owner; the fix (for example, a Docker base image change) goes in a separate PR that merges first.
- AC6: Envoy run: do not change files under `.github/workflows/`. The Envoy GitHub App has no `workflows` permission, so GitHub refuses a push that changes them. Make all the other changes in the run, including composite actions under `.github/actions/`. For each workflow file that the criteria above change, put the exact change as a `diff` block in the commit message body and in the PR description. The reviewer pushes it to the PR branch before the merge. In an Envoy run, this replaces the workflow-file part of the criteria above.
- AC7: PR CI log shows that `actions/setup-node` resolved Node `24.x` from `package.json`.
- AC8: In a fresh checkout, `mise ls --current node` shows `24.x` from `package.json` (needs `idiomatic_version_file_enable_tools` to include `node`, which `ax doctor` sets after AI-5532).

Changed files in review scope (vs `origin/main`, pipeline artifacts filtered out):

- package.json

## Unified diff

```diff
diff --git a/package.json b/package.json
index 00c14b2..7374ad1 100644
--- a/package.json
+++ b/package.json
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
