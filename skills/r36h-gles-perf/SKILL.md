---
name: r36h-gles-perf
description: >-
  Performance tuning, GLES 3.2 Mali-G31 TBDR optimization, cross-draw UI batching,
  pipelined async GLES render threads, SDL3 KMSDRM troubleshooting, LLVM IR PGO +
  Targeted ThinLTO on Cortex-A35, and CPU hotspot profiling workflow for handheld
  ports on R36H / R36S (playOS, RK3326 Cortex-A35, Mali-G31 MP2 v1.r13p0, Linux
  Kernel 4.4.189). Use when profiling FPS/frame-time bottlenecks, fixing KMSDRM
  pageflip -22 errors, optimizing GLES streaming buffers/shaders/batching/render
  threads, running LLVM PGO/ThinLTO cross-builds, or adding performance governor
  locks in R36H port launchers.
---

# R36H / Mali-G31 GLES 3.2 Performance & Profiling Runbook

Verified hardware/driver pitfalls and profiling workflows on **R36H / R36S (`playOS`, RK3326, Mali-G31 MP2 `v1.r13p0`, Kernel `4.4.189`)**.

## 1. SDL3 KMSDRM Gotchas (Kernel 4.4.189)
- **`ERROR: Could not queue pageflip: -22` (`-EINVAL`)**:
  - Cause 1: `SDL_GL_SetSwapInterval(0)` requests `DRM_MODE_PAGE_FLIP_ASYNC`, unsupported on Rockchip Kernel 4.4. Fix: Keep `SDL_GL_SetSwapInterval(1)` on KMSDRM.
  - Cause 2: Creating a **second `SDL_Window`** (e.g., auxiliary Win32 `"BlockingWindow"` before cinematics) steals the single DRM CRTC and causes `pageflip: -22` on every subsequent frame of the main window. Fix: Keep auxiliary/blocking windows headless (`!w->sdl`, skip `SDL_CreateWindow`) and make GDI fill/erase paths (`GdiFillWindow`) return `true` as a safe no-op for them.
- **Case-sensitive driver name trap**: `SDL_GetCurrentVideoDriver()` returns lowercase `"kmsdrm"`. Always compare with `SDL_strcasecmp(vdrv, "kmsdrm") == 0`.

## 2. Mali-G31 MP2 (`v1.r13p0`) GLES 3.2 Rules
- **Streaming VBO/IBO/UBO**:
  - **Never** use `glBufferSubData` on `GL_STREAM_DRAW` (forces GPU syncs; measured ~100× slower on Mali-G31).
  - **Always** use ring-buffered `glMapBufferRange(target, off, bytes, GL_MAP_WRITE_BIT | GL_MAP_UNSYNCHRONIZED_BIT)` with buffer orphaning (`glBufferData(target, cap, nullptr, GL_STREAM_DRAW)`) on wrap.
