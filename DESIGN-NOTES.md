# Warmenzacht: design notes (draft 2, 2026-12-08)

## Design cue (law 6): the client's own reference
The brief's design-cue file arrived as a screenshot uploaded through the Merritt console
(`merritt-studio/uploads/warmenzacht/mxep0ujq-valara_screenshot.jpeg`). It shows a homeware shop
called "Valara". Schyler's instruction: **follow its aesthetic.** Draft 2 does that, and replaces
draft 1's linen-cupboard concept (built before the cue was reachable; see git history `2003af7`).

**The reference's grammar, and where each part landed:**

| Valara device | Warmenzacht component |
|---|---|
| Dark brown utility bar: free shipping, returns, secure payment, language | `.util`: free shipping from €150, 14-day cooling-off, secure payment, NL/EN |
| Cream masthead: centred monogram, wide-tracked serif wordmark, dotted tagline, italic slogan between hairlines, menu left, icons right | `.mast`: W monogram with a small cotton-boll sprig (our own mark, not the V-leaf), WARMENZACHT, "Wonen • Slapen • Verzorgen", *Thuis, maar dan zachter.* ("Home, only softer.") |
| Uppercase category row with an underline on the active item | `.cats`: sticky, scrolls sideways on phones, and shows a small basket once the masthead scrolls away |
| Full-width warm photo hero, light serif headline, italic subline, square brown button with arrow | `.hero` (on phones the photo sits above the text instead of under it) |
| Four-up promise strip with line icons | `.promise` |
| Three photo tiles with cream caption panels and an arrow | `.tiles`: Slapen / Bad & verzorging / Wonen & sfeer (Sleep / Bath & care / Living & mood); each one filters the collection |
| "Popular Categories" between long hairlines, with round thumbnails | `.circles`. **These are also the collection filter** (radio inputs, so they work with JS off) |

**Palette, pixel-sampled from the screenshot:**
- Utility bar and footer `#533722`
- Header cream `#F4EBE4`, page ground `#FAF5F2`
- Ink `#221912`
- Button caramel `#744416`
- Logo bronze `#623F21`
- Hairline `#8C7F77`

