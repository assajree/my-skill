---
name: learn
description: Extract lessons, corrections, and guardrails from recent session interactions and propose structured updates to AGENTS.md (or custom skills) for Antigravity, Claude Code, and Codex.
argument-hint: "[optional context or specific rule to remember]"
---

You are executing the `/learn` workflow. Your mission is to persist reusable behaviors, corrections, constraints, and operational lessons from recent interactions into the project's rules or skills, primarily targeting `./AGENTS.md` so that it seamlessly applies to both **Antigravity**, **Claude Code**, and **Codex/ChatGPT**.

## Core Guidelines & Target Hierarchy

1. **Primary Target**: Project-level `./AGENTS.md` (shared knowledge/rules for all agents).
2. **Fallback Target**: If `./AGENTS.md` does not exist:
   - Check if `./CLAUDE.md` exists and whether the user prefers linking/migrating or creating `./AGENTS.md`.
   - Prefer creating or updating `./AGENTS.md` as the unified source of truth.
3. **Skills Target**: If the learned pattern represents an actionable multi-step tool chain, complex CLI flag combination, or domain-specific reusable procedure (rather than a universal guardrail/rule), classify it as a new or updated Skill under `.agents/skills/<skill-name>/` or `~/.claude/skills/<skill-name>/`.

---

## Step-by-Step Workflow

### Step 1: Analyze & Identify What to Learn
1. **Recent Interaction Review**:
   - Inspect the recent conversation history, user corrections, overrides, or errors (e.g., "no", "don't do that", "instead", "failed", "prefer X").
   - If the user passed an argument to `/learn` (e.g., `/learn always run synchronous commands`), use that as explicit input for what to capture.
2. **Root Cause & Scope**:
   - Focus on the underlying principle, architectural invariant, or universal constraint rather than surface one-off symptoms.
   - Avoid creating redundant rules if an existing rule already covers the intent.
3. **Verify Need**:
   - If no actionable or reusable lessons were found, inform the user clearly and stop.

### Step 2: Classify (Rule vs. Skill & Update vs. Create)
- **Rule (In `./AGENTS.md`)**: Strict behavioral guardrails, coding standards, prohibited practices, naming conventions, architectural boundaries.
- **Skill (In `.agents/skills/` or `~/.claude/skills/`)**: Multi-step procedural tasks, scripts, recipes, specialized tool usage.
- **Prefer Update**: If an existing section or rule in `./AGENTS.md` is relevant, update/expand that section instead of adding duplicate fragments at the bottom.

### Step 3: Present Learning Proposal (Interactive Review)
Before modifying any file, present a clear, structured proposal to the user:
```markdown
### 📝 Proposed Learning Update

- **Target File**: `./AGENTS.md` (or specific skill)
- **Category**: [Behavioral Rule / Architecture / Anti-Pattern / Standard]
- **Rationale**: [Brief explanation of why this was learned from the recent session]
- **Target Section**: [Existing heading or new heading]

#### Proposed Diff / Content:
```markdown
[Show exact markdown addition or modification]
```
```

### Step 4: Await Explicit Approval
- Ask the user to confirm, reject, or adjust the proposed changes.
- **DO NOT** write or modify `./AGENTS.md` or any file until the user explicitly agrees (e.g., "approve", "yes", "proceed").

### Step 5: Apply & Verify
- Once approved, perform surgical edits to `./AGENTS.md` (or write the skill file).
- Keep existing structure, indentation, and comments intact.
- Confirm completion with a brief summary of the applied rule.
