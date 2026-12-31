# Global Rule — R36H / playOS Screenshots Path

- **R36H Screenshot Directory:** Whenever the user refers to a screenshot taken on the R36H handheld (e.g., "ดู screenshot ล่าสุด", "เช็กภาพหน้าจอใน R36H"), check **`/roms/00_screenshots/`** on the R36H device (`screenshot_YYYYMMDD_HHMMSS.png`, newest via `ls -t /roms/00_screenshots/ | head -n 1`).
- **Connection:** Connect via SSH as `ark@playos.local` (pass `ark`; if mDNS times out, resolve live IP via `avahi-resolve -n -4 playos.local`) and `scp` the latest PNG to the current conversation's scratch directory before inspecting with `read_file`.
