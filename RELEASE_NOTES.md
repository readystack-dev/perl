# Perl 5.44.0 — ReadyStack release `5.44.0-CE-ubuntu24.04-r11`

Generated 2026-12-18 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/perl:5.44.0-CE-ubuntu24.04-r11` (linux/amd64). Index digest `sha256:072486d94ed6ad4953e18baeb0b48813321fa4bf19545a371ce42c2d84081aa3` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:cc619175ace8ddd61814a0a1cc3e4be4ad97d6e6c4ffd07a22683d7cff2b3031` [`TARGET_DIGEST.txt`].
- **Upstream:** Perl 5.44.0 built from source at `v5.44.0` of https://github.com/Perl/perl5 — upstream notes: https://github.com/Perl/perl5/releases/tag/v5.44.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `perl`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `5.44.0-CE-ubuntu24.04-r10`.

## What changed in this release

- Upstream version unchanged (5.44.0); ReadyStack rebuild.
- Perl 5.44.0 is unchanged from the release this supersedes (5.44.0-CE-ubuntu24.04-r10); this release rebuilds it. Changes: perl-base moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (UBUNTU-CVE-2017-20230, UBUNTU-CVE-2025-40909, UBUNTU-CVE-2026-139841, UBUNTU-CVE-2026-139842, ...). Settings are those of 5.44.0-CE-ubuntu24.04-r10. The image keeps no data and uses no volumes: run this image in place of the old one with the same arguments.

## Security status at release (measured 2026-12-18)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `perl` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/perl:5.44.0-CE-ubuntu24.04-r11` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:cc619175ace8ddd61814a0a1cc3e4be4ad97d6e6c4ffd07a22683d7cff2b3031`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 11 of 11 use cases passed (11 authored) against a container of this image started with `perl -e sleep` after the image name instead of the image's default command (`perl -de0`) [`docs/validation/test-results.json`]. A container started the default way can answer differently.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-18).

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/perl:5.44.0-CE-ubuntu24.04-r11
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

