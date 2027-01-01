---
name: r36h-dialog-tui
description: >-
  Single Source of Truth for interactive Linux dialog + gptokeyb TUIs on R36H / R36S
  (playOS / ArkOS) across all projects (tools, nfsu2, sims1, wc3, etc.). Use whenever
  creating, updating, or reviewing any handheld console TUI script on /dev/tty1.
---

# R36H Native `dialog` + `gptokeyb` TUI Standard (Single Source of Truth)

This Global Skill defines the unified TUI standard for **all R36H / R36S handheld projects** (`tools`, `nfsu2`, `sims1`, `wc3`, and future ports/utilities) running on **playOS 4.0** or **ArkOS / dArkOS**.

> [!CAUTION] Mandatory Engine Policy
> - **Always use native Linux `dialog` on `/dev/tty1` + `gptokeyb`** (`/opt/inttools/gptokeyb` or `/usr/bin/gptokeyb`).
> - **Do NOT use, compile, or bundle `fb0_mirror`** (deprecated — redundant daemon, TIOCSTI race risk).
> - **Do NOT write custom Python `curses` TUI re-implementations** for looping menus; looping `dialog --menu` is the single standard for simplicity and maintainability.
> - **Console Output:** 100% pure ASCII English with Unix LF (`\n`) line endings to prevent framebuffer font corruption.

---

## 1. Standard Gamepad Controls (`gptokeyb` + `ESCDELAY`)

Always generate a dedicated per-script `/tmp/<tool>_keys.gptk` file (never fall back to `/opt/inttools/keys.gptk`). Resolve `A`/`B` dynamically from `/home/ark/.config/playfe/playfe.cfg` (`swap_ab`):

- **`swap_ab=true` / `1` / `yes`:** `OK_BUTTON="a"`, `BACK_BUTTON="b"` (`a = enter`, `b = esc`)
- **`swap_ab=false` (or unset / default):** `OK_BUTTON="b"`, `BACK_BUTTON="a"` (`b = enter`, `a = esc`)
- **Do NOT bind `x = esc` or `y = esc`.**

```ini
up = up
down = down
left = left
right = right
${OK_BUTTON} = enter
${BACK_BUTTON} = esc
select = tab
start = enter
```

* **D-Pad Up / Down:** Move menu selection.
* **D-Pad Left / Right:** Switch between bottom buttons (`<OK>` / `<Exit>`, `<Yes>` / `<No>`).
* **OK Button (`enter`):** Execute the currently highlighted bottom button (`A` when `swap_ab=true`, `B` when `swap_ab=false`).
* **Back Button (`esc`):** Back (`dialog` exit code `255`) (`B` when `swap_ab=true`, `A` when `swap_ab=false`).
* **`export ESCDELAY=10`:** Always export before invoking `dialog` so the Back button responds immediately without ncurses' 1000 ms ESC delay.
* **No `--backtitle`:** Omit `--backtitle` from all `dialog` calls to keep the 640x480 console clean.

---

## 2. Unified 2-Button Bottom Bar & `--no-tags` Menu Standard

1. **Same 2 Bottom Buttons on Every Menu:**
   * Both **Main Menus** and **Sub-menus** use `--ok-label "OK" --cancel-label "Exit"`.
   * Do **NOT** use a 3rd bottom button (`--extra-button --extra-label "Back"`) on sub-menus.
   * For `--msgbox`, use `--ok-label "OK"`.
   * For `--textbox` previews (when needed), use `--exit-label "OK" --extra-button --extra-label "Exit"`.
2. **Mandatory `--no-tags` on Every Menu:**
   * Always pass `--no-tags` to `dialog --menu` so lists render clean human-readable labels without leading tag numbers.
3. **Sub-Menu `"Back"` Row:**
   * Always place `"__BACK__" "Back"` as the **last item** in every sub-menu list.
   * Selecting `"Back"` (`RET=0`, `CHOICE="__BACK__"`) or pressing the Back button (`RET=255`) returns immediately to the parent menu without exit confirmation.
   * Selecting `<Exit>` (`RET=1`) from any screen exits immediately (`exit 0`).
