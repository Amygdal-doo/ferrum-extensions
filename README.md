# Ferrum extensions registry

The list of extensions FerrumIDE shows on its Extensions page (⇧⌘X). FerrumIDE
clones this repository with `git` and reads one file per extension:
`extensions/<id>.toml`. Set `FERRUM_EXTENSIONS_INDEX` to use another registry.

## Adding an extension

1. Publish your extension as a `.tar.gz` holding its `extension.toml`
   (see FerrumIDE's extension docs), for example as a GitHub release asset.
2. Open a pull request adding `extensions/<id>.toml`. `<id>` must match the
   `id` in your `extension.toml` (lower case, digits and `-`).

```toml
name = "Ocean"
description = "A blue theme"
repository = "https://github.com/ada/ocean"

[[versions]]
version = "1.2.0"
ferrum = ">=0.24"
url = "https://github.com/ada/ocean/releases/download/v1.2.0/ocean.tar.gz"
sha256 = "…"                     # of the .tar.gz: shasum -a 256 ocean.tar.gz

[versions.capabilities]          # optional: shown before download
fs = ["worktree:read"]
```

To publish an update, add another `[[versions]]` entry; FerrumIDE installs the
newest version compatible with it.

Every extension must have an open source licence, and its capabilities must
match what it does: they are shown to users before they install it.
