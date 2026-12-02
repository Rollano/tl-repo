# TermLauncher Official Repository

Independent HTTPS package repository for TermLauncher.

## Repository status
Published packages:

- `tl-tree 1.0.0` — list files under a directory.
- `nmap 7.993.1` — Android ARM64 Nmap package with bundled runtime libraries; rootless TCP connect scans are supported.
- `git-tools 1.0.0` — inspect Git workspaces.

## Layout
- `repo.json`: repository metadata and client configuration.
- `Packages.json`: top-level package index.
- `dists/stable/<channel>/Packages.json`: channel indexes.
- `pool/<channel>/`: package archives.
- `packages/`: compatibility archive path for TermLauncher.
- `keys/`: reserved for repository signing keys.

## Channels
- `main`: stable utilities and Nmap.
- `dev`: development tools.
- `net`: networking tools.
- `security`: security and diagnostic tools.

## Package format
Archives use the `.tlpkg` ZIP format with `manifest.json`, checksummed payload files, and permitted install paths under `usr/bin`, `usr/lib`, and `usr/share`. Index entries include SHA-256 checksums.

The Nmap package is built for Android ARM64 and bundles its required libraries and data in TermLauncher's private PREFIX. It does not use a Termux installation. Raw-packet scan modes may still require root or other privileged access; use TCP connect scan (`-sT`) for rootless operation.

## Security
SHA-256 integrity checking is required. Repository signature verification is not configured yet; clients must not treat this repository as cryptographically signed until signing keys and signature verification are implemented.

## Repository URL
Use the raw GitHub base URL:
`https://raw.githubusercontent.com/Rollano/tl-repo/main/`