Chart marks use `#8F4A12`, because the button caramel fails the dataviz chroma floor (0.088 < 0.1).
Type is the system serif at weight 400 (the reference's headings are light, not bold) plus the system
sans for apparatus. No font requests (Law 3).

## Photography
- **Source:** [Burst by Shopify](https://www.shopify.com/stock-photos). Licence ("Burst Some Rights
  Reserved"): free for commercial use, may be modified, no attribution required, photos may not be
  resold as photos. Read on 2026-12-08.
- **Why stock:** there is no local image model (4 GB GPU) and no paid image-API key. Unsplash and Pexels
  refuse scripted access. Burst's shoots come in series (several angles of the same towels, candle or
  robe), which gives honest 3–5 views per product.
- **One grade for every photo** (`warm` white balance, lifted warm blacks, cream highlights, −16%
  saturation) so that mixed sources read as one shoot, like the reference. Bright originals get a
  lighter grade.
- **Files:** WebP at 160/600/1200 (products), 600/1000 (tiles), 240 (circles), 800/1600 (hero).
  3.7 MB total, lazy-loaded below the fold. Hero is 41 KB.
- **Labelling:** illustrative until the client's product photography arrives, and labelled that way in
  the footer credit line. Sources are listed at the end of this file.

## What is real and what is illustrative
- **Catalogue:** 12 sample products across Plaids / Bedlinnen / Bad / Verzorging / Wonen / Keuken,
  shaped by the reference's range (home, bedding and textiles, beauty and care). Names, prices,
  specs, costs and stock are samples. **Replace with the client's list.**
- **Payments:** test-only. "Bestellen en betalen" ("order and pay") leads to a labelled test step.
  Nothing is charged.

## Live element (law 4)
Current weather in **De Bilt** (Open-Meteo; keyless, CC BY 4.0, credited on the page) in a cream
panel under the hero button, with a pick driven by the feels-like temperature (≤4 °C throw, ≤12 °C
candle, ≤18 °C cushions, otherwise linen). Seeded values are in the markup. End states: green "Live
· hh:mm" or amber "Indicatieve waarden" ("indicative values"). Orders and withdrawals placed in the
shop appear in the Linnenboek **live**, across tabs.

## Scope coverage (brief → build)
| Brief asks | Draft 2 |
|---|---|
| Gallery of products, 3–5 pictures each | 12 products, 3–5 photos each. The card shows a second photo on hover. The product page is a swipe gallery with thumbnails, prev/next and arrow keys, and it also works with JS off (`:target`). |
| Cart and checkout | Basket drawer; checkout with NL/BE/DE postcodes, standard/evening delivery, iDEAL \| Wero / card / Bancontact / Klarna, and a VAT split. |
| Secure payments | Demo: test step. **Production: Mollie hosted checkout** (Dutch-first methods; card and bank data never touch our server, PCI SAQ-A; status by webhook). Stripe Checkout is the alternative. |
| Back office: sales, profits, shipping, returns | `beheer/` (Het Linnenboek, same palette): KPIs, revenue chart, profit build-up, order and shipping flow with tracking, returns flow, stock cover with reorder flags, CSV export. |
| Dutch law | **Herroepingsknop** (one-click withdrawal button, required since 25 June 2026): `#ontbinden`, linked from the order confirmation, the menu and the footer, and feeding the returns ledger. Prices incl. 21% VAT, 14-day cooling-off period. |

## Facts to confirm with the client before production
- **Legal and contact details:** KvK (Chamber of Commerce) number, VAT number, trading address and a
  service contact. All are required on a Dutch webshop; the footer currently says "volgen bij
  livegang" ("to follow at launch").
- **Catalogue:** the real product list, prices, unit costs and photos.
- **Shipping:** carrier and rates, free-shipping threshold (the reference says €50; this draft uses €150
  as a sample), whether evening delivery is offered.
- **Returns:** who pays return shipping.
- **Payments:** whether Klarna is offered.
- **Languages:** NL+EN is built.
- **Entity:** "LLC" in the brief; a Dutch business would normally be a BV or eenmanszaak (sole
  proprietorship).

## Gate evidence (draft 2)
- **Width law:** pass at 390/834/1280 on store, product page, basket, checkout and back office
  (Chromium). WebKit can't run on this box (missing system libraries). **Verify on Schyler's iPad
  Safari.**
- **axe-core:** 0 violations across 3 widths × 5 states.
- **impeccable 3.3.1:** 0 hard-fail findings; exceptions are documented in `.impeccable/config.json`.
- **CWV** (390, 4× CPU, slow network, 3 runs): LCP ≈ 0.54 s (hero image, preloaded) · CLS ≤ 0.003,
  flat through a full scroll cycle · tap-to-frame ≈ 32 ms.
- **JS off:** 12 cards, product pages open and keep their images, category filters work.
- **Reduced motion:** 0 animations, 0 hidden reveals.
- **Feed blocked:** amber, seeded 6°. **Feed live:** green.
- **Dataviz six-check** on the chart colour `#8F4A12` against `#FFFDFB`: pass.

## Kit learnings (carried from draft 1, for the console lead)
1. `overflow:hidden` on a section freezes `animation-timeline:view()` reveals inside it, because the
   section becomes the timeline's scroll container. Use `overflow:clip`.
2. Anchor ornaments with `top`, not `bottom`. Bottom anchors shift during streamed paint (measured
   CLS 0.129 → 0.002).
3. (new) `pkill -f "<pattern>"` run inside a shell whose own command line contains the pattern kills
   that shell (exit 144). Use a bracketed pattern such as `http.server 873[2]`.

## Photo sources (Burst by Shopify)
- https://www.shopify.com/stock-photos/photos/amber-beard-oil-bottle
- https://www.shopify.com/stock-photos/photos/bathrobe-on-bathroom-door
- https://www.shopify.com/stock-photos/photos/bedroom-bed-with-brown-throw-pillows
- https://www.shopify.com/stock-photos/photos/bedroom-side-table-light
- https://www.shopify.com/stock-photos/photos/book-in-bedroom
- https://www.shopify.com/stock-photos/photos/candle-burning
- https://www.shopify.com/stock-photos/photos/candle-light
- https://www.shopify.com/stock-photos/photos/candle-lit-at-spa
- https://www.shopify.com/stock-photos/photos/candles-and-spa-towels
- https://www.shopify.com/stock-photos/photos/close-up-of-a-white-sheets-and-pillow-on-a-cozy-bed
- https://www.shopify.com/stock-photos/photos/couples-hotel-bath-robes-on-holiday
- https://www.shopify.com/stock-photos/photos/cozy-light-pink-bed-scene
- https://www.shopify.com/stock-photos/photos/diy-jar-candle
- https://www.shopify.com/stock-photos/photos/folded-dusty-blue-and-pink-towels
- https://www.shopify.com/stock-photos/photos/folded-towels-placed-on-couch
- https://www.shopify.com/stock-photos/photos/hand-and-a-glass-jar-of-hand-cream
- https://www.shopify.com/stock-photos/photos/hand-holding-a-white-pump-bottle
- https://www.shopify.com/stock-photos/photos/hand-holds-a-stainer-from-a-cup-of-tea
- https://www.shopify.com/stock-photos/photos/hand-lather-lotion-on-in-front-of-a-beige-background
- https://www.shopify.com/stock-photos/photos/hands-grip-a-thick-wool-blanket
- https://www.shopify.com/stock-photos/photos/hands-lathered-in-hand-cream-against-beige-background
- https://www.shopify.com/stock-photos/photos/hotel-toiletries
- https://www.shopify.com/stock-photos/photos/loftstyle-bedroom-with-throw-pillows
- https://www.shopify.com/stock-photos/photos/metal-strainer-with-loose-tea-next-to-a-tea-towel
- https://www.shopify.com/stock-photos/photos/neatly-folded-towels-placed-on-a-bed
- https://www.shopify.com/stock-photos/photos/oil-dripping-into-jar
- https://www.shopify.com/stock-photos/photos/spa-candle-towel-and-stones
- https://www.shopify.com/stock-photos/photos/top-view-of-a-tea-towel-and-container-holding-grain
- https://www.shopify.com/stock-photos/photos/unmade-dusty-pink-bedding
- https://www.shopify.com/stock-photos/photos/white-pillows-and-sheets-of-a-bed-unmade
- https://www.shopify.com/stock-photos/photos/white-pillows-and-sheets-on-an-unmade-bed
- https://www.shopify.com/stock-photos/photos/white-pump-bottle-sits-on-a-white-porcelain-sink
- https://www.shopify.com/stock-photos/photos/woman-relaxes-at-hotel
- https://www.shopify.com/stock-photos/photos/wood-wick-candle-from-above
- https://www.shopify.com/stock-photos/photos/wood-wick-jar-candle
- https://www.shopify.com/stock-photos/photos/wooden-cutlery-on-linen
