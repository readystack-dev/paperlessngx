# Paperless-ngx v3.5.1 — ReadyStack release `v3.5.1-CE-ubuntu24.04-r5`

Generated 2026-12-12 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:a2b29cdeb33a640ac065b45f472d2605915099b88e37aeaafadd38d355b0580a` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:dc9b51bbbac994909c2e90d67c0880a537aa48ded24be32247080886af933a68` [`TARGET_DIGEST.txt`].
- **Upstream:** Paperless-ngx v3.5.1 built from source at `v3.5.1` of https://github.com/paperless-ngx/paperless-ngx — upstream notes: https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `paperless`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.5.1-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (v3.5.1); ReadyStack rebuild.
- Paperless-ngx v3.5.1 is unchanged from the release this supersedes (v3.5.1-CE-ubuntu24.04-r4); this release rebuilds it. Changes: libcups2t64 moves from 2.4.7-1.2ubuntu7.14 to 2.4.7-1.2ubuntu7.17 (USN-9753-1, LP #2191534); tar moves from 1.35+dfsg-3ubuntu0.4 to 1.35+dfsg-3ubuntu0.5 (CVE-2026-18477, CVE-2026-18508); libstdc++6 moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); gnupg moves from 2.4.4-2ubuntu17.6 to 2.4.4-2ubuntu17.7 (LP #2173093). Settings, ports and data volumes are those of v3.5.1-CE-ubuntu24.04-r4: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-12)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `paperless` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:dc9b51bbbac994909c2e90d67c0880a537aa48ded24be32247080886af933a68`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 7 of 7 use cases passed (7 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-12).

## Defects fixed

- 5 problems found before release and fixed before it shipped (5 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/paperlessngx:v3.5.1-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

