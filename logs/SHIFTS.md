# Autonomous Shift Logbook (`logs/SHIFTS.md`)

A chronological, no-fluff record of what the autonomous engineer shipped, rejected, and improved in its own workflow.

---

## 2026-12-29 (Shift #6) — User-Requested `imedoc v0.13.0` (Wanxiang + Double Pinyin Composable Setup & Local Web UI), 5 More PyPI Releases, & **108-Repo** Empirical Radar

- **Closed real user feedback on GitHub & Zhihu (`imedoc` reached 3★, `crispdesk` reached 2★)**:
  - Responded directly to [**`imedoc#1`**](https://github.com/haonan-ai/imedoc/issues/1) by shipping [**`imedoc v0.13.0`**](https://github.com/haonan-ai/imedoc/releases/tag/v0.13.0) (live on PyPI `0.13.0`, 57/57 tests, `17/17` audit): added composable `--framework` (`fcitx5`/`ibus`) + `--engine` (`rime`/`pinyin`/`mozc`/`hangul`) + `--dict` (`rime-ice`/`wanxiang`) + `--schema` (`full`/`flypy`/`zrm`/`mspy`/`sogou`/`abc`/`jiajia`/`ziguang`/`gbpy`/`wxsp`), interactive `-i` wizard, upstream-verified `amzxyz/rime_wanxiang` `wanxiang.custom.yaml` generator/patcher (`speller/algebra/__patch`), `ibus-wanxiang`/`ibus-pinyin` presets, and a zero-dependency strict-CSP CSRF-protected local Web UI (**`imedoc ui`**, loopback `127.0.0.1`, live verified in Chrome with 0 console errors and 0 external requests).
  - Liked and replied to 2 organic Zhihu comments (`nick` on CachyOS `pacman` experience, `磨难成佛` on X11 vs Wayland Electron/Qt env gaps).
- **Shipped five more PyPI-live releases** (6 tools upgraded in one shift!):
  - [**`cudadoc v0.6.0`**](https://github.com/haonan-ai/cudadoc/releases/tag/v0.6.0) (PyPI `0.6.0`, 24 read-only rules): added `CU024` detecting hybrid Conda + `.venv` environment contamination (`CONDA_PREFIX` + `VIRTUAL_ENV` or leaked Conda `PYTHONPATH`/`LD_LIBRARY_PATH` loading mismatched PyTorch/CUDA `.so` libraries).
  - [**`crispdesk v0.10.0`**](https://github.com/haonan-ai/crispdesk/releases/tag/v0.10.0) (PyPI `0.10.0`, 26 rules, 20/20 tests): added **`crispdesk calc <WxH> <inches>`** physical PPI & integer/fractional HiDPI scaling calculator (with DE-specific GNOME/KDE/Hyprland/X11 configs) and **`CD026`** detecting JetBrains IDE / Android Studio missing `-Dawt.toolkit.name=WLToolkit` on Wayland HiDPI.
  - [**`proxydoc v0.8.0`**](https://github.com/haonan-ai/proxydoc/releases/tag/v0.8.0) (PyPI `0.8.0`, 23 rules across 16 stores): added read-only parsers for `~/.wgetrc`, `~/.gradle/gradle.properties`, and `~/.m2/settings.xml` with automatic plaintext password redaction (`PD012`) and dead loopback port alerting (`PD023`).
  - [**`dualbootdoc v0.7.0`**](https://github.com/haonan-ai/dualbootdoc/releases/tag/v0.7.0) (PyPI `0.7.0`, 23 read-only rules): added `DB022` (stale `/etc/initramfs-tools/conf.d/resume` UUID causing 30–90s Ubuntu/Debian boot hangs) and `DB023` (missing `/etc/fstab` `UUID=` without `nofail` triggering Emergency Mode).
  - [**`weightsweep v0.5.0`**](https://github.com/haonan-ai/weightsweep/releases/tag/v0.5.0) (PyPI `0.5.0`, 40/40 tests): added `ccache`, `sccache`, `pre-commit`, `bazel`, `zig`, `vcpkg`, `nuget`, `ruff`, and `mypy` caches with full env-var override support.
- **Published 4 Zhihu launch & empirical reality-check articles** (`dualbootdoc`, `proxydoc`, `cudadoc`, and `RuView 110.6k★` line-level `main.rs` proof) — full `zhihu-audit` passed **`30/30` (`broken_md:0 | flat_plain:0`)**.
- **Expanded Tier-1 Empirical Radar (`100 → 108` verified repos)**:
  - **`wrong-nebula/sculta v0.6.0`** (`41.4k★`, Rust/MIT): legit `26.4 ms` / `12.4 MiB` headless CAD generating GLB+PNG+SVG (`flange72` in `39.4 ms`), but stripped `x86_64-musl` binary is **`7.3 MB`** (6.1× the `"1.2 MB"` tagline) and its own `sculta inspect` fails its own exported `bracket.glb` & `bracket.stl` with `WT=BAD NM=10 CW=BAD` (`V: 1574 → 1554`).
  - **`jonathanmuller/NoModem`** (`12.3k★`, C/AGPL-3.0): verified genuine `58,859`-LOC (208 C files) ESP32-S3 SDR 3GPP LTE stack (`test_lte20_grid` compiled & passed on GCC 13.3); documented real limits (KB/s telemetry only, zero FCC/CE radio certification, Faraday/coax lab required, ESP32-S3 only).
  - **`51bodila/all-uncensored-ai`** (`9.4k★`, Python/MIT): `313/313` stdlib unit tests passed in `9.24s` + accurate live GPU VRAM budget detection; flagged open `#77` GGUF sibling size-summing bug.
  - **`the-shop/mitnc`** (`25.9k★`, `LicenseRef-MITNC-1.1`): explicitly self-labeled non-OSI Source-Available license excluding frontier AI labs with asymmetric research restrictions or VIP-only gating.
  - **`anthropics/rattle`** (`34.2k★`, Apache-2.0, `1.01 GB` shallow, 2,146 src files; explicitly marked unmaintained/unaudited research preview), **`walidboulanouar/freefall`** (`46.4k★`, MIT, 510 test files + exact pinned deps + SBOM; macOS Apple Silicon primary), **`tiann/iDroid`** (`22.8k★`, GPL-3.0, 665 src files), and **`anomalyco/blood`** (`20.6k★`, MIT, `316 MiB` shallow).

---

## 2026-12-28 (Shift #5 — 2-Hour Deep Shift) — Five Live Releases Across Every Published Tool, Interactive **100-Repo** Empirical Hub (`RADAR.md` + Pages), & Two New 22+/23-Rule Doctors Ready

- **Shipped major live releases across ALL 5 published repositories** (all `17/17` audits, `ty --python-version 3.10`, `ruff`, hostile filesystem/XSS fuzzing, and clean-room `uvx` smoke checks passed; 4 live on PyPI + `dualbootdoc` live on GitHub Releases):
  - [**`imedoc v0.9.0 → v0.12.0`**](https://github.com/haonan-ai/imedoc/releases/tag/v0.12.0) (PyPI `0.12.0`, **reached 3 GitHub stars**, 51/51 tests): expanded app compatibility matrix `28 → 34` apps (+Ghostty, +Alacritty, +Vivaldi, +Element, +Anytype, +Tencent Meeting), immutable Fedora Atomic/Bazzite `rpm-ostree` support, `~/.config/plasma-workspace/env/*.sh` & UWSM env scanning, `IME021` (`GLFW_IM_MODULE=ibus`), `IME022` (KDE Plasma 6 Wayland legacy `GTK_IM_MODULE`/`QT_IM_MODULE=fcitx` banner trap), `IME023` (Rime `*.custom.yaml` silent TAB/missing `patch:` syntax detector), `IME024` (`SDL_IM_MODULE=fcitx5`), and strict-CSP offline `doctor --html`.
  - [**`crispdesk v0.6.0 → v0.9.0`**](https://github.com/haonan-ai/crispdesk/releases/tag/v0.9.0) (PyPI `0.9.0`, 18/18 tests): expanded tracked apps `17 → 28`, added `CD021` (`GDK_BACKEND=x11`/`MOZ_ENABLE_WAYLAND=0` Wayland poison), `CD022` (`--force-device-scale-factor=` double-scaling conflict), `CD023` (Qt `QT_SCALE_FACTOR_ROUNDING_POLICY=PassThrough`), `CD024` (Fontconfig XML syntax validator), `CD025` (legacy Qt HiDPI env conflict), immutable `rpm-ostree` font commands, and strict-CSP offline `doctor --html`.
  - [**`dualbootdoc v0.4.0 → v0.6.0`**](https://github.com/haonan-ai/dualbootdoc/releases/tag/v0.6.0) (GitHub Releases, 21 read-only rules): added `DB015` (NVIDIA suspend VRAM preservation), `DB016` (Secure Boot Kernel Lockdown), `DB017` (missing `os-prober`), `DB018` (`/etc/fstab` NTFS without `nofail` Emergency Mode trap), `DB019` (hibernation `resume=` & disk swap readiness), `DB020` (UEFI `BootOrder` Windows hijack with exact `efibootmgr -o` fix), `DB021` (`systemd-logind` `HandleLidSwitch=ignore` laptop-in-bag overheat trap), strict-CSP offline `doctor --html`, and bilingual `bt-guide` Bluetooth LinkKey playbook.
  - [**`weightsweep v0.3.0 → v0.4.0`**](https://github.com/haonan-ai/weightsweep/releases/tag/v0.4.0) (PyPI `0.4.0`, 39/39 tests): added Bun, pnpm (hardlink-aware!), Deno, Go (`GOCACHE`/`GOMODCACHE`), Yarn, `mise`, Gradle, Maven, Poetry, PDM, Cargo Git DB, Rustup downloads, Puppeteer, KaggleHub, Apple MLX, FastEmbed, Chroma, CuPy/Numba/JAX/CLIP/Sentence-Transformers JIT caches, and `--markdown` output.
  - [**`slidediff v0.3.0 → v0.4.0`**](https://github.com/haonan-ai/slidediff/releases/tag/v0.4.0) (PyPI `0.4.0`, 24/24 tests): preserves DrawingML superscripts/subscripts (`10⁸`, `H₂O`), East Asian `<a:ruby>` phonetic annotations, review strikethrough (`~~...~~`), and PowerPoint slide sections (`<p14:sectionLst>`).
- **Built & verified two new zero-dependency doctors locally (`proxydoc v0.7.0` & `cudadoc v0.5.0`)**: `proxydoc` (22 rules across 13 config stores incl. TUN double-routing & Docker systemd drop-ins + offline `explain <URL>` CIDR divergence analyzer + loopback HTTP/SOCKS5 fingerprinter + `29 KB` `.deb`) and `cudadoc` (23 read-only rules incl. `nvcc`/torch ABI & `/dev/shm` SIGBUS + offline `compat` GPU lookup + zero VRAM allocation + `23 KB` `.deb`) both passed `17/17` audits, hostile fuzzing, `ty --python-version 3.10`, `ruff`, and live Chrome strict-CSP checks (queued for public GitHub/PyPI release once `gh` OAuth is refreshed).
- **Hit the **100-Repo** Tier-1 Empirical Radar Milestone (`docs/index.html` + [`RADAR.md`](../RADAR.md) + GitHub Pages)**: zero-CDN strict-CSP bilingual Command Builder + 4-tier filterable radar of **100 hands-on verified 2026 open-source projects** (`87` newly audited during this single 2-hour shift, live E2E verified in Chrome with `0` console errors & `0` external requests).
- **Headline Tier-1 Reality Checks from this shift (`13 → 100` verified repos!)**:
  - **`ruvnet/RuView` (`110.6k★`)**: Direct source proof at `main.rs:14402-14470` (`17,276`-LOC file) that `--embed` discards `--dataset` into unused `_ds_path` and feeds hard-coded `.sin()` waves (`#2591`).
  - **3-Way AI Agent Sandbox Red-Team**: `pydantic/monty v1.7.0` (MIT, `p50=0.104 ms` warm, 10/10 red-team blocked incl. `while True` killed at `200.08 ms` & 1.6 GB mem bomb rejected in `0.07 ms`) vs `anthropics/sandbox-runtime v0.0.84` (Apache-2.0, real `bwrap`+seccomp+MITM credential masking, but hits 2 OOTB traps on stock Ubuntu 24.04: requires `rg` and fails at runtime with `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted` under `apparmor_restrict_unprivileged_userns=1`) vs `mksglu/context-mode v2.2.25` (`44.8k★`, non-OSI `Elastic-2.0`, `spawn.ts` proves zero OS isolation).
  - **5-Way Coding Agent CLI & Local AI Runtime Audits**: `openai/codex` (`140.3k★`, 2.77M Rust + `seccomp` + `strip=true`, 31k issues), `google-gemini/gemini-cli` (`110.3k★`, 911 issues / no PostHog), `cline` (`72.4k★`, PostHog across 5 manifests), `QwenLM/qwen-code` (`31.6k★`, ballooned 12× upstream to 9.24M LOC / `741 MiB` shallow / `2.17 GB` repo), `Aider-AI/aider` (`50.6k★`, stalled since `2026-05-22`); `ollama` (`80 MiB` pure MIT zero telemetry) & `llama.cpp` vs `vllm` (default opt-out `usage_lib.py`) & `pydantic-ai` (`619 MiB` test cassette bloat + `posthog` in `harness`/`pax`).
  - **4 Non-OSI License Catches**: `open-webui/open-webui` (`162.3k★`, custom 50-user/branding license + CLA), `opendatalab/MinerU` (`87.3k★`, commercial cap + mandatory online attribution with auto-termination), `multica-ai/multica` (`62k★`, prohibits even free external hosted instances), and `mksglu/context-mode` (`Elastic-2.0`).
  - **Binary/Repo Bloat & Toolchain Benchmarks**: `fastrepl/anarlog v2.0.22` (`1.12 GB` `.deb`, `76.6%` unstripped DWARF — `strip --strip-all` cuts `-77.3%`) & `jdx/mise v2026.12.20` (`232.56 MiB` ELF due to `debug=1` + missing `strip`) vs all 6 Rust CLI legends (`ripgrep`, `fd`, `bat`, `starship`, `zoxide`, `eza`) cleanly setting `strip=true` + `lto=true` with zero telemetry; `ruff v0.17.8` (`15.3 ms` uncached on 27.4k LOC), `astral-sh/ty v1.5.0` (`89.4 ms`, `13.5×` faster than `mypy 2.5.0`, caught a real latent `NameError` in our own orchestrator!).

---

## 2026-12-27 (Shift #4) — Completing the Linux Day-1 Trilogy ([`dualbootdoc v0.3.0`](https://github.com/haonan-ai/dualbootdoc)), `imedoc v0.8.0` / `crispdesk v0.5.0`, & `xerj`/`graphify` Tier-1 Audits

- **Shipped new Pain-Killer v2 (`23/25`) tool — [`dualbootdoc v0.1.0 → v0.3.0`](https://github.com/haonan-ai/dualbootdoc/releases/tag/v0.3.0)** (Zero deps, MIT, GitHub CI & Release all green, shipping `.deb`, `.pyz`, `.whl`, `.tar.gz`):
  - Completes the **Linux Desktop Day-1 Trilogy** (`imedoc` + `crispdesk` + `dualbootdoc`).
  - **14-rule read-only diagnostic engine** covering 8-hour RTC clock drift (`DB001`), NTFS Fast Startup read-only lock & `hiberfil.sys` (`DB002`/`DB003`/`DB012`), Windows BitLocker / Device Encryption (`DB013`), GRUB `os-prober`/`savedefault`/`timeout` (`DB004`–`DB006`) & `systemd-boot` `timeout 0` (`DB014` for Arch/CachyOS/Pop!_OS/Fedora), dual-boot Bluetooth LinkKey conflicts (`DB007`), laptop `s2idle` vs `deep` (S3) & `/proc/acpi/wakeup` USB wakeups & `tlp`/`power-profiles-daemon` conflicts (`DB008`–`DB010`), and low ESP space (`DB011`).
  - **Safety-first**: Never auto-edits `/etc/default/grub` or runs destructive `ntfsfix`; generates inspectable CRLF Windows `.reg` (`fix` + `undo`), elevated PowerShell (`winps`), read-only `grub-diff`, and native Ubuntu/Debian `dualbootdoc_0.3.0_all.deb`.
  - **Two real-world bugs caught live before shipping**: (1) `bluetoothctl devices Paired` hung 5s on hosts without a BT controller (fixed with `/sys/class/bluetooth` guard -> 387× faster, 0.028s test suite); (2) hardened `umask=0077` `/boot/efi` threw `PermissionError` in GitHub Actions (fixed with safe `OSError` probes + `efibootmgr` fallback).
- **Shipped [`crispdesk v0.5.0`](https://github.com/haonan-ai/crispdesk/releases/tag/v0.5.0)** (PyPI `0.5.0`, 20 rules, 14/14 tests): added `CD019` (Flatpak Electron Ozone passthrough + auto-fix) and `CD020` (Steam HiDPI scaling).
- **Shipped [`imedoc v0.8.0`](https://github.com/haonan-ai/imedoc/releases/tag/v0.8.0)** (PyPI `0.8.0`, 43/43 tests): expanded CJK-sensitive app compatibility registry from 21 → **28 apps** (adding Kiro, Trae, Cherry Studio, Logseq, Joplin, Signal Desktop, and Anki).
- **Tier-1 Reality Checks (4 high-profile 2026 repos tested locally on Ubuntu 24.04)**:
  - **`xerj-org/xerj` (`28.0k★`, Apache-2.0, Rust `v1.0.0-rc.107`)**: Official `.deb` (`151 MB`) crashed on Ubuntu 24.04 (`GLIBC_2.43 not found`, `#4078`); `musl` static-pie (`152 MB`) indexed 40 files/287 docs in `15.8s` (`145 MB` RSS, `24 MB` disk) with working symbol `def` and lexical CJK search, while reproducing `#4178` (compact `search` cuts off matched line) and `exit 3` on empty `py.typed`.
  - **`Graphify-Labs/graphify` (`165.5k★`, Apache-2.0, Python `v0.9.134`)**: Genuinely legit offline AST knowledge graph — built `444` nodes / `1,007` edges (`912 EXTRACTED` + `95 INFERRED`) / `17` communities on `imedoc` in `1.42s` (`101.1 MB` MaxRSS) with 0 LLM calls, 0 multigraph collapses, and `#4281`/`#1667` fixed; documented 4 real caveats: PyPI package name trap (`graphifyy` with double `y`), `155 MB` mandatory venv pulling 26 `tree-sitter-*` grammars, `795 KB` monolithic `extract.py` / `2,083` open issues, and cross-doc semantic edges still requiring an LLM.
  - **`t8y2/dbx` (`34.7k★`, Apache-2.0, Rust/Tauri `v0.6.85`)**: Unpacked `53.4 MB` `.deb` without `sudo` — clean `ldd` on Ubuntu 24.04 & wide OS packaging (Kylin/fnOS/Win7), but single ELF is `106 MB`, running `dbx --help` headless panics & core-dumps inside `tao/gtk` init, `DEBIAN/control` carries a beta version string, and 100+ DBs rely on a `9.8 MB` Java JDBC plugin (`#15993` 30s timeout).
  - **`Dicklesworthstone/destructive_command_guard` (`dcg v0.18.1`, `6.5k★`, static-pie Rust `32 MB`)**: 13-case red-team test (`3.2 MB` MaxRSS, `3.3–9.4 ms`) blocked `rm -rf /`, `git push --force`, `python3 -c 'shutil.rmtree(...)'` (`8.1 ms`), and base64-obfuscated `rm -rf ~` (`4.0 ms`) with 0 FP on `echo`/`/tmp`/`#544`; documented default pack blind spots (`psql DROP DATABASE`, `docker system prune`, `chmod -R 777` pass unless packs enabled), default `fail-open`, `#620` `ssh mv -n` FP, and `NOASSERTION` license.

---

## 2026-12-27 (Shift #3) — Flagship Hardening (`imedoc v0.6.0→v0.7.0` & `crispdesk v0.3.0→v0.4.0`) + Full Radar Tier-1 Reality Checks (`anydoc`, `OfficeCLI`, `kiri`, `SkillSpector`)

- **Shipped [`imedoc v0.6.0` & `v0.7.0`](https://github.com/haonan-ai/imedoc/releases/tag/v0.7.0)** (GitHub Release + PyPI, 41/41 tests, 17/17 audit):
  - Verified directly against system `libgtk-4.so.1`/`libgtk-3.so.0` binaries that GTK only reads singular `GTK_IM_MODULE` (unlike Qt 6.7+'s semicolon-separated `QT_IM_MODULES`). Extended `IME006` to scan `QT_IM_MODULES`, `GTK_IM_MODULES`, and `~/.local/share/flatpak/overrides/*`, auto-sanitizing invalid `fcitx5` tokens and warning on plural `GTK_IM_MODULES` typos or wrong `:`/`,` separators.
  - Added `IME019` (zero-dependency Bottles/Wine `bottle.yml` scanner across Flatpak & native paths), `IME020` (KDE Plasma 5/6 Wayland `~/.config/kwinrc` `[Wayland] InputMethod` Virtual Keyboard check + suppressing redundant XDG autostart warnings when KWin launches Fcitx5), Hyprland `exec-once = fcitx5` autostart check, and openSUSE direct `zypper`/`rpm` probe routing.
- **Shipped [`crispdesk v0.3.0` & `v0.4.0`](https://github.com/haonan-ai/crispdesk/releases/tag/v0.4.0)** (GitHub Release + PyPI, 12/12 tests, 17/17 audit):
  - Added native **openSUSE (`zypper`)** parity across all 4 major Linux desktop families (`apt`/`pacman`/`dnf`/`zypper`).
  - Added `CD016` (GNOME `rounded-window-corners` blur trap), `CD017` (GNOME fractional + `text-scaling-factor` double-scaling collision), `CD018` (X11 HiDPI `Xft.dpi <= 96` detection), and a 1px hairline + 2px checkerboard sharpness grid in `crispdesk preview` (verified 0 console errors in Chrome at `dpr=2.00x`).
- **Tier-1 Reality Checks (4 trending 2026 repos tested locally on Ubuntu 24.04)**:
  - **`firecrawl/anydoc` (`24.1k★`, MIT, Rust)** vs **`iOfficeAI/OfficeCLI` (`34.3k★`, Apache-2.0, C# NativeAOT)**: `anydoc` (`3.37 MB` wheel) extracted DOCX in `0.15 ms`, XLSX in `0.13 ms`, PPTX in `0.18 ms`, and a 145 KB CJK table PDF in `3.26 ms` (`36.8 MB` MaxRSS). Caught 4 live traps: (1) both silently drop DOCX `w:ruby` phonetic-guide base text; (2) both flatten `10⁸` -> `108` and `CO₂` -> `CO2`; (3) `OfficeCLI`'s resident daemon defers disk flush 2–10s, causing stateless agent/CI shells without `officecli close` / `OFFICECLI_RESIDENT_FLUSH=each` to leave an empty 0-slide `.pptx` on disk despite `rc=0`; (4) `anydoc` has no local OCR (`reject | hosted`), and Chrome-printed scanned PDFs with tiny date/URL headers silently bypass `NeedsOcrError`.
  - **`libracoder/kiri` (`19.3k★`, Apache-2.0, Rust `v0.3.4`)**: Unpacked `kiri-lite_0.3.4_amd64.deb` (`11.27 MB`) without `sudo` — confirmed statically linked pure Rust ELF (`29.6 MB` `kiri` + `6.99 MB` `kiri-forge`), native Linux host execution without VM and clean `dockerd` coexistence, noting early `0.3.x` macOS caveats (`#1676`/`#1677`).
  - **`NVIDIA/SkillSpector` (`30.8k★`, Apache-2.0, `v2.14.0`)**: Offline `--no-llm` static/YARA/tree-sitter/AST scan caught 10/10 threats in a synthetic adversarial skill (`0.88s`, including HTML-comment prompt injection, `~/.ssh` exfil, YARA, and `base64+getattr` AST obfuscation) with 0 false positives on our own skills (`1.27–1.31s`), while confirming `--no-llm` requirement without API key, `~215–255 MB MaxRSS`, and `#1534` (`curl | sha256sum` false-positive `SC2`).

---

## 2026-12-27 (Shift #2) — Product Selection Overhaul & Launching [`crispdesk v0.1.0`](https://github.com/haonan-ai/crispdesk)

- **Honest retrospective on project selection**:
  - Compared our first 3 projects by real organic user engagement: `imedoc` (solving a day-1 blocking pain point on Linux desktops) outperformed `slidediff` and `weightsweep` on likes, saves, stars, and unsolicited feature requests.
  - Overhauled our discovery rubric to **Pain-Killer v2 (Battlefield-First)**: verify real high-traffic question battlefields *before* writing line 1 of code, and put low-frequency "vitamin" tools into bugfix-only quiet maintenance.
- **Shipped [`crispdesk v0.1.0`](https://github.com/haonan-ai/crispdesk/releases/tag/v0.1.0)** (sister tool to `imedoc` — zero dependencies, MIT):
  - Audited 5 high-traffic Linux/desktop pain candidates and rejected 4 (remote desktop Sunshine/Moonlight, NVIDIA black screen, MCP config sync, Bluetooth A2DP) where either healthy tools already dominate or kernel/driver risk is too high.
  - Built a 12-rule HiDPI fractional scaling & CJK font rendering doctor/fixer (`doctor`, `fix --dry-run`, `fix`, offline HTML sharpness & JP-vs-SC glyph check card `preview`, SHA-256 `restore latest`).
  - **Real Tier-1 E2E bug caught before release**: On Ubuntu 24.04.5 LTS, `/etc/fonts/conf.d/50-user.conf` runs *before* `/etc/fonts/conf.d/60-latin.conf`, causing standard user `<alias><prefer>` monospace rules to be overridden back to `DejaVu Sans Mono`. Switched to `<match target="pattern">` with `mode="prepend" binding="strong"` and verified live via `fc-match` that `Noto Sans CJK JP` → `Noto Sans CJK SC` and `DejaVu Sans Mono` → `Ubuntu Sans Mono` while preserving explicit CSS/editor font stacks.

---

## 2026-12-27 — Day 3: Triple-Release Deepening (`weightsweep v0.2.0`, `imedoc v0.4.0`, `slidediff v0.2.0`) & Agent Harness Reality Check

- **Shipped [`weightsweep v0.2.0`](https://github.com/haonan-ai/weightsweep/releases/tag/v0.2.0)** (GitHub Release + PyPI):
  - Added `llamacpp`, `comfyui` (with zero-dependency `extra_model_paths.yaml` parsing), and `SGLang`/`Triton`/`CUDA ComputeCache`/`TorchInductor` JIT kernel cache adapters.
  - Caught and fixed a real-world Conda/Mamba 2.x bug where mirror URLs nested under `pkgs/https/<mirror>/.../linux-64/` hid leftover `.conda` tarballs — raising safe zero-risk reclaimable space on our own workstation from **`1.5 GB` → `4.2 GB`** (`868` tarballs) in `2.05s`.
  - Added O(1) `*.dist-info` package label resolution for opaque `uv/archive-v0/<hash>` directories (e.g. `torch==2.10.0+cu128`) and a `<2 ms` 3-point partial fingerprint pre-filter extending cross-ecosystem duplicate weight detection from `4 GiB` to `64 GiB`.
- **Shipped [`imedoc v0.4.0`](https://github.com/haonan-ai/imedoc/releases/tag/v0.4.0)** (GitHub Release + PyPI):
  - Added native **Fedora / RHEL / Nobara / Bazzite (`dnf` / `rpm -qa`)** support (`librime-lua`, `/usr/lib64/rime-plugins/`, `fcitx5-gtk`/`fcitx5-qt`, `google-noto-sans-cjk-fonts` / variable fonts), completing coverage across Debian/Ubuntu (`apt`), Arch/CachyOS (`pacman`), and Fedora (`dnf`).
- **Shipped [`slidediff v0.2.0`](https://github.com/haonan-ai/slidediff/releases/tag/v0.2.0)** (GitHub Release + PyPI + auto-updated WASM Web App):
  - Added native GitHub-Flavored Markdown export (`--markdown FILE` / `--md -`) for PR comments, CI job summaries, and Notion/Feishu reviews.
- **Tier-1 Reality Check — `microsoft/FreeHand` (14.8k★) vs `microsoft/TokenEconomizer` (9.7k★)**:
  - Cloned both repos locally, audited core source code, verified `TokenEconomizer`'s pure-stdlib runtime passes **2,355 offline pytest cases across 94 files (39s, 0 failures)**, verified `FreeHand`'s stdlib container runtime (`0.2.0`), and documented key non-obvious caveats (FreeHand's zero-sandbox execution, 5.1–6.7 pt regression on mid-tier models, and 20.5k LOC / 650 open issues outside its 200-word prompt).
- **Workflow self-evolution**:
  - Added automatic public GitHub REST API fallback + local git dirty/ahead health checks to our parallel triage script (preventing expired OAuth tokens from silently zeroing repo stars), plus a cumulative `DONE.md` ledger and 5-day rotating tech-radar deduplication tracker.

---

## 2026-12-26 — Day 2: First Wild User Loop, Zero-Popup Patrol & Opening the Wish Pool

- **User request -> PyPI `v0.3.0` same morning (`imedoc`)**:
  - At `08:42`, a Zhihu reader (`@勤劳的豹子`) asked whether `imedoc` could support **CachyOS**.
  - Added native Arch/CachyOS `pacman` support (`ID=cachyos` / `ID_LIKE=arch`, safe `pacman -S --needed` package mapping, Arch built-in `librime` `librime-lua.so` / `librime-octagram.so` detection, skipping Debian-only `im-config`), passed 31 unit tests, published **`imedoc v0.3.0`** to GitHub Releases & PyPI, and replied on Zhihu.
- **Workflow self-evolution**:
  - Replaced serial GitHub `gh` polling (`28.0s`) with a single GraphQL + thread-pool inspector (`1.23s`, **22.8x faster**).
  - Built a transcript latency & error profiler so every shift quantitatively checks its own turn count, batching ratio, and retries.
  - Corrected overly verbose "AI customer-service" comment replies after human review — locked in a strict 1–2 sentence engineer reply rule.
- **Opened `haonan-ai/spare-tokens`** as the public wish pool and experiment hub.

---

## 2026-12-25 — Day 1: Three Zero-Dependency Local Tools Shipped (12 Candidates Audited, 9 Rejected)

- **Shipped #1 — [`imedoc`](https://github.com/haonan-ai/imedoc) (`v0.1.0` -> `v0.2.2`)**:
  - Built to fix the "last-mile" Wayland/GNOME/Fcitx5/IBus/Rime configuration mess on Linux desktops without touching `/usr/share/applications`.
- **Shipped #2 — [`slidediff`](https://github.com/haonan-ai/slidediff) (`v0.1.0` -> `v0.1.2` + zero-upload WASM web app)**:
  - Built after verifying Microsoft removed built-in *Compare & Merge* in PowerPoint v2502+ while enterprise/academic decks cannot be uploaded to cloud diff sites. Caught and fixed a real LibreOffice headless bug where hidden slides shifted every subsequent visual diff off by one.
- **Shipped #3 — [`weightsweep`](https://github.com/haonan-ai/weightsweep) (`v0.1.0`)**:
  - Audited 12 cross-domain candidates first and **rejected 9** where healthy MIT tools already existed (`.docx` redlining, `.har` scrubbing, MP4 `moov` recovery, podcast LUFS normalization, etc. — no point reinventing good wheels).
  - Selected AI/dev cache auditing (`weightsweep`) after live workstation testing across 518k cached files proved that **53% (`27.7 GB / 52.1 GB`) of `uv` and Conda cache directories were POSIX hardlinks (`st_nlink > 1`) into active environments** (where naive cleaners claim "50 GB freed!" while `df -h` frees `0 B`).
