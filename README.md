# TermLauncher Official Repository

Independent package repository for TermLauncher.

## Repository status
Initialized — package indexes are empty. No packages have been published yet.

## Layout
- `repo.json`: repository metadata and client configuration.
- `Packages.json`: top-level package index.
- `dists/stable/<channel>/Packages.json`: channel indexes.
- `pool/<channel>/`: package archives.
- `keys/`: future repository signing keys.

## Channels
- `main`: stable core utilities.
- `dev`: development tools.
- `net`: networking tools.
- `security`: security and diagnostic tools.

## Package format
The initial native format is `.tlpkg`. Package metadata will include name, version, architecture, channel, dependencies, archive path, and SHA-256 checksum.

## Security
SHA-256 integrity checking is required. Repository signature verification is not configured yet; clients must not treat this repository as cryptographically signed until signing keys and signature verification are implemented.

## GitHub Pages
After enabling Pages for the `main` branch with the repository root as the publishing source, the base URL is:
`https://rollano.github.io/tl-repo/`
