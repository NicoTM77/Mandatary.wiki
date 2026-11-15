# Running Mandatary (image and Compose)

> **In active development — the roadmap is not complete.** This describes the production image and Compose examples
> delivered by the P1.19 change. There is **no published image and no release**; you build the image yourself, and it has been tested only in an
> isolated environment on `linux/amd64` (`linux/arm64` by CI). Do not run it on a production host. This page summarizes the repository's
> deployment guide, `docs/deployment.md`, which is authoritative and carries the exact commands. The guide is part of
> [pull request #24](https://github.com/NicoTM77/Mandatary/pull/24): it is on that branch until the repository owner merges the change, and at `docs/deployment.md` on `main` afterwards.

## What the image is

A static Go binary with the admin web app embedded, on a digest-pinned distroless non-root base, running as `65532:65532` with a read-only root
filesystem, all capabilities dropped and `no-new-privileges`. It has no shell. The Compose example publishes **no port**: a TLS reverse proxy
(an example is provided) terminates HTTPS and reaches the container over a private network.

## The short version

1. Build from the exact commit: `docker build --build-arg VCS_REF="$(git rev-parse HEAD)" -t mandatary:local .`
2. Prepare the host: data directory `65532:65532` mode 0700 on a local filesystem; a 0400 master-key file; a bind mount (not a managed volume).
3. Copy `deploy/env.example` to `.env`, fill every value (image digest, public HTTPS origin, instance UUID, Docker socket group, SMTP relay with verified TLS).
4. `docker compose config -q`, then `docker compose up -d` with the proxy file.
5. Reveal the one-time setup token **on the host** with the same binary run as `mandatary setup reveal` from a real terminal (the image has no shell), then complete setup
   in the browser: password, verified notification address, TOTP. Setup issues no session; sign in afterwards.

## Things worth knowing first

* **Docker socket = root on that host.** Mandatary is the intermediary, not a way around that. Without a socket it serves no Docker surface at all.
* **Readiness is not liveness.** `GET /api/v1/readyz` (or `mandatary healthcheck --ready`) is true only when Mandatary has proven which container it is and
  can see its peers; otherwise every Docker-backed request is refused. A running-but-not-ready instance is the safe state, not a bug.
* **Self-protection binding:** one UUID appears as a container label and as `MANDATARY_SELF_INSTANCE_UUID`; exactly one labelled container must exist.
* **No native mode with a real socket.** With a Docker socket configured the process must be provably inside a container; started directly on a host it stays not ready. A native run is only possible with the in-memory mock.
* **Unraid and other hosts:** not yet exercised by this project; treat them as unqualified.
* **Limits:** see *Evidence and limits* in the deployment guide. No NIST, FIPS or compatibility claim is made.

[Home](Home) · [Developer guide](Developer-guide) · [Implementation status](Implementation-status) · [Security model](Security-model-and-limitations)
