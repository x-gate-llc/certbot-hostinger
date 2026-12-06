ARG BUILD_FROM=ghcr.io/home-assistant/aarch64-base:latest
FROM ${BUILD_FROM}

ENV LANG=C.UTF-8 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_ROOT_USER_ACTION=ignore

# Pinned commit of BackBenchDevs/certbot-dns-hostinger (audited 2025-11-27)
ARG PLUGIN_SHA=b1273a5bdfcf72aaef46fe9b859f26975aaadc90

RUN apk add --no-cache \
      python3 \
      py3-pip \
      ca-certificates \
      openssl \
      tzdata \
    && apk add --no-cache --virtual .build-deps git \
    && python3 -m pip install --no-cache-dir --break-system-packages --upgrade pip \
    && python3 -m pip install --no-cache-dir --break-system-packages \
        "certbot>=4.2.0" \
        "git+https://github.com/BackBenchDevs/certbot-dns-hostinger@${PLUGIN_SHA}" \
    && apk del --no-cache .build-deps \
    && rm -rf /root/.cache /tmp/*

COPY rootfs/ /

RUN chmod a+x /etc/services.d/certbot/run
