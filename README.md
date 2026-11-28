# dsh-workspace-default-dir-desktop

[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md)
![设置卡片](assets/settings-card.png)

这是 [dragan2023/dsh-workspace-default-dir](https://github.com/dragan2023/dsh-workspace-default-dir) 的独立 fork，增加了 **Windows 桌面版（Electron）支持**。它让 dsh 的「添加工作区 → 选择工作区目录」默认打开在**你指定的目录**（例如 `E:\python_project`），而不是 Windows 用户主目录；原生、browse 和桌面三种选择器都覆盖。

> **这是独立 fork。** 本包和上游包只装一个，不要同时安装。设置数据共用 `~/.dsh/workspace-default-dir.json` 和 `DSH_PICKER_INITIAL_DIR`，切换版本不会丢失已保存的目录。如果已经装了上游包，请先在 dsh 插件管理器里卸载。

## 安装

需要较新的 dsh（已在 Windows + dsh 0.2.2-rc.5 上验证）。三种方式任选其一，然后重启 `dsh web`：

```powershell
# 1) npm 包（发布后可用）
dsh plugin --profile web add dsh-workspace-default-dir-desktop

# 2) GitHub 仓库（仓库内已含预构建 lib/，无需本地构建）
dsh plugin --profile web add https://github.com/xiao-Helium/dsh-workspace-default-dir-desktop

# 3) 本地目录（开发/自用）
dsh plugin --profile web add D:\path\to\dsh-workspace-default-dir
```

重启 `dsh web` 后，设置页出现 **工作区默认目录** 一项。

### 从上游版本升级

先在插件管理器里卸载 `dsh-workspace-default-dir`，再安装 `dsh-workspace-default-dir-desktop`。已保存的目录不受影响。

## 使用

打开 **设置 → 工作区默认目录**。输入绝对路径（例如 `E:\python_project`），点 **保存**。之后每次打开「添加工作区」目录选择器，都会直接定位到该目录——无需重启。

![目录选择器已定位到 E:\\ComfyUI-aki-v3](assets/picker-dialog.png)

卡片始终显示当前生效目录（`当前生效`）。输入留空保存，或点 **清除**，即恢复默认（用户主目录）。

同样可在命令行使用：

```bash
dsh-workspace-default-dir set E:\python_project   # 设置默认目录
dsh-workspace-default-dir get                     # 查看当前默认目录
dsh-workspace-default-dir clear                   # 清除（回到主目录）
dsh-workspace-default-dir status                  # 补丁与设置状态
```

GUI 卡片与 CLI 写的是同一个 `DSH_PICKER_INITIAL_DIR`（setx 持久化），二者始终同步。

## 桌面版（Electron）支持

Windows 桌面版不经过两个 Web 选择器后端：preload 直接调用
`resources/app.asar` → `lib/main.js` → `dialog.showOpenDialog`。插件就地改写这一处调用（保持字节数不变），传入从 `~/.dsh/workspace-default-dir.json` 读取的 `defaultPath`，因此下次启动 DSH 后会在保存的目录打开。原始文件备份在
`~/.dsh/workspace-default-dir-main.js.bak`，可用 `dsh-workspace-default-dir desktop-restore` 恢复。桌面版更新会替换 `app.asar`，所以更新后的第一次启动打补丁，第二次启动生效。详见 [docs/DESKTOP.md](docs/DESKTOP.md)。

额外命令：

```bash
dsh-workspace-default-dir desktop-status    # 查看 app.asar 补丁状态
dsh-workspace-default-dir desktop-patch     # 立即打补丁（然后重启 DSH）
dsh-workspace-default-dir desktop-restore   # 恢复备份
```

## 行为与限制

- **三种桌面路径都覆盖**：原生 Windows 对话框（`IFileDialog::SetFolder`）、browse 应用内选择器（webserver 绑定非 127.0.0.1，如局域网 `0.0.0.0` 时自动启用）、以及 Electron 桌面版 `dialog.showOpenDialog`（通过同尺寸 `app.asar` 补丁）。
- **注册表兜底**：补丁后的选择器先读进程环境变量 `DSH_PICKER_INITIAL_DIR`，没有则直接查 `HKCU\Environment`——绕开 Explorer 环境陈旧问题（`setx` 后无需重启 Explorer）。
- **启动自愈**：每次 dsh 启动插件幂等重打后端补丁；设置了默认目录时，也会重打桌面 `app.asar` 补丁。dsh 升级恢复原文件后会自动修复。
- 属于**补丁型**插件：会修改 dsh 安装目录内的选择器包文件（幂等、只增不改），桌面版还会改 `app.asar` 中的一处调用。browse 后端在 dsh 启动时加载补丁模块，安装/升级后需重启一次 `dsh web`；原生对话框每次弹窗读 worker，即时生效。
- 已验证于 Windows + dsh 0.2.2-rc.5；其他平台/版本如编辑对不匹配会打印警告并跳过补丁（不影响 dsh 启动）。

## 维护

本 fork 按 **best-effort** 维护：可能更新较慢，也可能因 dsh 变化太大而暂停；上游也可能先修好。需要稳定保证的话，请自行 fork 或固定一个可用版本。欢迎 issue 和 PR，但不承诺响应时间。

发布步骤见 [docs/PUBLISHING.md](docs/PUBLISHING.md)。

## 致谢与许可

基于 dragan2023 的 [dsh-workspace-default-dir](https://github.com/dragan2023/dsh-workspace-default-dir)。本 fork 增加了桌面支持、打包和测试。MIT，详见 [LICENSE](LICENSE)。
