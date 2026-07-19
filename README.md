# Innovate Imported Gym Equipment

Marketing website for **Innovate Imported Gym Equipment** — a commercial gym equipment supplier/wholesaler with showrooms across Metro Manila.

> Build Your Dream Gym with Elegance and Class.

```
site/           → the public website (deploy this)
CONTENT.md      → every business fact on the site, real vs. placeholder, and where to replace it
.impeccable.md  → the design context/direction this site was built against
```

## The website (`site/`)

Pure HTML/CSS/JS. No build step, no framework, no backend.

**Run locally**

```sh
cd site
python -m http.server 8080
# open http://localhost:8080
```

(Or point any static server — Laragon, `php -S`, etc. — at the `site/` folder.)

**Deploy**

Upload the contents of `site/` to any static host:

- **Cloudflare Pages (direct upload):** dashboard → Workers & Pages → Create → Pages → *Upload assets* → drag the `site/` folder in. Security headers and asset caching are handled by `site/_headers`.
- Any other static host (Netlify drop, shared hosting, etc.) works the same way — the folder is self-contained.

## Brand

- Logo source: `Innovate Imported Gym Equipment.jpg` at the repo root. The brand blue (`#0065A3`) was sampled directly from it; `site/assets/img/logo-mark.svg` is a simplified diagonal-banner mark derived from the same logo, used for the nav brand mark and favicons.
- Palette: warm-white paper, navy-tinted ink, and that one brand blue — rationed to CTAs, active states, and icon strokes — with a deep navy bookending the footer and the "process" band.
- Type: **Big Shoulders** (display, condensed/industrial) + **Public Sans** (body), both self-hosted as variable woff2 files under `site/assets/fonts/`.
- No stock photography is used — the hero illustration and equipment-category icons are original hand-authored SVG line art, since no real showroom/product photography was available at build time. See `CONTENT.md` for what to replace once real photos exist.
- Full design rationale (audience, brand personality, aesthetic direction, principles) lives in `.impeccable.md`.

## Before launch

- Replace every placeholder fact listed in [`CONTENT.md`](CONTENT.md) — showroom street addresses, social links, phone/email, and the placeholder deploy domain.
- Replace the hand-drawn SVG hero/category art with real showroom and product photography when available.

## Note on repo history

This repo previously hosted a different business's site (a single membership gym) along with a PHP membership/attendance dashboard app. Both were removed as part of the rebrand to Innovate Imported Gym Equipment, a B2B equipment wholesaler with no membership model — git history was reset to start clean from this rebrand.
