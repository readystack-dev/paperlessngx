# Provenance — Paperless-ngx (`v3.5.1-CE-ubuntu24.04-r12`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/paperless-ngx/paperless-ngx
- Revision built: `v3.5.1` (commit `35b0439195bbdb87a6d519152e6782abe0720c3b`)
- Source tree: `9e55ff6a20ea8440e2fedce73c0dbe08e6a4523abd1c15119273105d35648ab2` over 1584 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798567446` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r12` — index digest `sha256:8ea72e6036e2428a749d16dc5ee650503af4f39c65e72d6e0a4e9564fa89cbb9` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:8d13fdf6bcc3764580774f1a42c7f525a89f30b9b1f6fe36e5469f021932ad81` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r12`

## Pinned inputs, and why

- 18 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 1, pins in the kit's dockerfiles 5, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 4).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-paperlessngx-v3.5.1-CE-ubuntu24.04-r12.trail.json`, published beside this archive and signed with the release key (`ReadyStack-paperlessngx-v3.5.1-CE-ubuntu24.04-r12.trail.json.sigstore`), and readable at https://readystack.dev/products/paperlessngx/trail/v3.5.1-CE-ubuntu24.04-r12.

