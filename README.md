# certbot-hostinger

Home Assistant OS add-on that issues and renews Let's Encrypt certificates for
domains hosted on Hostinger DNS, using the DNS-01 challenge via the
[`certbot-dns-hostinger`](https://github.com/BackBenchDevs/certbot-dns-hostinger)
plugin, and writes `fullchain.pem` + `privkey.pem` into `/ssl/` for the Home
Assistant core to serve TLS directly.

## Why

- Works behind CGNAT / without any public inbound port (DNS-01, no HTTP-01).
- Produces a trusted cert for `ha.<your-domain>` so the HA mobile app connects
  over HTTPS without warnings.
- No reverse proxy. Home Assistant serves TLS itself via `http:` config.

## Install

1. In HAOS: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**.
2. Paste the repository URL:
   `https://github.com/x-gate-llc/certbot-hostinger`
3. Install **Certbot Hostinger DNS-01** from the resulting list.
4. Open the add-on, switch to the **Configuration** tab, fill in options.
5. Start the add-on. Check the **Log** tab — on success you will see
   `Certificates copied to /ssl/`.

## Options

| Option                 | Type       | Required | Description                                                                 |
| ---------------------- | ---------- | -------- | --------------------------------------------------------------------------- |
| `token`                | password   | yes      | Hostinger API token (account-wide; create at hpanel.hostinger.com)          |
| `email`                | email      | yes      | Registration email for Let's Encrypt                                        |
| `domains`              | list(str)  | yes      | FQDNs to include. First entry is the primary; rest become SANs              |
| `renew_interval_hours` | int(1,168) | no       | How often `certbot renew` runs after the first issuance. Default `24`       |
| `staging`              | bool       | no       | Use Let's Encrypt staging CA (certs not trusted; for testing). Default `false` |

Example:

```yaml
token: "<your-hostinger-api-token>"
email: "you@example.com"
domains:
  - ha.example.com
renew_interval_hours: 24
staging: false
```

## Wire Home Assistant to the certificate

After the add-on has populated `/ssl/`, edit `configuration.yaml`:

```yaml
http:
  ssl_certificate: /ssl/fullchain.pem
  ssl_key: /ssl/privkey.pem
```

Restart Home Assistant. Reload the mobile app — it should connect via HTTPS
with a valid cert.

## Staging smoke test

Before putting load on the Let's Encrypt production rate limits, run once with
`staging: true` to prove the DNS-01 round-trip:

1. Set `staging: true` in the Configuration tab.
2. Start the add-on, watch the Log — issuance should complete.
3. `openssl x509 -in /ssl/fullchain.pem -noout -issuer` should report
   `(STAGING) Let's Encrypt`.
4. Stop the add-on, delete `/ssl/fullchain.pem` + `/ssl/privkey.pem` **and**
   wipe the add-on's persistent certbot state (Supervisor: Reset Data), flip
   `staging: false`, start again.

## Troubleshooting

- **"Option 'token' is empty"** — fill the token in the Configuration tab.
- **`certbot` fails with DNS error** — verify the token has not been revoked
  on Hostinger and that the domain's DNS is actually hosted at Hostinger
  (not just the registration). `dig NS <domain>` should return Hostinger
  nameservers.
- **Issued cert does not become active in HA** — `http:` block edits require a
  full Home Assistant core restart, not just a config reload.
- **Multi-label TLDs** (`co.uk`, `com.br`) — the upstream plugin currently
  splits the zone on the last two labels only. Single-label TLDs
  (`.com`, `.io`, `.tld`, …) work as expected.

## Security

The Hostinger API token is account-wide (no scope restriction) and can modify
every DNS zone on your Hostinger account. Treat it as a high-value secret:

- Only enter it through the add-on Configuration tab. The HAOS supervisor
  stores add-on options encrypted at rest.
- Do **not** commit it, paste it into issues, or expose it in logs.
- Rotate it at Hostinger if you suspect disclosure.

## Development

Build the image locally on an arm64 host (M-series Mac, Pi):

```sh
docker buildx build \
  --platform linux/arm64 \
  --build-arg BUILD_FROM=ghcr.io/home-assistant/aarch64-base:latest \
  -t ghcr.io/x-gate-llc/certbot-hostinger-aarch64:dev \
  --load \
  certbot-hostinger/
```

Verify the plugin is registered:

```sh
docker run --rm --platform linux/arm64 \
  --entrypoint certbot \
  ghcr.io/x-gate-llc/certbot-hostinger-aarch64:dev plugins
```

Real smoke testing must happen on a HAOS host — the service uses `bashio` to
read `/data/options.json`, which depends on the HAOS supervisor API.

## Versioning

Tags on this repository drive the add-on version. Publish a new release with:

```sh
git tag v0.1.1
git push --tags
```

(CI pipeline to push to `ghcr.io/x-gate-llc/certbot-hostinger-aarch64` will be
added after the first in-HAOS validation pass.)

## License

[GPL-3.0](./LICENSE)

## Credits

- [`certbot`](https://github.com/certbot/certbot)
- [`certbot-dns-hostinger`](https://github.com/BackBenchDevs/certbot-dns-hostinger)
  — third-party plugin, pinned to commit
  `b1273a5bdfcf72aaef46fe9b859f26975aaadc90` (audited 2025-11-27).
- [Home Assistant base images](https://github.com/home-assistant/docker-base).
