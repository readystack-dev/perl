[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fperl-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/perl) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/perl)](https://hub.docker.com/r/readystack/perl) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-A%20%2894%25%29-2ea44f)](https://readystack.dev/products/perl) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# Perl: ReadyStack build kit

The offline build kit for the Docker image `readystack/perl:5.44.0-CE-ubuntu24.04-r10`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [5.44.0-CE-ubuntu24.04-r10](https://github.com/readystack-dev/perl/releases/tag/5.44.0-CE-ubuntu24.04-r10)
- Image: [`docker.io/readystack/perl:5.44.0-CE-ubuntu24.04-r10`](https://hub.docker.com/r/readystack/perl/tags), manifest digest `sha256:46c0481fd6ca923db1de75d1a5818331e9c1116bc1f883980e87df4b87467fef`
- Product page: https://readystack.dev/products/perl
- Source and build recipe: https://readystack.dev/products/perl/recipe
- Build trail: https://readystack.dev/products/perl/trail/5.44.0-CE-ubuntu24.04-r10
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=perl

## The image

A language runtime image: use it as the FROM base of your own image, or run a script with `docker run --rm`. It runs no service.

## Who uses Perl and why

System administrators, web developers and anyone who writes scripts that process text, files and data.

Perl is a general-purpose programming language, first built for text manipulation and now used for system administration, web development, network programming and more, with a large collection of third-party modules on CPAN.

A typical use: An administrator needs to pull errors out of large server logs every night and mail a summary. A short Perl script reads the logs, matches the lines with regular expressions, counts them per service and writes the report, using modules from CPAN for anything it does not do itself.

From the upstream project's own description: https://www.perl.org/about.html, https://github.com/Perl/perl5.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-12-17 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 85 packages with copyleft licences (GPL, LGPL, MPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`perl`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-17; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/perl.

Perl is distributed under its upstream licence (Artistic-1.0-Perl OR GPL-1.0-or-later); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [5.44.0-CE-ubuntu24.04-r10 release](https://github.com/readystack-dev/perl/releases/tag/5.44.0-CE-ubuntu24.04-r10): `ReadyStack-perl-5.44.0-CE-ubuntu24.04-r10.tar.gz` (269.9 MB), SHA-256 `a52008a6d7755951b72962cb7b1148e7cbbe9baf1eeeda6820977433237fb2ac`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-perl-5.44.0-CE-ubuntu24.04-r10.rebuild.json.sigstore ReadyStack-perl-5.44.0-CE-ubuntu24.04-r10.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-perl-5.44.0-CE-ubuntu24.04-r10.tar.gz
cd 5.44.0-CE-ubuntu24.04-r10
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-perl-5.44.0-CE-ubuntu24.04-r10.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/perl/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
