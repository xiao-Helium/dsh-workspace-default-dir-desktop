# Publishing

This package is published to npm as `dsh-workspace-default-dir-desktop` and mirrored on GitHub at
`https://github.com/xiao-Helium/dsh-workspace-default-dir-desktop`.

## Prerequisites

- An npm account with permission to publish the package name.
- `npm login` on the machine doing the first publish (or `NPM_TOKEN` in CI).
- The intended version is `1.0.0`; update `package.json` and `CHANGELOG.md` before each release.

## Preflight

Run from the repository root:

```powershell
npm test
npm pack --dry-run
npm publish --dry-run
```

Check that the tarball contains `lib/desktop.js`, `lib/index.js`, `lib/client.js`, `cordis.patch.yml`,
`docs/`, `README*`, `LICENSE`, and `CHANGELOG.md`, and that it does **not** contain `test/`, `.git/`,
`tsconfig*.json`, or `tsdown.config.ts`.

## Publish

```powershell
npm publish --access public
```

If npm asks for a one-time password, enter the current 2FA code. The `prepublishOnly` script runs the
test suite again.

After publishing, verify:

```powershell
npm view dsh-workspace-default-dir-desktop version
npm view dsh-workspace-default-dir-desktop dist.tarball
```

## Tag and GitHub release

```powershell
git tag v1.0.0
git push origin release --tags
gh release create v1.0.0 --generate-notes
```

The release page should mention: the upstream base (`0.2.2`), the desktop fix, the restart requirement,
and that only one of upstream/fork should be installed.

## CI publishing

`.github/workflows/release.yml` is manual. Add a repository secret named `NPM_TOKEN` with an npm
automation token, then go to Actions → Release → Run workflow and check `publish`. Tag pushes do not
publish automatically. `--provenance` is enabled, so the repository must be public and the workflow
needs `id-token: write` (already set). Remove `--provenance` if provenance cannot be used.

## Versioning

- `1.0.x`: compatible fixes.
- `1.x.0`: new features, no breaking package/API changes.
- `2.0.0`: breaking changes (package name, plugin ids, settings format, supported dsh range).
- Keep the package name stable after the first publish. Renaming later means a new npm package and a
  migration note; users must uninstall the old name first.

## If the name is taken

Pick another unscoped name (for example `dsh-workspace-default-dir-xiaohe`) and update
`package.json`, `cordis.patch.yml`, and the README install commands together. Do not change only
`package.json`; the bundle will fail to load.
