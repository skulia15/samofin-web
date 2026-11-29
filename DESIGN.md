# Samofin design rules

Every page on samofin.com follows this file. The rules come from ten construction-tech websites that look good (screenshots in `design/refs/`, captured 2026-11-29 at 1440px wide). Copy rules live in memory and in the existing pages. This file covers only how pages look.

## Hard bans

If a page has any of these, redo it:

- Inter (in any form, including "Inter Display")
- Purple or violet gradients, and gradient text
- Glowing buttons, coloured drop shadows, neon outlines
- A serif headline with one word set in italic
- Four stat cards in a row, or any row of big numbers with small captions
- Stock photos of people in hard hats looking at tablets
- Logo walls of customers we do not have
- A page that could swap its logo with any other SaaS site and still make sense. If it looks like every other AI-made site, start over. Don't patch it.

Also avoid the "AI technical editorial" look we already tried: cream paper with one accent colour, small uppercase mono labels on everything, "Fig. 1 ·" captions, hard offset shadows, and the same left-heading/right-text split repeated for every section.

---

## The ten references

### 1. Arcol (arcol.io): `design/refs/01-arcol.jpg`
- **Layout:** a short headline across the top, then a full-width product render (≈1100px) that does all the selling. Below it, one wide paragraph and three small numbered points. A bright yellow scrolling band of customer names separates the sections.
- **Type:** PP Telegraf / PP Neue Montreal at a light weight (≈300–400), headline ≈44px, tight but not cramped. The paragraph is large (≈26px), and its second sentence is grey, so the reader gets two levels in one block. Fragment Mono appears only in tiny UI labels.
- **Colour:** warm white `#FFFCF6`, ink `#171717`, and one loud yellow `#F1FF06` used once on the page. The product render supplies the other colours.
- **Spacing:** ≈120px between sections, ≈32px from headline to image. The text column runs to ≈640px.
- **Take:** big light headlines, the real product as the hero, one loud colour used once.
- **Leave:** the slogan headline ("Constructible. By Design.").

### 2. Agave (agaveapi.com): `design/refs/02-agave.jpg`
The closest to us in business, since Agave connects construction systems.
- **Layout:** a full-width landscape photo hero with a two-line headline at bottom-left and one quiet button. The content below sits in a centred column with thin vertical guide lines at its edges.
- **Type:** PP Mori, light weight, headline ≈56px in sentence case. Geist Mono handles small data.
- **Colour:** navy-black `#0C1B31` / `#050F1D` and pale sage `#D7E0D4`. A green `#17CF60` appears only as a status dot.
- **Spacing:** the hero is ≈60% of the viewport, and blocks below are separated by ≈160px.
- **Take:** calm confidence: one photo, one sentence, one button. The faint vertical guide lines that frame the content column.
- **Leave:** the generic glass-tower stock image.

### 3. Part3 (part3.io): `design/refs/03-part3.jpg`
Construction admin software for architects. It shows drawings, RFIs and Procore, which is our audience.
- **Layout:** a centred headline, then a large device frame showing a real drawing sheet with a red markup rectangle and a response panel. The section after it states "The problem" next to three small icon points.
- **Type:** Inter (banned), so take only the layout.
- **Colour:** deep teal-black `#00212A`, with a lime `#C9F78F` that appears only on the primary button.
- **Spacing:** dense near the top and generous further down.
- **Take:** showing a real construction document inside the product UI. "Integrates with Procore" sits right under the buttons. An accent colour used only on the primary action.

### 4. Augmenta (augmenta.ai): `design/refs/04-augmenta.jpg`
- **Layout:** a full-bleed monochrome 3D model of building services (MEP), with blue runs as the only colour. A wide-set headline sits top-left. Nav items are numbered (`01 PRODUCT`, `02 OUR APPROACH`).
- **Type:** Pilat Extended, a very wide display face in all caps, used for the headline only. Satoshi is used for everything else.
- **Colour:** graphite `#37393D`, with ochre `#DEB45F` for buttons and the top banner. Blue appears only inside the model.
- **Spacing:** the hero is taller than the viewport, so the image has room to be the page.
- **Take:** colour lives in the subject (the model), not in the interface. A single extended display face gives instant character.
- **Leave:** all-caps body labels.

