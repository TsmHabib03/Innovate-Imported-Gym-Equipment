# Website content — what's real, what's placeholder

Business facts below are the **real details** provided for Innovate Imported Gym Equipment and are live on the site (including the JSON-LD block in `<head>` of `site/index.html`). Anything marked *placeholder* should be replaced when official details are available.

## Real business facts (already on the site)

| Fact | Value used |
|---|---|
| Business name | `Innovate Imported Gym Equipment` |
| Category | Commercial Gym Equipment Supplier / Wholesaler |
| Tagline | `Build Your Dream Gym with Elegance and Class.` |
| Service pitch | Helping you become the best fitness gym in your area by providing unmatched-quality commercial equipment without hurting your wallet |
| Showroom — Manila | Status: **Active** |
| Showroom — Valenzuela | Status: **Active** |
| Showroom — Quezon City | Status: **Coming soon** |
| Operating hours | Always open / inquiry lines active 24/7 |
| Logo / brand blue | Sampled directly from `Innovate Imported Gym Equipment.jpg` at the repo root → `#0065A3` |

## Pricing — intentionally not shown

No prices are invented. The FAQ and CTAs point buyers to "get a quote" / message the team, since this is wholesale, project-based pricing (varies by equipment mix and volume), not a fixed price list.

## Placeholders still to replace

| Item | Where | Note |
|---|---|---|
| Showroom street addresses | `#showrooms`, `#contact`, JSON-LD `department[].address` | Only city-level locations were provided (Manila, Valenzuela, Quezon City). The map and "Get directions" links use a Google Maps **search query** (business name + city), not a pinned address — replace with the real street address and a precise map embed per branch once available. |
| Facebook link `#` | `#contact`, footer | Placeholder — add the real Page URL and handle. |
| Instagram link `#` / `@innovategymequipment` | `#contact`, footer | Placeholder handle — verify the real one. |
| Messenger link `#` | `#contact`, footer | Placeholder — add the real `m.me/...` link once confirmed. |
| Phone number | not on site | None provided; add to contact section + JSON-LD if there's a business line. |
| Email address | not on site | None provided. |
| Showroom visiting hours | FAQ mentions "hours vary by branch, message ahead" | No specific per-branch hours were provided; add real ones once known (inquiry lines are 24/7, but that's not the same as showroom floor hours). |
| Equipment line-up detail | `#equipment` | The six categories (strength & racks, free weights, cardio, functional, studio & recovery, flooring) are a reasonable commercial-gym category set, written generically — refine with the actual brands/models carried. |
| Photography | `site/assets/img/` | No real photography was supplied — the hero and category icons are original hand-drawn SVG line art instead of stock photos. Replace with real showroom/product photography when available. |
| Canonical/OG URL | `<head>`, `robots.txt`-adjacent | `https://innovateimportedgymequipment.pages.dev/` is a placeholder deploy URL — update to the real domain at launch. |
