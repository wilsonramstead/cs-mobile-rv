# C&S Mobile RV Services — demo site

Single-page demo for **C&S Mobile RV Services**, a **mobile RV repair** business run by
**Chris & Stacey** out of **Lake Wales, FL** (Polk County). Rated **5.0★ across 33 Google
reviews**. Built demo-first as a sales lead by Wilson Innovations.

- **Live demo:** https://wilsoninnovations.net/cs-mobile-rv/
- **Phone:** (863) 604-8493 — `tel:+18636048493` (GBP phone, used everywhere; no other contact
  channel is evidenced, so there is no email CTA and no form)
- **Centerpiece angle:** warranty advocacy — a customer's two RV air conditioners were replaced
  by the manufacturer after C&S made the case.

## Provenance
- **Business:** C&S Mobile RV Services — mobile RV repair, Lake Wales / Winter Haven / Polk
  County, FL
- **Wave:** 64 (`wave64_manifest.json`, index 10, slug `cs-mobile-rv`)
- **Built:** 2026-08-20
- **Facts source:** Google Business Profile data via the wave 64 manifest entry. Nothing on the
  page originates anywhere else — no invented certifications (no NRVIA or similar), no years in
  business, no emergency or 24/7 claims, no prices, no package names, no staff beyond the two
  owners the reviews name.
- **First RV-trade site in the portfolio** — no trade siblings to differentiate against.

## Address / service-area framing
The GBP address (3 W Grove Ave, Lake Wales 33853) is the base for a **mobile** operation, so the
site uses **service-area framing** and publishes **no street address**: no display address, no
`streetAddress` in the JSON-LD (locality + region + postal code only), and no map embed. The
service area is stated as Lake Wales, Winter Haven, Babson Park, Frostproof, Dundee, Haines City,
Bartow, Lakeland, Polk County RV parks and the Sebring corridor.

## Stack / design
- Single self-contained `index.html` — inline CSS, ~20 lines of vanilla JS. Renders from `file://`
  and with JavaScript disabled (scroll reveals are gated behind a `js` class that only exists when
  the script runs; `prefers-reduced-motion` respected). `noindex` until the client goes live.
- **Tier 1 — "Clean Slate."** Bright and crisp: white and warm-mist paper, hairline borders, soft
  layered shadows, 18px radii, a curved white sweep under the hero, tan eyebrow rules, hover lift
  on cards and a slow Ken Burns settle on the hero photo.
- **Palette (per manifest hint):** clean white (`#ffffff` / `#f7f3f0`) + **deep burgundy**
  (`#6b1220` / `#4b0b16`) with a **warm tan** accent (`#c1904f` / `#e6c894`) over a warm near-black
  ink (`#1d1518`). Burgundy-on-white — a different value structure from Signature Barber Cuts'
  black/burgundy/ivory, and a different trade and tone from BJ's saddle-tan.
- **Fonts:** **Alfa Slab One** (display) + **Mukta** (body) via Google Fonts — the manifest's
  assigned pair, used by no known sibling site.
- **CTAs:** call only. Sticky header call button (icon-only ≤600px) plus hero, hours-card and
  final-CTA call buttons. **No bottom sticky call bar.** No forms.
- Tap targets ≥44px, zero horizontal scroll at 390px and 1440px, H1 wraps to exactly 2 lines on a
  phone, full hero stack visible with no scroll at 1440×900 and 1366×768.

## Content rules observed
- Reviews are **verbatim** from the manifest (checked programmatically against the source strings,
  original typos preserved), attributed **first name + last initial** — Lesley W., Jane M.,
  Esther E., Thomas B., Dariel P. **No review dates** anywhere on the page.
- The 5.0 / 33 aggregate appears as a hero chip, two trust-strip cells and a summary panel. The
  summary panel is styled as a **stat panel, not a quote**. All 33 reviews are five stars
  (per-review star check in the manifest), so "every one of them five stars" is stated as fact.
- Services are limited to what the reviews and manifest evidence: RV air conditioning (repair and
  replacement), manufacturer warranty work, general RV repair, fifth wheels and towables, routine
  maintenance, and mobile service. No towing, no collision, no bodywork, no roof/sealant claims.
- **No owner-personality section.** Chris & Stacey are named factually as the owners running the
  business (evidenced: "Chris and Stacey are good honest business owners", plus the C&S initials).
- Hours presented plainly as listed — Mon–Fri 9:00 AM – 6:00 PM, Sat 9:00 AM – 4:00 PM, Sunday
  closed — with a softening line about flexible scheduling that is itself evidenced ("Very
  accomodating with flexible time").
- `AutoRepair` JSON-LD with locality-only address, `areaServed` list, `aggregateRating` 5.0 / 33,
  `openingHoursSpecification`, absolute-URL `og:image` (the hero photo).
- Exactly one footer credit: "Website by Wilson Innovations" → https://wilsoninnovations.net.

## Images
Hotlinked from Unsplash (`?q=75&auto=format&fit=crop`), each verified HTTP 200 and visually
inspected against its alt text. IDs used:

- `photo-1652904276139-878ff8f3c9ab` — hero / og:image: Class A motorhome with its awning out at a
  wooded campsite
- `photo-1780387910369-e6077eed232b` — warranty feature: rooftop air conditioning unit on a curved
  RV roof
- `photo-1596470689751-54f9687c1b7f` — gallery: Class C motorhome set up at a pine campsite
- `photo-1596470690184-104ca02cb57c` — gallery: couple loading gear into a Class A storage bay
- `photo-1645533922376-d459bb0d01df` — gallery: exterior appliance vent on an RV's aluminum skin
- `photo-1596470693312-9a3686a0af0f` — final CTA: Class C motorhome on a pine-lined road at golden
  hour

Every ID was checked against the union of IDs already present in `websites/*/index.html`,
`websites/*/README.md` and `templates/*/index.html` before selection and again immediately before
commit — zero overlap. No `premium_photo-` IDs. `photo-1735494033576` (known collision landmine)
is not used. Two otherwise-good candidates were dropped because the grep showed them already in
use elsewhere in the portfolio (IDs deliberately not reprinted here, so this README does not
pollute the dedup set), and several more were rejected on visual inspection (derelict RV, UK
number plate, desert/mountain backdrops that misrepresent Florida).

---
Website by Wilson Innovations — https://wilsoninnovations.net
