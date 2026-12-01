# coda-build

The build of [Coda](https://github.com/xinggaoya/coda), not its source.

Coda's source is private. This repository is public, and that is the whole
point: a public repository builds on GitHub-hosted runners for free, while a
private repository spends a small monthly pool of build minutes. The desktop
artifacts are the expensive part -- a macOS artifact can only be built on
macOS -- so they are built here, on runners that cost the private repository
nothing.

## What lives here

* `.github/workflows/build-desktop.yml` — builds the desktop artifacts.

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
  │                                    ├─ build the CLI archives (6 platforms)
  │                                    ├─ build the desktop app (3 platforms)
  │                                    ├─ build the relay binary
  │                                    ├─ deploy the relay to the release host
  │                                    └─ publish the merged tree as v<version>
```

The version is cut in the private repository and built here: the dispatch
carries the tag, and the build publishes one release per version. The
credentials that can write to the release host live here, in this repository's
secrets -- the release host runs the relay binary this build just produced,
so the release and the running service are the same bytes.

## Triggering it

The workflow has exactly one trigger, a `repository_dispatch` from the
private repository. There is no `workflow_dispatch` input to type a ref
into, because a ref is a pointer into private source.

```sh
gh api --method POST repos/xinggaoya/coda-build/dispatches \
  -f event_type=build-desktop \
  -f 'client_payload[ref]=main' \
  -f 'client_payload[version]=0.85.20'
```

## Network steps are retried

Every step that downloads something -- the dependency install, the CLI
packaging (it installs the tree for six platforms), the electron-builder
packaging and the release upload -- is attempted three times. A tarball
download that closes mid-flight otherwise fails the whole release, and a
release whose version is already cut cannot be cut again.

The macOS runner also gets `cairo` and `pango`: `canvas` installs by
downloading a prebuilt binary and falls back to compiling from source when
that download times out, and the fallback needs those two.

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
