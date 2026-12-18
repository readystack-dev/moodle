# Moodle v5.3.1 — ReadyStack release `v5.3.1-CE-ubuntu24.04-r9`

Generated 2026-12-18 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/moodle:v5.3.1-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:dde22e83a2ab8bc317c9e92ce4a52343ba4200cc717509c2265b055140edad58` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:47347a09be2e94c6ffba59bab6a9527cbd881f75c1d1b57f8777e1856b58f500` [`TARGET_DIGEST.txt`].
- **Upstream:** Moodle v5.3.1 built from source at `v5.3.1` of https://github.com/moodle/moodle — upstream notes: https://github.com/moodle/moodle/releases/tag/v5.3.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `www-data`.
- **Build:** `source-rebuild-php`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v5.3.1-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (v5.3.1); ReadyStack rebuild.
- Moodle v5.3.1 is unchanged from the release this supersedes (v5.3.1-CE-ubuntu24.04-r8); this release rebuilds it. Changes: curl moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (UBUNTU-CVE-2026-8926); libcurl4t64 moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (UBUNTU-CVE-2026-8926); libperl5.38t64 moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1); perl moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1); perl-base moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1); perl-modules-5.38 moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1). Settings, ports and data volumes are those of v5.3.1-CE-ubuntu24.04-r8: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-18)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `www-data` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/moodle:v5.3.1-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:47347a09be2e94c6ffba59bab6a9527cbd881f75c1d1b57f8777e1856b58f500`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /login/index.php` (200), `GET /login/forgot_password.php` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-18).

## Defects fixed

- 2 problems found before release and fixed before it shipped (2 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/moodle:v5.3.1-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