- **Driver caps**: `GL_MAX_VERTEX_SHADER_STORAGE_BLOCKS == 0`, no S3TC/DXT, no anisotropic filtering, no clip-distance ext. Use VAO attributes (`GL_ARRAY_BUFFER`), software DXT decode (+ optional 16-bit texture repacking), and `mediump` (`fp16`) shaders without `discard` on opaque paths to preserve Early-Z / Forward Pixel Kill.
- **Context Recreation / Teardown Trap**: When a game recreates its window/device before destroying the old one, `~Device()` calling `SDL_GL_MakeCurrent(old_win, old_ctx)` + `SDL_GL_DestroyContext(old_ctx)` leaves **no current EGL context** (symptoms: `err=0x0`, `gl=0.0ms`, `swap=0.0ms`, shader compile fails with `len=0`, black screen). Always save/restore `SDL_GL_GetCurrentWindow()` / `SDL_GL_GetCurrentContext()` when `prev_ctx != old_ctx`, and guard `Present()` with `if (SDL_GL_GetCurrentContext() != ctx_) SDL_GL_MakeCurrent(window_, ctx_);`.
- **Mali-G31 TBDR & Batching Patterns**:
  - **Direct-to-Backbuffer (`FBO 0`) + `glInvalidateFramebuffer(GL_FRAMEBUFFER, 2, {GL_DEPTH, GL_STENCIL})`**: At native `640x480`, render directly to `FBO 0` (Y-flip projection/viewport/scissor/winding) and discard depth/stencil before swap to eliminate offscreen FBO writeback and blit (~60% lower GPU `swap`).
  - **Hybrid 3D-Only Render Scale (`render_scale < 1.0`, Sharp Native `640x480` UI)**: Instead of rendering both 3D and 2D into a scaled FBO (blurry text), render 3D perspective draws (`fabs(proj[15]) < 0.5`) into the scaled `bb_fbo_`, call `glInvalidateFramebuffer` on its depth/stencil, and on the first 2D/UI draw (`RHW` or ortho `fabs(proj[15]) > 0.5`) blit `bb_tex_` onto `FBO 0` via `GL_LINEAR` (clearing `FBO 0` depth/stencil for 3D HUD portraits) and switch viewport/scissor/Y-flip to native `640x480` on `FBO 0` until `Present()`. Gives `-2.5 to -4.2 ms` GPU savings in gameplay and `+10 FPS` on GPU-bound 3D menus while keeping UI/text pixel-sharp.
  - **Deferred Per-Pass Single-Upload**: Queue draws per pass and upload VBO/IBO/VS-UBO/FS-UBO once via `RingMap`/`RingUpload` + `glDrawElementsBaseVertex` with cached VAO/sampler/texture tables.
  - **Cross-Draw Non-Overlapping UI Batching**: For small affine draws, pre-transform positions into view space, deduplicate UBOs with a small zero-copy hash cache, elide lighting loops when material/light terms are algebraically zero, and merge non-adjacent matching draws via a `SubDraw` linked list only while screen-pixel AABBs are strictly disjoint (100% painter's order safe).
  - **Pipelined Async GLES Render Thread & RK3326 Core 0 IRQ Trap**:
    - Move `SDL_GLContext` permanently onto a dedicated Render Thread (`SDL_GL_MakeCurrent(win, nullptr)` on Main Thread after init → `MakeCurrent` on Render Thread), with double-buffered staging slots (`kStagingSlots = 2`), logical `TextureId`/`SamplerKey` handles (zero `gl*` calls on Main Thread), sync barriers only on `ReadBack`/`ResetSwapChain`/`DestroyDepth`/teardown, and GL/context teardown performed on the Render Thread itself. Always expose a `*_GLES_SYNC=1` fallback toggle for A/B testing.
    - **Never pin the Main Thread to Core 0 on RK3326 Kernel 4.4**: DRM/Mali/ALSA IRQs run on Core 0 and cause `26–37 ms` jitter spikes; leave threads unpinned (Linux CFS) by default, or opt-in pin to Cores `2`/`3`.
  - **Compact UBOs (`ubo_align == 16`), GLES 3.2 `glBindVertexBuffer` VAOs & Uninitialized `PodVec`**:
    - Mali-G31 `r13p0` reports `GL_UNIFORM_BUFFER_OFFSET_ALIGNMENT == 16`; split fixed-function UBOs into compact unlit (`~368 B`) / lit (`~1.5 KB`) VS blocks and minimal FS blocks (`~48 B`) to keep UBO upload `~0.0–0.1 ms`.
    - Cache one VAO per `(fvf, stride)` via GLES 3.2 `glVertexAttribFormat`/`glVertexAttribIFormat` + `glBindVertexBuffer` (keep a legacy VAO fallback toggle) plus `RenderStateSnap` `memcmp` fast-skip and `active_tex_unit_` tracking.
    - Replace `std::vector` with an uninitialized `PodVec<T>`/`RawPodBuf<T>` on hot per-frame vertex/index/UBO staging buffers to avoid `std::vector::_M_default_append` (`memset(0)`) whenever draw sizes alternate between UI quads and 3D meshes.
  - **Tiered Multi-Texture Batching (`1 / 4 / 8` slots), HW Normalized Color & Zero-Copy `MapDraw`**:
    - On Mali-G31 MP2, routing `tex_count == 1` draws through an 8-sampler fragment shader causes fragment register pressure (`+4–5 ms` GPU `swap` regression). Compile tiered `1 / 4 / 8`-slot fragment shaders selected dynamically by `cmd.tex_count` at draw time, and keep a `*_NO_MTEX_BATCH=1` A/B toggle.
    - Pass packed 32-bit vertex colors (`0xAARRGGBB`) as hardware `GL_UNSIGNED_BYTE` (`size=4, normalized=GL_TRUE`) with `.zyxw` swizzle instead of `GL_UNSIGNED_INT` shader bit-unpacking.
    - Allocate `MapDraw()` directly inside the active staging slot's vertex/index buffers (aligned to `stride`, with rollback guard on multi-texture merge) to eliminate double-copy staging overhead.
  - **Native `YUV420P` Video Playback on Existing GLES Render Thread**:
    - On KMSDRM, decode video (`libavformat`/`libavcodec`) and upload `Y`/`U`/`V` planes into 3× `GL_R8` textures (`GL_UNPACK_ROW_LENGTH` for FFmpeg `linesize[]`) using a BT.601 fragment shader + `FitRect` letterbox + optional RGBA8 subtitle texture directly on the existing `GlesDevice` Render Thread (`SDL_GLContext`) rather than opening a second window/player, yielding `0` dropped frames and `0` pageflip errors.

## 3. Safe Governor Lock Pattern for `playOS` Launchers
- User `ark` has `(root) NOPASSWD: ALL`.
- Save and restore all three governors (`cpu0`, `dmc`, `ff400000.gpu`) in a `trap cleanup EXIT INT TERM HUP`.
- **Never use `exec`** to launch the game binary when a `trap` must run on exit; run `./game ...; RC=$?; exit $RC` instead.
- Respect default `scaling_max_freq` (`1.296 GHz` CPU / `520 MHz` GPU); do not overclock.
- **SSH Test Wrapper Hygiene**: When driving `playOS` over SSH from Python, never quote bash scripts with `subprocess.list2cmdline` (Windows quoting breaks POSIX `awk`/`cut` quotes) — upload a Unix-LF `.sh` via `scp` or use `shlex.quote`. When `timeout`/`gdb` interrupts a nested launcher, the inner exit trap may be skipped; have the outer SSH script's `trap` explicitly restore `conservative`/`dmc_ondemand`/`simple_ondemand` and `systemctl start playfe.service`.
- **mDNS Stale IP & Nested `python3 -c` Quoting Trap**: If `ssh ark@playos.local` times out on an old subnet IP after moving networks, resolve the live IPv4 via `avahi-resolve -n -4 playos.local` (or `ip neigh show`) and connect directly to the resolved IP. When running Python SSH harnesses that embed nested bash scripts with literal quotes/backslashes (e.g. Windows map paths `'"Maps\..."'`), always write the Python runner via single-quoted heredoc (`cat << 'PYEOF' > /tmp/run.py`) instead of `python3 -c '...'` so the outer shell never strips quotes or escapes.
- **`timeout` Wrapper `VmRSS` Trap**: When launching under `timeout ... ./game & PID=$!`, `$!` is `timeout`'s PID (~268 kB RSS), not the game's; always resolve the real game PID via `pidof <binary> | awk '{print $1}'` before reading `/proc/$RPID/status`.
- **Safe Remote Poweroff over SSH**: Before powering off R36H remotely, verify `playfe.service=active`, restored governors (`conservative dmc_ondemand simple_ondemand`), and zero stray `/roms/ports/*_pgo_*` staging dirs, then trigger `sudo -n sync && (nohup bash -c 'sleep 1 && sudo -n systemctl poweroff' >/dev/null 2>&1 &)` (avoids hanging the SSH channel) and confirm TCP port 22 closes within ~3–5s.

## 4. On-Device CPU Hotspot Profiling (No `perf`)
`playOS` ships `/usr/bin/gdb` and `/usr/bin/strace` (not `perf`). Over SSH (with `playfe.service` stopped and restored via `trap`):
```sh
RPID=$(pidof <binary> | awk '{print $1}')
ps -T -p "$RPID" -o pid,tid,pcpu,stat,comm
cat /proc/"$RPID"/maps > /tmp/maps.txt
# Single-session gdb script (loads >100 MB symtab ONCE: ~150 samples in ~35s instead of ~2.8s/sample):
cat <<EOF > /tmp/sample.gdb
set auto-solib-add off
set pagination off
set confirm off
set \$cnt = 0
while \$cnt < 150
  attach $RPID
  printf "=== SAMPLE %d ===\\n", \$cnt + 1
  thread 1
  bt 10
  detach
  shell sleep 0.10
  set \$cnt = \$cnt + 1
end
quit
EOF
sudo -n gdb -n -batch -x /tmp/sample.gdb /roms/ports/<port>/<binary> 2>/dev/null | grep -E '^(=== SAMPLE|#[0-9]+)'
```
- **Large-binary symtab reload trap**: Never invoke `gdb -batch -p $RPID` inside a shell `for` loop on `>100 MB` binaries (reloads the main symtab every iteration at ~2.8s/sample and risks SSH timeout leaving `playfe` stopped). Use a single `-x /tmp/sample.gdb` `attach`/`detach` loop with `set auto-solib-add off` and save `/proc/$RPID/maps` to symbolize shared DSOs offline on the host via `nm`/`llvm-symbolizer`.
- **Profiler observer effect & shell `grep -c` trap**: Per-draw CPU timers (e.g. `REFROZEN_GL_PROFILE=1`) add ~2–3 ms/frame (`7–16%` `__kernel_clock_gettime` samples); filter timer stacks in `gdb` breakdowns and unset per-draw GL timers for final A/B FPS runs. In POSIX `sh`, use `CNT=$(grep -cE ... || true)` — never `|| echo 0` (which outputs `"0\n0"` and breaks `[ "$CNT" -ge N ]`).
- **Live Guest Memory Inspection (No DWARF needed)**: When `gdb` cannot resolve stripped/optimized symbols, read `/proc/$RPID/maps` and `/proc/$RPID/mem` directly via `sudo -n python3` (fast, non-intrusive, no thread-stop quirks). For 32-bit guest arenas (e.g. `x86recomp`), select the exact `0x100000000` (4 GB) contiguous reservation and verify a known module header (e.g. `MZ` at `base + 0x6F000000`) rather than picking the last large mapping.

## 5. Cortex-A35 LLVM IR PGO + Function Splitting + Targeted ThinLTO
Cortex-A35 has a small **32 KB L1 I-cache**; large static recompilations benefit heavily from PGO cold-block splitting and cross-TU ThinLTO on hot TUs:
- **Debian Trixie cross packages**: Install `llvm-19` (`llvm-profdata-19`) and `libclang-rt-19-dev:arm64` (`libclang_rt.profile-aarch64.a`).
- **Prefer LLVM IR PGO (`-fprofile-generate` / `-fprofile-use`)** over frontend `-fprofile-instr-generate`: smaller counter footprint on 1 GB RAM and faster Pass 1 gameplay capture.
- **Gotcha — `std::_Exit()` skips profile write**: Processes exiting via `std::_Exit()` skip `atexit`/`.fini_array`. Under `#ifdef *_PGO_GENERATE`, explicitly call `__llvm_profile_write_file()` across the executable and every instrumented `.so` before `_Exit()`, using `LLVM_PROFILE_FILE=".../pgo_%p_%m.profraw"` so DSOs do not overwrite each other.
- **Gotcha — `%m` online-merge counter doubling**: Never call `__llvm_profile_write_file()` repeatedly in the same process with `%m` without `__llvm_profile_reset_counters()`, or counters double (`2^K`) per flush and exceed `llvm-profdata`'s `2^56` sanity limit. Flush on clean exit (or reset counters immediately after each periodic flush).
- **Pass 2 optimal flags**:
  - All TUs + runtimes: `-fprofile-use=<r36h.profdata> -Wno-profile-instr-unprofiled -Wno-profile-instr-out-of-date -fsplit-machine-functions -mllvm -enable-ext-tsp-block-placement`
  - Top hot TUs (auto-selected from `llvm-profdata show`, covering >95% weight): add `-O3 -ffunction-sections -flto=thin` and link with `-flto=thin -Wl,--thinlto-jobs=4` + `lld --symbol-ordering-file`.
- **Gotcha — `__builtin_expect` + short-circuit `&&`**: Clang splits `A && B && C` before `llvm.expect`, leaving cold fallbacks inline. Combine hot guard conditions with bitwise `|` / `^` (`((a ^ mask) | b | c) == 0`) so Clang emits a single hot fallthrough branch.
- **Gotcha — Stale PGO Hash Mismatches After Runtime Refactors**: Editing control flow in hot runtime functions (e.g., `Dispatch`, `CallThunk`, `DrawElements`, `GlesDevice::Draw`) causes Clang to discard their PGO counts (`hash mismatch`); plan a fresh PGO capture after major runtime architecture changes.
- **Fast Runtime-Only PGO Refresh & Clean SSH Capture**:
  - When only shared runtime DSOs changed CFG (and large lifted TUs did not), build Pass 1 (`*-pgo-gen`) and Pass 2 (`*-rt-pgo`) in separate build directories targeting only the runtime DSOs (~4 min instead of ~50 min full rebuild). When configuring a fresh R36H cross-build dir, pass `-DSDL3_DIR=/opt/r36h-sdl3/lib/cmake/SDL3`.
  - Under headless SSH capture, `kill -INT` skips `.profraw` writes; trigger clean counter reset (`REFROZEN_PGO_RESET_FILE` -> drain async Render Thread -> `__llvm_profile_reset_counters()` across exe + all DSOs right after map load finishes) and clean flush (`REFROZEN_PGO_FLUSH_FILE` -> drain -> `__llvm_profile_write_file()` + `std::_Exit(0)`) from the Main Thread under `#ifdef *_PGO_GENERATE`. Resetting counters after map load prevents MPQ/JPEG loading TUs from crowding out steady-state gameplay TUs in Top Hot ThinLTO / L1I symbol order without regressing load time.
- **Gotcha — Pass 1 vs Pass 2 Compile-Define Parity**: Before starting a full Pass 1 build (~45–50 min), diff `CMakeCache.txt` flags/defines (e.g. `RECOMP_FAST_FP_INLINE=ON`) against Pass 2; any mismatch causes massive CFG `hash mismatch` warnings across lifted TUs. Likewise, land high-ROI (>5% self-PC) leaf hotspot replacements *before* running a full Pass 1+2 PGO rebuild so Pass 2 runs once with zero mismatches.
- **Gotcha — 1 GB RAM `tmpfs` & Bundled `.so` Trap During Pass 1 Capture**: Never stage instrumented Pass 1 binaries (`~195 MB`) or `.profraw` outputs (`~28 MB` each) in `/tmp` (`tmpfs`) while profiling memory-heavy maps (`~580–600 MB` RSS); stage them under `/roms` (`exfat`) and delete them after pulling to host. Set `LD_LIBRARY_PATH="$PGO_DIR:$PORT_DIR:/usr/lib/aarch64-linux-gnu"` (or copy bundled libs like `libSDL3.so.0` into `$PGO_DIR`) so `$PGO_DIR` instrumented DSOs take precedence without missing bundled `.so` dependencies.
- **Automated Gameplay-Only PGO Reset Trigger**: Under Pass 1 instrumentation, map loads run ~1.8–2× slower (e.g. ~108s / ~305s); poll `grep -cE 'gles:.*draws=[2-9][0-9][0-9]->'` (`>= 3` lines, distinguishing gameplay from `draws=24->6` loading screens) before touching `*_PGO_RESET_FILE`, sleeping 60–75s, and touching `*_PGO_FLUSH_FILE`.
- **Batching Shared-Header Inlines (`lifted.h` / `x87.h`)**: Group cross-TU header inlines (e.g., inline primary-module `Dispatch` fast path, inline `x87::run::ConstValue`) right before a single Full Gameplay-Only PGO Pass 1+2 rebuild so the 242-TU rebuild runs once with zero hash mismatches.
- **Gotcha — AArch64 `-fsplit-machine-functions` + Async-Signal `backtrace()` Watchdog Crash**: On RK3326, long single-threaded custom-map loads (>5s, e.g. DotA JASS compilation) can trigger `SIGUSR2` hang-dump handlers calling async-signal-unsafe `backtrace()` (`libgcc_s` `_Unwind_Backtrace`), which can recursively `SIGSEGV` when interrupting split AArch64 frames. Default `*_WATCHDOG_SECS=0` in RK3326 launchers.
- **System library SONAME check**: Before linking system media libs (e.g. `libavcodec`/`libavutil`), verify the SONAME on `playOS` matches the cross-container so no extra `.so` bundling is needed.
- **Gotcha — Headless `-loadfile` Paths with Spaces & Custom Loading Screen Key Prompt**: When the launcher concatenates CLI arguments with spaces without re-quoting, wrap map paths containing spaces in literal double quotes (e.g. `-loadfile '"Maps\Downloads\DotA AI ...w3x"'`), or the game ignores `-loadfile` and idles at `draws=1->1`. Custom maps with a "Press Any Key to Continue" loading screen (e.g. DotA AI) stay at `draws=10->3` after load finishes until a key press; feed periodic `key Space` lines via `REFROZEN_TEST_INPUT` (with `REFROZEN_TEST_FOCUS=follow`) during headless PGO/A-B capture.
- **Core 0 vs Core 1 3D Lit Transform Offload**: When Core 0 CPU is the bottleneck (`33–46 ms`) while Core 1 GPU has spare headroom (`rt = 15–24 ms`), skip CPU `world_view`/`proj` AABB projection and CPU vertex/normal baking on 3D perspective lit meshes (keep it for 2D/unlit UI batching only); shifting 3D lit transforms to the Mali-G31 vertex shader cuts Core 0 staging time ~60% (`-2.7 to -3.6 ms/frame`) while keeping Core 1 `rt` below Core 0 (`wait=0.0 ms`).
- **AArch64 Micro-Arch Traps (`__builtin_parity` & `static const bool`)**: On AArch64 (`Cortex-A35`), `__builtin_parity(byte)` lowers to 4 cross-domain GPR↔NEON instructions (`fmov`/`cnt`/`uaddlv`/`fmov`); replace with a pure-integer nibble-LUT `(0x9669u >> ((v ^ (v >> 4)) & 0xFu)) & 1u`. Avoid function-local `static const bool` inside multi-million-call helpers (emits `__cxa_guard` branches every call); initialize feature flags once at startup into plain globals.
- **Gotcha — x87 `fld [addr]` 64-bit `double` Constants & ARM64 `gl_draw_test` `-ffast-math`**: In x86 lifted binaries, `fld [addr]` loads either `float` (32-bit) or `double` (64-bit) depending on opcode (`D9` vs `DD`); always verify constant width in the PE image (`0.5`, `1/3`, `1/128`, `65536.0` are often `double` where reading as `float` yields `0.0f`/`2.0f`) and confirm via Shadow-Verify (`0 diff`). When running strict bit-exact `gl_draw_test` on ARM64, link against `context.cpp` compiled at `-O2` (without `-ffast-math`) because GLES-only `librecomp_opengl.so` enables `-ffast-math`.
- **Static Runtime + `WHOLE_ARCHIVE` + Cross-TU ThinLTO + PGO Deduplication**: Statically linking hot runtime libraries (`recomp_runtime`, `recomp_opengl`, `recomp_gfx`, `recomp_x87`) into the game executable (using CMake `$<LINK_LIBRARY:WHOLE_ARCHIVE,...>` for libraries with static HLE registrars) eliminates PLT/GOT overhead and enables cross-TU `-flto=thin` + `lld --symbol-ordering-file` across lifted and runtime code. Under `REFROZEN_PGO_GENERATE`, guard DSO `dlsym` flush/reset loops with `#ifndef RECOMP_STATIC_RUNTIME` so `__llvm_profile_write_file()` runs only once (avoiding `%m` counter doubling). When uploading large (`>100 MB`) ARM64 binaries over handheld Wi-Fi, prefer `zstd -9 -T0` (`~3.5×` smaller and faster to decompress on RK3326 than `gzip -1`) with `scp -q` and drain the Python PTY `fd` until EOF (never exit the PTY read loop early before `waitpid`, or `scp` blocks on a full PTY buffer); avoid `rsync --inplace` on large static binaries after code shifts.
- **`3:1` Weighted PGO + Loading ThinLTO + Loading-Bar VSync Throttle + Background `gdb` `</dev/null` Trap**: Merge separate profiles via `llvm-profdata-19 merge --weighted-input=3,gameplay.profdata --weighted-input=1,loading.profdata` with Top 68 Gameplay + Top 15 Loading-only TUs in `-flto=thin` while keeping `lld --symbol-ordering-file` strictly Gameplay-only Top 450 symbols (accelerates map loading ~20% with zero gameplay FPS regression). On KMSDRM (`SwapInterval(1)` mandatory), throttle `SDL_GL_SwapWindow` to `~8.3 Hz` (`120 ms`) strictly on 2D-only loading-bar frames (opt-out `*_NO_LOAD_THROTTLE=1`) to eliminate `16.67 ms` VSync stalls during progress-bar bursts (`~4–5s` saved, 100% presentation-only). When running `gdb -batch ... &` in the background over SSH, always redirect stdin from `</dev/null` to prevent `SIGTTIN` hangs. On Linux 4 KB hosts, coalesce contiguous unused pages in `GuestMemory::Decommit` into a single `mmap(PROT_NONE, MAP_FIXED)` call.
- **RK3326 ARMv8 Crypto/CRC32 Extensions & Itanium Mangling TU-Mapping Trap**: RK3326 Cortex-A35 supports `sha1`, `sha2`, `aes`, `pmull`, and `crc32` (`getauxval(AT_HWCAP)` → `HWCAP_SHA1`/`HWCAP_CRC32`); guard hardware SHA-1 (`__attribute__((target("+crypto")))`, `vsha1*q_u32`) and IEEE CRC32 (`__attribute__((target("+crc")))`, `__crc32d`/`w`/`h`/`b` in `<arm_acle.h>`) behind startup-cached `HWCAP` flags for 100% bit-exact multi-fold speedups. When mapping `llvm-profdata show` Itanium-mangled lifted symbols (`_ZN6recomp3gen10f_6F706B40ERNS_3CtxE`) back to `gen_*.cpp` TUs, anchor the regex before `ERNS_3CtxE` (`(f_[0-9A-Fa-f]+(?:_lifted)?)ERNS_3CtxE`) — otherwise greedy `[0-9A-Fa-f]+` swallows the trailing `E` of the mangled name!
- **Zero-Overhead A/B Harness, Direct TEB Access & `inflate_fast` 64-bit Refill Parity**: Never spawn `python3` inside a tight shell polling loop (`sleep 0.25`) on Cortex-A35 while benchmarking (4–8 Python forks/sec steals ~1.5–3s load time and ~2.5 FPS gameplay); use pure-bash `SECONDS` + `grep -qE` during load and zero polling (`sleep` chunks) during gameplay, and send `key Space` at `1s` intervals (not `5s`) for maps with a "Press Any Key" loading screen to avoid 5s load-time quantization. For hot Win32 TLS wrappers in `x86recomp`, read the guest TEB directly via `c.fs_base` (`Wr32(fs_base + 0x34, 0)` + `Rd32(fs_base + 0xE10 + 4*slot)`) to bypass `CallThunk`/`CurrentThread()`. When optimizing zlib `inflate_fast` with 32-bit unaligned refills into a `uint64_t` bit-buffer, gate the 4-byte refill on `n >= 14u` (not `n >= 10u`) so `while (m >= 258 && n >= 10)` exits on the exact same byte boundary as scalar byte-by-byte refill, and mask/compare `s->bitb` on the low `k` bits during Shadow-Verify.
- **Shadow-Verify `orig_ctx` on Sub-Call Replacements, Docker `/tmp` Isolation & Registry A/B `trap`**: In native replacements that invoke lifted/replaced sub-calls (which clobber caller-saved `eax`/`ecx`/`edx`, including `__thiscall` `ecx`), snapshot `const recomp::Ctx orig_ctx = c;` on entry, restore `c.ecx = self_va` after sub-calls, and pass `orig_ctx` (never the mutated `c`) into `*_lifted` under `REFROZEN_VERIFY_REPLACED=1`. Remember that host `/tmp` is not mounted into `refrozen-r36h-cross:latest` — stage temporary helper scripts inside the mounted workspace (e.g. `game/pgo/`) and delete them after use. When running in-game quality A/B tests via `registry.txt`, always `cp -a "$REG" "$BAK"` and restore + `sync` inside `trap ... EXIT INT TERM HUP`, then verify the restored keys post-run.

## 6. Verification Checklist
- Run A/B benchmarks with `stop playfe.service` → run → `trap` `start playfe.service` and confirm `PLAYFE=active` and original governors restored after exit.
- Inspect screenshots after any shader, batching, or vertex-path change to verify visual correctness.
