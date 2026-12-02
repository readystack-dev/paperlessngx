# Paperless-ngx v3.5.1 — ReadyStack release `v3.5.1-CE-ubuntu24.04-r2`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:7ba5e4eeef319501ccb635a927574666320dca428cf1aed82419db5469f51f81` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:a8eb534fdd0a3115237bb34c3dcc6c0902ffdd992bc21c760196aed4180a9e06` [`TARGET_DIGEST.txt`].
- **Upstream:** Paperless-ngx v3.5.1 built from source at `v3.5.1` of https://github.com/paperless-ngx/paperless-ngx — upstream notes: https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `paperless`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.5.1-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v3.5.1); ReadyStack rebuild.
- Paperless-ngx v3.5.1 is unchanged from the release this supersedes (v3.5.1-CE-ubuntu24.04-r1); this release rebuilds it. Changes: libexpat1 moves from 2.6.1-2ubuntu0.7 to 2.6.1-2ubuntu0.8 (USN-9276-1); libicu74 moves from 74.2-1ubuntu3.1 to 74.2-1ubuntu3.2 (UBUNTU-CVE-2025-5222); libpython3.12-minimal moves from 3.12.3-1ubuntu0.17 to 3.12.3-1ubuntu0.18 (USN-9293-1); libpython3.12-stdlib moves from 3.12.3-1ubuntu0.17 to 3.12.3-1ubuntu0.18 (USN-9293-1); libsasl2-2 moves from 2.1.28+dfsg1-5ubuntu3.1 to 2.1.28+dfsg1-5ubuntu3.2 (USN-9275-1); libsasl2-modules-db moves from 2.1.28+dfsg1-5ubuntu3.1 to 2.1.28+dfsg1-5ubuntu3.2 (USN-9275-1); python3.12 moves from 3.12.3-1ubuntu0.17 to 3.12.3-1ubuntu0.18 (USN-9293-1); python3.12-minimal moves from 3.12.3-1ubuntu0.17 to 3.12.3-1ubuntu0.18 (USN-9293-1). Settings, ports and data volumes are those of v3.5.1-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `paperless` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:a8eb534fdd0a3115237bb34c3dcc6c0902ffdd992bc21c760196aed4180a9e06`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 7 of 7 use cases passed (7 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-02).

## Defects fixed

- 4 problems found before release and fixed before it shipped (4 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

