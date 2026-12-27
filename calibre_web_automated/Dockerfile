# Calibre-Web Automated as a Home Assistant app
#
# The upstream image declares VOLUME /config, /calibre-library and
# /cwa-book-ingest. Under the HA Supervisor those would become anonymous
# Docker volumes that are thrown away whenever the app container is
# recreated (restart with changed options, update), taking the library with
# them. A Dockerfile cannot remove a VOLUME, so stage 2 flattens the image
# into a fresh one without them; the app keeps its data in /config
# (app_config) and /share or /media instead.
ARG CWA_VERSION=v4.0.8

FROM crocodilestick/calibre-web-automated:${CWA_VERSION} AS cwa

# Set by the Home Assistant builder (amd64 / aarch64)
ARG BUILD_ARCH=amd64
# Calibre (calibredb, ebook-convert) newer than the 9.1 that CWA v4.0.8 ships
ARG CALIBRE_VERSION=9.21.0

# nginx: ingress proxy (X-Ingress-Path -> X-Script-Name)
# apt-get upgrade: the upstream image is only as current as its release, so
# this applies the Ubuntu security fixes published since (ImageMagick and
# Ghostscript, which open every uploaded book and cover, among them) each
# time the app is built.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && apt-get install -y --no-install-recommends nginx patch \
    && rm -rf /var/lib/apt/lists/* /etc/nginx/sites-enabled/*

# Calibre from its GitHub release (the same build as calibre-ebook.com),
# replacing the one in the upstream image
RUN case "${BUILD_ARCH}" in \
        amd64) calibre_arch=x86_64 ;; \
        aarch64) calibre_arch=arm64 ;; \
        *) echo "unsupported arch ${BUILD_ARCH}" >&2; exit 1 ;; \
    esac \
    && curl -fsSL -o /tmp/calibre.txz \
       "https://github.com/kovidgoyal/calibre/releases/download/v${CALIBRE_VERSION}/calibre-${CALIBRE_VERSION}-${calibre_arch}.txz" \
    && rm -rf /app/calibre && mkdir -p /app/calibre \
    && tar -xJf /tmp/calibre.txz -C /app/calibre \
    && rm /tmp/calibre.txz \
    && printf "%s\n" "${CALIBRE_VERSION}" > /CALIBRE_RELEASE

# Upload fixes from CWA's main branch, not yet in a release:
# - an upload from Safari (iPhone, iPad, Mac) ends on the task list instead
#   of a page of raw JSON (upstream 8373ba2)
# - file names that are not ASCII or very long no longer fail or get lost
#   in ingest (upstream 68a7d48, 4a722d7)
COPY patches/ /tmp/patches/
RUN patch -p1 -d /app/calibre-web-automated < /tmp/patches/upload-fixes.patch \
    && python3 -m py_compile /app/calibre-web-automated/cps/editbooks.py \
    && rm -rf /tmp/patches

# Calibre ships in /app/calibre, but upstream runs its post-install (command
# links in /usr/bin and such) at every container start, which takes minutes
# on a Home Assistant machine. Do it once here; CWA's calibre-binaries-setup
# then finds calibredb and skips it.
RUN /app/calibre/calibre_postinstall \
    && calibredb --version

COPY rootfs/ /
RUN chmod +x /etc/s6-overlay/s6-rc.d/init-ha-addon/run \
             /etc/s6-overlay/s6-rc.d/svc-ha-ingress/run \
             /etc/s6-overlay/s6-rc.d/init-ha-library-perms/run \
             /etc/s6-overlay/s6-rc.d/svc-ha-ingress-login/run \
             /usr/local/bin/ha-ingress-login

FROM scratch
COPY --from=cwa / /

# Config of the upstream image (lost by flattening)
ENV PATH="/lsiopy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
    HOME="/root" \
    LANGUAGE="en_US.UTF-8" \
    LANG="en_US.UTF-8" \
    TERM="xterm" \
    S6_CMD_WAIT_FOR_SERVICES_MAXTIME="0" \
    S6_VERBOSITY="1" \
    S6_STAGE2_HOOK="/docker-mods" \
    VIRTUAL_ENV="/lsiopy" \
    CALIBRE_CONFIG_DIR="/config/.config/calibre"

# Stop the app (visible in HA) when an init step such as the option check
# fails, instead of running on half-initialised
ENV S6_BEHAVIOUR_IF_STAGE2_FAILS="2"

WORKDIR /config
EXPOSE 8084 8099
ENTRYPOINT ["/init"]
