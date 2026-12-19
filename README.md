<div align="center">
  <img src="src-tauri/icons/icon.png" width="96" alt="Spark 图标" />

  <h1>Spark</h1>

  <p><b>极简 Linux 桌面速记工具</b> —— 一个快捷键唤起，记下就走，不打断你的心流。</p>

  <p>
    <a href="https://github.com/Louisyoung7/Spark/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/Louisyoung7/Spark?style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC" /></a>
    <a href="https://github.com/Louisyoung7/Spark/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Louisyoung7/Spark/actions/workflows/ci.yml/badge.svg" /></a>
    <a href="https://github.com/Louisyoung7/Spark/blob/main/LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/Louisyoung7/Spark?style=flat-square&label=MIT" /></a>
    <img alt="平台" src="https://img.shields.io/badge/platform-Linux-2f6feb?style=flat-square&logo=linux&logoColor=white" />
    <img alt="桌面环境" src="https://img.shields.io/badge/desktop-X11%20%7C%20Wayland-6c7ae0?style=flat-square" />
    <img alt="语言" src="https://img.shields.io/badge/language-JavaScript%20%7C%20Rust-f7df1e?style=flat-square" />
  </p>

  <p>
    <a href="#特性">特性</a> ·
    <a href="#安装">安装</a> ·
    <a href="#快速开始">快速开始</a> ·
    <a href="#功能详解">功能详解</a> ·
    <a href="#数据与文件">数据</a> ·
    <a href="#开发">开发</a> ·
    <a href="#贡献指南">贡献</a>
  </p>
</div>

---

## 关于

**Spark** 是一个面向 Linux 桌面（X11 / Wayland）的轻量速记工具。

灵感很简单：想法冒出来的时候，人不会主动去打开一个应用、找到一条笔记、想好标题再保存。Spark 把这个过程压缩成 **一次按键 + 一次保存**——窗口直接浮现在你光标旁边，写完 `Ctrl+Enter`，窗口收起，应用继续在后台安静待命。

它不是一个"全功能笔记软件"，也不打算成为。Spark 只做三件事：

1. **唤起要快** —— 全局快捷键随叫随到，窗口贴着鼠标出现；
2. **录入要顺手** —— 纯文本 + 列表层级，键盘全程可达，不做格式噱头；
3. **数据要可信** —— 纯文本 JSONL 存在你自己的磁盘上，原子写入、可备份、可迁移，不锁定任何用户。

> 仅支持 Linux（X11 / Wayland）。Windows / macOS 不在计划内。

---

## 特性

### ⚡ 随处唤起

- **全局快捷键**唤出速记窗口 / 历史记录窗口，X11 直接 grab，Wayland 走 XDG Portal
- 窗口**出现在鼠标附近**，多显示器场景自动 clamp 到当前屏幕
- 单实例运行，重复启动只会唤起已有窗口
- 常驻托盘：显示窗口 / 历史记录 / 设置 / 退出
- 关闭窗口 = 隐藏进程，不退出应用

### ⌨️ 专注输入

- 基于 **CodeMirror 6** 的编辑器，底层始终是纯文本，随时手改
- 列表层级快捷键化：`Tab` / `Shift+Tab` 增减缩进，`Enter` 自动续行并补标记
- `- ` `* ` `+ ` 输入后实时渲染为圆点
- 顶部实时统计字数与行数
- **草稿自动写入 localStorage**，误按 `Esc`、点到窗外、退出应用都不丢

### 🗂️ 可检索的历史

- 记录按最新在前排列，卡片内直接渲染列表层级
- 本地搜索 + 时间筛选（全部 / 今天 / 近 7 天 / 近 30 天），**不请求后端**
- 悬停即可复制 / 编辑 / 删除；编辑是整窗浮层，交互与速记编辑器完全一致
- 多选模式：批量复制纯文本、**导出为 PNG 图片**、批量删除

### 🗑️ 安全的回收站

- 删除的记录不立即消失，进入回收站**固定保留 30 天**
- 恢复时保留原始时间，并按时间插回原来的位置
- 彻底删除需二次确认，确认后不可恢复
- 应用启动 / 打开回收站时自动清理过期记录

