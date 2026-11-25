# Perl: ReadyStack build kit

The offline build kit for the Docker image `readystack/perl:5.44.0-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [5.44.0-CE-ubuntu24.04-r5](https://github.com/readystack-dev/perl/releases/tag/5.44.0-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/perl:5.44.0-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/perl/tags), manifest digest `sha256:9ed666b7541b622a0fc4c00ae1854f9749536d1e068303ecae89e49224ca2d32`
- Product page: https://readystack.dev/products/perl
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=perl

Perl is distributed under its upstream licence (Artistic-1.0-Perl OR GPL-1.0-or-later); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [5.44.0-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/perl/releases/tag/5.44.0-CE-ubuntu24.04-r5): `ReadyStack-perl-5.44.0-CE-ubuntu24.04-r5.tar.gz` (271.1 MB), SHA-256 `9bff9211d0f8d9458ffa630bb6fd9d1e6460f55e23b5d6d6dfcc13543afbc138`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-perl-5.44.0-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-perl-5.44.0-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-perl-5.44.0-CE-ubuntu24.04-r5.tar.gz
cd 5.44.0-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-perl-5.44.0-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/perl/recipe. The complete kit is the release download. Each release is a tag here.