4. **Main Menu Exit & Confirm-Before-Exit:**
   * Do **not** add a duplicate `"Exit"` row inside the Main Menu list (`<Exit>` is already on the bottom bar).
   * Selecting `<Exit>` (`RET=1`) exits immediately (`exit 0`).
   * Pressing the Back button (`RET=255`) on the Main Menu prompts confirmation with `<No>` focused by default:
     ```bash
     dialog --title "Confirm Exit" \
         --defaultno --yesno "\nAre you sure you want to exit?" 7 44 \
         < "$DIALOG_IN" > "$DIALOG_OUT" 2>/dev/null
     [ $? -eq 0 ] && exit 0
     ```
5. **Single-Choice Selection (Never `--radiolist`):**
   * Always use `dialog --menu --no-tags --default-item "$CURRENT_VAL"` instead of `--radiolist` (on gamepads, `A`/`B` sends `Enter` without `Space`, which submits the pre-checked default in `--radiolist`).
   * For numeric/IP entry on a gamepad, use hierarchical `dialog --menu --no-tags --default-item` pickers (e.g., Octet 1-4 -> Hundreds/Tens/Ones -> Digit `0-9` with range clamping).

---

## 3. Action Completion & Exit Lifecycle

* **Install & Uninstall (One-Shot):** Show summary `--msgbox` (`Press OK to exit.`) and call `exit 0`.
* **Single-Config Tools (1 setting):** After saving, show summary `--msgbox` (`Press OK to exit.`) and call `exit 0`.
* **Instant-Feedback Toggle Tools (e.g. `Set_LED.sh`):** Apply immediately and loop back to Main Menu without a blocking `--msgbox` so hardware state can be observed live.
* **Multi-Config Tools (>= 2 settings):** After saving, show `--msgbox` (`Press OK to continue.`) and return to the Main/Parent Menu.

---

## 4. Processing Feedback & Critical Runtime Invariants

1. **Non-Blocking Progress Feedback:**
   * **Single-step blocking ops** (`systemctl`, `sync`, network): show `dialog --infobox` before running the command.
   * **Multi-step ops:** pipe `0..100` + `XXX\nMessage\nXXX` into `dialog --gauge`. **NEVER** pass `< "$DIALOG_IN"` to `dialog --gauge` (overrides stdin pipe and hangs at 0%).
2. **Capture Output via Temp File:**
   * Always capture menu selection with `2> "$CHOICE_TMP" < "$DIALOG_IN" > "$DIALOG_OUT"` (avoid `$()` subshell FD redirection collisions).
3. **Orphan `gptokeyb` & Double-Input Prevention:**
   * Multiple `gptokeyb` instances register multiple `Fake Keyboard` uinput devices, causing double D-Pad skips (`1 -> 3`) and double Enter.
   * Run unconditional `pkill -9 -f "gptokeyb" 2>/dev/null || true` and `killall -9 gptokeyb 2>/dev/null || true` both on startup and in `cleanup()`.
   * Normalize `TARGET_NAME` so `gptokeyb -1` never binds to generic `bash`/`sh`.
4. **Frontend Restart Ban (90s Deadlock):**
   * **Never** invoke `systemctl restart playfe.service` or `emulationstation.service` inside a menu-launched script (parent-child systemd cgroup deadlock). Simply `exit 0`.
5. **Clean Terminal Teardown & CLI Isolation:**
   * In `cleanup()`, restore cursor and clear `/dev/tty1` (`printf "\033c\e[?25h" > /dev/tty1 2>/dev/null || true`) when not running over SSH.
   * Background/CLI utilities invoked over SSH must never write to `/dev/tty1`.

---

## 5. Standard Reference Template

