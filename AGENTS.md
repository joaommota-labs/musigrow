# musigrow agent guide

## Choose tests for a change

Start with `git diff --name-only origin/main...HEAD` for the PR diff and `git status --short` for local work. For a merge commit, compare against its first parent. Check imports and callers with `rg`. If Codebase Memory is available and the call crosses modules, use it to identify indirect callers and verify them in source.

| Changed area or test | Focused check |
| --- | --- |
| Biome rules contract | `node --test scripts/biome-plugins.contract.mjs` |
| Application browser project | `yarn workspace musigrow-app cypress:open` |
| UI browser project | `yarn workspace musigrow-ui cypress:open` |

For shared changes or changes that cross test groups, run every affected suite defined by the project and its CI.
Use the existing integration or end-to-end gates for behavior that crosses service, data, or UI boundaries.
