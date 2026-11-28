# Publishing to GitHub

Repository: `https://github.com/xiao-Helium/dsh-workspace-default-dir-desktop`

The local repository is prepared with three branches:

- `release` — the independent package (`dsh-workspace-default-dir-desktop` 1.0.0); **make this the default branch**
- `main` — upstream `0.2.2` snapshot, used as the base for the PR branch
- `fix/desktop-picker` — functional desktop + DSH 0.2.2-rc.5 fixes only (PR material)

Check the current commit with `git log -1 --oneline`; the working tree should be clean.

## 1. Create the empty repository

On GitHub, create `xiao-Helium/dsh-workspace-default-dir-desktop` **without** a README,
`.gitignore`, or license (the local repository already has them).

## 2. Push

```powershell
cd D:\dev\dsh\forks\dsh-workspace-default-dir
git push -u origin release
git push origin main
git push origin fix/desktop-picker
```

Then open the repository settings and set `release` as the default branch.

## 3. Tag and release

```powershell
git tag v1.0.0
git push origin v1.0.0
```

Then create a GitHub release for `v1.0.0` (web UI or `gh release create v1.0.0 --generate-notes`).
Mention the upstream base `0.2.2`, the Windows desktop fix, and that only one of upstream/fork
should be installed.

## If HTTPS fails

This machine previously failed GitHub HTTPS with `schannel` / `SEC_E_NO_CREDENTIALS` and
`curl 28 Recv failure`. Options:

1. **GitHub Desktop** — add the local repository and publish it.
2. **SSH** — if an SSH key is configured:
   ```powershell
   git remote set-url origin git@github.com:xiao-Helium/dsh-workspace-default-dir-desktop.git
   ssh -T git@github.com
   git push -u origin release
   ```
3. **Bundle transfer** — copy `D:\dev\dsh\forks\dsh-workspace-default-dir-desktop.bundle`
   to a machine with GitHub access:
   ```powershell
   git clone D:\path\to\dsh-workspace-default-dir-desktop.bundle dsh-workspace-default-dir-desktop
   cd dsh-workspace-default-dir-desktop
   git remote set-url origin https://github.com/xiao-Helium/dsh-workspace-default-dir-desktop.git
   git push -u origin release
   git push origin main
   git push origin fix/desktop-picker
   git push origin --tags
   ```

## npm

npm publishing is separate and still requires `npm login`:

```powershell
npm publish --access public
```
