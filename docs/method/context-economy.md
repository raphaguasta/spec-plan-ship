# Context economy

Cost driver: **number of turns × context size**, not output length. Every main-session tool call re-reads the whole context. A subagent pays a small fixed cost instead. Keep the main session lean.

## Delegate vs do directly
| Delegate to a subagent | Do directly |
|---|---|
| ≥4 consecutive read/search/check calls | 1–3 calls |
| reading >~20k tokens when only the conclusion matters | needs exact text to edit or decide |
| repetitive edits over many files | depends on the conversation |
| browser work, screenshots | — |
Decisions, strategy, delicate code and final text stay in the main session.

## Before delegating
1. Can a script do it with no AI? Use the script.
2. Parts independent? Launch several subagents in one message (no shared files).
3. Batch small; ask for short output or output to a file.

## Enforcement (optional hook)
Warn on the 4th consecutive read-type call (shell/read/grep/glob/browser), block from the 8th; repeating the call passes. A subagent spawn or a new human message resets the count. A shell call marked `direct: <reason>` is never blocked.

## Command output
Filter before it enters context: `tail -20`, `grep -i error`, quiet flags, SQL `count(*)` or `limit`. Output is re-sent on every later call; keep only what the decision needs.

## Platform services
Use the service's CLI first (hosting CLI, DB CLI; read-only queries for DB). MCP/connector only when the CLI can't do it; tell the owner immediately so the CLI gets fixed afterwards.

## Images
Compare by script, no AI: download, perceptual hash, distance per pair, contact sheet. Never batch-read images into the model; above ~20 model-read images, get owner approval. One contact sheet, one read, for doubtful pairs. Perceptual hash finds the same photo (small distance), not the same object: combine with other fields (e.g. size, date). Per-source threshold: [TBC].

## Prompts for subagents
They start cold. Give: goal, absolute paths, exact sections to read, output format and length cap, what not to do, explicit `model` and `effort` (`model-routing.md`).

## Reading files
- Large file (rule of thumb: >~15 KB): `grep -n '^#' file`, then read with offset/limit for the section only. Whole file only if the task requires it.
- Logs: read the tail only (`tail -15`), never whole. Keep entries one line.
- Archive old log entries into dated files.
- CSV/large data: never read whole; `head`, `grep`, or a script.
- Ignore heavy vendored/cloned dirs via deny rules.
- Executor prompts list which sections to read; plans carry `reads:` per step.

## Sessions
- One big task per session. When done, the AI hands over a ready-to-paste prompt for a fresh session instead of chaining.
- Alarm at ~150k context: before it, decide compact (same task) or fresh session (new task).
- Topic change: clear. Long session: compact, ideally before stepping away while the cache is warm.
- Context cache expires after a while; resuming after a long pause with a large context re-writes it at a higher price. Compact or clear first if substantial work remains.
- Change model/effort only at session start.
- Compaction instruction to keep: current request and what remains, human decisions, files/branches/commits touched, errors and fixes, next steps. Drop: used tool output, file contents already read (keep path + finding), dead ends.

## Operational sessions
- Top-model session turned operational (≥5 consecutive CLI/log/curl calls): delegate the rest to a mid-tier subagent with goal + stop criterion, or switch the session model. A hook can nudge once per session on the 5th such call.

## Auto-compaction
- The threshold is a tunable setting. Measure where tokens go first (usually the main session dominates). Raising it trades per-turn cost for fewer lossy summaries. Value: team choice.

## Orchestrator discipline
- Read only the step list and open questions of a plan.
- Verify cheaply (log, `show --stat`, checkbox), do not re-run.
- Git ceremony was a measured cost driver: commit each step with a single script call, not many git commands.
- No screenshots in the main session; a subagent returns a short summary.

## Specialist agents
Thin agent definition (role, tools, output format, "read the playbook") + separate evergreen playbook with the method + one registry listing all agents. Method changes touch the playbook only.

## Keep notes cheap to load
- Short, dense notes written as context for an AI, not as manuals.
- Index file with one line per note; map of "where is what" in the root instruction file.
- Prefer editing an existing note over creating a near-duplicate.

## Measure
Track turns per session, share of sessions using subagents, and cost per model. If most sessions never delegate, the rule above is not being applied.