### 5. Motif (motif.io): `design/refs/05-motif.jpg`
- **Layout:** a 4-word centred headline on black. Below it is one huge photograph of a real architect's desk, with the product on the monitor among models and drawings.
- **Type:** Season Sans (light, ≈48px). ABC Diatype Mono is used for small UI text.
- **Colour:** black, warm wood tones from the photo, and orange `#FC6238` for the single pill button.
- **Spacing:** almost nothing above the fold except the headline. The photo starts ≈100px below it.
- **Take:** the product shown where it is actually used. Restraint, with one button and one image.
- **Leave:** the pill button shape and "A BIM of beauty" wordplay (slogan).

### 6. Doxel (doxel.ai): `design/refs/06-doxel.jpg`
- **Layout:** a full-bleed drone photo of a real site, darkened, with a centred headline. A dark navy page follows, with a large product screenshot of an MEP progress view.
- **Type:** Newsreader Regular (serif, no italic trick) for headlines at ≈64px, and Archivo for UI and body.
- **Colour:** navy `#182736` / `#0F101F`, with construction orange `#EF7300` used only for small rules and active states.
- **Spacing:** large and even, with ≈140px between sections.
- **Take:** real site photography, and a serif used plainly (whole headline, upright). Orange as a thin accent line, not a fill.
- **Leave:** logos in a grey strip.

### 7. Buildots (buildots.com): `design/refs/07-buildots.jpg`
- **Layout:** a city/crane photo hero in greyscale. The yellow appears in the logo frame, the CTA and the overlay on a site photo (yellow wall framing).
- **Type:** Sharp Grotesk Medium for headlines (narrow, sturdy) and NT Bau for body (a Bauhaus-inspired geometric).
- **Colour:** near-black `#292929`, light grey `#F7F7F7`, and high-vis yellow `#E5F100` borrowed from site safety gear.
- **Spacing:** feature rows alternate text left and image right, ≈160px apart.
- **Take:** an accent colour that means something on a building site. Photos made grey so the yellow is the only colour.
- **Leave:** the 64% progress donut graphic.

### 8. Higharc (higharc.com): `design/refs/08-higharc.jpg`
- **Layout:** a short centred headline, then the full product (plan, 3D, AI panel) shown edge to edge at real size on a faint grid background.
- **Type:** Knockout (condensed display) and Circular for body.
- **Colour:** white, ink and mint green `#4DD694` for CTAs and an underline under the key words.
- **Take:** product at full width and real size, not shrunk into a laptop frame. The faint grid ties to drafting without copying a drawing sheet.
- **Leave:** the four-number stat row (banned).

### 9. OpenSpace (openspace.ai): `design/refs/09-openspace.jpg`
- **Layout:** photo hero of a real jobsite worker, then a section on warm off-white with one big statement and alternating feature rows.
- **Type:** Barnum (a heavy, wide slab-like display) in electric blue for the statement headline, which gives it a strong personality. Inter is used for body (banned).
- **Colour:** electric blue `#0039FF` on off-white `#F9F9F1`.
- **Take:** one display face with real personality, used for one line per section.
- **Leave:** the Inter body text and empty placeholder cards.

### 10. Speckle (speckle.systems): `design/refs/10-speckle.jpg`
An AEC data-integration platform, so it sells the same "data moves between systems" idea we do.
- **Layout:** left-aligned headline with the second line in blue, on a faint dot-grid background. A clean logo list follows, then four discipline cards with photos.
- **Type:** Inter (banned) and DM Mono. Take only the layout.
- **Colour:** white, ink `#111113`, blue `#136CFF`.
- **Take:** the dot-grid as a quiet technical background, and the plain left-aligned hero.
- **Leave:** the two-colour headline, the four cards in a row and the stat tiles.

### What the good ones share
1. **The product or real site is the hero image**, at large size: Arcol, Part3, Higharc, Motif, Doxel. Nobody leads with an abstract illustration.
2. **Headlines are big but light** (300–400 weight) and short. Bold-everything looks cheap.
3. **One accent colour, used for one job.** The accent is a construction signal: high-vis yellow (Buildots, Arcol), construction orange (Doxel, Motif) or lime (Part3).
4. **A custom-feeling typeface** is the main source of identity: Telegraf, Mori, Pilat, Barnum, Knockout, Sharp Grotesk. Nobody good uses only a default.
5. **Huge vertical space** (120–160px) between sections, with dense detail inside them.
6. **Dark and light sections alternate** to set rhythm, instead of every section using the same split.

