# Zeno

Complete source for the **ASA** venture-studio platform — recovered from the live
Cloudflare Worker `asa` and deployed as a Cloudflare Pages project.

| | |
|---|---|
| **Pages project** | `Zeno` |
| **Pages URL** | https://zeno.pages.dev *(assigned on first deploy)* |
| **Custom domain** | `publicvm.com` |
| **D1 database** | `asa-db` (`332d0325-cab9-4b0a-ad90-65da9bf9acbe`) |

## What is in this repo

```
original-worker/worker.js   The exact Worker script recovered from the
                            Cloudflare API (GET /workers/scripts/asa).
pages/_worker.js            Pages-Functions port of the same script.
pages/                      Static site: 13 HTML pages, styles.css, app.js,
                            favicon, og:image, sitemap, robots.txt.
original-assets/            The same static files as served by the Worker,
                            with the original Worker-hostname URLs left intact.
schema.sql                  D1 schema, recovered verbatim from sqlite_master.
wrangler.toml               Worker config: ASSETS + DB bindings.
fetch-assets.sh             Re-crawls the live site if assets need refreshing.
```

## Provenance of every file

- **`original-worker/worker.js`** — byte-for-byte from the Cloudflare API.
- **`schema.sql`** — `SELECT type, name, sql FROM sqlite_master` against `asa-db`.
- **`pages/*`, `original-assets/*`** — crawled from the live site. Cloudflare
  exposes **no** API that returns a Worker's uploaded assets, so these are the
  exact bytes the site serves, not the original upload bundles. Any file the
  running site never serves could not be recovered.

## Deploy

```bash
npx wrangler pages deploy pages --project-name Zeno
```

## API routes (from the Worker script)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/apply` | Venture application — inserts into `applications` |
| `POST` | `/api/support` | Support request — inserts into `applications` (`kind='support'`) |
| `GET` | `/api/health` | Health check |
| `GET` | `/*` | Falls through to `env.ASSETS` |