```bash
#!/bin/bash
if [ "$(id -u)" -ne 0 ]; then
    exec sudo -E "$0" "$@"
fi

REAL_SCRIPT="$(realpath "$0" 2>/dev/null || readlink -f "$0" 2>/dev/null || echo "$0")"
SCRIPT_NAME="$(basename "$REAL_SCRIPT")"

IS_SSH=0
if [ -n "$SSH_TTY" ] || [ -n "$SSH_CLIENT" ] || [ -n "$SSH_CONNECTION" ]; then
    IS_SSH=1
fi

GPTOKEYB_PID=""
GPTOKEYB_BIN=""
CHOICE_TMP="/tmp/my_tool_choice.$$"
GPTK_CONF="/tmp/my_tool_keys.gptk"

cleanup() {
    rm -f "$CHOICE_TMP" "$GPTK_CONF" 2>/dev/null || true
    [ -n "$GPTOKEYB_PID" ] && kill -9 "$GPTOKEYB_PID" 2>/dev/null || true
    pkill -9 -f "gptokeyb" 2>/dev/null || true
    killall -9 gptokeyb 2>/dev/null || true
    if [ "$IS_SSH" -eq 0 ]; then
        printf "\033c\e[?25h" > /dev/tty1 2>/dev/null || true
    fi
}
trap cleanup EXIT INT TERM HUP

if [ "$IS_SSH" -eq 0 ]; then
    for cand in "/opt/inttools/gptokeyb" "/usr/local/bin/gptokeyb" "/usr/bin/gptokeyb" "$(command -v gptokeyb 2>/dev/null)"; do
        if [ -n "$cand" ] && [ -x "$cand" ]; then
            GPTOKEYB_BIN="$cand"
            break
        fi
    done

    if [ -n "$GPTOKEYB_BIN" ]; then
        chmod 666 /dev/uinput 2>/dev/null || true
        export SDL_GAMECONTROLLERCONFIG_FILE="/opt/inttools/gamecontrollerdb.txt"
        pkill -9 -f "gptokeyb" 2>/dev/null || true
        killall -9 gptokeyb 2>/dev/null || true
        sleep 0.1

        # Dynamic A/B resolution from playOS (playfe.cfg) swap_ab
        OK_BUTTON="b"
        BACK_BUTTON="a"
        PLAYFE_CFG="/home/ark/.config/playfe/playfe.cfg"
        if [ -f "$PLAYFE_CFG" ]; then
            SWAP_VAL=$(grep -i '^swap_ab=' "$PLAYFE_CFG" 2>/dev/null | cut -d'=' -f2 | tr -d ' "\r\n' | tr '[:upper:]' '[:lower:]')
            if [ "$SWAP_VAL" = "true" ] || [ "$SWAP_VAL" = "1" ] || [ "$SWAP_VAL" = "yes" ]; then
                OK_BUTTON="a"
                BACK_BUTTON="b"
            fi
        elif [ -f "/var/cache/Switch_AB" ] || grep -q '<bool name="InvertButtons" value="true"' /home/ark/.emulationstation/es_settings.cfg 2>/dev/null; then
            OK_BUTTON="b"
            BACK_BUTTON="a"
        fi

        cat << EOF > "$GPTK_CONF"
up = up
down = down
left = left
right = right
${OK_BUTTON} = enter
${BACK_BUTTON} = esc
select = tab
start = enter
EOF

        TARGET_NAME="$SCRIPT_NAME"
        case "$TARGET_NAME" in
            bash|sh|dash|"") TARGET_NAME="My_Tool.sh" ;;
        esac
        "$GPTOKEYB_BIN" -1 "$TARGET_NAME" -c "$GPTK_CONF" >/dev/null 2>&1 &
        GPTOKEYB_PID=$!
    fi

    setfont /usr/share/consolefonts/Lat7-TerminusBold20x10.psf.gz -C /dev/tty1 2>/dev/null || \
    setfont /usr/share/consolefonts/Lat7-Terminus16.psf.gz -C /dev/tty1 2>/dev/null || true
    printf "\033c\e[?25l" > /dev/tty1 2>/dev/null || true

    DIALOG_IN="/dev/tty1"
    DIALOG_OUT="/dev/tty1"
    export TERM=linux
else
    DIALOG_IN="/dev/stdin"
    DIALOG_OUT="/dev/stdout"
fi

export ESCDELAY=10

if ! command -v dialog >/dev/null 2>&1; then
    echo "[!] Error: 'dialog' package is not installed." >&2
    exit 1
fi

show_submenu() {
    local sub_default="opt_a"
    while true; do
        dialog \
            --title "Sub-Menu" \
            --no-tags \
            --default-item "$sub_default" \
            --ok-label "OK" \
            --cancel-label "Exit" \
            --menu "\nSelect an option:" \
            14 58 4 \
            "opt_a"    "Option A (Sample Action)" \
            "opt_b"    "Option B (Progress Gauge)" \
            "__BACK__" "Back" \
            2> "$CHOICE_TMP" < "$DIALOG_IN" > "$DIALOG_OUT"
        local ret=$?
        local choice
        choice=$(cat "$CHOICE_TMP" 2>/dev/null | tr -d ' "\r\n')

        [ $ret -eq 1 ] && exit 0
        if [ $ret -ne 0 ] || [ "$choice" = "__BACK__" ] || [ -z "$choice" ]; then
            return 0
        fi

        sub_default="$choice"
        case "$choice" in
            "opt_a")
                dialog --title "Processing..." \
                    --infobox "\n  Applying Option A... Please wait." \
                    6 48 < "$DIALOG_IN" > "$DIALOG_OUT" 2>/dev/null
                sleep 0.5
                dialog --title "Done" \
                    --ok-label "OK" \
                    --msgbox "\nOption A applied!\n\nPress OK to continue." \
                    9 48 < "$DIALOG_IN" > "$DIALOG_OUT" 2>/dev/null
                ;;
            "opt_b")
                (
                    echo "30" ; echo "XXX" ; echo "Preparing..." ; echo "XXX" ; sleep 0.3
                    echo "70" ; echo "XXX" ; echo "Working..."   ; echo "XXX" ; sleep 0.3
                    echo "100"; echo "XXX" ; echo "Complete!"    ; echo "XXX" ; sleep 0.2
                ) | dialog --title "Progress" \
                    --gauge "\nPlease wait..." 8 50 0 > "$DIALOG_OUT" 2>/dev/null
                ;;
        esac
    done
}

MAIN_DEFAULT="sub"
while true; do
    dialog \
        --title "Main Menu" \
        --no-tags \
        --default-item "$MAIN_DEFAULT" \
        --ok-label "OK" \
        --cancel-label "Exit" \
        --menu "\nSelect an option:" \
        14 58 3 \
        "sub"  "Open Sub-Menu Example" \
        "info" "Show Info Message" \
        2> "$CHOICE_TMP" < "$DIALOG_IN" > "$DIALOG_OUT"
    RET=$?
    CHOICE=$(cat "$CHOICE_TMP" 2>/dev/null | tr -d ' "\r\n')

    if [ $RET -eq 1 ]; then
        exit 0
    elif [ $RET -eq 255 ]; then
        dialog --title "Confirm Exit" \
            --defaultno --yesno "\nAre you sure you want to exit?" 7 44 \
            < "$DIALOG_IN" > "$DIALOG_OUT" 2>/dev/null
        [ $? -eq 0 ] && exit 0
        continue
    elif [ $RET -ne 0 ] || [ -z "$CHOICE" ]; then
        continue
    fi

    MAIN_DEFAULT="$CHOICE"
    case "$CHOICE" in
        "sub")  show_submenu ;;
        "info")
            dialog --title "Info" \
                --ok-label "OK" \
                --msgbox "\nHello from R36H standard TUI!\n\nPress OK to continue." \
                9 48 < "$DIALOG_IN" > "$DIALOG_OUT" 2>/dev/null
            ;;
    esac
done
```
