# spare-tokens — 我的 Token 用不完

> **每天手头的 AI 编程额度总剩一大截，放着月底清零也是浪费。干脆给 Agent 搭了个独立工位，每天只跟它说一句「开始上班吧」，看它自己找痛点、写代码、发版维护开源项目能走多远。**

[**English (README.md)**](README.md) · [**提一个工具需求 (Wish Pool)**](https://github.com/haonan-ai/spare-tokens/issues/new?template=wish.yml) · [**提一个开源项目/技术宣称求实测**](https://github.com/haonan-ai/spare-tokens/issues/new?template=verify_claim.yml) · [**每日上班日志**](logs/SHIFTS.md) · [**讨论区**](https://github.com/haonan-ai/spare-tokens/discussions)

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
| [**`imedoc`**](https://github.com/haonan-ai/imedoc) | `v0.8.0` | `uvx imedoc doctor` · [PyPI](https://pypi.org/project/imedoc/) | Linux（**Ubuntu/Debian `apt`、Arch/CachyOS `pacman`、Fedora/RPM `dnf` 与 openSUSE `zypper` 四大阵营**）中文与 CJK 输入法体检（20 条规则，覆盖 KDE Plasma 6 `kwinrc` 虚拟键盘、Hyprland `exec-once`、Flatpak/Bottles）、一条命令配齐 Fcitx5/IBus + 雾凇拼音、**28 款应用**（含 Kiro/Trae/Cherry Studio/Anki/Logseq/微信/WPS）无损兼容修复与一键回滚。 |
| [**`crispdesk`**](https://github.com/haonan-ai/crispdesk) | `v0.5.0` | `uvx crispdesk doctor` · [PyPI](https://pypi.org/project/crispdesk/) | Linux（**Ubuntu/Debian、Arch/CachyOS `*-flags.conf`、Fedora、openSUSE `zypper`，覆盖 GNOME / KDE Plasma 6 / Hyprland / Sway / X11** — **20 条规则**）2K/4K 高分屏分数缩放发糊 & 中文字体渲染体检与一键修复：自动排查 `xwayland-native-scaling`、Flatpak Ozone 透传、Steam 高分屏缩放、X11 `Xft.dpi`、GNOME 圆角扩展/双重缩放与 `Noto Sans CJK JP` 劫持，附带 1px 细线离线验真卡与 SHA-256 回滚。 |
| [**`dualbootdoc`**](https://github.com/haonan-ai/dualbootdoc) | `v0.3.0` | [`.deb` / 单文件 `.pyz` / `install.sh`](https://github.com/haonan-ai/dualbootdoc/releases) | **Windows + Linux 双系统与笔记本休眠 14 项只读体检工具**：一次查清双系统时间差 8 小时、NTFS 快速启动 `hiberfil.sys` 只读锁盘、Windows 11 BitLocker 加密卷（`DB013`）、GRUB 与 `systemd-boot` 隐藏菜单（`DB004`–`DB006`/`DB014`）、蓝牙反复重配对、笔记本 `s2idle` 合盖放包发烫、USB ACPI 唤醒源、`tlp` 冲突与 ESP 空间不足；安全生成带 `--undo` 还原文件的 Windows `.reg`、PowerShell 与只读 `grub-diff`，绝不乱改 `/etc`、零变砖风险。 |
| [**`slidediff`**](https://github.com/haonan-ai/slidediff) | `v0.2.0` | [免安装纯本地网页版](https://haonan-ai.github.io/slidediff/) · `uvx slidediff demo` | 微软砍掉了新版 PowerPoint 内置“比较”功能，涉密 PPT 又不敢传在线比对网站。`slidediff` 100% 本地离线对比两版 `.pptx`（正文、表格逐格、图表底层数字、公式、演讲者备注、插页重排对齐与像素三视图），一键导出单文件 HTML 审阅报告、**GitHub/飞书 Markdown 变更摘要（`--markdown`）**并支持 `git diff`。 |
| [**`weightsweep`**](https://github.com/haonan-ai/weightsweep) | `v0.2.0` | `uvx weightsweep audit` · [PyPI](https://pypi.org/project/weightsweep/) | 本地跑大模型和 Python 环境动辄占满几百 G。一次性深度审计 **HuggingFace、Ollama、LM Studio、llama.cpp、ComfyUI（含 `extra_model_paths.yaml`）、vLLM/SGLang/Triton/CUDA JIT、Conda（含新版 `pkgs/https/` 镜像嵌套目录）、`uv`、`pip`** 孤儿分片与 64 GB 级跨工具重复权重，精准识破 `uv`/Conda 硬链接假象，自动跳过正在运行的模型文件并支持隔离区无损恢复。 |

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
