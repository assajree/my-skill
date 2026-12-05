---
name: bedtime-poweroff
description: >-
  Safely finish or pause overnight/bedtime agent runs on Linux (systemd) or
  Windows and schedule a verified 60-second delayed poweroff so the final summary
  is written and persisted in chat before the PC shuts down. Use whenever the
  user asks to shut down / power off the PC after finishing a task (e.g.,
  "ทำเสร็จแล้วปิดคอมให้ด้วย", "ปิดเครื่องนอน", "shut down when done").
argument-hint: "[optional delay e.g. 60s]"
---

# Bedtime Poweroff Runbook (Safe Overnight Shutdown — Linux & Windows)

Use this skill whenever the user asks the agent to shut down the computer after finishing work (e.g., going to sleep).

## 1. Core Behavioral Contract (Do & Don't)

1. **Never block overnight waiting for user input ("ติดอะไรค่อยถามตอนเช้าเลย")**:
   - If you hit a blocker, ambiguity, offline device, or failing test that requires a user decision, **stop immediately** — do **not** guess risky fixes and do **not** pause waiting for a reply all night.
   - Instead, summarize what succeeded, what is blocked, and the exact questions for the user to answer in the morning, then **still proceed to Section 2 (Schedule Verified Poweroff)**.
2. **Never auto-commit or auto-push Git changes**:
   - Unless the user explicitly asked to commit/push in the same request, **do not** run `git add`, `git commit`, or `git push`.
   - Capture `git status --short` (if inside a git repo) so the morning summary clearly lists any uncommitted files left in the working tree.
3. **Summary first, poweroff after (60-second grace period)**:
   - Schedule the 60-second delayed poweroff as the **very last tool call** right before outputting your final summary message (after all subagents/builds have finished or stopped cleanly).
   - This guarantees your full summary finishes streaming and is persisted in chat well before the PC powers off, while giving the user 60 seconds to read or cancel if they are still awake.
4. **Never use fragile background shell jobs (`nohup ... sleep ... &`)**:
   - Background child processes launched in an agent command shell are terminated when the command exits, silently failing to shut down the PC. Always use the OS-native scheduler below.

## 2. Pre-Flight & Verified 60s Poweroff Procedure

Detect the host OS automatically and run the matching procedure as the **final tool call**. Do **not** hide stderr (`>/dev/null 2>&1`).

### Linux (`systemd` Desktop)

```bash
set -euo pipefail

# 1. Flush all pending filesystem writes
sync

# 2. Verify logind grants passwordless poweroff (must return `s "yes"`)
CAN_POWEROFF=$(busctl call org.freedesktop.login1 /org/freedesktop/login1 org.freedesktop.login1.Manager CanPowerOff)
echo "CanPowerOff: $CAN_POWEROFF"
if [ "$CAN_POWEROFF" != 's "yes"' ]; then
    echo "ERROR: Cannot power off non-interactively ($CAN_POWEROFF)" >&2
    exit 1
fi

# 3. Warn if any active `shutdown` block inhibitor exists
systemd-inhibit --list --no-pager | grep -E 'shutdown.*block' && echo "WARNING: shutdown block inhibitor detected" || true

# 4. Clear any stale bedtime timer and arm a fresh 60-second transient user timer
systemctl --user stop agent-bedtime-poweroff.timer agent-bedtime-poweroff.service 2>/dev/null || true
systemctl --user reset-failed agent-bedtime-poweroff.timer agent-bedtime-poweroff.service 2>/dev/null || true

systemd-run --user \
    --on-active=60s \
    --unit=agent-bedtime-poweroff \
    --description="Agent bedtime poweroff" \
    /usr/bin/systemctl poweroff

# 5. Verify the timer is actively armed
systemctl --user list-timers --all agent-bedtime-poweroff.timer --no-pager
```

- **Cancel command (Linux)**: `systemctl --user stop agent-bedtime-poweroff.timer`

### Windows (PowerShell / CMD)

```powershell
# 1. Clear any previously pending shutdown (ignore exit 1116 if none active)
shutdown /a 2>$null

# 2. Schedule a 60-second delayed shutdown (survives shell exit natively)
shutdown /s /t 60 /c "Agent bedtime poweroff (run 'shutdown /a' to cancel)"
if ($LASTEXITCODE -ne 0) {
    Write-Error "ERROR: shutdown /s /t 60 failed with exit code $LASTEXITCODE"
    exit $LASTEXITCODE
}
Write-Output "Poweroff scheduled in 60 seconds (verified exit 0)."
```

- **Cancel command (Windows)**: `shutdown /a`

### Failure Handling
- If the pre-flight check or scheduling command fails, **do not claim the PC will shut down** — report the exact error clearly in your final message.

## 3. Final Morning-Handoff Message Format

Immediately after Section 2 succeeds, end your turn with a concise summary containing:
1. **Completed work**: What finished and key results/artifacts.
2. **Uncommitted files** (if in a git repo): Output of `git status --short` (confirming nothing was auto-committed).
3. **Open questions / blockers for the morning** (if any): Clear bullet points ready to answer when the user wakes up.
4. **Poweroff confirmation + cancel command**: Confirm the verified 60-second poweroff is armed and include the OS-appropriate cancel command (`systemctl --user stop agent-bedtime-poweroff.timer` on Linux, or `shutdown /a` on Windows).
