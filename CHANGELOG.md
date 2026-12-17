# Changelog

## 1.0.1 — 2026-12-18

- Fix the browser client registration id to match the renamed package
  `dsh-workspace-default-dir-desktop`, restoring compatibility with DSH 0.3.

## 1.0.0 — 2026-11-28

First independent release, forked from
[dragan2023/dsh-workspace-default-dir](https://github.com/dragan2023/dsh-workspace-default-dir) 0.2.2.

- Windows desktop (Electron) support: same-size in-place patch of `app.asar` `lib/main.js` so `dialog.showOpenDialog` receives `defaultPath` from `~/.dsh/workspace-default-dir.json`.
- Desktop backup/restore/status and `desktop-patch` / `desktop-status` / `desktop-restore` CLI commands.
- Boot-time self-heal for native, browse, and desktop pickers; disabled in tests via `DSH_WORKSPACE_DEFAULT_DIR_NO_DESKTOP=1`.
- Settings card and HTTP API expose desktop patch status; a failed desktop patch is surfaced instead of silently ignored.
- Portable tests (no author-machine fixture paths); `npm test` covers patches, desktop asar handling, and plugin context.
- Packaging: npm metadata, install/upgrade docs, `docs/PUBLISHING.md`, CI and release workflows.
