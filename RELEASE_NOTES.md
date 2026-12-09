# Moodle v5.3.1 — ReadyStack release `v5.3.1-CE-ubuntu24.04-r5`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/moodle:v5.3.1-CE-ubuntu24.04-r5` (linux/amd64). Index digest `sha256:35157e47e8abbf1d871d9291c9f7f2135523646b24e888ae8bb869236d45049b` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:50e9fdab291746b38e9c76224da5ef0aabdcec92106d321592f26898d40302e4` [`TARGET_DIGEST.txt`].
- **Upstream:** Moodle v5.3.1 built from source at `v5.3.1` of https://github.com/moodle/moodle — upstream notes: https://github.com/moodle/moodle/releases/tag/v5.3.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `www-data`.
- **Build:** `source-rebuild-php`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v5.3.1-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version unchanged (v5.3.1); ReadyStack rebuild.
- Moodle v5.3.1 is unchanged from the release this supersedes (v5.3.1-CE-ubuntu24.04-r4); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-100290, UBUNTU-CVE-2026-115819, UBUNTU-CVE-2026-121758, UBUNTU-CVE-2026-124024, ...); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-139881, CVE-2026-141595, CVE-2026-141596, UBUNTU-CVE-2026-139881, ...); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (CVE-2025-5222, UBUNTU-CVE-2025-5222, USN-9584-1). Settings, ports and data volumes are those of v5.3.1-CE-ubuntu24.04-r4: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `www-data` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/moodle:v5.3.1-CE-ubuntu24.04-r5` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:50e9fdab291746b38e9c76224da5ef0aabdcec92106d321592f26898d40302e4`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /login/index.php` (200), `GET /login/forgot_password.php` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-09).

## Defects fixed

- 2 problems found before release and fixed before it shipped (2 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/moodle:v5.3.1-CE-ubuntu24.04-r5
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

