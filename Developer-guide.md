# Developer guide

> **In active development — the roadmap is not complete.** This guide covers building, testing and running the code that
> exists today. Features marked *planned* on [Implementation status](Implementation-status) are not available. Details and
> exact versions live in the repository's [development guide](https://github.com/NicoTM77/Mandatary/blob/main/development.md), which is authoritative.

## What you need

Git, Bash, Make, Python 3 (standard library only), curl, tar, SHA-256 tooling and a C compiler (for Go's race detector). The
build requires exactly **Go 1.27.4** and **Node 24.22.1** (npm 11.19.1); Go 1.26.11 is the compatibility check. The bootstrap script
installs both into a project-local ignored directory after verifying reviewed checksums. **No Docker is needed** for development
and unit tests, and development must never touch a production Docker socket.

## Build, test, run

```bash
git clone https://github.com/NicoTM77/Mandatary.git && cd Mandatary
bash scripts/bootstrap.sh
export PATH="$PWD/.toolchains/go1.27.4/bin:$PWD/.toolchains/node24.22.1/bin:$PATH"
mkdir -p -m 0700 "$PWD/.toolchains/test-tmp" && export TMPDIR="$PWD/.toolchains/test-tmp"
make install && make check          # locked install, build, lint, unit and integration tests
make negative-control               # proves the test gates fail when they should
make tools && make security         # pinned govulncheck, gosec, golangci-lint, npm audit gate
```

Storage tests enforce the production permission rules, so `TMPDIR` must sit under owner-controlled, non-group/world-writable
directories; a leaf under `/tmp` does not qualify. `make dev` runs the loopback server (`127.0.0.1:8080`); it needs a master key and
a private data directory (see the development guide). With no Docker setting there is no Docker surface; `MANDATARY_DEV_MOCK_DOCKER=true`
selects an in-memory mock backend. Unknown or refused settings stop the server at startup rather than being ignored.

## Workflow

Work on a feature branch, write the failing test first, keep changes small, run `make check` before pushing, and open a **draft** pull
request. CI runs both pinned Go versions, a negative control, the security scanners and (with the P1.19 change, [pull request #24](https://github.com/NicoTM77/Mandatary/pull/24)) a native `linux/amd64` and `linux/arm64`
image build and acceptance run. The image acceptance harness only ever talks to an explicitly named, identity-checked test daemon, never to your default Docker. Reviews inspect the exact head commit; new commits invalidate a review; the repository owner alone merges.
Contributions follow the repository's engineering and security rules in `.agents/skills/`.

## Configuration, security and deployment prerequisites

* A master key (32 random bytes) must come from outside the repository; wrong, missing or unsafely stored keys stop startup.
* The data directory must be local, owned by the service user and mode 0700.
* Browsers need HTTPS to the public origin; Mandatary serves HTTP behind a TLS proxy and trusts no forwarded header.
* Mounting a Docker socket is root-equivalent on that host: use an isolated test host, never production, until release evidence exists.

Settings reference: [configuration and logging](https://github.com/NicoTM77/Mandatary/blob/main/docs/configuration-logging.md).
Running the image: [Running Mandatary](Running-Mandatary).

[Home](Home) · [Implementation status](Implementation-status) · [Security model](Security-model-and-limitations)
