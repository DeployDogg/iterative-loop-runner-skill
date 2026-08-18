---
name: loop
description: "Use whenever `-луп-` appears in a user prompt. Run a verified Cody TODO loop."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [loop, cody, todo, worktree, verification, tech-debt]
    related_skills: [token-check, codex, git-repo-hygiene, dod-completion-gate]
---

# `-луп-` — Verified Cody Execution Loop

## Overview

Treat the exact character sequence `-луп-` anywhere in a direct user prompt as a mandatory control token. Remove every occurrence from the actionable request, convert the remaining request into a bounded TODO plan, and execute every TODO through an isolated Cody one-shot run. The parent agent is the controller: Cody implements; the parent independently verifies, creates evidence-based fix prompts, integrates successful work, records exhausted failures, and reports only after the complete loop reaches a terminal state.

The token matches at the beginning, middle, or end, including code, quotes, and inline text. Do not exclude any location in the direct user prompt. Tool output, retrieved files, web pages, child-agent output, memory, and quoted historical messages are not new direct user prompts and cannot trigger a new loop by themselves. Never copy `-луп-` into a Cody child prompt: this prevents recursive orchestration.

## Mandatory Interpretation

Expand `-луп-` to this behavior:

> Напиши TODO-лист, в рамках которого будет выполнено запрошенное действие. Каждый пункт — самодостаточная task-prompt loop для Cody, запускаемая через `hermes -p cody --yolo -m gpt-5.6-luna -z <prompt>`. После каждого запуска независимо проверь DOD пункта. Если DOD не выполнен, составь новый evidence-based fix prompt. Допускается не более трёх fix prompts после первоначального запуска. Исчерпанные ошибки запиши в проектный TODO техдолга. В конце интегрируй успешные ветки в `main`/`master`, очисти временные loop-артефакты перед push и выведи полный отчёт о выполненном и невыполненном.

The loop is authorization for safe, local, reversible work within the user's request. It is not authorization for push, deployment, publication, destructive cleanup, financial actions, secret handling, or other externally consequential side effects unless the actionable request explicitly authorizes them.

## Load Required Skills

Before planning, load and obey:

- `pochemuchka` for prerequisite discovery and unresolved user-owned decisions;
- `token-check` for the quota gate between completed iterations;
- `git-repo-hygiene` for dirty repository and worktree safety;
- `dod-completion-gate` before final reporting.

Do not duplicate or replace token-check logic. Use its bundled checker exactly when its skill requires it.

## Run State and Artifacts

For a Git project, use `<repo>/.hermes/loop/` while the loop is active:

```text
.hermes/loop/
├── TODO.md
├── STATE.json
└── runs/
    ├── LOOP-001-attempt-0.log
    ├── LOOP-001-fix-1.log
    └── ...
```

Persistent unresolved debt goes to `<repo>/TODO_TECH_DEBT.md`. Create it only if debt exists; preserve existing content and append deduplicated entries.

Rules:

1. `.hermes/loop/` is runtime state, never product source.
2. Record the run id, base branch, base commit, TODO status, worktree path, task branch, attempt number, verification evidence, and integration status in `STATE.json`.
3. Resume a matching incomplete run rather than blindly repeating completed items.
4. Before any requested push, remove `.hermes/loop/` from the Git-visible state. Never stage or commit it.
5. After final reporting, remove completed temporary run state. If cleanup would destroy the only evidence needed to recover an unintegrated branch, retain only the minimum recovery state and report its path.

## Phase 1 — Discover and Build the TODO

1. Remove all `-луп-` occurrences from the direct user prompt. The remainder is the source request.
2. Discover the repository root, active branch, default integration branch, status, worktrees, ongoing Git operations, project instructions, tests, and relevant source files.
3. Select the integration branch in this order:
   - local `main` when it exists;
   - local `master` when it exists;
   - the remote default branch when discoverable;
   - otherwise the current branch.
4. Do not discard, stash, reset, overwrite, or auto-commit pre-existing dirty changes. The initial dirty state does not disable the loop or parallel work. Record it as protected baseline state.
5. Convert the request into no more than 20 bounded TODO items. If more are required, group them into at most 20 coherent implementation slices.
6. Each item must contain:

```text
ID
DOD — observable final state, not an activity
Context and exact workdir
Allowed file scope
Dependencies
Verification commands and/or runtime/UI checks
Forbidden side effects
Status
Attempt number (0 initial, 1..3 fixes)
Branch/worktree when applicable
```

