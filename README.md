<h1 align="center">
  <img src="docs/img/logo-light.svg?v=3#gh-light-mode-only" width="40" height="40" align="absmiddle" alt="">
  <img src="docs/img/logo-dark.svg?v=3#gh-dark-mode-only" width="40" height="40" align="absmiddle" alt="">
  Context Gateway Control
</h1>

<p align="center">The control plane for managed Context Gateway deployments: tenants, plans, models, modules and billing, from one console.</p>

## Run

```bash
docker run -d --name contextgw-cp -p 8200:8200 \
  -e CP_DSN='postgresql://contextgw_cp:***@pg.example.com:5432/contextgw_cp' \
  -e CP_OIDC_ISSUER=https://idp.example.com \
  -e CP_OIDC_CLIENT_ID=control -e CP_OIDC_CLIENT_SECRET=*** \
  -e CP_SESSION_SECRET=$(openssl rand -hex 32) \
  -e CP_BASE_URL=https://control.example.com \
  ghcr.io/context2/cxt2/control:latest
```

Open `http://localhost:8200` and sign in with your identity provider. An operator in the group `cp-admin` can change things; one in
`cp-viewer` can only look.

Locally, without sign-in or a database:

```bash
(cd console && pnpm install && pnpm build)   # the console, into src/cp/static
pip install -e ".[dev]"
CP_AUTH=off python -m cp.app                  # http://127.0.0.1:8200, state in data/cp.json
pytest && ruff check .
```

In a cluster it is one service of the [SaaS chart](https://github.com/context2/contextgw-deployment-pipeline).

## What it does

- **Gateways.** Register, connect and watch each gateway's health and version.
- **Tenants and organizations.** Everyone who signs in to a gateway becomes a tenant on the Basic plan; change plan, limits and status here.
- **Plans and models.** Edit plan prices, limits and features, and roll models out to an organization, a tenant, a plan or everything.
- **Modules.** Install, update and uninstall each gateway's modules.
- **Usage, billing and mail.** Daily usage per gateway, Stripe invoices, and plain templated mail over Resend.
- **Audit.** Every change names the operator who made it.

## Configuration

| Variable | Meaning |
|---|---|
| `CP_OIDC_ISSUER`, `CP_OIDC_CLIENT_ID`, `CP_OIDC_CLIENT_SECRET` | The OpenID Connect provider operators sign in with |
| `CP_SESSION_SECRET` | 32 or more characters; signs the session cookie |
| `CP_BASE_URL` | The console's public address |
| `CP_DSN` | PostgreSQL address; unset keeps one JSON file at `CP_DATA` |
| `CP_SECRET_KEY` | A Fernet key that encrypts the gateways' secrets at rest |

The rest, Stripe, mail and sign-up included, is in the [docs](https://contextgw.cxt2.xyz/docs/administrator/control-plane). The state is one document, so run a single replica.

## License

Proprietary: all rights reserved by CXT2.
