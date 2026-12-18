# Fork changes

This is a fork of [kryptamine/herdr-auto-title](https://github.com/kryptamine/herdr-auto-title)
(MIT, see LICENSE). Changes are marked `herdrMod fork:` in code.

- The desktop service no longer checks GitHub for newer releases: `internal/release`
  and `internal/desktop/releases.go` are deleted, so the binary holds no HTTP client
  and makes no network call. Updates come
  from merging upstream and rebuilding.
- Install from source only: `go build -o herdr-auto-title ./cmd/herdr-auto-title`, then
  `./herdr-auto-title desktop install`. The gallery mod in `mod/`, which downloads
  release binaries, is not used.
- `scripts/install.sh` (Herdr TUI's `plugin install`) still fetches upstream release
  binaries; it is not used here.
