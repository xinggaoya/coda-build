# coda-build

The build of [Coda](https://github.com/xinggaoya/coda), not its source.

Coda's source is private. This repository is public, and that is the whole
point: a public repository builds on GitHub-hosted runners for free, while a
private repository spends a small monthly pool of build minutes. The desktop
artifacts are the expensive part -- a macOS artifact can only be built on
macOS -- so they are built here, on runners that cost the private repository
nothing.

## What lives here

* `.github/workflows/build-desktop.yml` — builds the CLI archives, the desktop
  artifacts and the relay binary, then publishes the release.

That is all. There is no source in this repository, and there never will be:
the workflow checks out the private repository with a read-only token, builds
it, and publishes the resulting binaries.

## How a release works

```
private repository                    this repository
──────────────────                    ───────────────
bun run deploy
  ├─ bump the version, commit, tag ─▶ git push origin v<version>
  ├─ POST /dispatches ─────────────▶ build-desktop.yml
  │     {ref, version}                 ├─ checkout the private source
  │                                    ├─ build the CLI archives (6 native runners, AOT)
  │                                    ├─ build the desktop app (4 platform rows, Tauri + CLI sidecar)
  │                                    ├─ build the relay binary
  │                                    ├─ deploy the relay to the release host
  │                                    └─ publish the merged tree as v<version>
```

The CLI is compiled with Bun's AOT mode (`bun build --compile --aot --trim`),
which can only emit machine code for the platform it runs on and cannot
cross-compile. `build-cli` is therefore a matrix with one native runner per
target: `ubuntu-latest` (linux-x64), `ubuntu-24.04-arm` (linux-arm64),
`macos-latest` (darwin-arm64), `macos-15-intel` (darwin-x64), `windows-latest`
(windows-x64) and `windows-11-arm` (windows-arm64). Each runner builds its own
kernel sandbox runner with the host C compiler or MSVC (no zig or cross
toolchain is installed), uploads `cli-<target>`, and the publish job merges the
six parts. The Windows arm64 runner needs the ARM64 Visual Studio toolchain
that ships in the `windows-11-arm` image.

The desktop app is a Tauri v2 Rust shell plus the Bun AOT sidecar. Each
`build-desktop` row depends on `build-cli`, downloads the matching
`cli-<target>` archive and extracts its `coda` binary as
`--sidecar=<path>`; the Rust shell is then built natively with Rust 1.99.1
(plus WebKitGTK/GTK dev packages on Linux) and bundled as the same release
names the updater expects.

The version is cut in the private repository and built here: the dispatch
carries the tag, and the build publishes one release per version. The
credentials that can write to the release host live here, in this repository's
secrets -- the release host runs the relay binary this build just produced,
so the release and the running service are the same bytes.

## Triggering it

The release trigger is a single `repository_dispatch` from the private
repository. (A `workflow_dispatch` exists only for manually building and
optionally deploying the relay binary; it never cuts a release.)

```sh
gh api --method POST repos/xinggaoya/coda-build/dispatches \
  -f event_type=build-desktop \
  -f 'client_payload[ref]=main' \
  -f 'client_payload[version]=0.85.20'
```

## Network steps are retried

Every step that downloads something -- the dependency install, the packaging
steps and the release upload -- is attempted three times. A tarball download
that closes mid-flight otherwise fails the whole release, and a release whose
version is already cut cannot be cut again. CLI packaging is now a host-only
AOT compile (no cross-target dependency download), and the desktop job reuses
that CLI artifact as its sidecar rather than compiling it a second time; both
steps keep the same retry wrapper.

## Security notes

* The source is read with a **read-only** token (`CODA_SOURCE_TOKEN`). It
  cannot write to the private repository, and it cannot reach the release
  host.
* The workflow logs are public. A build failure prints the offending source
  line, which is a few lines of private source in a public log. Releases are
  expected to build clean; this is the accepted cost of free runners.
* Do not accept contributions here. A pull request from a branch in this
  repository would run with the read-only token, and the token can read the
  private source.
