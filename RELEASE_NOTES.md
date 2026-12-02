# Moodle v5.3.1 — ReadyStack release `v5.3.1-CE-ubuntu24.04-r3`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/moodle:v5.3.1-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:d4de7158948d8faee005fa6860306716708820d30a34e7364e0d1911508b8347` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:1c070986852cb7a2016a89d4ff46c2ce82a6fb091fdcfa1c4118173cf16014c9` [`TARGET_DIGEST.txt`].
- **Upstream:** Moodle v5.3.1 built from source at `v5.3.1` of https://github.com/moodle/moodle — upstream notes: https://github.com/moodle/moodle/releases/tag/v5.3.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `www-data`.
- **Build:** `source-rebuild-php`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v5.3.1-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (v5.3.1); ReadyStack rebuild.
- Moodle v5.3.1 is unchanged from the release this supersedes (v5.3.1-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libexpat1 moves from 2.6.1-2ubuntu0.7 to 2.6.1-2ubuntu0.8 (USN-9276-1); libicu74 moves from 74.2-1ubuntu3.1 to 74.2-1ubuntu3.2 (UBUNTU-CVE-2025-5222); libsasl2-2 moves from 2.1.28+dfsg1-5ubuntu3.1 to 2.1.28+dfsg1-5ubuntu3.2 (USN-9275-1); libsasl2-modules-db moves from 2.1.28+dfsg1-5ubuntu3.1 to 2.1.28+dfsg1-5ubuntu3.2 (USN-9275-1). Settings, ports and data volumes are those of v5.3.1-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `www-data` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/moodle:v5.3.1-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:1c070986852cb7a2016a89d4ff46c2ce82a6fb091fdcfa1c4118173cf16014c9`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /login/index.php` (200), `GET /login/forgot_password.php` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-02).

## Defects fixed

- 3 problems found before release and fixed before it shipped (3 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/moodle:v5.3.1-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

