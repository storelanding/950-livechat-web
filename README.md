# Live Charator — website

Static site (HTML + CSS, no build step) for the Live Charator Android app on Google Play.

## Deploy

- **Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → pick this repo. Framework preset **None**, build command empty, output directory `/`. Add the domain under Custom domains.
- **Vercel:** Add New → Project → import this repo. Framework **Other**, no build command, output directory `.`. Add the domain under Settings → Domains.

## Store settings

- `app-ads.txt` must be reachable at `https://<domain>/app-ads.txt`, and the domain must match the developer website declared on the store.
- **Privacy Policy URL:** `https://<domain>/policies.html`
- **Data deletion URL:** `https://<domain>/policies.html#delete-data`

## Updating

Metadata lives in `site.json`. Once the store link or package name is known, add the "Get it on Google Play" button to `index.html` (hero and final call-to-action).