---

## Rules for Samofin pages

The stylesheet `src/partials/style.css` implements these rules as shared components: `.hero`, `.stage` + `.window` (product view on a dot grid), `.sec.night`, `.sec.signal`, `.two`, `.facts`, `.steps`, `.rows`, `.qa`, `.data`. Build new pages from them instead of adding page-specific styles.

### Type
- **Display and body:** Host Grotesk (OFL, self-host in `src/fonts/`). Headlines at weight 400, body at 400, emphasis at 600. Never use 700+ for headlines.
- **Data:** Fragment Mono (OFL), only for file names, versions (`V4`), paths, timestamps and log lines. Never use it for labels, nav or headings.
- Headline sizes: hero `clamp(40px, 5.5vw, 72px)`, line-height 1.05, letter-spacing −0.02em. Section h2 `clamp(30px, 3.4vw, 44px)`, line-height 1.1. Body 18px / 1.6. Small text 15px. Nothing under 13px.
- Sentence case everywhere. No uppercase labels except the language switch.
- Section headlines run at most 2 lines on desktop. The hero headline may run 3. If one runs longer, shorten the copy, not the font size.

### Colour
| Token | Hex | Use |
|---|---|---|
| `--ink` | `#161616` | Text, rules, dark sections |
| `--paper` | `#FAFAF8` | Page background (near-white, not cream) |
| `--night` | `#0F1C1A` | Dark sections (green-black, related to the logo teal) |
| `--grey` | `#6B6B66` | Secondary text |
| `--rule` | `#E2E2DD` | Hairlines on paper |
| `--signal` | `#E4F222` | High-vis yellow: primary button fill and the one highlight band. Text on it is always `--ink`. |

- `--signal` appears at most **twice per screen**. If you reach for it a third time, use ink instead.
- Product screenshots and photos supply the other colours. The UI itself stays ink, paper and night.
- The logo keeps its own navy and teal. Don't spread teal into the UI.
- Never use gradients. Shadows only on product screenshots: `0 1px 2px rgb(0 0 0 / .06), 0 12px 40px rgb(0 0 0 / .08)`.

### Layout
- Content width 1200px max, with a text column of 640px max. Gutters are `clamp(20px, 5vw, 64px)`.
- **Hero:** headline and one paragraph left-aligned, the primary button (`--signal`) and a quiet secondary link, then **the product at full content width**. The product here means a real view of the connector log or the Forma → site folder mapping. Leading with the problem is allowed, but only as a real artefact (for example a drawing list where the site is behind), not a diagram of boxes.
- Alternate section backgrounds paper → night → paper. Each page has at least one `--night` section.
- No two consecutive sections share the same layout. Pick from: full-width media, text over media, two columns with text and artefact, a numbered list, and a plain FAQ list.
- Maximum 3 items in any row of cards or points.
- Faint dot-grid (`--rule` dots, 24px pitch) is allowed as the background behind product images only.

### Spacing (8px base)
- Between sections: `clamp(96px, 12vw, 160px)`.
- Section heading to its content: 48px. Paragraph to paragraph: 24px. Heading to its paragraph: 20px.
- Hero headline to product image: 64px.
- Buttons: 14px × 22px padding, radius 6px, 16px text at weight 600. No pills, no glow. Hover darkens the fill by one step.

### Imagery
- Use real product screens (log, folder mapping, version history) at real size, or real photos of Icelandic or Nordic sites that we have the rights to.
- Make photos greyscale or darken them, so `--signal` stays the only strong colour.
- No illustrations of people, no 3D blobs, no icons-in-circles.

### Motion
- At most one animated element per page. On the home page that is the explainer video. Respect `prefers-reduced-motion`.

### Checklist before shipping a page
1. Is there anything from the bans list?
2. Does the hero show a real artefact at large size?
3. Does `--signal` appear more than twice on any one screen?
4. Do any two neighbouring sections use the same layout?
5. Is anything set in mono that isn't a file, version, path or time?
6. Would the page still make sense with another company's logo on it? If yes, it isn't specific enough.