### 💾 数据属于你

- 笔记以 **JSON Lines** 存储：一行一条 `{"time": ..., "content": ...}`
- 编辑与删除采用临时文件 + 原子替换，改写前自动生成 `.bak`
- 支持自定义笔记保存位置，随时可重置回默认
- 导入导出 JSONL 备份，导入时与现有笔记合并并按 `time + content` 去重

### 🎨 可个性化的细节

- 主题：**白天 / 黑夜 / 跟随系统**三档，切换后三个窗口即时生效
- 开机自启（Linux 写 `~/.config/autostart/spark.desktop`）
- 快捷键**可视化录制**：点进输入框直接按下组合键即可
- **应用内检查更新**：识别当前安装形态，自动下载并替换 AppImage，或经 `pkexec` 安装 deb / rpm

### 🪵 工程质量

- 前端单元测试（`node --test`）+ Rust 单元测试（`cargo test`）
- CI 覆盖 `cargo fmt` / `clippy` / `test`、ESLint、Prettier、资源引用与版本号一致性校验
- 完整运行日志：窗口焦点、前端心跳、异常与 `invoke` 失败均落盘，便于排查"界面卡住"

---

## 安装

从 [Releases](https://github.com/Louisyoung7/Spark/releases/latest) 页面下载对应产物：

| 格式       | 适用发行版                  | 安装方式                                    |
| ---------- | --------------------------- | ------------------------------------------- |
| `AppImage` | 任意 Linux 发行版           | 免安装，赋予执行权限后直接运行              |
| `deb`      | Ubuntu / Debian / Mint 等   | `sudo apt install ./Spark_<版本>_amd64.deb` |
| `rpm`      | Fedora / openSUSE / RHEL 等 | `sudo dnf install ./Spark_<版本>_amd64.rpm` |

<details>
<summary><b>AppImage 快速上手</b></summary>

```bash
chmod +x Spark_<版本>_amd64.AppImage
./Spark_<版本>_amd64.AppImage
```

</details>

<details>
<summary><b>从源码构建</b></summary>

需要 Rust、Node.js 22，以及 Tauri v2 的 Linux 依赖：

```bash
sudo apt install libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev libgtk-3-dev build-essential pkg-config

git clone https://github.com/Louisyoung7/Spark.git
cd Spark
npm install

npm run tauri dev     # 开发运行
npm run tauri build   # 产出安装包
```

</details>

---

## 快速开始

| 快捷键       | 功能                           |
| ------------ | ------------------------------ |
| `Alt+Q`      | 唤出速记窗口                   |
| `Ctrl+Alt+Q` | 唤出历史记录窗口               |
| `Tab`        | 增加列表嵌套层级               |
| `Shift+Tab`  | 减少列表嵌套层级               |
| `Enter`      | 换行；列表项上自动续行并补标记 |
| `Ctrl+Enter` | 保存并收起                     |
| `F11`        | 全屏 / 退出全屏                |
| `Esc`        | 退出全屏或收起窗口，保留草稿   |

三步走完一次记录：**`Alt+Q` → 写 → `Ctrl+Enter`**。

---

## 功能详解

### 速记窗口

- 编辑器基于 CodeMirror 6，底层仍是纯文本，可随时修改或删除列表标记
- 只解析列表层级：无序列表、有序列表，按行首缩进区分嵌套
- 标题、引用、代码块、分割线、行内格式等 Markdown 语法按普通文本显示
- 输入 `- ` / `* ` / `+ ` 后实时显示为圆点
- `Tab` / `Shift+Tab` 调整当前行或选中多行的层级；已无缩进时取消列表标记
- `Enter` 在列表项上自动续行并补 `- `；空列表项按 `Enter` 退出当前层级
- 顶部实时显示字数与行数
- `Ctrl+Enter` 或「保存」按钮保存并收起，成功后短暂提示「已保存」
- 空内容保存时直接收起，不写入记录
- 草稿自动存入 localStorage，`Esc`、点击窗口外、退出应用都不会丢失
- 无边框窗口：顶栏可拖动，右 / 下 / 右下角可缩放

### 历史记录窗口

- 记录按最新在前排列，卡片内直接渲染列表层级
- 顶部搜索框本地过滤，不请求后端
- 时间筛选：全部 / 今天 / 近 7 天 / 近 30 天，可与搜索叠加
- 悬停卡片显示操作图标：复制 / 编辑 / 删除
- 删除前弹出确认框；删除的记录进入回收站，不会立即丢失
- 编辑为整窗浮层，交互与速记编辑器一致，`Ctrl+Enter` 保存、`Esc` 取消
- 点「选择」进入多选模式，勾选卡片后可批量操作：
  - 复制原始文本：按列表顺序拼接，不带时间戳与列表标记
  - 导出图片：按当前列表排版绘制为 PNG，通过系统对话框选择保存位置
  - 删除：确认后批量移入回收站
  - 多选模式下 `Esc` 先退出选择，再按一次才关闭窗口
- 顶部「回收站」查看已删除记录：
  - 恢复：保留原时间，按时间插回原位置；重复恢复不会产生副本
  - 彻底删除：单条删除或清空回收站，确认后不可恢复
  - 每条显示删除时间与剩余保留天数；固定保留 30 天，到期自动彻底删除
- 刚保存的记录会短暂高亮
- 每次唤起或重新聚焦自动刷新；`Esc` 或 `✕` 关闭（不退出应用）

### 设置（历史窗口 ⚙ 或托盘 → 设置）

- **主题**：白天 / 黑夜 / 跟随系统三档，切换后三个窗口即时生效；跟随系统时随桌面明暗自动变化
- **开机自启**：登录后自动运行（Linux 写 `~/.config/autostart/spark.desktop`）
- **笔记保存位置**：自定义 `notes.jsonl` 路径；可随时重置为默认
- **数据**：导出 / 导入 JSONL 备份；导入与现有笔记合并并按 `time + content` 去重，写入前自动 `.bak`
- **快捷键**：点击输入框后直接按下组合键即可录制；X11 下立即生效，Wayland 受 Portal 限制需重启
  - `Esc` 取消录制，`Backspace` 恢复默认值
  - 录制期间会临时注销全局快捷键，避免按下组合键时弹出窗口打断
- **检查更新**：「关于」显示当前版本，可手动检查；发现新版本时展示更新说明摘要与「下载并安装」按钮
  - 自动识别当前安装形态并下载对应产物：
    - AppImage：替换当前 AppImage 文件后自动重启，无需管理员授权
    - deb：通过 `pkexec` 授权后用 `apt` 安装，装完自动重启
    - rpm：通过 `pkexec` 授权后用 `dnf`（或 `zypper`）安装，装完自动重启
  - 应用内下载会显示进度；取消授权或安装失败时提示原因，可重试或改为手动安装
  - deb/rpm 安装前会检测 polkit 认证代理：未检测到时（常见于 Sway / Hyprland 等未配置 agent 的桌面）隐藏安装按钮，改为「打开发布页」手动下载
  - 启动后每天最多自动检查一次，托盘菜单会同步显示「发现新版本 vX.Y.Z」
  - 检查失败时保留「打开发布页」入口，可交给浏览器走自己的网络环境
  - 支持为检查请求单独配置代理（如 `http://127.0.0.1:7890`、`socks5h://127.0.0.1:7890`）；留空时读取 `ALL_PROXY` / `HTTPS_PROXY` 环境变量
- 所有偏好持久化在 `~/.local/share/spark/settings.json`（原子替换写回）

### 通用行为

- 再次按快捷键：速记窗口重新聚焦；历史窗口在显示 / 隐藏间切换
- 关闭窗口 = 隐藏，应用常驻后台
- 托盘菜单：显示窗口 / 历史记录 / 设置 / 退出；左键点托盘也可切换速记窗口
- 单实例运行：重复启动会唤起已有窗口后退出

---

## 数据与文件

### 文件布局

| 路径                                            | 内容                             |
| ----------------------------------------------- | -------------------------------- |
| `~/.local/share/spark/notes.jsonl`              | 笔记正文（可在设置中自定义路径） |
| `~/.local/share/spark/trash.jsonl`              | 回收站记录，固定保留 30 天       |
| `~/.local/share/spark/settings.json`            | 偏好设置                         |
| `~/.local/share/com.spark.notes/logs/spark.log` | 运行日志（轮转，最多 5 个文件）  |

### 笔记格式

JSON Lines，每行一条记录，换行等特殊字符由 JSON 转义，**每条记录始终单行**：

```json
{ "time": 1735689600, "content": "- 买牛奶\n- 取快递" }
```

### 备份与迁移

设置窗口「数据」可手动备份与恢复：

- **导出**：把当前笔记文件逐字节复制为 `spark-notes-YYYYMMDD.jsonl`，可完整还原
- **导入**：选择 JSONL 备份，与现有笔记合并；按 `time + content` 去重，坏行跳过，写入前自动生成 `.bak`；导入后历史窗口自动刷新

未保存的草稿存在 WebView 的 localStorage 中，与笔记文件分开。

### 日志

- 启动时会把日志目录打印到终端（`npm run tauri dev` 可见）
- 单个文件达到 2MB 自动轮转，最多保留最近 5 个文件；时间戳使用本地时区
- 后端记录启动、窗口显示 / 隐藏、笔记读写、回收站、设置变更、快捷键注册与更新检查 / 下载 / 安装的关键步骤和失败原因
- 前端未捕获异常、未处理的 Promise 拒绝以及所有 `invoke` 调用失败也会写入同一文件，带 `[main]` / `[history]` / `[settings]` 窗口标记
- 为排查「界面变灰 / 点击无响应」，还会记录窗口焦点与页面可见性变化、前台窗口每 60 秒一次的前端心跳、历史窗口确认弹窗与编辑浮层的开关；心跳停止但窗口事件仍在时，通常说明 WebView 渲染进程挂起
- 应用自身日志为 Debug 级别，第三方依赖为 Info；不记录笔记正文、代理地址等敏感内容

---

## 开发

### 技术栈

- **外壳**：Tauri v2（Rust）+ WebView（webkit2gtk）
- **前端**：原生 JavaScript + Vite，无框架
- **编辑器**：CodeMirror 6
- **样式**：原生 CSS，按窗口拆分
- **平台插件**：`global-shortcut` / `single-instance` / `autostart` / `log` / `opener` / `xdg-portal` / `desktop-integration`

### 常用命令

```bash
npm run dev           # 仅启动前端（Vite）
npm run tauri dev     # 启动完整开发环境
npm run tauri build   # 产出安装包
npm run lint          # ESLint
npm run format        # Prettier 格式化
npm test              # 前端单元测试（node --test）
cargo test --manifest-path src-tauri/Cargo.toml   # Rust 单元测试
```

### 目录结构

```text
Spark/
├── src/                     # 前端
│   ├── editor/              # CodeMirror 装配、逐行装饰与主题
│   ├── markdown/            # 编辑器与历史预览共用的列表层级规则
│   ├── history/             # 历史渲染、格式化与 PNG 导出
│   ├── shared/              # 键盘、日志、窗口等跨窗口能力
│   ├── styles/              # 按窗口拆分的样式
│   ├── main.js              # 速记窗口入口
│   ├── history.js           # 历史窗口入口
│   ├── settings.js          # 设置窗口入口
│   └── theme.js             # 主题解析与跨窗口同步
├── src-tauri/               # Rust 后端
│   ├── src/config.rs        # 常量与默认快捷键（HOTKEY_MAIN / HOTKEY_HISTORY）
│   ├── src/notes.rs         # 笔记读写
│   ├── src/trash.rs         # 回收站：删除 / 恢复 / 彻底删除 / 过期清理
│   ├── src/settings.rs      # 设置持久化
│   ├── src/update.rs        # 版本检查与自更新
│   ├── src/hotkeys.rs       # 全局快捷键注册
│   ├── src/tray.rs          # 托盘菜单
│   ├── src/windows.rs       # 窗口创建与定位
│   └── src/logging.rs       # 日志初始化
└── .github/workflows/       # CI 与 Release 工作流
```

### 设计要点

- **三个窗口**：速记（`main`，400×450，可缩放）、历史（`history`，520×560，可缩放）、设置（`settings`，460×480，固定尺寸）；均无边框 / 置顶 / 不进任务栏，启动即隐藏
- **全局快捷键**：X11 直接 grab，Wayland 走 XDG Portal（首次绑定会弹系统授权对话框，属正常现象）。Wayland Portal 路径目前仅支持单个快捷键会话，双快捷键在 X11 下完整可用
- **版本更新**：查询 GitHub 最新 Release，版本比较与资产选择为纯函数；结果缓存在 `settings.json`，启动检查 24 小时节流。运行时按 `APPIMAGE` 环境变量与包管理器归属识别安装形态，选择同形态产物：AppImage 直接替换文件并延迟重启，deb/rpm 通过 `pkexec` 调 `apt-get` / `dnf` / `zypper` 安装后重启；失败时由 `tauri-plugin-opener` 打开发布页兜底
- **回收站**：与笔记文件共用同一把文件锁，删除顺序为「先写入回收站、再移除原记录」，中途失败最多留下重复，不会丢数据
- **窗口定位**：速记窗口显示时定位到鼠标附近（多显示器下 clamp 到所在显示器），失败回退居中
- **失焦行为**：速记窗口点击外部自动收起（250ms 防抖 + 边缘安全边距，避免缩放时误收起）；历史与设置窗口不自动收起
- **常驻后台**：拦截 `CloseRequested` 改为隐藏；single-instance 防双开；托盘提供退出入口
- **中文输入**：监听 `isComposing`，输入法选词不会误触发操作
- 修改默认快捷键：`src-tauri/src/config.rs` 顶部的 `HOTKEY_MAIN` / `HOTKEY_HISTORY` 常量

---

## 贡献指南

欢迎一切形式的贡献 —— 报告问题、提想法、改文档、补测试都算。

1. **Fork** 本仓库并创建分支：`git checkout -b feature/your-topic`
2. **开发**：`npm install && npm run tauri dev`
3. **自检**（提交前请全部通过）：

   ```bash
   npm run lint
   npm run format:check
   npm test
   cargo fmt --all --manifest-path src-tauri/Cargo.toml -- --check
   cargo clippy --all-targets --manifest-path src-tauri/Cargo.toml -- -D warnings
   cargo test --manifest-path src-tauri/Cargo.toml --all-targets
   ```

4. **提交信息**沿用 Conventional Commits：`feat:` / `fix:` / `docs:` / `refactor:` / `chore:`
5. **推送并发起 Pull Request**，CI 通过后即可合入 `main`

功能类改动请同步更新 README；涉及数据结构、配置或快捷键的改动，请一并更新对应模块的测试。

---

## 常见问题

**Q：Wayland 下快捷键不生效？**
首次绑定时系统会弹出授权对话框，需要允许；此外 Wayland Portal 目前只支持单个快捷键会话，`Alt+Q` 与 `Ctrl+Alt+Q` 同时使用需要 X11 环境。

**Q：为什么用了 `Esc` 之后内容还在？**
`Esc` 是"收起并保留草稿"，草稿存在 localStorage，重新唤起即可继续；真正保存请按 `Ctrl+Enter`。

**Q：卸载后笔记会丢吗？**
不会。笔记保存在 `~/.local/share/spark/notes.jsonl`，卸载应用不会删除该目录；也可以先用设置里的「导出」做一份备份。

**Q：能同步到其他设备吗？**
Spark 刻意不做账号与云同步，把数据留在本地。你可以用任意同步工具（Syncthing、Nextcloud 等）直接同步 `notes.jsonl`。

---

## 致谢

- [Tauri](https://tauri.app/) —— 让小体积 Linux 桌面应用成为可能
- [CodeMirror 6](https://codemirror.net/) —— 可靠且高度可定制的编辑器内核
- [Tauri 插件生态](https://tauri.app/plugin/) —— 全局快捷键、托盘、单实例、开机自启、日志与打开链接

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源。

```text
Copyright (c) 2026 Louisyoung7
```

如果你觉得这个工具还不错，欢迎给个 ⭐️ Star，或把它推荐给正在被"打开应用才能记事"折磨的朋友。
