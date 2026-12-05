![unypkg-github-banner](https://raw.githubusercontent.com/unypkg/.github/refs/heads/main/profile/unypkg-github-banner.svg)

# unypkg

> **Universal, pure and minimalist Linux package manager in POSIX shell, combining Nix-style deterministic isolation, atomic rollbacks, and cross-distro portability.**

- **Deterministic isolation:** Every package version lives in its own `/uny/pkg/<pkg>/<ver-rev>` prefix with `$ORIGIN/../dep` RPATHs—no `patchelf`, no global `ldconfig`, no distro conflicts.
- **Atomic generations & rollbacks:** `/uny/ver/` generations switch atomically via symlink (`unyp si`, `unyp rb`).
- **Cross-distro portability:** Pure POSIX `sh` + `awk` (`unyp` and `unyc`) runs on any Linux distribution.

## Ecosystem (`root` → `tree` → `fruits`)

- **[`unypkg/root`](https://github.com/unypkg/root)** — *the roots*: bootstraps the self-hosting `/uny` foundation from source (`seeds` → `seedling` → `sapling` → `timber`).
- **[`unypkg/tree`](https://github.com/unypkg/tree)** — *the branches & buds*: package recipes (`buds/`), build & DAG tooling (`tend/`), and the `harvest/fruits.idx` index.
- **[`unypkg/fruits`](https://github.com/unypkg/fruits)** — *the harvest*: centralized, immutable split `.tar.zst` binary packages (`runtime`, `-dev`, `-doc`, `-src` + `.sha256`).
- **[`unypkg/unypkg`](https://github.com/unypkg/unypkg)** — *the gardener*: pure POSIX `sh` package manager (`unyp`) and chroot runner (`unyc`).
