# Paperless-ngx v3.5.1 — ReadyStack release `v3.5.1-CE-ubuntu24.04-r9`

Generated 2026-12-22 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:fd4ce1a905da4f4190777134dcb029a0cd062ebb0bc44b2435c71d14ec8c6386` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:ac2398de277b178193a7ae7e483ed4c518123fe539a0c6efd8fbba84132a66d2` [`TARGET_DIGEST.txt`].
- **Upstream:** Paperless-ngx v3.5.1 built from source at `v3.5.1` of https://github.com/paperless-ngx/paperless-ngx — upstream notes: https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `paperless`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.5.1-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (v3.5.1); ReadyStack rebuild.
- Paperless-ngx v3.5.1 is unchanged from the release this supersedes (v3.5.1-CE-ubuntu24.04-r8); this release rebuilds it. Changes: transformers moves from 5.13.1 to 5.27.1 (GHSA-p9cj-vqc4-6qf6); krb5 (libgssapi-krb5-2, libk5crypto3, libkrb5-3, libkrb5support0) moves from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713, CVE-2026-144714, CVE-2026-144716). Settings, ports and data volumes are those of v3.5.1-CE-ubuntu24.04-r8: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-22)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `paperless` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:ac2398de277b178193a7ae7e483ed4c518123fe539a0c6efd8fbba84132a66d2`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 7 of 7 use cases passed (7 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-22).

## Defects fixed

- 5 problems found before release and fixed before it shipped (5 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

