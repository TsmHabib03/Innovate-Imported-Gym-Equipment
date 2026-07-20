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
| Logo / brand blue | The real logo (`Innovate Imported Gym Equipment.jpg` at the repo root) is used directly on the site — cropped/transparent versions live at `site/assets/img/logo-header.png` (nav) and `logo-full.png` (footer badge, JSON-LD `logo`). Brand blue `#0065A3` was sampled from it for the palette. The favicon (`favicon-32.png`, `apple-touch-icon.png`) is a tight crop of the same logo (the diagonal banner + "GYM") rather than an abstract mark — legible as a bold shape at tab size, with "GYM" readable even at 32px. |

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
| Photography | `site/assets/img/` | No real showroom/product photography was supplied yet, so the hero, "Why Innovate," and Manila/Valenzuela showroom cards use curated free-license stock photos (table below) as stand-ins — replace with real photography of your actual floors and equipment when available. The equipment-category icons in `#equipment` stay original hand-drawn SVG line art either way. |
| Canonical/OG URL | `<head>`, `robots.txt`-adjacent | `https://innovateimportedgymequipment.pages.dev/` is a placeholder deploy URL — update to the real domain at launch. |

## Stock photography in use (replace with real photos)

All five are free-license and commercially usable as-is; credited here for transparency even where the license doesn't require attribution.

| File | Used in | Source | Creator | License |
|---|---|---|---|---|
| `hero-gym-floor.webp` | Hero panel (main frame) | [Pexels](https://www.pexels.com/photo/interior-of-modern-fitness-club-with-various-machines-and-equipment-7031705/) | Max Vakhtbovych | Pexels License |
| `hero-gym-detail.webp` | Hero panel (accent frame) | [Pexels](https://www.pexels.com/photo/various-fitness-machines-in-modern-spacious-gym-7031706/) | Max Vakhtbovych | Pexels License |
| `why-plate-detail.webp` | "Why Innovate" section | [Pexels](https://www.pexels.com/photo/weights-at-a-gym-4162485/) | Ivan S | Pexels License |
| `showroom-manila.webp` | Manila showroom card | [WordPress Photo Directory](https://wordpress.org/photos/photo/7986a27d89/) | Rashed Hossain | CC0 |
| `showroom-valenzuela.webp` | Valenzuela showroom card | [WordPress Photo Directory](https://wordpress.org/photos/photo/3586a27d82/) | Rashed Hossain | CC0 |

Quezon City's card intentionally has no photo — it hasn't opened yet.
