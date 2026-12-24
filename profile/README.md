![unypkg-github-banner](https://raw.githubusercontent.com/unypkg/.github/refs/heads/main/profile/unypkg-github-banner.svg)

# unypkg

> **Universal, pure and minimalist Linux package manager in POSIX shell, combining Nix-style deterministic isolation, atomic rollbacks, and cross-distro portability.**

- **Deterministic isolation:** Every package version lives in its own `/uny/pkg/<pkg>/<ver-rev>` prefix with `$ORIGIN`-relative `DT_RPATH`s and `/uny` `PT_INTERP` isolation—no global `ldconfig`, no distro conflicts.
- **Atomic generations & rollbacks:** `/uny/ver/` generations switch `/uny/nux` atomically (`unyp install`, `unyp rollback`, `unyp clean`).
- **Cross-distro portability:** Pure POSIX `sh` + `awk` (`unyp` and `unyc`) runs on any Linux distribution, including BusyBox `ash`.

## Ecosystem

| Repository                                            | Role                                                                                                                    |
| :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| [`unypkg/root`](https://github.com/unypkg/root)       | _The roots_: bootstrap toolchain and `/uny` base rootfs (`seedling`, `sapling`, `trunk`).                               |
| [`unypkg/tree`](https://github.com/unypkg/tree)       | _The branches & bloom_: split package recipes (`bloom/`), build/DAG tooling (`tend/`), and signed indices (`harvest/`). |
| [`unypkg/pollen`](https://github.com/unypkg/pollen)   | _The pollen_: immutable, reproducible vendored source tarballs (GitHub Releases archive).                               |
| [`unypkg/fruits`](https://github.com/unypkg/fruits)   | _The harvest_: centralized, immutable split `.tar.zst` binary packages and `.sha256` checksums.                         |
| [`unypkg/unypkg`](https://github.com/unypkg/unypkg)   | _The gardener_: pure POSIX `sh` package manager (`unyp`) and chroot runner (`unyc`).                                    |
| [`unypkg/.github`](https://github.com/unypkg/.github) | _Org profile_: GitHub organization banner and profile README.                                                           |
