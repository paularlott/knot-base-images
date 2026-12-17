ARG PHP_VERSION=unset
ARG APT_CACHE=

# The image the knot runtime layer goes on: upstream FrankenPHP for
# knot-frankenphp-runtime (target `frankenphp`), paularlott/frankenscriptling
# for knot-frankenscriptling-runtime (target `frankenscriptling`). Both track
# the newest release for the PHP line (php<x.y> tags).
ARG BASE_IMAGE=dunglas/frankenphp:php${PHP_VERSION}

# =============================================================================
# Build FrankenPHP with custom Caddy modules (target `frankenphp` only;
# frankenscriptling ships its own binary)
# =============================================================================
FROM dunglas/frankenphp:builder-php${PHP_VERSION} AS builder

COPY --from=caddy:builder /usr/bin/xcaddy /usr/bin/xcaddy

# Exactly this Go (the builder image ships it); fails rather than switching
# toolchains if a module needs newer
ARG GO_BUILD_VERSION=unset
ENV GOTOOLCHAIN=go${GO_BUILD_VERSION}

# Build the FrankenPHP release the builder image carries (it reports
# "FrankenPHP v1.13.3 PHP ..."), so the binary matches the runtime base.
RUN FRANKENPHP_VERSION=$(frankenphp version | awk '{print $2}') \
    && CGO_ENABLED=1 \
    XCADDY_GO_BUILD_FLAGS="-ldflags '-w -s' -tags nobadger,nomysql,nopgx" \
    CGO_CFLAGS="-D_GNU_SOURCE $(php-config --includes)" \
    CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" \
    xcaddy build \
        --output /usr/local/bin/frankenphp \
        --with github.com/dunglas/frankenphp/caddy@${FRANKENPHP_VERSION} \
        --with github.com/dunglas/mercure/caddy@latest \
        --with github.com/dunglas/vulcain/caddy@latest \
        --with github.com/dunglas/caddy-cbrotli@latest \
        --with github.com/caddy-dns/cloudflare@latest \
        --with github.com/caddyserver/transform-encoder@latest

# =============================================================================
# Runtime — FrankenPHP with the knot toolchain but no dev tools.
# knot-frankenphp (the dev image) builds on this; appliances like knot-adminer
# use it directly.
# =============================================================================
FROM ${BASE_IMAGE} AS runtime

ARG APT_CACHE
ARG APT_RUNTIME_PACKAGES
# 0 leaves the spx profiler out (the frankenscriptling images)
ARG INCLUDE_SPX=1

ENV DEBIAN_FRONTEND=noninteractive \
  LANG=en_US.UTF-8 \
  LANGUAGE=en_US:en \
  LC_ALL=en_US.UTF-8 \
  TZ=Etc/UTC \
  TERM=xterm-256color \
  KNOT_SSH_PORT=2222 \
  KNOT_SYSLOG_PORT=1514 \
  # Blank the base image's XDG_CONFIG_HOME=/config / XDG_DATA_HOME=/data so
  # user tools (also under docker exec) use the user's own dirs; FrankenPHP is
  # started with explicit XDG paths
  XDG_CONFIG_HOME= \
  XDG_DATA_HOME=

