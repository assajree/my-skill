---
name: phased-subagent-goal
description: >-
  Orchestrate long-running, multi-phase autonomous engineering and optimization
  tasks (such as `/goal` runs, iterative A/B performance tuning, or multi-stage
  refactors) by keeping the main agent as a lightweight Coordinator and spawning
  one sequential `self` subagent per phase with a fresh context window, fix-first
  regression handling, direct auto-learn updates, and metric-driven stop
  conditions. Use when executing multi-phase autonomous work or when isolating
  each phase in its own subagent to prevent context exhaustion.
argument-hint: "[phases / target metrics]"
---

# Phased Subagent Goal Orchestrator

Run long, multi-phase tasks cleanly without context bloat by separating **orchestration** (Main Agent) from **phase execution** (one fresh `self` subagent per phase).

## 1. Architecture & Sequential Invariant
- **Main Agent (Coordinator):** Reads only high-level project rules (`AGENTS*.md`), handoff docs, and compact subagent reports. Never reads large generated files, full profiler dumps, or bulky build logs into the Coordinator context.
- **One `self` Subagent per Phase:** Invoke via `invoke_subagent(TypeName="self", Model="inherit", Role="Phase <N> <Short Role>", Prompt=...)` so every phase starts with a 100% fresh context window.
- **Strictly Sequential (No Parallel Phases):** Never run two phases concurrently when they share a workspace, build directory, git branch, or target hardware device. Wait for the active phase subagent to finish, verify its clean state, terminate it (`manage_subagents(Action="kill", ConversationIds=[...])`), and only then spawn Phase `N+1`.

## 2. Mandatory Per-Phase Subagent Contract
Every phase brief sent by the Coordinator must instruct the subagent to complete all five steps before reporting back:

1. **Context & Constraints:** Load the project's `AGENTS*.md`, relevant domain skills (e.g. `r36h-gles-perf`), and current handoff/knowledge docs. Respect all project invariants (e.g. determinism, native resolution, no unauthorized `git push`).
2. **Measure → Implement → Verify:** Profile/measure first (never guess), implement atomic change(s), run correctness/shadow/visual verification, and collect clean A/B benchmarks on the target environment.
3. **Fix-First Regression Policy:**
   - If A/B regresses or verification fails, diagnose the root cause and attempt **1–2 targeted fixes** inside the phase.
   - If proven slower or unviable due to structural/hardware limits (e.g. L1 I-cache pressure, excess overhead), revert **only** the offending change, document it as `FALSIFIED` in the project knowledge doc, and continue with the remaining tracks.
   - Halt and report `HARD_BLOCK` to the Coordinator **only** for unrecoverable environment/device failures (unreachable target, broken toolchain, unfixable crash).
4. **Always Auto-Learn (Direct Update, No Pause):**
   - Whenever a phase uncovers a verified new gotcha, pitfall, or reusable workflow, immediately append a concise, non-duplicative entry to the relevant existing `SKILL.md` (e.g. `~/.gemini/config/skills/<domain>/SKILL.md`) and/or project `AGENTS*.md` without pausing for user confirmation.
   - If a matching master copy exists in `/mnt/d/Project/my-skill/skills/<domain>/SKILL.md`, mirror the same concise update there to keep the Skill Hub in sync.
   - List every auto-learned update in the phase completion report.
5. **Clean-State Gate & Atomic Commit:**
   - Restore any modified host/target services, governors, or temporary staging directories.
   - Export patches (if subrepos were modified), update the project knowledge doc and `CHANGELOG.md`, and make clean local atomic commit(s) (never push unless explicitly authorized).
   - Return a **compact structured report** to the Coordinator containing:
     - Metric deltas (before → after) and verification/screenshot status
     - Commits/patches created and clean `git status` confirmation
     - Auto-learned updates applied
     - Remaining headroom and top candidate tracks (with estimated ROI) for the next phase

## 3. Coordinator Loop & Stop Conditions
After each phase subagent completes:
1. Spot-check `git status` / `git log -n 3 --oneline` (and target device health if applicable).
2. Kill the finished subagent (`manage_subagents kill`).
3. Evaluate **Stop Conditions** (no fixed phase cap by default unless the user specifies one):
   - **Target Achieved:** All user-defined target metrics are met, OR the active bottleneck has hit an external/hardware ceiling (e.g. CPU `gap <= GPU rt + 3 ms`).
   - **Diminishing Returns:** The completed phase gained `< 3%` (or `< 1.0 ms`) AND profiling confirms no remaining high-ROI (`>= 2%`) tracks within project constraints.
   - **Hard Block / User Stop:** Unrecoverable failure or user cancellation.
4. **If NOT stopped:** Formulate the next phase (`Phase N+1`) from the latest measured profile/remaining tracks and spawn a fresh `self` subagent.
5. **If stopped due to Hard Block or User Cap with remaining headroom:** Write and locally commit `HANDOFF_PHASE<N+1>.md` (verified current state, remaining tracks, guardrails, and a copy-paste Starter Prompt) before finishing.

## 4. Final Coordinator Report & Optional Poweroff
- Present a concise consolidated summary across all completed phases (phase-by-phase metric table, verification status, commits/patches, and all Auto-Learn updates).
- If running under `/goal`, include `<!-- GOAL_COMPLETE -->` once every condition is satisfied.
- If the user requested shutting down the PC upon completion, follow the `bedtime-poweroff` skill **only after** all commits, clean-state checks, and the final summary are ready.

## 5. Graceful Stop & Mid-Run Pause Protocol
- **Cancel Deferred End-of-Goal Side Effects:** On any mid-run pause/stop, **skip** pre-authorized end-of-goal actions (e.g. `git push`, target-device `poweroff`, host `bedtime-poweroff`) unless the user explicitly asks to still run them.
- **Stop after current phase** (e.g., *"stop after this phase"*): Let the active phase subagent finish its verification, cleanup, and local commit, then write `HANDOFF_PHASE<N+1>.md` (locally committed), present the consolidated summary, and emit `<!-- GOAL_CANCELLED -->` (if under `/goal`).
- **Stop immediately** (e.g., *"stop now"*):
  1. Terminate the active phase subagent (`manage_subagents kill`).
  2. Restore target device/host hygiene immediately (kill stray test binaries, restore services/governors, remove temp staging dirs).
  3. Preserve unfinished work safely — never discard edits with `git reset --hard` unless explicitly requested:
     - Commit verified partial changes normally if clean, OR save unverified edits via `git stash push -m "wip: phase <N>"` / a clearly marked `wip(...)` commit.
  4. Write `HANDOFF_PHASE<N>_WIP.md` noting exact completed vs remaining work and how to resume, report status concisely, and emit `<!-- GOAL_CANCELLED -->` (if under `/goal`).
