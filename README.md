# Sahel Gold — snapshot

Read-only web copy of the Sahel Gold monitor (gold mines, violence, actors, trade and news for Mali, Burkina Faso and Niger), with news collected up to 2 December 2026.

- Static site: no build step. Cloudflare Pages settings: framework preset **None**, build command empty, output directory `/`.
- Non-English headlines are shown in English (marked "translated") with the original underneath.
- News is sorted by keywords only: nothing in it is verified.
- To refresh: run the collection in the local version, then copy `dashboard/data.js` over `data.js` here and push.
