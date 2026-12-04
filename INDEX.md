# Nero image library — index

- `images/` — lifestyle/model shoots (900). One entry per image in `catalog.md`.
- `products/` — packshots per product, folder = Shopify handle. See `products/PRODUCTS.md`.
- `cutouts/` — models cut out on transparent background (PNG), for composing ads on any color/background. Name: `<source-id>__<products>.png`, e.g. `0412__green-lagoon-necklace-gold_eros-bracelet-gold.png` (source-id = number of the original in `images/`; use `x` if unknown, products `unknown` if not identified).
- `rename-map.csv` — original shoot file → library file.

## Tag vocabulary for catalog.md

Use only these values (comma-separated when several apply).

- **products:** Shopify handles + color, e.g. `orca-bracelet:gold, reef-necklace:silver`. `unknown` if not identifiable.
- **shot:** `closeup-product` | `closeup-body` (wrist/neck/hand) | `half-body` | `full-body` | `scenery` (no model)
- **setting:** `beach-sand` | `water` | `rocks` | `cliff` | `boat` | `nature-green` | `urban` | `studio`
- **colors:** dominant palette, e.g. `blue, beige, gold`
- **orientation:** `vertical` | `horizontal` | `square`
- **ad-fit:** where it works without heavy cropping: `story-9x16`, `feed-4x5`, `square-1x1`, `banner-wide`; add `text-space` if there is clean area for copy
- **mood:** `calm` | `summer` | `rugged` | `sunset` | `moody` | `lifestyle` | `luxury`
- **quality:** `A` (hero/ad-ready) | `B` (usable) | `C` (weak: blur, eyes closed, product hidden) | `dup` (near-duplicate of another file — note which)
- **used-in:** free text: ad/campaign name + date, e.g. `meta-story-orca-2026-12`
