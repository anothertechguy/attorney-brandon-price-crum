# Brandon Price-Crum, Esq. (version 1)

GitHub: `anothertechguy/attorney-brandon-price-crum`. Facts below were checked on 2026-12-11; re-check anything marked NOT CONFIRMED before relying on it.

- **Live address:** https://anothertechguy.github.io/attorney-brandon-price-crum/ (responded 2026-12-11). https://www.brandonpricecrum.com also responds, but whether it is served from this repo is NOT CONFIRMED.
- **Hosting:** GitHub Pages through the workflow `.github/workflows/deploy-pages.yml`. This repo is PUBLIC. A second near-identical repo exists: `brandon-price-crum-2`.
- **How it goes live:** A push to `main` runs the workflow and updates the public github.io page.
- **Build:** `npm install`, then `npm run build`. Set `CONTACT_WEBHOOK_URL` in production (README).

## Rules (client site)

- Do not push, deploy or publish from this project unless Sean says so in the current conversation. Committing locally is fine.
- Before asking, build it, check the result, and tell Sean in plain words what will change on the live site.
- After a deploy, open the live address and confirm the change is there.
- Do not change client content (prices, names, phone numbers, photos, legal text) without Sean's word.
- Never delete anything permanently.
