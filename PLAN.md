# certbot-hostinger — Plan

Side project. Not runtime-related. HAOS add-on that issues + renews Let's Encrypt certs via Hostinger DNS-01, writing `fullchain.pem` + `privkey.pem` into HAOS `/ssl/` for the HA core to consume.

## Goal

Replace HAOS self-signed cert with a valid LE cert on `ha.<customer-domain>` behind CGNAT. HA mobile app accepts the cert → app works.

## Scope

- Dockerfile: alpine + python + `certbot` + third-party plugin `certbot-dns-hostinger` (https://github.com/BackBenchDevs/certbot-dns-hostinger).
- `run.sh`: on boot run `certbot certonly` once, then renew loop every 24 h. Writes cert into `/ssl/`.
- HAOS add-on manifest (`config.yaml`) exposing options: `token`, `email`, `domains[]`.
- Multi-arch not required for first cut — target `aarch64` only (customer Pi runs 64-bit HAOS, dev host is M1).
- Published to `ghcr.io/<owner>/certbot-hostinger-aarch64:<version>`.
- Add-on repo metadata (`repository.yaml` at repo root) so HAOS Add-on Store can ingest the git URL.

Out of scope:
- WireGuard, runtime integration, k3s. Separate long-term topic.
- Multi-arch beyond `aarch64`.
- Nginx/reverse proxy — HA core serves TLS directly using `/ssl/*.pem`.

## Deliverable layout

```
certbot-hostinger/                         ← git repo root
├── repository.yaml                        ← add-on repo descriptor
├── README.md                              ← install instructions + options
├── LICENSE
├── .github/
│   └── workflows/
│       └── build.yml                      ← tag-triggered buildx → ghcr push
└── certbot-hostinger/                     ← the add-on itself
    ├── Dockerfile
    ├── config.yaml                        ← add-on manifest
    ├── run.sh                             ← entrypoint
    └── icon.png                           ← optional
```

## File contracts

### `repository.yaml` (repo root)
```yaml
name: <owner> HA Add-ons
url: https://github.com/<owner>/certbot-hostinger
maintainer: <owner> <email>
```

### `certbot-hostinger/config.yaml`
```yaml
name: Certbot Hostinger DNS-01
version: "0.1.0"
slug: certbot_hostinger
description: Let's Encrypt via Hostinger DNS-01 for HAOS
arch:
  - aarch64
image: ghcr.io/<owner>/certbot-hostinger-{arch}
startup: services
boot: auto
map:
  - ssl:rw
options:
  token: ""
  email: ""
  domains: []
  renew_interval_hours: 24
  staging: false
schema:
  token: password
  email: email
  domains:
    - str
  renew_interval_hours: int(1,168)
  staging: bool
```

### `certbot-hostinger/Dockerfile`
```dockerfile
ARG BUILD_FROM
FROM ${BUILD_FROM:-ghcr.io/home-assistant/aarch64-base:latest}

RUN apk add --no-cache python3 py3-pip certbot \
    && pip install --break-system-packages \
        git+https://github.com/BackBenchDevs/certbot-dns-hostinger

COPY run.sh /
RUN chmod +x /run.sh

CMD ["/run.sh"]
```

### `certbot-hostinger/run.sh`
Reads options from `/data/options.json` (HAOS supervisor convention). Writes Hostinger token to a `chmod 600` credentials ini. Loops: `certbot certonly --non-interactive --agree-tos --authenticator dns-hostinger --dns-hostinger-credentials <ini> -m <email> -d <domain>[ -d ...]` on first run, then `certbot renew` each cycle. On success, copy `/etc/letsencrypt/live/<primary>/fullchain.pem` + `privkey.pem` into `/ssl/`. `--staging` toggle respected.

### `.github/workflows/build.yml`
- Trigger: push tag `v*`.
- Steps: checkout → `docker/setup-qemu-action` → `docker/setup-buildx-action` → `docker/login-action` (ghcr, `${{ secrets.GITHUB_TOKEN }}`) → `docker/build-push-action` with `platforms: linux/arm64`, `tags: ghcr.io/<owner>/certbot-hostinger-aarch64:${{ github.ref_name }}` and `:latest`.
- Context: `certbot-hostinger/`.

## Build/test workflow

1. Build locally on M1:
   `docker buildx build --platform linux/arm64 -t ghcr.io/<owner>/certbot-hostinger-aarch64:dev --load certbot-hostinger/`
2. Smoke-run with `--staging`:
   ```
   mkdir -p ./ssl ./data
   cat > ./data/options.json <<EOF
   {"token":"<hostinger-token>","email":"you@example.com","domains":["ha.customer.tld"],"renew_interval_hours":24,"staging":true}
   EOF
   docker run --rm \
     -v $PWD/ssl:/ssl \
     -v $PWD/data:/data \
     ghcr.io/<owner>/certbot-hostinger-aarch64:dev
   ```
3. Verify `./ssl/fullchain.pem` + `./ssl/privkey.pem` present and parseable (`openssl x509 -in ssl/fullchain.pem -noout -subject -issuer`). Issuer must be `(STAGING) Let's Encrypt`.
4. Flip `staging: false`, re-run, confirm real LE issuer.
5. Tag `v0.1.0`, push, let CI publish to ghcr.
6. On HAOS: Settings → Add-ons → ⋮ → Repositories → paste repo URL. Install add-on, fill token/email/domain, start. Check logs: `certbot certonly` success + `/ssl/` populated.
7. Edit HA `configuration.yaml`:
   ```yaml
   http:
     ssl_certificate: /ssl/fullchain.pem
     ssl_key: /ssl/privkey.pem
   ```
   Restart HA core. App connects over HTTPS with valid cert.

## Secrets

- `<hostinger-token>` = Hostinger API token, account-wide (no scopes). Supplied via HAOS add-on options (supervisor-encrypted at rest). Never in repo.
- `GITHUB_TOKEN` in CI — auto-provided, has `packages: write` when workflow sets `permissions:`.

## Open decisions (defer to build phase)

- Base image: official `ghcr.io/home-assistant/aarch64-base` vs plain `python:3.12-alpine`. HA base integrates `s6-overlay`, cleaner logs; plain alpine is smaller. Pick during Dockerfile draft.
- Service loop: shell `while sleep` vs `cron`. HA base ships with `s6` — a service directory under `/etc/services.d/certbot/run` is the idiomatic way. Decide with base-image choice.
- Multi-arch extension (amd64/armv7) — park until requested.
- Audit `certbot-dns-hostinger` source once before pinning a commit SHA (the plugin is third-party).

## Done when

- `v0.1.0` published to ghcr.
- HAOS installs the add-on from the git repo, pulls the image, runs, writes valid LE cert to `/ssl/`.
- HA mobile app connects to `https://ha.<customer>.tld` without cert warning.
- README documents: install, options, staging toggle, troubleshooting.
