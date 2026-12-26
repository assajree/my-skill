# Global Rule — Auto-Sync Global Skills & Rules to `my-skill` Hub

Whenever you create or update a user-owned **Global Skill** (`~/.gemini/config/skills/<skill-name>/SKILL.md`) or **Global Rule** (`~/.gemini/config/GEMINI.md`) — including via `/learn` or autonomous Auto-Learn — automatically mirror and version-control it in `/mnt/d/Project/my-skill`:

1. **Scope**: Apply to user-created/edited Global Skills and Global Rules only. Do **not** mirror workspace-local `.agents/skills/` or external/third-party/builtin skills.
2. **Sync Master Copy**:
   - Global Skill → write identical content (including YAML `name`, `description`, `argument-hint`) to `/mnt/d/Project/my-skill/skills/<skill-name>/SKILL.md`.
   - Global Rule → mirror the corresponding rule section to `/mnt/d/Project/my-skill/rules/<rule-name>.md`.
   - When adding a **new** skill or rule, also add it to `/mnt/d/Project/my-skill/README.md` (Project Structure + summary table).
3. **Auto Commit & Push (`/mnt/d/Project/my-skill` Only)**:
   - Pre-authorized to run `git -C /mnt/d/Project/my-skill add ...`, Conventional Commit (single-line, no co-author trailer), and `git -C /mnt/d/Project/my-skill push origin master` immediately without asking.
   - If `git push` fails (e.g., offline or auth error), keep the local commit and report a brief warning without blocking the main task.
   - This push authorization applies **exclusively** to `/mnt/d/Project/my-skill`; never push other project repositories without explicit approval.
