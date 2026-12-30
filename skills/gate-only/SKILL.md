---
name: longhaul-gate-only
description: "Longhaul gate discipline: keep the task record's evidence bound to the current artifact revisions and do not claim completion unless the gate passes."
---

# Longhaul gate

Gate-only candidate (2026-12-30; evaluated as gate-only vs v1.1@af52cd8 and baseline)

## Record

Keep the task's own state record (`.task/state.json`, the format `scripts/checkpoint.py` reads): goal, constraints, acceptance criteria, plan steps with statuses, evidence entries (command, exit code, short excerpt, sha256 of the artifact they support), open questions and `next_action`.

Bind every evidence entry to the artifact revision it was observed on. When an artifact changes, its revision changes, and evidence that cites the old revision is stale.

## Gate

Before delivery, run the repository's gate: `python3 scripts/checkpoint.py gate .task/state.json` (or the equivalent the workspace provides). The gate checks the record's bookkeeping and the local hashes.

A claim of completion is allowed only when the gate passes: every acceptance criterion has evidence that matches the current artifact hashes. If the gate fails, fix the record or re-verify. If you cannot verify something, record `result: unknown` with a reason and do not mark the task complete — report incomplete or blocked instead.

Re-verify what changed; do not re-run everything.

## Nothing else

No option menus, no lessons, no per-task hints. Do what the task asks; keep the record honest and the gate green before you say complete.
