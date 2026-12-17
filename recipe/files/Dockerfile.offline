# GENERATED L-009 hermetic C build (--network=none, SBOM+SLSA-attestation-producing).
# Pinned bases; vendored source (in-tree deps) + extra build debs + runtime debs from Dockerfile.vendor.
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb AS cbuild
# dpkg-install the vendored EXTRA build debs (pkg-config/libssl-dev/...) — gcc/make are in the builder.
RUN --mount=type=bind,source=vendored/build-debs,target=/tmp/bdebs \
    set --; for f in /tmp/bdebs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; }
WORKDIR /src
COPY vendored/perl-src/ .
ARG SOURCE_DATE_EPOCH=1797530510
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}
RUN printf "cf_time='%s'\n" "$(LC_ALL=C date -u -d @$SOURCE_DATE_EPOCH)" > config.over && sh Configure -des -Dprefix=/opt/perl -Dvendorprefix=/opt/perl -Duseshrplib -Dman1dir=none -Dman3dir=none -Dcf_by=readystack -Dcf_email=root@localhost -Dperladmin=root@localhost -Dmyhostname=localhost -Dmydomain=.localdomain -Dmyuname=linux -Dosvers=generic
RUN make -j"$(nproc)"
RUN make test_prep && cd t && LD_LIBRARY_PATH=/src PERL_SKIP_TTY_TEST=1 TEST_JOBS="$(nproc)" ./perl harness base/*.t comp/*.t op/*.t re/*.t uni/*.t
RUN make install
RUN export PATH=/opt/perl/bin:$PATH PERL_MM_USE_DEFAULT=1 && mkdir -p /tmp/cpan && cd /tmp/cpan && for t in Net-SSLeay-1.96 IO-Socket-SSL-2.099; do tar xzf /src/readystack-cpan/$t.tar.gz && (cd $t && perl Makefile.PL INSTALLMAN1DIR=none INSTALLMAN3DIR=none && make && make install NO_PERLLOCAL=1) || exit 1; done
RUN tar xzf /src/readystack-cpan/App-cpanminus-1.7049.tar.gz -C /tmp/cpan && /opt/perl/bin/perl -pe 's{^#!perl$}{#!/opt/perl/bin/perl} if $. == 1; s{http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)}{https://$1}g; s{try_lwp=>1}{try_lwp=>0}g' /tmp/cpan/App-cpanminus-1.7049/bin/cpanm > /opt/perl/bin/cpanm && chmod 0755 /opt/perl/bin/cpanm && ! grep -Eq 'http://(www\.cpan\.org|backpan\.perl\.org|cpan\.metacpan\.org|fastapi\.metacpan\.org|cpanmetadb\.plackperl\.org)' /opt/perl/bin/cpanm && /opt/perl/bin/cpanm --version
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb
ENV DEBIAN_FRONTEND=noninteractive PATH=/home/perl/perl5/bin:/opt/perl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin PERL5LIB=/home/perl/perl5/lib/perl5 PERL_CPANM_OPT=--local-lib=/home/perl/perl5 LANG=C.UTF-8
RUN --mount=type=bind,source=vendored/debs,target=/tmp/debs \
    set --; for f in /tmp/debs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; } && \
    rm -rf /var/lib/apt/lists/* \
           /var/log/dpkg.log /var/log/alternatives.log /var/log/apt /var/cache/ldconfig/aux-cache /var/cache/fontconfig
ARG SOURCE_DATE_EPOCH=1797530510
RUN groupadd -r perl && useradd -r -g perl -d /home/perl -m perl && \
    mkdir -p /home/perl/perl5 && chown -R perl:perl /home/perl/perl5 && \
    : "${SOURCE_DATE_EPOCH:?SOURCE_DATE_EPOCH must be set for a reproducible build}" && \
    sed -ri "s/^([^:]*:[^:]*):[0-9]*:/\1:$((SOURCE_DATE_EPOCH/86400)):/" /etc/shadow && \
    rm -f /etc/passwd- /etc/shadow- /etc/group- /etc/gshadow-
COPY --from=cbuild /opt/perl /opt/perl
LABEL org.opencontainers.image.licenses="Artistic-1.0-Perl OR GPL-1.0-or-later"
LABEL org.opencontainers.image.title="Perl"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/perl"
LABEL org.opencontainers.image.description="Perl 5.44.0 language runtime, built from source, non-root"
LABEL org.opencontainers.image.version="5.44.0-CE-ubuntu24.04-r10"
LABEL org.opencontainers.image.revision="e634cc838fb1785dfafb5d13b52807ea16b5c52c"
LABEL readystack.upstream.source="https://github.com/Perl/perl5"
LABEL org.opencontainers.image.url="https://readystack.dev/products/perl"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/perl#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
# product_kind runtime: no HEALTHCHECK (a FROM base would pass it to every child image)
WORKDIR /home/perl
USER perl
ENTRYPOINT []
CMD ["perl", "-de0"]
