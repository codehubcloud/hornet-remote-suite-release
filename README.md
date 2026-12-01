# Hornet Remote Suite

Hornet Remote Suite 二进制安装包发布仓库，提供下载说明、版本说明和安装包。

当前最新版本为 **[0.0.46](https://github.com/codehubcloud/hornet-remote-suite-release/releases/tag/v0.0.46)**。

Windows x64 新增 **[便携版 ZIP](https://github.com/codehubcloud/hornet-remote-suite-release/releases/download/v0.0.46/Hornet-Remote-Suite-0.0.46-windows-x64-portable.zip)**（[独立 SHA-256](https://github.com/codehubcloud/hornet-remote-suite-release/releases/download/v0.0.46/Hornet-Remote-Suite-0.0.46-windows-x64-portable.zip.sha256)）。完整解压后运行根目录的 `Hornet Remote Suite Portable.exe`，配置保存在相邻 `data` 文件夹，无需安装或管理员权限。

- **主进程网络错误修复**：更新请求先校验响应状态，网络失败可正常重试；本地资源直接读取，缺失时返回明确状态，避免异常 Response 状态触发主进程错误弹窗。
- **Windows 安装范围与目录**：可选择“仅为当前用户安装”或“为所有用户安装”；后者按需通过标准 UAC 请求管理员权限。选择父目录后自动补全软件子目录，已有同名目录不重复追加；保留升级、占用确认、取消保护和延后安装。
- **SFTP 下载优化**：大文件采用有上限的并行预读，目录扫描、比较和任务提交并行处理；保留 SHA-256 校验、断点续传和独立取消。
- **耗时单位与计时修复**：消耗时间显示天、小时、分、秒，完成后停止累计；保留速度、预计剩余时间及系统本地开始／结束日期。
- **统一文件右键菜单**：Windows、macOS、Linux 的文件页和终端侧栏均显示应用内菜单，右键或 Shift+F10 不会自动下载文件或跳转文件管理器。
- **系统关联应用**：本地及远端普通文件的“打开方式”子菜单列出该文件类型的系统关联应用。远端文件先下载并校验，再交给选中的应用；编辑后可点击“上传编辑内容”，确认冲突策略后回传。
- **文件夹上传与下载**：SFTP 递归传输保留子目录和空目录，执行前显示预览及同名文件策略。终端侧栏可下载目录；文件页首次下载目录时可选择本地目标。
- **传输表格调整**：拖动标题右边界调整列宽，支持方向键微调、Esc 取消，并记忆宽度。开始、结束时间统一为系统本地日期时分秒，保留“消耗时间”、速度和预计剩余时间。

继续包含：

- **连接拖动排序**：分组内连接可用鼠标上下拖动，显示插入位置并保存顺序，刷新和重启后保持；搜索时保留未显示连接的相对顺序。
- **传输具体时间**：底部表格和紧凑列表显示系统本地开始、结束时间，保留耗时与剩余时间；未结束任务的结束时间显示为“—”。
- **传输右键控制**：传输任务右键支持暂停、继续、终止及失败重试，按任务状态启用；保留历史清除，正在提交阶段不允许中断。
- **整体界面缩放**：Ctrl +（或 Ctrl =）放大、Ctrl - 缩小、Ctrl 0 恢复默认，支持数字小键盘，macOS 另支持 Command。窗口间同步并记忆比例，终端自动适配尺寸且保持连接。
- **目录传输改进**：取消本地/SFTP 列表的 5000/10000 项截断，仅递归进入选中目录；预览每页 200 项，执行完整计划。内容比较在连续 120 秒无数据时超时；保留 32 层深度、路径、符号链接及覆盖内容校验。
- **欢迎页与日志命名**：工作台页签改名为“欢迎”，保留关闭、重开。日志默认名使用终端标题和系统本地时间，如 `hornet-服务器-2026-11-30-10-01-08-613.log`，保存对话框仍可自定义。

继续包含：

- **多行粘贴编辑**：终端多行粘贴先显示可编辑对话框，确认后只发送编辑内容，取消不发送。快捷键、菜单、右键和原生粘贴使用相同流程；Ctrl+Enter 确认，Esc 取消，保留缩进、空行及括号粘贴模式。
- **可关闭的欢迎标签**：欢迎页位于右侧，与终端及文件标签并列，支持 ×、关闭菜单和快捷键关闭。通过“查看 → 欢迎”重新打开，重复打开不新增标签，关闭最后一页后保留空白工作区。
- **连接管理器收起**：可向左收起并记忆状态，展开后恢复宽度、搜索和分组状态；连接远程会话或打开本地终端后保持侧栏显示状态。
- **分屏标题去重**：终端和文件标题只显示在各自窗格顶部，欢迎页只出现在一个公共标签组中；切换和关闭欢迎页、调整侧栏与分屏保持活动会话及页面实例。后台滚动且标签位置不变时，标题菜单保持打开。

继续包含：

- **侧栏宽度调整**：拖动连接管理栏右侧边界调整宽度并自动记忆，双击恢复默认宽度。
- **混合网格分割**：远程终端、本地终端及文件页签统一排列，5、6 个使用 2 行 3 列，7～9 个使用 3 行 3 列。新增或关闭页签自动适配；拖动页签到空格可移动，拖至已有格子可交换位置。
- **网格宽高调整**：拖动行列边界改变格子大小，保留终端连接和页面实例，兼容水平、垂直分割及取消分屏。

- **本地终端文件跟随**：Windows、Linux 和 macOS 默认显示左侧本地文件栏，并跟随终端的起始目录及目录切换；支持中文、空格和起始目录以外的位置。可关闭跟随后手动浏览，重新开启时定位当前终端目录。保留选择目录、隐藏/恢复与调整宽度。
- **文件操作**：本地文件右键支持上传、复制、粘贴、重命名、删除、新建目录和刷新；远端文件支持下载、编辑、重命名、权限和删除，按协议及文件种类启用。鼠标右键、“⋯”与 Shift+F10 使用共同的应用内菜单。

- **Linux 保存密码**：普通用户运行 AppImage 时，若系统密钥环不可用，可在首次保存时设置应用主密码，加密连接密码、身份验证凭据与私钥，无需 root 或 sudo。
- **启动后解锁一次**：首次使用已保存凭据时输入主密码，同次运行可继续使用，也可手动锁定；取消或输入错误主密码不会覆盖已有数据。请牢记主密码，遗忘后无法恢复凭据。

继续包含：

- **标签拖动排序**：终端和文件标签可用鼠标拖动调整顺序，显示插入位置，靠近标签栏边缘时自动滚动；保留当前选中页、终端连接和文件视图。
- **Linux 下划线显示**：修复终端文件名、命令行中的下划线可能被裁剪的问题，优化等宽字体回退，并同步修复离线回放。
- **跨平台本地终端**：Linux/macOS 检测并启动已安装的 Bash、Zsh、Fish、sh，优先当前用户的 Shell；复制标签保留 Shell 与起始目录，Windows 保留 ConPTY 终端。

其他功能：

- **传输历史清除**：任务中心传输列表右键可清除单条记录，或批量清除已完成、已取消和失败记录；保留进行中、已暂停及冲突任务。
- **持久化与多窗口同步**：已清除的传输历史在刷新和重启后不会恢复，其他工作台窗口同步更新，传输文件保持不变。
- **日志清空**：日志页右键可清空当前日志，后续状态变化继续记录；刷新或切换页签不会回填已清空的日志。菜单支持 Shift+F10、方向键和 Esc。

- **快速命令**：命令栏、窗格、管理器、命令集、导入导出与快捷键；按钮支持纯色、线性/径向渐变、文字颜色、预设及预览，右键按钮即可编辑。
- **会话属性**：分类配置、相邻的用户名/密码和密码查看按钮；底部显示当前终端名称、主机、账号、协议、端口及用户填写的说明。每会话支持终端/键盘/外观/保活/目录/快速命令设置，可选择启用异常断线自动重连，不重发历史命令。
- **工具栏**：顶部右键可显示/隐藏菜单栏、标准按钮、地址栏、链接栏，解锁后调整顺序；修复隐藏菜单后无法右键重新勾选。
- **帮助**：F1 离线指南、离线生成 PDF、网站、技术支持、反馈、检查更新和关于。帮助正文提供中文/英文；其他界面语言使用英文正文。更新检查显示稳定版本与发布说明，支持失败重试，由用户选择下载安装包，不自动安装。

继续包含 SSH 断线提示、Xshell 风格标签菜单与分屏、加密保存密码、透明 Logo 和合并标题菜单、Ctrl＋滚轮字号缩放、大文件 SHA-256 校验优化及后台无响应退出保障。覆盖安装保留连接、分组和配置，无需删除数据库。

从 [Releases](https://github.com/codehubcloud/hornet-remote-suite-release/releases) 下载。首个版本为 **0.0.1**。

| 系统 | 架构 | 格式 |
| --- | --- | --- |
| Windows | x64 | EXE 安装程序、便携 ZIP |
| macOS | Intel x64 / Apple Silicon ARM64 | DMG |
| Linux | x64 / ARM64 | AppImage、DEB |

请按系统和架构选择安装包，并用每个版本附带的 `SHA256SUMS` 核对 SHA-256；便携 ZIP 使用同名 `.zip.sha256` 独立校验文件。

Windows：`Get-FileHash <安装包路径> -Algorithm SHA256`。macOS：`shasum -a 256 <安装包路径>`；Linux：`sha256sum <安装包路径>`。

AppImage 下载后需赋予执行权限：`chmod +x <安装包路径>`。DEB 适用于 Debian/Ubuntu。

## Windows 便携版

将 ZIP 完整解压至当前用户可写的目录，运行根目录 `Hornet Remote Suite Portable.exe`，不要直接运行 `app` 内的 EXE。连接、设置及缓存默认位于 `data`；关闭应用后可整体移动目录。便携版不创建安装注册项或快捷方式，不主动提权。

程序文件与正式 0.0.46 Windows 版一致。已保存密码受 Windows 账户保护，换电脑或账户后可能需要重新输入。便携版升级请下载新的便携 ZIP，关闭程序后保留原 `data`；程序内更新入口仍提供标准安装包。显式设置 `HORNET_USER_DATA` 时使用指定的数据目录。

## Ubuntu 安装与 AppImage 启动

Ubuntu 可安装发布页提供的 DEB，或使用 AppImage。x86_64 对应 `linux-amd64.deb` / `linux-x86_64.AppImage`，ARM64 对应 `linux-arm64.deb` / `linux-arm64.AppImage`。

### 使用 DEB

从 [v0.0.46 发布页](https://github.com/codehubcloud/hornet-remote-suite-release/releases/tag/v0.0.46) 下载对应架构的 DEB。在下载目录执行（以下为 x86_64）：

```bash
sudo apt install ./Hornet-Remote-Suite-0.0.46-linux-amd64.deb
```

安装后从应用菜单启动。DEB 不通过 AppImage 挂载，因此不需要 FUSE。

### AppImage 提示缺少 libfuse.so.2

`dlopen(): error loading libfuse.so.2` 表示 AppImage 的启动运行时缺少 FUSE 2 兼容库，错误发生在 Hornet 应用启动之前。系统已安装 FUSE 3 并不代表包含这个库。

Ubuntu 24.04 及以上：

```bash
sudo apt update
sudo apt install libfuse2t64
```

Ubuntu 22.04：

```bash
sudo apt update
sudo apt install libfuse2
```

若 apt 找不到该包，先启用 Ubuntu 的 universe 软件源，再重试：

```bash
sudo add-apt-repository universe
sudo apt update
```

安装兼容库即可，保留现有 `fuse3`；不要用安装 `fuse` 包或移除 `fuse3` 的方式处理。然后以普通用户运行：

```bash
chmod +x ./Hornet-Remote-Suite-0.0.46-linux-x86_64.AppImage
./Hornet-Remote-Suite-0.0.46-linux-x86_64.AppImage
```

### 无需安装 FUSE 的启动方式

可以提取应用后运行，不需要 sudo。在下载目录执行（生成 `squashfs-root` 目录，应使用没有同名目录的位置）：

```bash
./Hornet-Remote-Suite-0.0.46-linux-x86_64.AppImage --appimage-extract
./squashfs-root/AppRun
```

解包后保留完整的 `squashfs-root` 目录，下次直接运行其中的 `AppRun` 即可。此方式绕过 FUSE 挂载，仍需满足系统图形运行库等应用依赖。

参考：[AppImage 官方 FUSE 指引](https://github.com/AppImage/AppImageKit/wiki/FUSE)、[官方解包运行说明](https://docs.appimage.org/user-guide/troubleshooting/fuse.html#extract-and-run-type-2-appimages)。

SSH/SFTP、FTP/FTPS、Telnet、会话管理、多语言和主题为通用能力。本地 Shell 支持 Windows ConPTY 和 Linux/macOS Unix PTY；串口、原生 RDP、VcXsrv 管理和系统打印提交目前使用 Windows 适配器，VcXsrv 需另行安装。尚未实现的 Xshell 功能仍显示为不可用，本软件不宣称完整覆盖其全部功能。

当前发行版未配置商业代码签名或 Apple 公证。

公开提供安装包不代表源码开源，也不授予开源许可；第三方组件按随附许可分发。问题反馈请使用本仓库的 [Issues](https://github.com/codehubcloud/hornet-remote-suite-release/issues)，不要包含密码、私钥或敏感日志。
