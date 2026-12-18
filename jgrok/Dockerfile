ARG BUILD_FROM=ghcr.io/home-assistant/base:3.22
FROM ${BUILD_FROM}

ARG BUILD_ARCH
ARG TARGETARCH
ARG BUILD_VERSION
ARG JGROK_VERSION=2026.12.5

SHELL ["/bin/ash", "-o", "pipefail", "-c"]

RUN apk add --no-cache ca-certificates curl \
    && addgroup --system --gid 65532 jgrok \
    && adduser --system --disabled-password --no-create-home \
        --uid 65532 --ingroup jgrok jgrok \
    && release_arch="${BUILD_ARCH:-${TARGETARCH:-}}" \
    && case "${release_arch}" in \
        amd64) \
          artifact_arch="amd64"; \
          artifact_sha256="2c48cc3d2fbfa8aef2c17978c1becf43754fef122deb7b87c0f5814aa0d78f92" \
          ;; \
        aarch64|arm64) \
          artifact_arch="arm64"; \
          artifact_sha256="93bbdb0de3decf9a3f29397ad57869788c58ac89738fd7ab7ab1bd49fd93d4d5" \
          ;; \
        *) \
          echo "Unsupported build architecture: ${release_arch}" >&2; \
          exit 1 \
          ;; \
      esac \
    && artifact="jgrok-agent-${JGROK_VERSION}-linux-${artifact_arch}.tar.gz" \
    && artifact_url="https://fmultmlsevqgtnqzaylg.supabase.co/storage/v1/object/public/jgrok-agent-releases/releases/linux/${JGROK_VERSION}/${artifact}" \
    && curl --fail --show-error --silent --location \
        --proto '=https' --tlsv1.2 \
        --output "/tmp/${artifact}" "${artifact_url}" \
    && echo "${artifact_sha256}  /tmp/${artifact}" | sha256sum -c - \
    && tar --extract --gzip --file "/tmp/${artifact}" \
        --directory /tmp ./jgrok-agent \
    && install -o root -g root -m 0755 /tmp/jgrok-agent /usr/bin/jgrok-agent \
    && rm "/tmp/${artifact}" /tmp/jgrok-agent

COPY run.sh /usr/bin/run-jgrok
RUN chmod 0755 /usr/bin/run-jgrok

LABEL \
    io.hass.name="JGROK Agent" \
    io.hass.description="Outbound-only JGROK agent for Home Assistant" \
    io.hass.type="app" \
    io.hass.version="${BUILD_VERSION}" \
    io.hass.arch="${BUILD_ARCH}" \
    org.opencontainers.image.source="https://github.com/liptonj/hassio-addons" \
    org.opencontainers.image.licenses="MIT"

CMD ["/usr/bin/run-jgrok"]
