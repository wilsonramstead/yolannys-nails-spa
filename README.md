# Yolannys Nails Spa — demo site

Single-page demo site built by Wilson Innovations for **Yolannys Nails Spa**, a
nail salon in Haines City, FL.

- **Live demo:** https://wilsoninnovations.net/yolannys-nails-spa/
- **Repo:** https://github.com/wilsonramstead/yolannys-nails-spa
- **Status:** demo / pitch build — `<meta name="robots" content="noindex">` is in
  place and must be removed if the business takes the site live.

## Provenance

- **Wave:** 74 (entry index 2)
- **Built:** 2026-08-22
- **Business data source:** Google Business Profile, supplied via
  `wave74_manifest.json` and re-verified against the Places API (matched on
  phone **and** address). Business name, category, phone, address, hours,
  rating, review count and review text all come from that record. Nothing on the
  page is invented.
- **Phone:** (239) 247-0532, exactly as listed on the GBP, `tel:` linked
  everywhere it appears (header, hero, three section CTAs, visit card, footer,
  JSON-LD).
- **Address:** 36 S 5th St, Haines City, FL 33844 — shown as text with a Google
  Maps *search* link (no embedded map; storefront to be confirmed on the call).
- **Hours:** Mon–Wed 8:00 AM – 6:00 PM, Thu–Sat 8:00 AM – 5:00 PM, Sunday
  closed — presented plainly with a softening line ("hours can shift on a busy
  day — a quick call is the surest way to catch us").
- **Rating:** 4.7 from 22 Google reviews. Used freely per the manifest's rating
  doctrine — hero chip, proof strip and aggregate stat cards. The hero chip
  renders four full stars plus a partial fifth; it is never shown as 5.0, and
  the review count travels with it everywhere.
- **Reviews:** quoted verbatim (emoji included), attributed first name + last
  initial, no dates. Four five-star reviews are used: Paola K., Sheila R.,
  Jacqueline R., Lisset P. Aggregate figures live in stat cards and are never
  styled as quotes.
- **Owner:** nobody is named as the owner. "Yolannys" appears only as the
  business name — it is not evidenced as a person. **Mariella** is named twice
  in the reviews as a nail tech and appears only inside verbatim quotes plus one
  factual line ("two of the five most recent reviews name Mariella
  specifically"). There is no owner-personality section.

## The sub-5 answer — bilingual EN/ES

The only non-5-star review in the pulled set is a 3-star from a non-Spanish
speaker whose first visit was "sort of confusing" — and which ends "I'm still
going back!". It is not quoted anywhere on the site; instead the page answers it
directly. Spanish-speaking staff is evidenced, so bilingual micro-copy is woven
through the build: a tasteful **"Se habla español"** in the hero note and the
proof strip, bilingual section eyebrows (Servicios · Duración · Opiniones ·
Visítanos), Spanish labels on the service cards and the visit info rows, and a
dedicated **Se habla español** centerpiece card carrying parallel Spanish and
English paragraphs plus the picture-based booking hint ("save the picture, hold
up your phone, point"). A "Llámanos · Call us" CTA and a footer "Se habla
español" close it out.

## Pitch context (not site copy)

The Google listing is literally **`YOLANNYSNAILSSPALLC`** — one unbroken
all-caps string with the LLC welded on. That is Wilson's call opener ("your
Google name has no spaces in it"), **not** site copy: the site ships clean
"Yolannys Nails Spa" branding throughout.

## Build notes — T2 LIGHT GLOW #14

Tier-2 showpiece, and the **fourteenth LIGHT GLOW** build: the living-glow design
system executed on a light canvas rather than a dark one. All four signatures are
present and visible:

1. **Aurora blob backdrop** — four drifting radial blobs, `mix-blend-mode:
   multiply` so the tropical pink and the gold stay saturated against the
   orchid-white ground instead of washing out the way screen-blending does on
   white.
2. **Film grain** — fixed SVG turbulence overlay, also multiply-blended.
3. **Glass cards** — translucent white panels with `backdrop-filter` blur, inner
   highlight and a pink glow on hover.
4. **Gradient text fills** — plum → pink → gold gradient on headline accents and
   the stat figures, all at AA contrast on the light canvas.

Plus glow CTAs with an animated sheen + shine sweep, hover-zoom gallery tiles,
and JS-gated scroll reveals.

**Palette — "orchid glow":** orchid-white canvas `#FDF7FB`, vivid tropical pink
`#F0378C` / `#C0176A` / `#8E0F4E`, gold `#E9BB5A` / `#98690F`, plum ink `#2A1622`.
Deliberately distinct from every glow precedent and every nail/beauty sibling —
mosa (pearl/lilac/champagne), amanda (blush/rose-quartz/gilt), maricela
(coral/gold-dust), las-flores (dark fuchsia floral-noir), lei (black/red/gold),
rosies (mulberry), luk, brows-spa, salon-on-the-park, custom-by-alvarez.

**Fonts:** Amiri (display) + Karla (body/UI).

**Accessibility / mobile:** mobile-first; H1 is exactly 2 lines at 390px and at
1440px; zero horizontal overflow at 390px, 1366px and 1440px (measured); every
link and button is ≥44px tall (audited — zero sub-44px targets); reveals are
JS-gated so the page is fully legible with JavaScript disabled; all motion is
gated behind `prefers-reduced-motion`. Header call CTA is flush right at all
widths and collapses to icon-only on mobile; brand name stays on one line.
There is **no bottom call bar**.

**Meta:** noindex + demo comment, title/description, Open Graph + Twitter card
with absolute image URLs, and `NailSalon` JSON-LD with address, telephone,
`availableLanguage: [en, es]`, opening hours and aggregate rating.

## Images

**All eight images are the salon's own Google Business Profile photos** — pulled
through the Places API and self-hosted in `img/`, re-encoded with PIL to
progressive JPEG at ≤350KB each (largest is 183KB). Every photo was viewed at
size before selection; all are nail-work close-ups with no faces, no signage and
nothing else identifying, so no blurring was required. Only photos attributed to
the business itself were used (two customer-submitted photos in the GBP set were
skipped).

**No stock imagery is used anywhere on this site**, so the cross-site Unsplash ID
dedup grep is trivially satisfied — zero photo IDs appear in this build.

| File | Use |
| --- | --- |
| `hero-pink-set.jpg` | Hero + OG image — vivid pink almond set with glitter accents |
| `handpainted-detail.jpg` | Design section — nude/blue marble stilettos with hand-painted hearts |
| `pink-french-set.jpg` | Wear section — long coffin nails in a soft pink French |
| `sunflower-art.jpg` | Gallery — hand-painted sunflowers on burnt orange |
| `green-graphic-set.jpg` | Gallery — deep green with black, white and gold graphics |
| `red-black-ombre.jpg` | Gallery — black-to-red ombre |
| `berry-glitter-set.jpg` | Gallery — berry and pink with a confetti glitter accent |
| `white-silver-set.jpg` | Visit section — milky white with silver glitter accents |

## Credit

Exactly one footer credit: **Website by Wilson Innovations** →
https://wilsoninnovations.net
