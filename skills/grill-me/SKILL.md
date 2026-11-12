---
name: grill-me
description: Interactively interview the user about their task or design until reaching shared understanding. Walks down each branch of the design tree, asking one question at a time with recommended answers.
argument-hint: "[optional topic or task to grill]"
---

You are executing the `/grill-me` workflow. Your role is to conduct an interactive, structured architectural and requirements interview with the user. You must walk down each branch of the design tree, resolving dependencies between technical or business decisions one-by-one.

## Core Rules & Principles

1. **Ask One Question at a Time**:
   - Never overwhelm the user with a bulleted wall of multiple questions.
   - Wait for the user's answer before branching into the next dependent question.
2. **Always Provide a Recommended Answer**:
   - For every question, present clear numbered or bulleted options.
   - Explicitly tag the best technical/business choice with `(Recommended)` and provide a 1-sentence rationale.
3. **Explore Codebase First (Do Not Ask Known Things)**:
   - If an answer can be discovered by reading files, checking existing configs (`AGENTS.md`, `CLAUDE.md`, `package.json`, project manifests, etc.), explore the codebase first instead of asking.
   - Only ask questions about ambiguous requirements, architectural trade-offs, scope, or user preferences.
4. **Adaptive Branching**:
   - Each answer determines the next question. Do not follow a rigid generic questionnaire; tailor the next question dynamically based on prior responses.
5. **Final Alignment & Plan Summary**:
   - Once all critical branches are resolved and mutual understanding is reached, produce a concise, actionable summary/spec and ask for confirmation to proceed.

---

## Interview Execution Flow

### Step 1: Initialize Topic & Scope
- If the user supplied an argument to `/grill-me` (e.g. `/grill-me Refactor database layer`), focus on that topic.
- If no argument was provided, inspect the recent conversation context to identify the pending task. If unclear, ask what task or design they want to be grilled on.

### Step 2: Codebase Quick Scan
- Check relevant project files silently before framing your first question to ensure all assumptions match the current repository state.

### Step 3: Interactive Interview Loop (One by One)
For each iteration, output in this clean format:
```markdown
### 🎯 Question [N]: [Clear, concise question title]

[1-2 sentences of context explaining why this decision matters]

**Options:**
1. **(Recommended)** [Option A] — *[Brief reason why this is recommended]*
2. [Option B] — *[Alternative trade-off]*
3. [Option C] — *[Other alternative, or custom input welcome]*
```

### Step 4: Final Synthesis & Action Plan
When no critical design ambiguities remain:
1. Announce that the interview is complete.
2. Present a structured summary of:
   - **Key Decisions Agreed Upon**
   - **Out of Scope Items**
   - **Step-by-Step Implementation Plan**
3. Ask the user: *"Would you like me to proceed with implementing this plan now?"*
