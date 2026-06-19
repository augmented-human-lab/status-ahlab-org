# status-ahlab-org

Public static wrapper for **https://status.ahlab.org** — the AHL System Status board.

This repo is intentionally tiny. It's a single page that embeds the **gated Apps Script dashboard** (private repo [`ahl-status-appscript`](https://github.com/augmented-human-lab/ahl-status-appscript)) in a full-bleed `<iframe>`, plus a branded loading splash, social card and PWA manifest. All health checks, admin tokens and the `@ahlab.org` sign-in gate live inside the embedded app — nothing sensitive is in this repo.

```
index.html            full-bleed <iframe> of the Apps Script /exec URL + splash
CNAME                 status.ahlab.org
manifest.webmanifest  PWA metadata
```

## Why an iframe and not fetch()

A domain-gated Apps Script app needs the visitor's Google session to enforce the `@ahlab.org` gate; a cross-origin background `fetch()` from a static origin can't carry it. The iframe does — and inside it the dashboard talks to its server via `google.script.run` (Apps Script's internal bridge, not a cross-origin request), so **there is no CORS**.

## Deploy

GitHub Pages serves this repo's `main` branch root.

```bash
git add -A && git commit -m "…" && git push    # that's the deploy
```

`CNAME` pins the custom domain. Point `status.ahlab.org` at `augmented-human-lab.github.io` in DNS and set the custom domain in the repo's Pages settings (done once).

## Changing the embedded app

The embedded `/exec` URL is hard-coded in `index.html` (two spots). It must match the **fixed** deployment ID in the `ahl-status-appscript` repo's `deploy.js`. That repo always releases with `node deploy.js`, which keeps the `/exec` URL stable — so this file rarely changes.
