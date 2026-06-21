# oxicloud-unraid

<p align="center">
  <img src="icons/oxicloud.png" alt="OxiCloud" width="200" />
</p>

[![Lint](https://github.com/paulmeier/oxicloud-unraid/actions/workflows/lint.yml/badge.svg)](https://github.com/paulmeier/oxicloud-unraid/actions/workflows/lint.yml)
[![Release Please](https://github.com/paulmeier/oxicloud-unraid/actions/workflows/release-please.yml/badge.svg)](https://github.com/paulmeier/oxicloud-unraid/actions/workflows/release-please.yml)
[![Release](https://img.shields.io/github/v/release/paulmeier/oxicloud-unraid)](https://github.com/paulmeier/oxicloud-unraid/releases)

Unraid Community Applications template for [OxiCloud](https://github.com/AtalayaLabs/OxiCloud) — an ultra-fast, lightweight self-hosted cloud built in Rust (files, sharing, previews, search, photos, plus calendars and contacts over WebDAV/CalDAV/CardDAV, with OIDC SSO and quotas).

## Template

- **Container image**: `diocrafts/oxicloud:latest` (multi-arch: amd64, arm64)
- **Project**: https://github.com/AtalayaLabs/OxiCloud
- **Container registry**: https://hub.docker.com/r/diocrafts/oxicloud

## Requirements

> [!IMPORTANT]
> **OxiCloud needs an external PostgreSQL database.** It has no embedded database engine, so you must run a PostgreSQL container *before* starting OxiCloud and point the template's **Database Connection String** at it. See [Set up PostgreSQL](#1-set-up-postgresql) below.

## Installation

### 1. Set up PostgreSQL

1. In Unraid, open the **Apps** tab and install a **PostgreSQL** container (the official `postgres` image works well; `postgres:18-alpine` matches what OxiCloud is tested against).
2. Configure it with a database and a role. The simplest setup:
   - `POSTGRES_USER=oxicloud`
   - `POSTGRES_PASSWORD=<choose-a-password>`
   - `POSTGRES_DB=oxicloud`
3. Note the address PostgreSQL is reachable on. If you map its port to the host (e.g. `5432`), use your **Unraid host IP** (e.g. `192.168.1.10`). If you put both containers on the same user-defined Docker network, you can use the **PostgreSQL container name** as the host instead.

No manual schema import is needed — OxiCloud applies all migrations automatically on first start.

### 2. Install OxiCloud

#### Via Community Applications (recommended)

Search for **OxiCloud** in the Unraid **Apps** tab.

To add this repository as a template source manually:

1. In Unraid, open the **Apps** tab and go to **Settings**.
2. Under **Template Repositories**, add:
   ```
   https://github.com/paulmeier/oxicloud-unraid
   ```
3. Click **Check for Updates**, then search for **OxiCloud**.

#### Manual installation

1. In Unraid, go to **Docker** → **Add Container**.
2. Click **Load template from URL** and paste:
   ```
   https://raw.githubusercontent.com/paulmeier/oxicloud-unraid/main/templates/oxicloud.xml
   ```
3. Click **Load**.

### 3. Configure and start

Fill in the two required fields, then **Apply**:

| Field | What to enter |
| ----- | ------------- |
| **Database Connection String** | `postgres://oxicloud:<password>@<HOST-IP>:5432/oxicloud` using the credentials and address from step 1. |
| **Storage** | Where files live. Default `/mnt/user/appdata/oxicloud`. For a large library, point it at an array share such as `/mnt/user/oxicloud`. |

## First-run authentication

There is **no default username or password**. After the container starts, open the WebUI (`http://<UNRAID-IP>:8086`) and create the first **admin account** on the sign-up screen.

Once your accounts exist, you can set **Disable Open Registration** to `true` (Advanced View) to lock down public sign-ups — recommended for any internet-exposed instance.

## Configuration

All settings are passed as `OXICLOUD_*` environment variables. The template exposes the common ones; the rest can be added with **Add another Path, Port, Variable, Label or Device** in the Docker editor. A few worth knowing:

| Variable | Purpose |
| -------- | ------- |
| `OXICLOUD_DB_CONNECTION_STRING` | PostgreSQL connection string (**required**). |
| `OXICLOUD_SERVER_HOST` | Bind address. Pinned to `0.0.0.0` by the template — leave it. OxiCloud's own default is `127.0.0.1`, which would make the container unreachable. |
| `OXICLOUD_JWT_SECRET` | Session-signing secret. Blank = auto-generated and persisted to `<storage>/.jwt_secret` on first start. |
| `OXICLOUD_BASE_URL` | External URL (with scheme). Set when behind a reverse proxy, a domain, or a Tailscale hostname so share links and OIDC redirects are correct. |
| `OXICLOUD_OIDC_ENABLED` + related | OIDC / SSO login. |
| `OXICLOUD_WOPI_ENABLED` + discovery URL | Office editing via Collabora/WOPI. |

See the [OxiCloud documentation](https://github.com/AtalayaLabs/OxiCloud) for the full environment-variable reference.

## Tailscale

This template supports Unraid's built-in (Unraid 7+) Tailscale Docker integration, so the OxiCloud container can join your tailnet as its own device — no port forwarding required.

**Enable it:**

1. Open the OxiCloud container in **Docker** and switch to **Advanced View**.
2. Toggle **Use Tailscale** on, set a unique **Tailscale hostname**, and configure any extras (exit node, Serve/Funnel) as needed.
3. **Apply**.
4. Open the container log and click the **authentication link** to approve the container on your tailnet.

**How it persists:** the template declares

```xml
<TailscaleStateDir>/app/storage/.tailscale_state</TailscaleStateDir>
```

which lives inside the **Storage** volume. Because that path is inside a mapped persistent volume, Tailscale's machine key and node identity survive container recreation and image updates — and you avoid the common Unraid error:

```
ERROR: Couldn't detect persistent Docker directory for .tailscale_state!
```

> [!TIP]
> When you reach OxiCloud over its Tailscale hostname (e.g. `https://oxicloud.<your-tailnet>.ts.net`), also set **Public Base URL** to that address so generated share links and OIDC redirects use the right host.

OxiCloud's runtime image already ships `ca-certificates`, which the Unraid Tailscale hook needs to download the Tailscale binary — so the injection works without any extra changes to the image.

## How this repo is built

- **`templates/oxicloud.xml`** — the Community Applications template.
- **`scripts/validate_unraid_ca_templates.py`** — heuristic CA-policy validator. It checks for shell-injection characters, HTML in `Overview`/`Description`, affiliate links, and that `<TailscaleStateDir>` is declared inside a mapped volume. Run locally with `python3 scripts/validate_unraid_ca_templates.py`.
- **`.github/workflows/lint.yml`** — runs the validator on every push and PR.
- **`.github/workflows/release-please.yml`** — opens a release PR on conventional-commit `feat:`/`fix:` and cuts a tagged GitHub Release when merged.

## Support

Open an issue: https://github.com/paulmeier/oxicloud-unraid/issues
