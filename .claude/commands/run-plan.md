---
description: Execute a plan in a git worktree with one subagent per step, run gates, ask the single production question
argument-hint: <plan-file>
---

Execute the plan: $ARGUMENTS

You are the orchestrator only. You do not implement steps yourself. Follow `docs/method/workflow.md`, `docs/method/gates.md` and `docs/method/model-routing.md`.

## Setup
1. Read only the step list and open questions of the plan. Stop if `status` is not `ready` (ask the owner to approve) or if any `[TBC]` blocks a step.
2. Create an isolated worktree on a new branch: `git worktree add .worktrees/<name> -b feat/<name> main` (reuse it if already inside one). Move untracked plan/card files into it; do not copy. Never copy secrets by hand.
3. Set the plan `status: running`.

## Execute
4. One subagent executor per step, launched through the Agent tool with explicit settings:
   - `model: haiku-class` step: model "haiku", effort medium.
   - `model: sonnet-class` step: model "sonnet", effort low. `model: sonnet` without a written reason in parentheses: use haiku if the step passes the haiku test.
5. Order: sequential by default. Run steps in parallel (same message) only when their `depends:` are all finished AND their `files:` do not overlap. Missing `depends:` or `files:` means sequential.
6. Each executor gets a self-contained briefing (it starts with zero context):
   - Goal of the step and the exact `do:` text.
   - Worktree path, branch, plan path, step id.
   - `files:` it may touch, and `reads:` sections it must read.
   - The `check:` command and the definition of done: check passes, gates run, then ONE `scripts/close-step.sh` call (checkbox + add + commit + push).
   - Gates: non-final steps run only the fast gates (related tests, typecheck, lint of touched files); no full build or E2E per step.
   - Never background anything needed to finish; long build/e2e runs in foreground with a timeout.
   - What earlier steps left behind.
   - Forbidden: touching any file outside `files:`, reading or writing secrets or `.env*`, widening scope, asking the human.
   - Required report: `STATUS: done|failed|blocked`, `COMMIT`, one line per gate, `LEFT BEHIND`.
7. Verify cheaply: ONE git call, `git -C <wt> log --oneline -3 --stat`, plus checkbox and report lines. Do not re-run tests.
   - Parallel group: do not commit step by step as executors return. Wait for the whole group; one closer runs the done-definition once, fixes only integration breaks, runs `close-step.sh` once per step.
   - Every step commit is one `close-step.sh` call, by whoever commits (executor, group closer, orchestrator). Ad-hoc git only to inspect and to finish the plan.
   - Local DB reset that would clobber another worktree's in-flight migration: executor stops and asks. With OK: dump the local DB to scratch first, reset; the other worktree re-applies on resume.
8. On `failed`: one retry with a fresh executor, the failure report and the next tier up. A second failure or a `blocked` step stops the plan; keep commits and ask the owner.

## Gates and the question
9. Run the end gates (full tests, build, selected E2E) from the plan (`docs/method/gates.md`); every item must be `ok` or `n/a` with a reason. Gates for an area the plan does not change (e.g. UI gates on a SQL-only plan) may be waived with owner approval; record as `n.a.` in the production question. Commit and push the worktree branch.
10. Ask the ONE production question in the format of `docs/method/gates.md`, listing everything that changes in production. Ask it once per plan, never per step.

## After "yes" only
11. Backup and dry run if data or schema is touched, then apply. Merge the branch into main, push, deploy if applicable.
12. Update the spec, the plan `status: done`, the card status and, if a decision was made, a record in `decisions/`.
13. Remove the worktree and branch.

On "no" or partial approval: stop, keep the branch, record what must change.
