# 都市回响 v0.8.0 · Windows 正式版

首个正式版，基于用户已验收的 beta.6。音乐由播放器负责，都市回响提供桌面歌词、逐字动画、字体效果、双语及主题设置。

**2026-12-08 QQ 音乐更新**。修复 22.82 升级后显示「未连接」的问题。新版 QQ 音乐改用了 `Tencent.QQMusic` 作为 Windows 播放来源标识。修复包兼容旧标识，并已在本机验证 QQ 音乐 22.82 的连接、进度和缓存歌词。更新时先从托盘退出都市回响，完整解压新版，保留旧目录的 `.state`。应用内版本仍显示 `0.8.0`，请认准文件名里的 `22.82-hotfix`。 [修复源码](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/commit/8b4c4f0993f9719f4b798891609d68ea61aaadb1)

请按播放器选择完整 ZIP，解压后保留 `_internal`，无需安装 Python：

- [网易云音乐版](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-netease-windows-x64.zip)：首次运行“安装网易云联动.bat”，之后从网易云播放栏打开。
- 开启 QQ 音乐系统媒体控制并播放歌曲，运行“启动QQ音乐联动.bat”。 [QQ 音乐版 ZIP（22.82 修复）](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-qqmusic-22.82-hotfix-windows-x64.zip) · [SHA-256](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-qqmusic-22.82-hotfix-windows-x64.zip.sha256)
- [酷狗音乐版](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-kugou-windows-x64.zip)：开启酷狗桌面歌词，运行“启动酷狗联动.bat”。

### 2026-12-11 酷狗歌词兼容测试包

用于复测部分歌曲无歌词、最小化后歌词停止的问题。压缩包文件名含 `kugou-metadata-test`，应用内仍显示 `0.8.0`。 [下载酷狗修复测试包 ZIP](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-kugou-metadata-test-windows-x64.zip) · [SHA-256](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-kugou-metadata-test-windows-x64.zip.sha256)

1. 从托盘退出旧版都市回响，完整解压测试包，双击“启动酷狗联动.bat”。在酷狗里保持自带桌面歌词开启。
2. 依次播放《vintage vuitton (Explicit)》（earfzilla）、《結び》（Ayumu Imazu）、《又三郎》（ヨルシカ / Yorushika），确认展开窗口时有歌词。
3. 每首歌继续播放时最小化酷狗主窗口，等歌词切换几句，确认文字和进度继续更新。若失败，请提供酷狗版本号、歌名和都市回响「当前音乐」的提示，并注明当时是展开、最小化还是隐藏到托盘。

本机酷狗 20.1.51.27967 已用此成品验证《結び》的 47 行歌词和 460 个逐字时间标记，最小化启动、播放中最小化及隐藏到托盘时均持续同步。另两首已覆盖模拟数据，等待实曲反馈。 [修复源码](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/commit/4ca5c3705c3a1e3474c7622b112abda4e473f600)

“歌词效果 → 律动与同步”开启“新句出现后保留旧句”后，可将“同时显示上限”选择为 **2／3／4 组**，默认 4 组。达到上限前最旧组完成退场，双语算一组；显示时长与组数自动保存，切换预设不会重置。实际数量仍受显示时长和可用空间影响。

支持“暂停播放时隐藏歌词”，默认关闭；开启后暂停隐藏，继续播放按当前进度显示。保留白芯发光、卡门的声音、自定义渐变、乱码退场、字体导入、多屏选择、纯音乐隐藏及三种主题。

首发实测范围为 Windows 11 x64 下的网易云 3.1.40.205461／3.1.41.205529 x64 与 BetterNCM 1.3.4、QQ 音乐 22.52／22.75、酷狗 20.1.51.27967。12 月 8 日的 QQ 音乐修复包增加了 22.82 实测。QQ 首次无缓存取词仍可能较慢，酷狗未知结构可能回退为需要展开窗口的界面模式。

更新前退出歌词程序，完整替换 EXE 与 `_internal`，保留 `.state` 中的设置、字体和预设；网易云换目录后需退出客户端并重新安装联动以更新启动路径。酷狗个人数据位于 `%LOCALAPPDATA%\DancingLyrics-Kugou\.state`，升级保留。旧发行版和附件继续保留，可用于回退。

[QQ 音乐首发原包（升级前回退用）](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/releases/download/v0.8.0/dancing-lyrics-0.8.0-qqmusic-windows-x64.zip)

已验收的候选版通过 556 项自动测试、三档缩放和实际 Windows 启动入口检查；正式打包后的实际结果见仓库变更日志与验证记录。演示时间的自动检查与真实客户端播放回归分别记录，不将用户发布授权扩大为未逐项记录的手动测试结论。

首发成品检查通过 558 项运行时自动测试、三包共 171 项原生组数检查、两份演示 BAT 静音各 75 字段及 QQ／酷狗入口共 10 项，暖绘制 P95 最大 12.059ms。首发六个公开附件的大小、SHA-256 和匿名下载已核对，校验文本已实际下载比对。首发最终交付共 560 项自动测试通过。

[完整正式版验证记录](https://github.com/Celine258/idea-from-limbus-company-dancing-lyrics/blob/main/docs/research/stable-release-20261117.json)