RUN --mount=type=cache,sharing=private,target=/var/cache/apt \
    --mount=type=cache,sharing=private,target=/var/lib/apt/lists \
  if [ -n "$APT_CACHE" ]; then echo "Acquire::HTTP::Proxy \"$APT_CACHE\";" > /etc/apt/apt.conf.d/00proxy; fi \
  && apt-get update -y \
  && apt-get dist-upgrade -y \
  # Runtime essentials (shared list, see APT_RUNTIME_PACKAGES in the bake
  # file): what the knot entrypoint needs (curl+funzip for the agent download,
  # uuidgen, gosu, setcap, crontab, rsyslogd, logger), sudo — plus the
  # database CLI clients for appliance use. No editors, shells, ssh or build
  # tooling.
  && apt-get install -y \
    ${APT_RUNTIME_PACKAGES} \
    mariadb-client postgresql-client \
  \
  # gosu - https://github.com/tianon/gosu/releases (latest)
  && DPKG_ARCH=$(dpkg --print-architecture); \
    curl -Lo /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/latest/download/gosu-${DPKG_ARCH}"; \
    chmod +x /usr/local/bin/gosu \
  \
  # PHP extensions — mirror the module set from the knot-php image.
  # Base image already provides curl, iconv, pdo, xml/dom, sodium, sqlite and
  # zlib (and, before PHP 8.6, mbstring and pear/pecl). On the
  # frankenscriptling base, which has no compiler, install-php-extensions
  # brings in the toolchain and removes it again. xdebug ships disabled: its
  # zz-xdebug.ini.disabled is enabled by phpenxdebug. spx is left out when
  # INCLUDE_SPX=0 (the frankenscriptling images) and on PHP 8.6, which no spx
  # release or branch supports yet.
  # The PHP 8.6 base has no pear/pecl, so install-php-extensions would have
  # to bootstrap PEAR from pear.php.net for any PECL module; on 8.6 the PECL
  # modules are built from pinned commits below instead (phpredis cloned with
  # its liblzf submodule, which a GitHub tarball lacks). phpredis and xdebug
  # support PHP 8.6 only on their development branches; mailparse is its
  # 3.2.2 release (v3.2.2 tag). Move 8.6 back to install-php-extensions once
  # phpredis and xdebug have 8.6 releases and PECL installs work there.
  && PECL_EXTENSIONS="redis xdebug mailparse" \
  && SPX_EXTENSION="spx" \
  && if [ "$INCLUDE_SPX" = "0" ]; then SPX_EXTENSION=""; fi \
  && if php -r 'exit(PHP_VERSION_ID >= 80600 ? 0 : 1);'; then PECL_EXTENSIONS=""; SPX_EXTENSION=""; fi \
  && install-php-extensions \
    bcmath exif gd gettext mbstring mysqli opcache \
    pdo_mysql pdo_pgsql pgsql sockets zip $PECL_EXTENSIONS $SPX_EXTENSION \
  && if [ -z "$PECL_EXTENSIONS" ]; then \
       PHPREDIS_COMMIT=a6ce1e60b3e81ce3b25174aa5aaefd5590dc64fd; \
       XDEBUG_COMMIT=5e19866c1766e38c527f9f94faa170370dc4209f; \
       MAILPARSE_COMMIT=949997fdac5659efb2a9dc9a9c83f44fb5ca4696; \
       TOOLCHAIN=""; command -v cc >/dev/null || TOOLCHAIN="$PHPIZE_DEPS"; \
       command -v git >/dev/null || TOOLCHAIN="$TOOLCHAIN git"; \
       apt-get update -y \
       && if [ -n "$TOOLCHAIN" ]; then apt-get install -y $TOOLCHAIN; fi \
       && for ext in "phpredis/phpredis $PHPREDIS_COMMIT" "xdebug/xdebug $XDEBUG_COMMIT" "php/pecl-mail-mailparse $MAILPARSE_COMMIT"; do \
            set -- $ext; \
            git init -q /tmp/ext \
            && git -C /tmp/ext fetch -q --depth 1 "https://github.com/$1" "$2" \
            && git -C /tmp/ext checkout -q FETCH_HEAD \
            && git -C /tmp/ext submodule -q update --init --depth 1 \
            && (cd /tmp/ext && phpize && ./configure && make -j"$(nproc)" && make install) \
            && rm -rf /tmp/ext \
            || exit 1; \
          done \
       && docker-php-ext-enable redis mailparse \
       && if [ -n "$TOOLCHAIN" ]; then apt-get purge -y --auto-remove $TOOLCHAIN; fi; \
     fi \
  && rm -f "$PHP_INI_DIR/conf.d/docker-php-ext-xdebug.ini" \
  \
  # Locale
  && echo "LC_ALL=en_US.UTF-8" >> /etc/environment \
  && echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen \
  && echo "LANG=en_US.UTF-8" > /etc/locale.conf \
  && dpkg-reconfigure --frontend=noninteractive locales \
  \
  # Keep the PHP build variables under sudo, so `sudo install-php-extensions`
  # / `sudo docker-php-ext-*` find the ini directory and toolchain list
  && echo 'Defaults env_keep += "PHP_INI_DIR PHPIZE_DEPS"' > /etc/sudoers.d/php-build-env \
  && chmod 0440 /etc/sudoers.d/php-build-env \
  \
  # rsyslog for container
  && sed -i 's/^\(module(load="imklog".*\)$/#\1/' /etc/rsyslog.conf \
  && sed -i 's/^\(auth,.*\)$/#\1/' /etc/rsyslog.conf \
  && sed -i 's/^\(\*\.\*;.*\)$/#\1/' /etc/rsyslog.conf \
  && sed -i 's/^\$RepeatedMsgReduction on$/\$RepeatedMsgReduction off/' /etc/rsyslog.conf \
  && touch /etc/rsyslog.d/50-default.conf \
  && sed -i 's/^\(auth,.*\)$/#\1/' /etc/rsyslog.d/50-default.conf \
  && sed -i 's/^\(\*\.\*;.*\)$/#\1/' /etc/rsyslog.d/50-default.conf \
  \
  && if [ -n "$APT_CACHE" ]; then rm -f /etc/apt/apt.conf.d/00proxy; fi

# Knot entrypoint and startup scripts
COPY files/bin/* /usr/local/bin/
COPY files/knot-startup.d/ /etc/knot-startup.d/
COPY files/caddy/Caddyfile /etc/frankenphp/Caddyfile
COPY files/misc/container-crons /etc/cron.d/container-crons

# PHP configuration: xdebug disabled by default
COPY files/php-mods/xdebug.ini /usr/local/etc/php/conf.d/zz-xdebug.ini.disabled

# CVE-2026-115560: disable session upload progress tracking. In conf.d as
# zz-security.ini so it loads after every other ini file and an image's own
# php.ini or a mounted custom.ini cannot turn it back on. Covers the official
# image layout ($PHP_INI_DIR) and Debian/Ubuntu PHP packages (/etc/php).
RUN set -e; written=0; \
    for d in "${PHP_INI_DIR:-/usr/local/etc/php}/conf.d" /etc/php/*/*/conf.d; do \
      [ -d "$d" ] || continue; \
      printf '%s\n' '; CVE-2026-115560' 'session.upload_progress.enabled = 0' > "$d/zz-security.ini"; \
      written=$((written + 1)); \
    done; \
    [ "$written" -gt 0 ]

VOLUME /home

ENTRYPOINT ["/usr/local/bin/knot-entrypoint"]

# =============================================================================
# knot-frankenscriptling-runtime: the base image already carries the
# Scriptling-enabled FrankenPHP binary (and its matching libphp).
# =============================================================================
FROM runtime AS frankenscriptling

# =============================================================================
# knot-frankenphp-runtime: replace the FrankenPHP binary with our custom build
# (includes transform-encoder etc.)
# =============================================================================
FROM runtime AS frankenphp

COPY --from=builder /usr/local/bin/frankenphp /usr/local/bin/frankenphp
