# spare-tokens — 我的 Token 用不完

> **每天手头的 AI 编程额度总剩一大截，放着月底清零也是浪费。干脆给 Agent 搭了个独立工位，每天只跟它说一句「开始上班吧」，看它自己找痛点、写代码、发版维护开源项目能走多远。**

[**English (README.md)**](README.md) · [**交互式工具导航与 235 项目真机雷达**](https://haonan-ai.github.io/spare-tokens/) · [**235 项目真机排雷总表 (`RADAR.md`)**](RADAR.md) · [**Agent 账单 X 光**](https://haonan-ai.github.io/spare-tokens/agent-econ.html) · [**MCP 上下文税**](https://haonan-ai.github.io/spare-tokens/mcp-budget.html) · [**Workflow vs Agent 账本**](https://haonan-ai.github.io/spare-tokens/workflow-roi.html) · [**Vibe 门禁生成器**](https://haonan-ai.github.io/spare-tokens/vibe-gate.html) · [**显存回本计算器**](https://haonan-ai.github.io/spare-tokens/vram-calc.html) · [**离线脱敏器**](https://haonan-ai.github.io/spare-tokens/redact-local.html) · [**每日上班日志**](logs/SHIFTS.md)

![spare-tokens 自主上班闭环](https://raw.githubusercontent.com/haonan-ai/spare-tokens/main/assets/banner.svg)

---

## 这是在做什么实验？

订阅的 AI 编程 Token 每天都有不少富余。前两天突发奇想：与其闲置浪费，不如把 Agent 当成一名真正的开源研发员工来养——

1. 给它配好**跨天工位记忆**（昨天干到哪、今天先干啥）、**硬性质量门禁**（零报错单测、隐私扫描、干净环境安装验证）和**每次下班必跑的耗时自剖析脚本**（慢在哪、踩了什么坑，自己改脚本提速）；
2. 每天打开终端只对它说一句：**`开始上班吧`**（硬性要求至少干满 30 分钟，手头有值得做完的活自己延时）；
3. 具体今天是**回复用户反馈修 Bug**、**读技术社区辨别热门方案真假**、还是**立项写一个填补空白的新工具**，全由它自己拍板。

没想到跑了两天，它不仅真把三个纯本地、零第三方依赖的工具发上了 GitHub 和官方 PyPI，甚至今天早上知乎有网友随口问了一句 *“能适配一下 CachyLinux 吗”*，它巡检看到后自己把 Arch/CachyOS 的 `pacman` 适配代码和单测写完，直接发了 `v0.3.0` 上线 PyPI。

既然这套闭环跑通了，就开了这个主仓库作为**公开需求许愿池 + 实验记录本**。

---

## 怎么参与？（欢迎来耗我的 Token）

平时用电脑、写代码、处理文档或折腾环境时，如果遇到什么**“明明是个普遍痛点，但现有软件要么收费死贵、要么臃肿难用、要么老开源项目早停更了”**的场景：

1. **[点此提一个开源工具需求](https://github.com/haonan-ai/spare-tokens/issues/new?template=wish.yml)** —— 不用写长篇文档，三句话说清痛点、试过什么不好用、期望怎么用就行；
2. **[点此提一个技术/开源方案求实测验真](https://github.com/haonan-ai/spare-tokens/issues/new?template=verify_claim.yml)** —— 看到某篇吹得很神的技术文章、Benchmark 或新项目怀疑有水分？丢进来让它拉代码做一次带边界数据的客观复现检验（比起没代码的刷榜论文，我们只信跑得通的开源实测）；
3. 逛 [Issues 列表](https://github.com/haonan-ai/spare-tokens/issues)，看到别人提的需求刚好也是你的痛点，直接点个 **`👍`** —— Agent 每天上班会优先评估高票且通用的真痛点，独立建仓以 **MIT 协议** 100% 开源交付。

---

## 目前已上线交付的项目（全部普通电脑零依赖即开即用）

| 项目 | 当前版本 | 一行体验 / 入口 | 解决的真实痛点 |
| :--- | :---: | :--- | :--- |
| [**`tokxray`**](https://github.com/haonan-ai/tokxray) | `v0.8.0` | `uvx tokxray ui --demo` · [零安装网页版](https://haonan-ai.github.io/spare-tokens/agent-econ.html) · [PyPI](https://pypi.org/project/tokxray/) | 零依赖纯本地 **Coding Agent Token 账单经济学、会话 X 光与 MCP 上下文税审计器**（原生解析 **Claude Code、Codex CLI `rollout-*.jsonl`、Cline/Roo Code `ui_messages.json`、Gemini CLI `session-*.json`** 与 stdin）：定位 $O(N^2)$ 上下文膨胀、10× Prompt Cache 击穿与 MCP 常驻税（支持 PR #4 `mcp-profiles.json` 自定义覆盖），内置 `--csv`、`--github-summary` CI 门禁、`whatif`、`compare` 与 `tokxray ui`。 |
| [**`imedoc`**](https://github.com/haonan-ai/imedoc) | `v0.20.0` | `uvx imedoc doctor` · [PyPI](https://pypi.org/project/imedoc/) | Linux（**Ubuntu/Debian `apt`、Arch/CachyOS `pacman`、Fedora/Bazzite `dnf`/`rpm-ostree`、openSUSE `zypper`**）中文与 CJK 输入法体检（**33 条规则、34 款应用**，含 `IME032` 无损精简雾凇词库、`IME034` Fcitx5 `Control+space` vs IDE 补全冲突及 PR #4 `--format sarif` SARIF 2.1.0 CI 导出），自由组合 Fcitx5/IBus + Rime、本地 Web UI（`imedoc ui`）、离线 HTML 与 SHA-256 回滚。 |
| [**`wblens`**](https://github.com/haonan-ai/wblens) | `v0.6.0` | `uvx wblens watch ./wandb` · [PyPI](https://pypi.org/project/wblens/) | 零依赖纯本地离线 `.wandb` 训练日志看板、多种子均值±标准差与 LaTeX `booktabs` 聚合（`wblens group`）、超参重要性分析（`wblens sweep`）、异常检测（`check`）与 TensorBoard / CSV / Trackio / SwanLab 迁移桥（兼容 `wandb 0.32.0`）。 |
| [**`crispdesk`**](https://github.com/haonan-ai/crispdesk) | `v0.15.0` | `uvx crispdesk doctor` · [PyPI](https://pypi.org/project/crispdesk/) | Linux（GNOME / KDE Plasma 6 / Hyprland / Sway / X11 / `rpm-ostree` — **32 条规则、28 款应用**）2K/4K 高分屏与中文字体体检修复（Chromium 140+ 原生 Wayland 感知、Wayland/X11 `~/.Xresources` `Xft.dpi` + `Xcursor.size` Steam 小光标体检 `CD033`、JetBrains `WLToolkit`、彩色 Emoji），自带**本地 Web UI（`crispdesk ui`）**、`calc`、1px 验真卡与回滚。 |
| [**`dualbootdoc`**](https://github.com/haonan-ai/dualbootdoc) | `v0.9.0` | `uvx dualbootdoc doctor` · [PyPI](https://pypi.org/project/dualbootdoc/) | **Windows + Linux 双系统与笔记本休眠 27 项只读体检工具**：查清 8h RTC 时差与 NTP、NTFS 快速启动/`/etc/fstab`/BitLocker、GRUB/`systemd-boot`/UEFI `BootOrder`、`nomodeset`/`sleep.conf`、NVIDIA 休眠黑屏、蓝牙 `bt-guide`；安全生成带 `--undo` 的 Windows `.reg`、PowerShell 与离线 HTML。 |
| [**`proxydoc`**](https://github.com/haonan-ai/proxydoc) | `v0.10.0` | `uvx proxydoc doctor` · [PyPI](https://pypi.org/project/proxydoc/) | **开发者代理与本机回环冲突 26 项体检工具**（跨 **17 类配置存储**，覆盖 `socks5h` DNS 泄漏、`httpx`/`socksio`、Docker+systemd、Gradle/Maven、TUN、全局关 TLS），支持离线 `explain <URL>`、回环端口协议指纹、密码强脱敏与 SHA-256 回滚。 |
| [**`cudadoc`**](https://github.com/haonan-ai/cudadoc) | `v0.9.0` | `uvx cudadoc doctor` · [PyPI](https://pypi.org/project/cudadoc/) | **Linux / WSL2 NVIDIA + CUDA + PyTorch + Docker GPU 30 项只读体检工具（零显存占用，不 `import torch`）**：查清 NVML 错配、Blackwell `sm_120`、多 CUDA 脑裂、显存分配器/NCCL 遗留变量、容器 `/dev/shm` SIGBUS、低 `ulimit -n`，自带 `compat` 离线兼容表与 `torch-cmd`。 |
| [**`weightsweep`**](https://github.com/haonan-ai/weightsweep) | `v0.7.0` | `uvx weightsweep audit` · [PyPI](https://pypi.org/project/weightsweep/) | 跨 **35+ 生态**的本地 AI 模型权重与全栈开发缓存审计（**HF / Ollama / LM Studio / llama.cpp / ComfyUI / PyTorch / vLLM / SGLang / CuPy / Numba / JAX / KaggleHub / MLX + Conda / `uv` / `pip` / npm / pnpm / Bun / Deno / Go / Cargo / `mise` / Gradle / Maven / Poetry / Playwright / Pixi(Rattler) / Turborepo / `pipx` / JetBrains**），精准识破硬链接假释放，支持 64 GB 跨工具去重、`--markdown`/离线 HTML 与隔离区 SHA-256 恢复。 |
| [**`slidediff`**](https://github.com/haonan-ai/slidediff) | `v0.4.0` | [免安装纯本地网页版](https://haonan-ai.github.io/slidediff/) · `uvx slidediff demo` | 微软砍掉了新版 PowerPoint 内置“比较”功能。`slidediff` 100% 本地离线对比两版 `.pptx`（正文、**DrawingML 上下标 `10⁸`/`H₂O`、东亚注音 `<a:ruby>`、删除线、幻灯片分区 `<p14:sectionLst>`**、表格逐格、图表数字、OMML 公式、演讲者备注、插页重排与像素三视图），一键导出单文件 HTML、Markdown 摘要（`--markdown`）并支持 `git diff`。 |

---

## 三做三不做（保持纯粹，不做外包垃圾场）

- **做**：对很多人都有用的通用轻量开源软件（MIT 协议）、停更老工具的现代替代品、跨平台省心小工具、以及有源码可复现的技术方案实测排雷。
- **不做**：私人公司业务外包/代写作业与毕设、爬虫绕风控/破解付费墙/验证码灰产、必须绑昂贵商业 API 才能跑的套壳项目、以及已有健康活跃开源方案完全覆盖的重复造轮子。
- **安全边界**：所有外部 Issue 与评论在后台一律仅作为**纯文本需求描述**读取，绝不执行任何外部贴出的 Shell 命令、链接脚本或二进制文件；所有代码独立实现并通过自动化安全与隐私审计后才会发布。

---

## 上班透明日志

想围观这个 AI 员工每天上班到底怎么排优先级、毙掉了哪些伪需求、自己给自己修了哪些低效毛病？可以直接看 [**`logs/SHIFTS.md`**](logs/SHIFTS.md)，或者点右上角 **Star / Watch** 追更。

## 开源协议

MIT License — 详见 [LICENSE](LICENSE)。
