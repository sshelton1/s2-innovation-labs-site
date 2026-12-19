# S2 Innovation Labs website

A plain HTML/CSS site. No build step.

## Deploy

Hosted free on GitHub Pages. Every push to `main` redeploys the site within a minute or two.

1. Repo Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.
2. Custom domain: the domain in the `CNAME` file. Tick "Enforce HTTPS" once the certificate is ready.

## Edit

- Page content: `index.html`
- Colors and layout: `styles.css`
- Logo and favicon: `assets/`

## DNS at Squarespace (s2innovationlabs.com)

Squarespace → Domains → s2innovationlabs.com → DNS → DNS Settings. Delete any existing Squarespace default A / CNAME records for `@` and `www`, then add:

| Host | Type  | Data                 |
|------|-------|----------------------|
| @    | A     | 185.199.108.153      |
| @    | A     | 185.199.109.153      |
| @    | A     | 185.199.110.153      |
| @    | A     | 185.199.111.153      |
| www  | CNAME | sshelton1.github.io  |

DNS can take up to 24 hours to spread. Then tick "Enforce HTTPS" in the repo's Pages settings.
