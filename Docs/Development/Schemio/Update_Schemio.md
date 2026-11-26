# Updating bundled Schemio

Sketch serves the Schemio filesystem editor through its PHP facade. The upstream
static web app is not a substitute: it does not use Sketch's filesystem API.

## 1. Pick a release

Choose a stable version from the [Schemio releases](https://github.com/ishubin/schemio/releases).
Read the release notes for changes to the filesystem API, diagram format, or
asset paths. In a separate working directory, check out the matching `vX.Y.Z`
tag of [ishubin/schemio](https://github.com/ishubin/schemio). Use the Node.js
version specified by the release workflow at that tag.

## 2. Build the browser bundles

Run these commands in the upstream checkout (PowerShell):

```powershell
npm ci --ignore-scripts
npm test

$env:NODE_ENV = 'production'
node .\node_modules\webpack\bin\webpack.js --config webpack.build.app.prod.js
node .\node_modules\webpack\bin\webpack.js --config webpack.standalone.prod.js
Remove-Item Env:\NODE_ENV
```

Stop if any command fails. Use the build configurations from the chosen tag if
upstream renames them. The 0.32.2 release archive contains
`schemio-standalone.js` but not `schemio.app.js`; the filesystem editor must be
built from source for that release. If you use a prebuilt standalone bundle,
verify the archive's published SHA-256 digest and use the same release tag for
the rest of the files.

## 3. Refresh the vendored files

In [Facades/Schemio](../../../Facades/Schemio/):

- Sync `assets` and `html` from the upstream checkout. Review removals in the
  diff so obsolete upstream files do not linger and any Sketch-specific changes
  are preserved.
- Copy `schemio.app.js`, `schemio-standalone.js`, and their generated
  `*.LICENSE.txt` notices from upstream `dist\assets` into Sketch's
  `Facades\Schemio\assets`.
- Check the upstream `LICENSE` and `README.md` for changes and update the
  vendored copies as needed.
- Update the existing `npm-asset/schemio` entry in the root
  [includes.json](../../../includes.json) to `X.Y.Z` (no `v` prefix). Confirm
  that its license metadata and local license path still match the bundle.

Do not copy upstream `node_modules` or server code. Sketch's
[SchemioFacade.php](../../../Facades/SchemioFacade.php) renders
`html\index-server.tpl.html` by substituting `{{ routePrefix }}` and delegates
filesystem requests to [SchemioFs.php](../../../Facades/Schemio/SchemioFs.php).
If the new release changes that contract, update the integration before
shipping the bundle.

## 4. Verify in Sketch

- Run `node --check` on both copied JavaScript bundles and `git diff --check`.
- Launch Sketch from the Apps page. Confirm that the editor loads under the
  app's route prefix and that the browser console and network panel show no
  startup errors or missing assets.
- Open an existing diagram, then create, edit, save, and reopen a disposable
  diagram to verify that changes persist. Check that the shape and template
  pickers load.
- Review the diff for unexpected files and confirm that no existing diagrams
  were modified by the update.