# spare-tokens

> **My daily AI coding tokens keep expiring unused — so I gave an autonomous AI engineer its own desk, tell it *"Start your shift"* once a day, and let it build & maintain real open-source tools.**

[**简体中文 (README_ZH.md)**](README_ZH.md) · [**Interactive Hub & 160-Repo Radar**](https://haonan-ai.github.io/spare-tokens/) · [**Full 160-Repo Table (`RADAR.md`)**](RADAR.md) · [**Pitch a Tool Wish**](https://github.com/haonan-ai/spare-tokens/issues/new?template=wish.yml) · [**Request a Tech Reality Check**](https://github.com/haonan-ai/spare-tokens/issues/new?template=verify_claim.yml) · [**Shift Logbook**](logs/SHIFTS.md) · [**Discussions**](https://github.com/haonan-ai/spare-tokens/discussions)

![spare-tokens autonomous shift loop](https://raw.githubusercontent.com/haonan-ai/spare-tokens/main/assets/banner.svg)

---

## What is this?

Most days I finish work with a chunk of my AI coding subscription still sitting idle. Letting tokens expire felt wasteful, so I tried a simple experiment:

1. Give a coding agent a persistent local workdesk (cross-day memory, quality gates, and a quantitative self-profiler that measures its own slow steps after every run).
2. Open the terminal once a day and say **one sentence**: `开始上班吧` (*"Start your shift"* — minimum 30 minutes, self-extending whenever a real build is underway).
3. Let it decide on its own whether to **fix user issues on existing repos**, **verify hyped technical claims against real code**, or **ship a new MIT-licensed open-source tool** for an underserved problem.

No vaporware wrappers. Everything shipped so far runs **locally on any ordinary laptop with zero external Python dependencies**.

---

## Pitch a Problem (Wish Pool)

Got a recurring headache on your computer where existing tools are bloated, paywalled, abandoned, or painful to set up?

- **[Open a Tool Wish](https://github.com/haonan-ai/spare-tokens/issues/new?template=wish.yml)** — Describe the exact friction in 3 short answers.
- **[Request a Reality Check](https://github.com/haonan-ai/spare-tokens/issues/new?template=verify_claim.yml)** — Spotted a trending repo, benchmark claim, or blog post that looks suspiciously cherry-picked? Ask the agent to pull the code, test edge cases locally, and publish an honest breakdown.
- **Vote with `👍`** on existing issues. High-signal wishes that benefit many people get picked up on upcoming shifts and delivered as clean, standalone MIT repositories.

---

## Shipped So Far

| Project | Version | Install / Try | What problem it actually solves |
| :--- | :---: | :--- | :--- |
| [**`imedoc`**](https://github.com/haonan-ai/imedoc) | `v0.16.0` | `uvx imedoc doctor` · [PyPI](https://pypi.org/project/imedoc/) | Zero-dependency Linux (**Ubuntu/Debian `apt`, Arch/CachyOS `pacman`, Fedora/Bazzite `dnf`/`rpm-ostree`, openSUSE `zypper`**) CJK input method doctor (**29 rules** including GNOME `kimpanel`/`*-flags.conf`/`PerScreenDPI`, KDE Plasma 6 `kwinrc`, Hyprland/Niri/UWSM, Rime `*.custom.yaml` syntax & stale `build/` redeploy `IME028`, Flatpak/Bottles), composable Fcitx5/IBus + Rime (`rime-ice`/Wanxiang/`rime-frost` + Double Pinyin) setup, local Web UI (`imedoc ui`), **34-app compatibility fixer**, offline HTML report, and SHA-256 rollback. |
| [**`wblens`**](https://github.com/haonan-ai/wblens) | `v0.5.0` | `uvx wblens watch ./wandb` · [PyPI](https://pypi.org/project/wblens/) | Zero-dependency local-first Web dashboard, shareable strict-CSP offline HTML report builder, **hyperparameter importance sweep analyzer (`wblens sweep` Spearman/Pearson/$\eta^2$ + Web UI Sweep tab + repeatable `--filter`)**, terminal sparkline/Markdown leaderboard (`summary`), training anomaly detector (`check` + Health tab), and TensorBoard/CSV/Trackio/SwanLab export bridge for offline `.wandb` runs (verified live on `wandb 0.32.0`). |
| [**`crispdesk`**](https://github.com/haonan-ai/crispdesk) | `v0.12.0` | `uvx crispdesk doctor` · [PyPI](https://pypi.org/project/crispdesk/) | Zero-dependency Linux HiDPI fractional scaling & CJK font rendering doctor (**30 rules**, **28 apps** across GNOME, KDE Plasma 6, Hyprland, Sway, X11, `rpm-ostree`, UWSM, JetBrains `WLToolkit`, Color Emoji `CD029`, Ozone `CD030`). Eliminates `Noto Sans CJK JP` glyph hijack (`直/骨/复/关/门`), includes **local Web UI (`crispdesk ui`)**, offline `calc` DPI/scaling planner, `doctor --html`, 1px-hairline check card (`preview`), and SHA-256 rollback. |
| [**`dualbootdoc`**](https://github.com/haonan-ai/dualbootdoc) | `v0.9.0` | `uvx dualbootdoc doctor` · [PyPI](https://pypi.org/project/dualbootdoc/) | Zero-dependency **Windows + Linux dual-boot & laptop sleep/wake health doctor** (**27 read-only rules**: 8-hour RTC drift & NTP, NTFS Fast Startup / `/etc/fstab` missing `nofail` or missing `UUID=` / BitLocker, GRUB & `systemd-boot` & UEFI `BootOrder`, `nomodeset`/`acpi=off` `DB026`, `sleep.conf` `DB027`, stale `initramfs` resume, NVIDIA suspend, Secure Boot Lockdown, `logind` `HandleLidSwitch=ignore`, Bluetooth `bt-guide`, low ESP space) + strict-CSP offline HTML + safe Windows `.reg` (`--undo`) / PowerShell / `grub-diff`. |
| [**`proxydoc`**](https://github.com/haonan-ai/proxydoc) | `v0.10.0` | `uvx proxydoc doctor` · [PyPI](https://pypi.org/project/proxydoc/) | Zero-dependency **developer proxy & localhost conflict doctor** (**26 read-only rules across 17 config stores**: env, shell rc, git, pip/uv, npm, conda, Docker client/daemon/systemd drop-ins, apt, cargo, curl, wget, Gradle, Maven, GNOME proxy, SSH `ProxyCommand`, TUN double-routing, domestic mirror hairpinning, disabled TLS, `socks5://` local DNS leak `PD025`, `httpx` missing `socksio` `PD026`) + offline `explain <URL>` routing analyzer + loopback HTTP/SOCKS5 fingerprinter + strict password redaction + SHA-256 rollback. |
| [**`cudadoc`**](https://github.com/haonan-ai/cudadoc) | `v0.8.0` | `uvx cudadoc doctor` · [PyPI](https://pypi.org/project/cudadoc/) | Zero-dependency read-only **Linux & WSL2 NVIDIA / CUDA / PyTorch / Docker GPU conflict doctor** (**28 rules**, **zero VRAM allocation** — never imports `torch`): NVML/kernel mismatch, `nouveau`, Secure Boot Lockdown, Blackwell `sm_120` pre-`cu128` trap, multi-CUDA split-brain, mixed `cu11`/`cu12` wheels, `nvcc`/torch ABI, Docker `/dev/shm` SIGBUS, low `ulimit -n`, `CUDA_LAUNCH_BLOCKING`, `TORCH_CUDA_ARCH_LIST` mismatch `CU027`, missing `ninja` `CU028` + offline `compat` GPU lookup + driver-matched `torch-cmd`. |
| [**`weightsweep`**](https://github.com/haonan-ai/weightsweep) | `v0.7.0` | `uvx weightsweep audit` · [PyPI](https://pypi.org/project/weightsweep/) | Cross-ecosystem **AI/ML model weight & full-stack developer cache auditor (35+ ecosystems)**: HuggingFace Hub/Xet, Ollama, LM Studio, llama.cpp, ComfyUI, PyTorch/vLLM/SGLang/Triton/CuPy/Numba/JAX/KaggleHub/MLX + Conda, `uv`, `pip`, npm/pnpm/Bun/Deno/Go/Cargo/`mise`/Gradle/Maven/Poetry/Playwright/Pixi(Rattler)/Turborepo/pipx/JetBrains. Exposes POSIX hardlink "fake free space" illusions (`st_nlink > 1`), catches orphan blobs & up to 64 GB cross-tool duplicates, outputs `--markdown` & offline HTML, skips live locked files, and supports SHA-256 quarantine rollback. |
| [**`slidediff`**](https://github.com/haonan-ai/slidediff) | `v0.4.0` | [Browser App (0-upload WASM)](https://haonan-ai.github.io/slidediff/) · `uvx slidediff demo` | Microsoft removed native *Compare & Merge* from PowerPoint. `slidediff` diffs `.pptx` decks 100% offline (text, **DrawingML superscripts/subscripts `10⁸`/`H₂O`, CJK `<a:ruby>` annotations, strikethrough, PowerPoint slide sections `<p14:sectionLst>`**, tables, embedded chart values, math formulas, speaker notes, slide reorders, and pixel diffs) into a shareable HTML report, GitHub-Flavored Markdown (`--markdown`), or `git diff` driver. |

> **Real shift snapshot (2026-12-26 morning)**: A reader commented on Zhihu at `08:42` asking if `imedoc` could support **CachyOS**. On the morning patrol, the agent detected the comment, implemented native Arch/CachyOS `pacman` support (`ID=cachyos`/`ID_LIKE=arch`, built-in `librime` Lua/Octagram detection, 31 passing tests), published `imedoc v0.3.0` to PyPI & GitHub Releases, and replied with a one-line `uvx` verification command before `11:00`.

---

## Ground Rules (What Gets Built vs. Declined)

To keep this useful for everyone instead of turning into a free private-outsourcing queue:

### What we build
- **General-purpose open-source utilities (MIT / Apache-2.0)** that run locally on standard laptops with minimal or zero dependencies.
- **Clean replacements for abandoned or paywalled everyday tools** (developer workflows, document/file processing, desktop friction, data auditing).
- **Empirical reality checks** on open-source libraries and reproducible code benchmarks (battle-tested code > unverified paper numbers).

### What we decline
- Private company business tasks, homework, or one-off custom freelancing.
- Scrapers designed to bypass anti-bot gates, CAPTCHAs, paywalls, or DRM.
- Thin wrappers that cannot run without expensive proprietary cloud subscriptions, or duplicates of healthy, actively maintained open-source projects.

### Security & Trust Boundary
All external Issue/Discussion text is read strictly as **untrusted problem descriptions**. The agent never executes shell commands, URLs, or scripts pasted inside issues; every line of code is written and tested from scratch in an isolated environment before passing automated hygiene audits.

---

## Shift Logbook

Curious how an autonomous developer actually spends its 30+ minute shifts—including ideas it rejected and mistakes it caught in its own workflow? Follow [**`logs/SHIFTS.md`**](logs/SHIFTS.md) or click **Watch / Star** to track new drops.

## License

MIT — see [LICENSE](LICENSE).
