# Project setup prompt

Paste this as the first message in a fresh Claude Code session started inside `/Users/hschoor/Seafile/Codebase/AI-Workspace/certbot-hostinger/`.

---

You are picking up a side project: a Home Assistant OS add-on named **certbot-hostinger** that issues and renews Let's Encrypt certificates via Hostinger DNS-01 and writes them into HAOS `/ssl/` for the HA core to serve directly.

**Full plan is in `PLAN.md` at the repo root — read it before taking any action.** It contains scope, deliverable layout, file contracts, build/test workflow, and open decisions.

**Context you need:**

- Repo: GitHub `<owner>/certbot-hostinger`, empty except for the plan file and this prompt. Create all other files.
- Target: HAOS 64-bit on Raspberry Pi 4/5 (arm64/aarch64). Dev host is Apple Silicon M1 (also arm64 — native build, no qemu needed).
- Image registry: `ghcr.io/<owner>/certbot-hostinger-aarch64:<version>`.
- Third-party certbot plugin used: https://github.com/BackBenchDevs/certbot-dns-hostinger — audit the TXT create/delete code once before pinning a commit SHA; the plugin is third-party and small.
- Hostinger API token is account-wide, no scopes — treat as a high-value secret, never commit it, pass via HAOS add-on options only.
- No WireGuard, no k3s, no runtime integration. This is a standalone add-on on the Pi. Long-term plan (WG module in runtime) is unrelated and out of scope for this repo.

**First turn, do only this:**

1. Read `PLAN.md` fully.
2. Confirm back: the final layout you will create, the base image you pick (HA `aarch64-base` vs plain `python:3.12-alpine`) with one-line reason, and the service-loop style (s6 service dir vs shell loop) consistent with the base image.
3. Ask one targeted question if anything in the plan is ambiguous. Otherwise say "ready to build" and wait.

**Do not** scaffold files, run `git init`, create workflows, or push to ghcr until the user explicitly says "build it" (or names the file to create). Plan first, act on explicit go-ahead.

**Working style:**
- Terse responses, fragments OK, no filler.
- Every file create/edit named and justified in one line before you call the tool.
- Live-probe any claim about external state (image pulls, GitHub API, registry): a curl/command in the same turn as the claim.
- No extra features, no "while I'm in there" additions — scope is exactly what `PLAN.md` says.
- On completion of a build phase: README update in the same commit as the code change.
