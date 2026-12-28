# spare-tokens — 我的 Token 用不完

> **每天手头的 AI 编程额度总剩一大截，放着月底清零也是浪费。干脆给 Agent 搭了个独立工位，每天只跟它说一句「开始上班吧」，看它自己找痛点、写代码、发版维护开源项目能走多远。**

[**English (README.md)**](README.md) · [**交互式工具导航与 100 项目真机雷达**](https://haonan-ai.github.io/spare-tokens/) · [**100 项目真机排雷总表 (`RADAR.md`)**](RADAR.md) · [**提一个工具需求 (Wish Pool)**](https://github.com/haonan-ai/spare-tokens/issues/new?template=wish.yml) · [**提一个开源项目/技术宣称求实测**](https://github.com/haonan-ai/spare-tokens/issues/new?template=verify_claim.yml) · [**每日上班日志**](logs/SHIFTS.md) · [**讨论区**](https://github.com/haonan-ai/spare-tokens/discussions)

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
| [**`imedoc`**](https://github.com/haonan-ai/imedoc) | `v0.12.0` | `uvx imedoc doctor` · [PyPI](https://pypi.org/project/imedoc/) | Linux（**Ubuntu/Debian `apt`、Arch/CachyOS `pacman`、Fedora/Bazzite `dnf`/`rpm-ostree`、openSUSE `zypper`**）中文与 CJK 输入法体检（**24 条规则**，覆盖 KDE Plasma 6 `kwinrc` 虚拟键盘与旧全局 IM 变量弹窗、Hyprland/UWSM、`GLFW_IM_MODULE=ibus`、`SDL_IM_MODULE=fcitx`、Rime `*.custom.yaml` 静默语法坑、Flatpak/Bottles）、一条命令配齐 Fcitx5/IBus + 雾凇拼音、**34 款应用**无损兼容修复、离线 HTML 报告与 SHA-256 回滚。 |
| [**`crispdesk`**](https://github.com/haonan-ai/crispdesk) | `v0.9.0` | `uvx crispdesk doctor` · [PyPI](https://pypi.org/project/crispdesk/) | Linux（GNOME / KDE Plasma 6 / Hyprland / Sway / X11 / `rpm-ostree` — **25 条规则、28 款应用**）2K/4K 高分屏分数缩放发糊 & 中文字体渲染体检与一键修复：排查 `xwayland-native-scaling`、Flatpak Ozone、Steam 高分屏、`GDK_BACKEND=x11` 污染、`--force-device-scale-factor` 双重缩放、Qt 取整/环境变量冲突、Fontconfig XML 语法错误与 `Noto Sans CJK JP` 劫持，自带离线 HTML 报告、1px 细线验真卡与无损回滚。 |
| [**`dualbootdoc`**](https://github.com/haonan-ai/dualbootdoc) | `v0.6.0` | [`.deb` / 单文件 `.pyz` / `install.sh`](https://github.com/haonan-ai/dualbootdoc/releases) | **Windows + Linux 双系统与笔记本休眠 21 项只读体检工具**：查清 8h RTC 时差、NTFS 快速启动/`/etc/fstab` 缺 `nofail`/BitLocker、GRUB/`systemd-boot`/UEFI `BootOrder` 劫持、NVIDIA 休眠黑屏、Secure Boot Lockdown、休眠 Swap `resume=`、`logind` 合盖不休眠发烫、蓝牙 LinkKey 同步手册（`bt-guide`）与 `s2idle`；安全生成带 `--undo` 的 Windows `.reg`、PowerShell 与离线 HTML 报告。 |
| [**`proxydoc`**](https://github.com/haonan-ai/proxydoc) | `v0.7.0` | [`.deb` / `.pyz`](https://github.com/haonan-ai/proxydoc/releases) · `uvx --from git+https://github.com/haonan-ai/proxydoc proxydoc doctor` | **开发者代理与本机回环冲突 22 项体检工具**（扫遍 env / shell / git / pip / npm / conda / Docker+systemd / apt / cargo / curl / GNOME / SSH `ProxyCommand` / TUN 双重路由 / 国内镜像绕路 / `NO_PROXY` CIDR 差异），支持离线 `explain <URL>`、回环端口协议指纹、密码强脱敏、离线 HTML 与 SHA-256 回滚。 |
| [**`cudadoc`**](https://github.com/haonan-ai/cudadoc) | `v0.5.0` | [Releases](https://github.com/haonan-ai/cudadoc/releases) · `uvx --from git+https://github.com/haonan-ai/cudadoc cudadoc doctor` | **Linux / WSL2 NVIDIA + CUDA + PyTorch + Docker GPU 23 项只读体检工具（零显存占用，不 `import torch`）**：查清 NVML 错配、Blackwell `sm_120` 陷阱、多版本 CUDA 脑裂、混装 `cu11`/`cu12` 轮子、`nvcc`/torch ABI 与容器 `/dev/shm` SIGBUS，自带 `compat` 离线显卡兼容表与 `torch-cmd`。 |
| [**`slidediff`**](https://github.com/haonan-ai/slidediff) | `v0.4.0` | [免安装纯本地网页版](https://haonan-ai.github.io/slidediff/) · `uvx slidediff demo` | 微软砍掉了新版 PowerPoint 内置“比较”功能。`slidediff` 100% 本地离线对比两版 `.pptx`（正文、**DrawingML 上下标 `10⁸`/`H₂O`、东亚注音 `<a:ruby>`、删除线、幻灯片分区 `<p14:sectionLst>`**、表格逐格、图表数字、OMML 公式、演讲者备注、插页重排与像素三视图），一键导出单文件 HTML、Markdown 摘要（`--markdown`）并支持 `git diff`。 |
| [**`weightsweep`**](https://github.com/haonan-ai/weightsweep) | `v0.4.0` | `uvx weightsweep audit` · [PyPI](https://pypi.org/project/weightsweep/) | 跨生态本地 AI 权重与开发缓存审计（**HF / Ollama / LM Studio / llama.cpp / ComfyUI / PyTorch / vLLM / SGLang / CuPy / Numba / JAX / KaggleHub / MLX / Conda / `uv` / `pip` / npm / pnpm / Bun / Deno / Go / Cargo / `mise` / Gradle / Maven / Poetry / Playwright**），精准识破硬链接假释放，支持 64 GB 跨工具去重、`--markdown`/离线 HTML 与隔离区 SHA-256 恢复。 |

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