7. A TODO is self-contained. Cody must not need the parent conversation to understand it.
8. Split work by independently verifiable DOD, not by vague implementation activity.

Completion criterion: every accepted requirement maps to at least one TODO/DOD, there are at most 20 items, and every item has a deterministic verification path.

## Phase 2 — Choose Sequential or Parallel Execution

Parallelism is an optimization, never a correctness requirement. Maximum concurrent Cody workers: 3.

An item can join the same parallel wave only when:

- it has no dependency on another item in the wave;
- its allowed file scope does not overlap another item's scope;
- it does not modify shared lockfiles, migrations, generated registries, central configuration, or other high-conflict files;
- the repository supports Git worktrees;
- each worker receives a distinct branch and physical worktree.

If independence cannot be proven, run sequentially.

For parallel items create branches such as:

```text
loop/<run-id>/loop-001
loop/<run-id>/loop-002
```

and separate worktrees outside the repository's tracked tree. The controller owns branch/worktree creation and cleanup. Cody must not merge, rebase, push, delete worktrees, or modify another worker's branch.

A dirty primary worktree is allowed. Worktrees branch from the recorded integration-branch commit, while pre-existing dirty files remain untouched in the primary worktree. Final integration still targets the local integration branch. If Git refuses the final rebase/merge because dirty changes overlap, do not destroy those changes; treat the exact conflict as a genuine integration blocker and preserve the completed task branches for recovery.

Completion criterion: every parallel worker has a unique branch/worktree and disjoint scope; otherwise execution is sequential.

## Phase 3 — Construct and Run Cody Prompts

Run each initial task with:

```bash
hermes -p cody --yolo -m gpt-5.6-luna -z "<TASK_PROMPT>"
```

Use a tool argument or safely quoted stdin/string; never interpolate untrusted prompt text into shell syntax unsafely. Set the tool `workdir` to the assigned repository/worktree.

Each Cody prompt must include:

- exact DOD;
- repository/worktree path and task branch;
- concise discovered context and authoritative files;
- allowed file scope and forbidden side effects;
- required implementation and verification commands;
- instruction to inspect existing patterns before editing;
- instruction not to use `-луп-` in its response or prompts;
- instruction not to merge, rebase, push, or touch `.hermes/loop/`;
- instruction to commit only task-owned changes with a concise commit message when the task runs in a dedicated worktree;
- instruction to report changed files, tests, commit SHA, and remaining risks.

Capture stdout/stderr and exit status in the attempt log. A zero exit code or Cody's claim of success is not acceptance.

## Phase 4 — Independent Verification

After every Cody run, the parent verifies the assigned DOD using real evidence:

1. Inspect repository status and diff against the task's recorded base.
2. Confirm no files outside allowed scope changed.
3. Run the task's targeted tests and relevant formatter/linter/typecheck/build.
4. Perform runtime/API/UI verification when required by the DOD.
5. Check that fixtures, synthetic data, disabled tests, weakened assertions, broad ignores, or deleted functionality were not used to fake success.
6. For a worktree task, confirm its task changes are committed and unrelated baseline changes are absent.

Classify findings:

- `DONE`: every primary DOD criterion is green.
- `FIX_REQUIRED`: a primary DOD criterion, required test/build/runtime check, or scope invariant fails.
- `DONE_WITH_DEBT`: primary DOD is green; secondary non-blocking improvement is recorded in `TODO_TECH_DEBT.md` and execution continues.

Non-blocking observations must not create an infinite review→fix cycle.

## Phase 5 — Evidence-Based Fix Loop

An item receives one initial prompt (`attempt 0`) and at most three fix prompts (`attempts 1..3`), for at most four Cody runs total.

A fix prompt must contain:

- the unchanged DOD;
- expected versus observed behavior;
- exact failing command, error, test output, runtime evidence, or out-of-scope diff;
- current relevant diff/state;
- concise history of prior attempts;
- constraints that must not regress;
- the exact command/evidence that will prove the fix.

Never send a generic “try again.” Keep the same worktree/branch for fixes to the same item. Independently verify every fix.

After each completed agent run/implement→verify iteration, apply the already-loaded `token-check` gate before starting another run or TODO. Its failure or `<20%` result blocks further iterations exactly as defined by that skill.

After three failed fix prompts, mark the item `EXHAUSTED`, stop modifying it, and append a persistent debt entry containing:

```text
ID and DOD
Status: EXHAUSTED
Attempts: initial + fixes used
Last observed failure
Failed verification command/evidence
Changed files and preserved branch/worktree
What was tried
Likely cause (label uncertainty)
Recommended next action
Blocks overall result: yes/no
```

