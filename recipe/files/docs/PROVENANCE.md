# Provenance — Perl (`5.44.0-CE-ubuntu24.04-r9`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/Perl/perl5
- Revision built: `v5.44.0` (commit `e634cc838fb1785dfafb5d13b52807ea16b5c52c`)
- Source tree: `798436621305c697a963e9634f981a1392eb03308f55a9a7653150306e9182cc` over 6949 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797396556` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/perl:5.44.0-CE-ubuntu24.04-r9` — index digest `sha256:392db3b84ea409daeefc03078ac990e4678fa4ce661dd2385039ae1bbd67da6f` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:ae4cfd6db13d6eaaa64baf59069eb6ffd0ef611316f2b790d792e001021f72db` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/perl:5.44.0-CE-ubuntu24.04-r9`

## Pinned inputs, and why

- 22 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 1, dependency versions readystack sets 5, components from other repositories 3, pins in the kit's dockerfiles 5, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-perl-5.44.0-CE-ubuntu24.04-r9.trail.json`, published beside this archive and signed with the release key (`ReadyStack-perl-5.44.0-CE-ubuntu24.04-r9.trail.json.sigstore`), and readable at https://readystack.dev/products/perl/trail/5.44.0-CE-ubuntu24.04-r9.

