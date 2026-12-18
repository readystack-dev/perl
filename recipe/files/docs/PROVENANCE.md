# Provenance — Perl (`5.44.0-CE-ubuntu24.04-r11`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/Perl/perl5
- Revision built: `v5.44.0` (commit `e634cc838fb1785dfafb5d13b52807ea16b5c52c`)
- Source tree: `798436621305c697a963e9634f981a1392eb03308f55a9a7653150306e9182cc` over 6949 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797607307` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/perl:5.44.0-CE-ubuntu24.04-r11` — index digest `sha256:072486d94ed6ad4953e18baeb0b48813321fa4bf19545a371ce42c2d84081aa3` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:cc619175ace8ddd61814a0a1cc3e4be4ad97d6e6c4ffd07a22683d7cff2b3031` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/perl:5.44.0-CE-ubuntu24.04-r11`

## Pinned inputs, and why

- 25 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 1, dependency versions readystack sets 8, components from other repositories 3, pins in the kit's dockerfiles 5, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-perl-5.44.0-CE-ubuntu24.04-r11.trail.json`, published beside this archive and signed with the release key (`ReadyStack-perl-5.44.0-CE-ubuntu24.04-r11.trail.json.sigstore`), and readable at https://readystack.dev/products/perl/trail/5.44.0-CE-ubuntu24.04-r11.