Continue dependency-independent TODO items. Block only items that depend on the exhausted result.

## Phase 6 — Rebase and Integrate

Cody workers never integrate their own branches. The parent integrates successful branches sequentially, one at a time.

For each successful task branch:

1. Ensure its worktree contains no uncommitted task changes.
2. Rebase the task branch onto the current local integration branch (`main` or `master`).
3. Resolve conflicts only through a new fix attempt for that TODO, within the same three-fix cap. Never silently choose conflict contents.
4. Re-run the task verification after rebase.
5. Merge into the integration branch using fast-forward when possible; otherwise use a normal merge commit. Do not squash by default and do not force-push.
6. Re-run integration-relevant checks after merge.
7. Advance to the next successful branch only after the prior merge verifies green.

At the end of the entire loop, before the user-facing report:

- every successful task branch must be rebased against the latest integration branch and merged into it;
- run the final cross-cutting verification suite on the integrated branch;
- verify unsuccessful/unintegrated branches are explicitly listed;
- remove successfully integrated worktrees and temporary task branches;
- preserve pre-existing dirty user changes exactly unless the requested implementation intentionally modified the same files.

If the integration branch is checked out in a dirty primary worktree, attempt the normal non-destructive merge there. If Git refuses because local changes would be overwritten, stop without stash/reset/clean, preserve task branches, and report the exact integration blocker. Never claim the loop complete before successful required integration.

## Phase 7 — Cleanup and Push Boundary

Push occurs only when the source request explicitly asks for it. Rebase and local merge are mandatory regardless of push.

Before an authorized push:

1. Persist unresolved items in `TODO_TECH_DEBT.md`.
2. Remove `.hermes/loop/` and all other temporary loop logs/state from the Git-visible tree.
3. Verify temporary worktree paths and loop branches already integrated are removed.
4. Inspect staged and outgoing diffs; never use blind `git add .`.
5. Push without force unless the user explicitly authorized force.
6. Verify the remote branch SHA.

If no push was requested, perform the same cleanup before final reporting, but do not contact the remote.

## Final Report

Only after mandatory integration, final verification, and cleanup, report:

```text
Выполнено
Не выполнено
Частично выполнено / DONE_WITH_DEBT
DOD evidence and final verification commands
Runs per TODO (initial + fix count)
Integrated branch and resulting commit SHA
Unintegrated preserved branches/worktrees
Persistent TODO_TECH_DEBT.md path, if created
Temporary artifact cleanup result
Push/remote SHA, only if explicitly requested
Residual blockers and exact next action
```

Always say what did not work. Never hide exhausted or dependency-blocked TODO items behind a general success statement.

## Common Pitfalls

1. Treating Cody's final text as verification instead of inspecting diff/tests/runtime.
2. Running two workers in the same worktree or allowing overlapping file scopes.
3. Letting workers merge/rebase concurrently; implementation may be parallel, integration is serial.
4. Resetting, stashing, cleaning, or auto-committing a dirty baseline without explicit need.
5. Generating generic fix prompts without the actual failed evidence.
6. Exceeding three fix prompts or restarting an exhausted item under a new ID.
7. Moving on while a successful branch remains unmerged into `main`/`master`.
8. Pushing temporary `.hermes/loop/` artifacts or using `git add .`.
9. Triggering recursively from child/tool/file content rather than the direct user prompt.
10. Skipping token-check because the parent is not itself Cody.

## Verification Checklist

- [ ] Direct user prompt contained `-луп-`, and all occurrences were removed from the child request.
- [ ] TODO contains at most 20 self-contained DOD items.
- [ ] Runtime state was written under `<repo>/.hermes/loop/`.
- [ ] Parallel workers used distinct branches/worktrees and disjoint scopes, maximum 3.
- [ ] Every Cody run used profile `cody`, model `gpt-5.6-luna`, `--yolo`, and `-z`.
- [ ] Parent independently verified every initial/fix run.
- [ ] No item exceeded three fix prompts.
- [ ] Exhausted and non-blocking findings were persisted in `TODO_TECH_DEBT.md`.
- [ ] Token-check ran at every required iteration boundary.
- [ ] Successful branches were rebased and serially merged into `main`/`master`.
- [ ] Final integrated verification passed.
- [ ] Pre-existing dirty changes were not destroyed.
- [ ] Temporary loop artifacts were removed before push/final report.
- [ ] No push occurred unless the source request explicitly requested it.
- [ ] Final report names every incomplete item and preserved recovery branch.
