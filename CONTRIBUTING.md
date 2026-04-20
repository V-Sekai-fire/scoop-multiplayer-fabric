# Contributing

A Scoop bucket that distributes multiplayer-fabric CLI tools on Windows.
Manifests live in `bucket/` as JSON files and are evaluated by
`scoop install multiplayer-fabric/<manifest>`.  No build system beyond
Scoop itself — contributions are manifest edits and version bumps.

## Guiding principles

- **One manifest per tool.** Each binary or CLI gets its own `.json`
  file in `bucket/`.  Shared extraction logic uses Scoop's `installer`
  and `uninstaller` fields, not copy-pasted shims.
- **Pin the hash.** Every `url` must have a matching `hash` (SHA256).
  Generate with `(Get-FileHash <file> -Algorithm SHA256).Hash.ToLower()`.
- **Validate before submitting.** Run
  `scoop install bucket/<name>.json` on a clean Windows environment and
  confirm the installed binary runs.  Use
  `scoop checkver bucket/<name>.json` to validate the version autoupdate
  block.
- **Support `checkver` and `autoupdate`.** Every manifest should
  include `checkver` and `autoupdate` so the Scoop tooling can propose
  version bumps automatically.  Point `checkver` at the GitHub releases
  API where possible.
- **Architecture guards.** If the release ships separate
  `x86_64`/`arm64` binaries, use the `architecture` map rather than a
  single `url`.

## Version bump workflow

1. Download the new Windows release archive and compute its SHA256.
2. Update `version`, `url`, and `hash` in the manifest.
3. Remove any `pre_install` workarounds that were version-specific.
4. Run `scoop install bucket/<name>.json` to confirm install and
   uninstall cleanly.
5. Commit as `bucket(<name>): bump to <version>`.

## Design notes

### Manifest vs installer

These manifests install compiled CLI binaries distributed as `.zip`
archives.  Avoid the `installer` / `uninstaller` hooks unless the
binary ships an embedded setup routine — prefer portable extraction.

### Shim generation

Scoop auto-generates shims for executables listed in `bin`.  List
every exposed binary explicitly; do not rely on wildcard matching.
If a binary requires a wrapper script, use `bin` with a two-element
array `["original.exe", "alias"]`.
