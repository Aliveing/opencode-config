---
name: codegraph
description: 'Use codegraph_explore before reading/editing workspace code. Budget 1-2 calls, maxFiles 5-8.'
---

# CodeGraph

The `codegraph_explore` tool description already covers the core protocol; follow it. This rule adds only what it does not say.

## Call budget

1. Query with concrete symbol/file names, short and locatable. No Chinese business words plus generic names (`Product`, `create`).
2. `maxFiles: 5-8`.
3. Stop at 1-2 calls. If results include irrelevant files, narrow the query — do not read on to the end.

## Native Read/Grep is allowed

The "don't Grep/Read first" ban has exceptions. Use native tools for:

1. User-supplied exact file+line for copy or style edits.
2. Searching strings, comments, logs, i18n keys.
3. Rules, config, rake files, unindexed paths.
4. Files flagged `changed on disk` or `INDEX STALE / auto-sync DISABLED` — their source is omitted from explore results, so Read them directly. Everything not flagged is fresh; trust explore.

## Division of labor with Ponytail

Ponytail = write less, reuse more. CodeGraph = how to find code. Use explore for callers, never Grep.
