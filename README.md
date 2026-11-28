# dsh-workspace-default-dir-desktop

[English](README.md) · [中文](README.zh.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md)
![Settings card](assets/settings-card.png)

Fork of [dragan2023/dsh-workspace-default-dir](https://github.com/dragan2023/dsh-workspace-default-dir) with **Windows desktop (Electron) support**. It makes dsh's workspace directory picker (`Add workspace → Select workspace directory`) open at a directory **you** choose — for example `E:\python_project` — instead of the Windows user home. Native, browse, and desktop pickers are all covered.

> **This is an independent fork.** Install either this package or the upstream one, not both. The setting is shared through `~/.dsh/workspace-default-dir.json` and `DSH_PICKER_INITIAL_DIR`, so switching between them keeps your saved directory. If the upstream package is already installed, remove it in the dsh plugin manager first.

## Install

Requires a recent dsh build (tested with dsh 0.2.2-rc.5 on Windows). Pick one method, then restart `dsh web`:

```powershell
# 1) npm package (after publishing)
dsh plugin --profile web add dsh-workspace-default-dir-desktop

# 2) GitHub repository (ships the prebuilt lib/, no local build required)
dsh plugin --profile web add https://github.com/xiao-Helium/dsh-workspace-default-dir-desktop

# 3) Local directory (development / self-hosted)
dsh plugin --profile web add D:\path\to\dsh-workspace-default-dir
```

After restarting `dsh web`, a **Workspace default directory** entry appears under **Settings**.

### Upgrading from the upstream package

Remove `dsh-workspace-default-dir` in the plugin manager, then install `dsh-workspace-default-dir-desktop`. Your saved directory is not affected.

## Usage

Open **Settings → Workspace default directory** (`设置 → 工作区默认目录`). Type an absolute path — for example `E:\python_project` — then click **Save** (`保存`). The next time you open the `Add workspace` directory picker it starts at that folder — no restart needed.

![Directory picker opening at E:\ComfyUI-aki-v3](assets/picker-dialog.png)

The card always shows the currently active directory (`当前生效`). Leave the input empty and save, or click **Clear** (`清除`), to return to the default (the user home).

The same setting is available on the command line:

```bash
dsh-workspace-default-dir set E:\python_project   # set the default directory
dsh-workspace-default-dir get                     # show the current default
dsh-workspace-default-dir clear                   # clear it (back to home)
dsh-workspace-default-dir status                  # patch & setting state
```

The GUI card and the CLI write the same `DSH_PICKER_INITIAL_DIR` (`setx`-persisted), so they stay in sync.

## Desktop (Electron) support

The Windows desktop build bypasses both web picker backends: its preload calls
`resources/app.asar` → `lib/main.js` → `dialog.showOpenDialog` directly. The
plugin rewrites that one call site in place (same byte size) to pass a
`defaultPath` read from `~/.dsh/workspace-default-dir.json`, so it opens at the
saved directory after the next DSH start. The original entry is kept at
`~/.dsh/workspace-default-dir-main.js.bak`; `dsh-workspace-default-dir
desktop-restore` puts it back. A desktop update replaces `app.asar`, so the first
launch after an update patches it and the following launch uses the patch. See
[docs/DESKTOP.md](docs/DESKTOP.md).

Additional CLI commands:

```bash
dsh-workspace-default-dir desktop-status    # show app.asar patch state
dsh-workspace-default-dir desktop-patch     # patch it now (then restart DSH)
dsh-workspace-default-dir desktop-restore   # restore the backup
```

## Behavior & limitations

- **All desktop paths are covered**: the native Windows dialog (via `IFileDialog::SetFolder`), the browse picker (used when the web server binds a non-loopback host, e.g. LAN `0.0.0.0`), and the Electron desktop `dialog.showOpenDialog` (via a same-size `app.asar` patch).
- **Registry fallback**: the patched pickers read `DSH_PICKER_INITIAL_DIR` from the process environment first, then straight from `HKCU\Environment` — bypassing the stale-Explorer-environment problem (no Explorer restart needed after `setx`).
- **Self-healing**: on every dsh boot the plugin idempotently re-applies the backend patches and, when a default directory is set, the desktop `app.asar` patch. A dsh upgrade that restored the stock files is repaired automatically.
- This is a **patch-type** plugin: it modifies picker package files inside the dsh installation (idempotent, additive only) and, on desktop, one call site in `app.asar`. The browse backend loads its patched module at dsh startup, so one `dsh web` restart is needed after install/upgrade; the native dialog reads its worker on every open.
- Verified on Windows + dsh 0.2.2-rc.5. On other platforms/versions, if the edit pairs do not match, a warning is logged and the patch is skipped (dsh still boots).

## Maintenance

This fork is maintained on a **best-effort** basis. It may be updated slowly, or paused if dsh changes too much; the upstream project may also fix things first. If you need a guarantee, fork it or pin a working version. Issues and pull requests are welcome, but no response-time promise is made.

Release steps are documented in [docs/PUBLISHING.md](docs/PUBLISHING.md).

## Credits & license

Based on [dragan2023/dsh-workspace-default-dir](https://github.com/dragan2023/dsh-workspace-default-dir) by dragan2023. Desktop support, packaging, and tests in this fork are additional changes. MIT — see [LICENSE](LICENSE).
