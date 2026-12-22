# Zel for Scoop

The Scoop bucket maintained by **Shebka** for the Zellij website engine's `zel`
CLI. Shebka uses the GitHub account `mylife-inc`. This is not the unrelated
Zellij terminal multiplexer.

## Install

Install [Scoop](https://scoop.sh/) first, then run in PowerShell:

```powershell
scoop bucket add mylife-inc https://github.com/mylife-inc/scoop-bucket
scoop install mylife-inc/zel
zel --version
```

The current package is **0.2.0-rc.30**, a development preview, for native Windows
x64 and ARM64. The manifest uses immutable release URLs and SHA-256 checksums.
Portable Markdown builds run entirely inside the CLI. Rich builds download and
cache a private renderer; no separate Docker, Node.js, npm or Python installation
is needed. Both outputs open by double-clicking `site/index.html`. Cached rich
builds accept `--offline`. Rich `--target static` builds share the cache for HTTP hosting. Image builds and explicitly selected container development/PDF retain their container prerequisites.

To publish one document, run `zel html chapter.md` or `zel pdf chapter.md`.
These commands also accept MDX and YAML files. Use `zel compile chapter.md -o notes.html`
to choose the filename. See [single-document compilation](https://zellij.shebka.net/cli/compile).

Use `zel pdf my-book` for PDF only, or `zel bp my-book` for a website with a
PDF download. PDF uses the verified cached compiler by default, without installed
Docker, Node.js, Python or TeX. The optional compiler is about 12 MB and reuses
the renderer's private Node; subsequent runs support `--offline`. Its matching
sources remain separate release downloads. PDF generation stays optional and
preserves the documented print-content limits. `zel bs` builds an HTTP static
site, `zel vw` previews and rebuilds edits, and `zel lint` runs deep/strict checks.

For the standard hosted wrapper, `zel dev my-site --open` downloads optional
verified development dependencies and reuses private Node and source packages.
No separately installed Docker, Node.js, npm or Python is needed.
`zel dev my-site --offline --open` reuses those packages after the first download.
Stopping removes the temporary session; downloaded packages remain cached.
`zel vw` is the lighter watched static-preview workflow. Custom Next apps keep
their own toolchain requirements.

Default `zel eject` and `zel new app` also need only `zel` to create editable
Next.js wrappers. A separate version-matched source archive is downloaded into
`ZELLIJ_HOME/cache/sources`; `--offline` reuses prepared sources. Each app gets
its own engine copy. Running the generated app still needs Node/npm. Explicit
image ejection and local-engine overrides keep their existing requirements.

Rich `zel check`, `zel watch` and `zel view --watch` also use the cached renderer
without separately installed tools. The first rich operation downloads it;
`--offline` reuses the verified cache for both `file` and `static` targets.
Static deployment builds and optional import validation also use that cache. Validation reports source errors without executing authored
MDX; live preview retains the last successful site after an invalid edit.

The nine bundled starters include `book-classic`, `book-technical` and
`book-study`. With `pdf.enabled: true`, both static and Next book images include
a matching downloadable PDF; the toolchain stays outside the serving image.
Print supports English/French/German/Spanish LTR and Arabic RTL, pinned
Amiri/Libertinus fonts and `pdf.style` customization. `zel create my-api -t api-platform`
uses the light/dark Kie theme.

The hosted section composer now includes video, layered layouts, semantic
content, product selectors, scroll stories and reuse of eight built-in sections.
Run `zel presets` to list nine editable section presets, or create one with
`zel ns -p product-overview --out content/sections/overview.yaml`.
Rich builds use the automatically downloaded matching renderer.

Scoop keeps the executable and shim in its managed directories. Zellij downloads use `ZELLIJ_HOME`, defaulting to `%USERPROFILE%\Dev\config\zellij`: renderers live under `cache\engines`, remote templates under `cache\templates`, editable sources under `cache\sources`, development dependencies under `cache\development`, and PDF compilers under `cache\pdf`. Set an absolute `ZELLIJ_HOME` to change the resource root. Standalone installers use its `bin` directory; Scoop retains its own installation paths. Existing caches are not silently moved.

Rc.28 rejects layout-changing edits during a flat-folder watch or preview
session. Preview keeps the last working export and recovers after restoring
the original layout. Stop and restart when intentionally converting a flat
folder to `zel.yaml` plus `content/`. Earlier navigation rendering and focus
corrections remain included. Windows development retries pending preparation
after an asset sharing lock clears, without another save or restart. Cached
development also retries transient session cleanup errors and reports any
folder it cannot remove.

## Update or remove

```powershell
scoop update
scoop update zel
scoop uninstall zel
```

Scoop owns this installation. `zel upgrade`, including `--force`, refuses to
replace its binary and prints `scoop update zel` before any network request.
Use the Scoop commands above for updates.
The package does not edit your PowerShell profile or install a completion script
into it. See [CLI completions](https://github.com/mylife-inc/Zellij/blob/main/examples/zellij-docs/content/02-cli/completions.mdx) for
optional shell setup.

For commands that use a container, the matching engine is
`ghcr.io/mylife-inc/zellij-base:0.2.0-rc.30` (already the CLI default).
[Release assets](https://github.com/mylife-inc/releases/releases/tag/zellij-v0.2.0-rc.30)
and [source/issue tracker](https://github.com/mylife-inc/Zellij).

## Maintenance

`bucket/zel.json` is generated by Zellij's `engine/scripts/scoop-manifest.mjs` from a
verified release checksum inventory. Adopt new candidates only after native
package acceptance; update the manifest, this version reference and the CI
version together. The workflow pins the tested Zellij acceptance tooling and
Scoop v0.6.0. It checks both CPU architectures under Windows PowerShell 5.1 and
PowerShell 7, including a bad-checksum update, a fixture package-revision update,
portable builds, ownership protection, public installation and uninstall.
The fixture revision is only a test and does not claim a new CLI release.

Maintainers may dispatch acceptance with `upgrade_from` set to a still-published
previous version before retirement. This additionally
installs that real CLI from its checksummed HTTPS archive and upgrades it to the
current release through an isolated Git bucket. Leaving the input empty avoids
depending on retired downloads.

CLI releases also include verified WinGet manifests and ownership protection.
Microsoft catalog acceptance is separate from this candidate verification;
Scoop provides the verified managed installation path described here.
