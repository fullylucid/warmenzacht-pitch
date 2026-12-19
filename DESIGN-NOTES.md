# Warmenzacht: design notes (draft 4, 2026-12-08)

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

## Catalogue (draft 3): the client's supplier sheet
Source: `merritt-studio/uploads/warmenzacht/mxf3kb7t-warmenzacht_supplier_source_-_Sheet1.pdf` (Google Sheets export,
one page, received 2026-12-08). It came with a directive: launch with **7 blankets on next-day delivery within
the Netherlands** (Hugg, Sugar, Cotton Bee, Heaven Soft, Sweet Dreams, Soft & Cozy, Lama); **everything else
shows a 5–7 day window.** Draft 3 replaces draft 2's 12 invented samples with the supplier's range.

**How the sheet became a shop (40 products):**
- One row per article and size in the sheet becomes one product with size options in the shop. For example,
  Every Day single and double duvet covers become one duvet cover in 150 × 200 and 200 × 220. Royal 3/4/5-piece
  becomes one set with three options. Towels come in 30 × 50 / 50 × 90 / 70 × 140, and robes in S/M · L/XL · XXL.
- Categories follow the sheet's sections: Plaids, Bedlinnen (bed linen, which also holds the one bedspread),
  Dekbedden (duvets, plus the pillow), Beschermers (protectors), Sierkussens (cushions), Handdoeken (towels),
  Badjassen (bathrobes). **Morgen in huis** (next-day) is an extra filter circle. It works through a `morgen`
  token on the 7 cards' `data-cat`, so it also works with JS off.
- Cyrillic cells were translated (RELAX/BALANCE/SILVER GUARD duvets, the bed cover, the LUX colours, the
  TREASURE/CHIC/CLASSIC robes). Copy states only what the sheet says, plus plainly true material properties.
  "Eco wool" is described as 100% polyester and "eco rabbit fur" as faux fur, so no customer is misled.
  Silver Guard's silver-ion finish is stated **without** any antibacterial or health claim.
- **Prices:** the list carries the client's purchase prices (excl. VAT) but no selling prices. The shop shows
  **indicative** selling prices derived from them with a placeholder markup, rounded to x,95. A dearer size never gets
  the same or a lower price. **This repo and the site are public**, so the purchase prices and the markup stay in the
  private authoring source. The Linnenboek runs on sample costs until it sits behind a login (one switch,
  `REAL_COSTS=1`).

**Delivery windows** (directive above):
- **Card:** "Morgen in huis" (caramel, clock icon) or "Levertijd 5–7 dagen".
- **Product page:** a delivery panel above the description, plus a `Levering` spec row.
- **Basket and checkout:** each line shows its own window. The Standard delivery option names this basket's
  window: all next-day → "Morgen in huis"; mixed → "Deels morgen, de rest binnen 5–7 dagen"; otherwise
  "5–7 dagen".
- **Netherlands only** (Zach, 2026-12-15, via the studio lead: no delivery to Belgium or Germany). Checkout has no
  country choice, only "We bezorgen binnen Nederland"; the promise strip says "Bezorging in NL" and the 5–7 day panel
  "Bezorgd in heel Nederland". The Linnenboek seeds Dutch towns only and picks PostNL or DHL without regard to country.
- **Order record:** each order carries `eta` (`next` / `mixed` / `std`; an `abroad` order saved before 2026-12-15 is re-read from its lines) and each line its own.
- **Linnenboek:** unshipped orders show the promise and a **deliver-by date** (next-day +1 day, otherwise +7).
  The "To ship" KPI counts how many orders are next-day. The stock table flags the 7 next-day lines, because a
  stock-out there breaks the promise. The CSV gains `delivery` and `due_by`.
- **Copy elsewhere:** promise strip ("Morgen in huis · zeven plaids, binnen Nederland"), the service block, and
  the weather pick, which now chooses a next-day throw by warmth: ≤3 °C Heaven Soft (700 g/m²), ≤7 Soft & Cozy,
  ≤11 Sweet Dreams, ≤15 Lama, otherwise Cotton Bee. The checkout's old "1–2 werkdagen" (1–2 working days) is gone.

**The supplier deck** (the manufacturer's 2026 catalogue, 48 pages, uploaded through the Merritt console on 2026-12-08;
the manufacturer is not named here because the repo is public). Rule from the
directive: the **list is the master**. A deck item is used only if it matches a list item, it always carries the
**list's** name, and deck items that aren't on the list are ignored. The deck's contribution is kept as a separate layer
in the authoring source, on top of the list data, so each fact can be traced to its source.
- **Matched (39 of 40)**, often under another name: Coral fleece blankets → Hugg · Outdoor polar fleece → Sugar ·
  Cotton blankets → Cotton Bee · Mix & Match → Every Day ×4 · Lazy Morning → Lazy Time ×2 · Royal Linen → Royal ·
  VIVA → Sprei Doubleface · Wool quilt → Dekbed Wol · Design Sherpa → Plaid Sherpa · Design deco cushion → Sierkussen
  Accent · Bella Bath → Bella · Paola · Carla · unnamed waffle bathrobe → Badjas Merilin · the rest under the same name.
- **Name trap:** the deck's own "ACCENT" is a satin **pillowcase set**, a different product from the list's Accent
  (a printed velvet cushion), so it is ignored. The list's Accent matches the deck's "Design" cushion.
- **Not in the deck at all:** Matrasbeschermer Kids. Its 3 photos are Burst stock showing the setting (cot,
  white sheet), not the product.
- **Ignored (not on the list):** Sferra, Amber, Elegant, Eco Fox Fur, Nature towels, the rabbit-fur and Lama
  45 × 45 deco cushions as separate items, Hotel Line, 90 × 200 flat sheet, 70 × 70 pillow protector, Mystic
  100 × 150, kids' Classic sizes.
- **What the deck added:** colour names for 31 products (now selectable), real product photos, descriptions
  (Sugar for outdoors, wool cool in summer and warm in winter, Balance a four-season duvet, protectors noiseless),
  OEKO-TEX Standard 100 where the deck shows the badge (Every Day, Royal, Cotton Bee, Bellissima, Bella, Merilin
  robe, Chic; shown as "getest op schadelijke stoffen", tested for harmful substances), and recycled polyester where it says so.
  It also settled two questions from the list: the **Every Day fitted sheet** comes in 90/160/200 × 200 (three
  sizes for the three prices), and **Relax vs Balance** differ (Relax: peach-touch special weave; Balance:
  embossed, four seasons).

**Read from the list and deck together, needing the client's confirmation:**
- **Selling prices** (indicative until set).
- **Fitted sheet 180 × 200** is in the list without a price and isn't in the deck, so it is left out for now.
- **Colour count list ≠ deck** (the shop shows the deck's colours): Every Day 12 vs 11 · Royal 7 vs 5 · Hugg 6 vs 7 ·
  Sweet Dreams 6 vs 7 · Sugar 6 vs 7 · Cotton Bee 4 vs 5 · Mystic 8 vs 9 · Bellissima 4 vs 5 · Classic 10 vs 12.
  Which colours does the client actually buy?
- **Spec conflicts (the list wins on the site):** Lama 300 vs 320 g/m² · Sweet Dreams 400 vs 460 · Soft & Cozy 450 vs
  460 (EN) / 500 (BG) · Bellissima 500 vs 450 · waffle towel 300 vs 280 · Lama cushion 50 × 50 vs 45 × 45 ·
  Royal duvet covers (list 150 × 200 / 200 × 220; deck 150 × 210 / "220 × 240") · Doubleface bedspread (list
  150 × 240 / 220 × 240; deck VIVA 150 × 200 / 200 × 215).
- **Bella · Paola · Carla:** the deck shows only "Bella Bath", in mint, powder and beige (3, matching the list's
  count), so those are the selectable colours. What are Paola and Carla?
- **Designs:** the deck shows 4 Sherpa and 4 Accent designs, and 6 VIVA bedspread designs. The list says 7, 12 and
  12 colour combinations.
- **OEKO-TEX:** certificate numbers are needed before the badge claim goes live.
- **Doubleface bedspread:** the list says "IN STOCK END OF THE YEAR". It shows 5–7 days per the directive, which
  over-promises if it sells before stock lands.
- **Boho / Merilin / Bellissima / Mystic / Betty:** the deck's photos show the difference (relief patterns); the
  shop names Merilin's floral and Betty's herringbone relief. Boho and Bellissima both read as thick terry.
- **Sierkussen Lama** (cushion) shares a name with the next-day Plaid Lama but is **5–7 days**. The directive
  names blankets only.
- **Next-day details:** order cut-off time and weekends.
  Mixed baskets are shown as arriving partly tomorrow; confirm split shipments (and their cost) are intended.
- **Gaps in the list's numbering** (rows 8, 9, 22, 25, 28, 38): deliberately dropped, or missing?

## Client answers (Zach on the console form, recorded 2026-12-16, applied 2026-12-18)
Processed from the studio lead's record (ledger 619819). These settle several questions in the catalogue list above.
- **Contact (Q4):** service@warmenzacht.nl, in the service block ("Vragen?") and the footer. No phone number.
- **Business form (Q5):** eenmanszaak (sole trader), in the footer line. The demo has no terms page or invoice yet;
  both must say it when written, with the KvK number, VAT number and the address (Q3, still open).
- **Shipping (Q12, Q13):** standard delivery €6.95, the only option; evening delivery is gone from checkout and from
  the Linnenboek's seeded orders. Orders saved earlier with evening delivery still show it by name.
- **Two parcels (Q10, as built):** the Linnenboek now costs a mixed order as two carrier parcels (€5.25 each).
- **Returns (Q15, Q16):** Warmenzacht pays the return postage when the item goes back to the trading address within
  14 days of withdrawing (the service block and the withdrawal confirmation say so). How it pays (a prepaid
  label or a refund of the postage) is not settled.
- **Doubleface bedspread (Q65):** "Binnenkort verkrijgbaar" / "Coming soon" on the card, the delivery panel and the
  spec row, and it cannot be ordered: the button is disabled and an older basket line for it is dropped. The
  Linnenboek shows it as "Binnenkort" with 0 in stock and seeds no orders for it.
- **Colours (Q67–Q75):** all catalogue colours, which is what the shop already offered for the nine products.
- **Sizes (Q81–Q83):** Lama cushion 45 × 45; Royal duvet covers 150 × 210 (3-piece) and 220 × 240 (4-piece);
  Doubleface 150 × 200 and 200 × 215. Prices per option are unchanged.
- **Designs (Q84–Q86):** only what the catalogue shows. A "Dessin" choice with a swatch per design: Sherpa 4 (Ruit,
  Mozaïek, Streep, Salie), Accent 4 (Granaatappel, Kaki, Paarse bloem, Groen blad), Doubleface 6 (Harlekijn,
  Ornament, Zigzag, Ginkgo, Paisley, Bloemen). The catalogue numbers the designs; the names are ours, from what
  each print shows. Picking a design moves the gallery to its photo. The deck photographs only the Doubleface's
  Zigzag, so the other five come from the deck's print strips: a fourth gallery image shows all six. Swatches:
  `img/p/<sku>-d<n>-96.webp`.
- **Confirmed as built:** Dutch and English (Q6), Klarna (Q17), Lama cushion 5–7 days (Q64), the skipped list rows were
  dropped on purpose (Q66), photo permission in writing (Q87).
- **Still open:** Q3 address, Q8 weekend orders, Q14 free-shipping amount (€150 stays a sample), Q18 payment
  provider, Q59, Q61, Q63, and Q62 (Merilin: Zach says the catalogue's hooded waffle robe is not Merilin; the shop
  is unchanged until the lead has his answer).

## Copy (2026-12-15, Zach's direction): a luxury shop, not a wholesale catalogue
- **No weight and no packaging** anywhere a customer looks: not in the spec list, the card line, the description or
  the alt text. The list's g/m² and packaging data stay in the private authoring source.
- **Plain words for the supplier's terms:** rPET → recycled polyester · Watersave, babyface, "special weave" → dropped ·
  4D nano filling → light, airy fibre filling · peach touch → peach-soft · laminated → backed with · eco wool →
  wool-look fleece · corner depth → "Past op: matrassen tot 25 cm dik" (Fits) · "per the supplier" → dropped.
- **Kept on purpose:** fibre composition (100% katoen, 100% polyester): EU Regulation 1007/2011 requires it before a
  distance sale. Thread count, because shoppers for bed linen look for it.
- **Colour counts** were removed where the text and the colour choices disagreed (Every Day says twelve and shows 11;
  Mystic 8 vs 9; Bellissima 4 vs 5; Classic 10 vs 12). The question to the client stands (above).
- **OEKO-TEX** now reads as a plain claim, so the certificate numbers (above) gate it going live.
- The demo line in the footer still names the supplier list; it goes with the rest of the demo labelling at launch.
- **Hero (2026-12-18, Zach picked line A of three):** "Essentials, / in hun zachtste vorm." (EN "Essentials, / in
  their softest form.") with "Plaids, bedlinnen en badtextiel, gekozen op hoe ze voelen." (EN "Throws, bed linen and
  bath, chosen for how they feel."). The heading box went from 16ch to 20ch and the phone size from 11vw to 10vw so
  it stays two lines from 360 px up, in both languages; the subline uses `text-wrap: pretty` so no word sits alone.

## Photography
- **Product photos: the supplier's own**, taken from the deck's embedded images (322 extracted; cutouts
  recombined with their masks onto cream). **Not colour-graded**, so a customer choosing "Mosterd" (mustard) sees
  the real colour. The deck has 1–7 photos per product; to reach 3–5 views, some views are detail crops of the same
  photo (fabric, label, piping), labelled as close-ups in the alt text. Product cutouts are **padded** onto their
  own cream background rather than cropped, so the whole cushion or towel stack stays in frame. Many sources are
  smaller than 1200 px; the 1200 w files are upscaled, and **higher-resolution originals from the supplier would
  sharpen the product pages.**
- **Category circles, homepage tiles, the story image:** also from the deck.
- **Stock (Burst by Shopify)**, only where the deck has nothing: the hero (bedroom) and Matrasbeschermer Kids
  (3 views of the setting). Licence ("Burst Some Rights Reserved"): free commercial use, may be modified, no
  attribution required (read 2026-12-08). These keep draft 2's warm grade.
- **Files:** WebP at 160/600/1200 (products), 600/1000 (tiles), 240 (circles), 800/1600 (hero); 14 MB in total,
  but a page view loads only what it shows (lazy). The grid uses the 600s, and a product page loads its 3–5 1200s.
- **Rights:** the deck is the supplier's catalogue, supplied by the client for this shop. Confirm the supplier
  allows resellers to use its imagery (usual, but put it in writing).

## Motion (draft 4): scroll reveal and scroll fade
Pure CSS on the view timeline (DESIGN-STANDARD §5.1); no script; Safari 26+, Chrome and Edge run it, others simply
show the page.
- **What moves:** product cards, homepage tiles and the story image rise in (40 px, 97% scale → in place). Section
  headings, the filter circles, the promise strip, the story copy and the service column lift in (20 px).
- **How they leave:** everything fades and drifts up 16 px as it slides under the sticky category bar. The
  second timeline is inset 64 px at the top for the bar. The hero text fades as you scroll past it.
- **Ranges use `cover`, not `entry`:** every element reveals over the same scroll distance (about a fifth of the
  viewport). With `entry`, a one-line heading finished its reveal within 40 px and read as a pop.
- **Stagger:** later columns in a product row trail a little (2/3/4 columns by width). Sibling text (promise
  strip, service list, story copy) steps in up to 4 beats.
- **Hard switch:** all of it sits inside `prefers-reduced-motion: no-preference` and `@supports
  (animation-timeline: view())`. Reduced motion or no support means the static page, fully visible.
  Opacity and transform only, so no layout shift.
- **Test note:** scripted checks must scroll with `behavior:'instant'`. `html{scroll-behavior:smooth}` otherwise
  leaves the page mid-scroll when values are read.
- **Measured (Chromium):** a card entering at the bottom edge sits at 0.26 opacity, the next column at 0. In view:
  1.0. Bottom edge 150 px from the top: 0.31; at 90 px: 0.13. **Verify the feel on Schyler's iPad** (A12X, Safari
  26.5): Safari may run these on the main thread.

## What is real and what is illustrative
- **Real:** the 40 products, their materials and sizes (the list); colour
  names, descriptions and product photos (the deck); and the delivery windows (client directive).
- **Illustrative:** selling prices (indicative), the Linnenboek's unit costs (sample values: the real purchase
  prices stay out of this public demo), the hero and kids-protector stock photos, stock levels, seeded orders, and
  carrier and fee rates.
- **Payments:** test-only. "Bestellen en betalen" ("order and pay") leads to a labelled test step.
  Nothing is charged.

## Live element (law 4)
Current weather in **De Bilt** (Open-Meteo; keyless, CC BY 4.0, credited on the page) in a cream
panel under the hero button, with a next-day throw picked by the feels-like temperature (≤3 °C Heaven Soft,
≤7 Soft & Cozy, ≤11 Sweet Dreams, ≤15 Lama, otherwise Cotton Bee). Seeded values are in the markup. End states: green "Live
· hh:mm" or amber "Indicatieve waarden" ("indicative values"). Orders and withdrawals placed in the
shop appear in the Linnenboek **live**, across tabs.

## Scope coverage (brief → build)
| Brief asks | Draft 3 |
|---|---|
| Gallery of products, 3–5 pictures each | 40 products from the supplier list, 3–5 views each, from the supplier's own photos (one product uses stock). The card shows a second photo on hover. The product page is a swipe gallery with thumbnails, prev/next and arrow keys, and it also works with JS off (`:target`). |
| Cart and checkout | Basket drawer; checkout with Dutch postcodes, standard/evening delivery, iDEAL \| Wero / card / Klarna (Bancontact removed 2026-12-15 with Belgian delivery), and a VAT split. |
| Secure payments | Demo: test step. **Production: Mollie hosted checkout** (Dutch-first methods; card and bank data never touch our server, PCI SAQ-A; status by webhook). Stripe Checkout is the alternative. |
| Back office: sales, profits, shipping, returns | `beheer/` (Het Linnenboek, same palette): KPIs, revenue chart, profit build-up, order and shipping flow with tracking, returns flow, stock cover with reorder flags, CSV export. |
| Dutch law | **Herroepingsknop** (one-click withdrawal button, required since 25 June 2026): `#ontbinden`, linked from the order confirmation, the menu and the footer, and feeding the returns ledger. Prices incl. 21% VAT, 14-day cooling-off period. |

## Facts to confirm with the client before production
- **Legal and contact details:** KvK (Chamber of Commerce) number, VAT number and trading address (the service
  contact and the business form are answered, above). All are required on a Dutch webshop; the footer currently says "volgen bij
  livegang" ("to follow at launch").
- **Catalogue:** selling prices, plus the list/deck questions above.
- **Shipping:** carrier, and the free-shipping threshold (the reference says €50; this draft uses €150
  as a sample). Rate and evening delivery are answered (above).
- **Returns:** answered (Warmenzacht pays, above); how it pays is open.
- **Payments:** Klarna is answered (yes); the payment provider is open.
- **Languages:** NL+EN is built.
- **Entity:** "LLC" in the brief; a Dutch business would normally be a BV or eenmanszaak (sole
  proprietorship).

## Gate evidence (draft 3, re-run for draft 4)
- **Width law:** pass at 390/834/1280 on the store, the next-day and 12-colour product pages, the 4-size product
  page, basket, checkout and back office (Chromium). WebKit can't run on this box. **Verify on Schyler's iPad Safari.**
- **axe-core:** 0 violations across 3 widths × 6 states (store, 2 product pages, basket, checkout, back office).
- **impeccable 3.3.1:** 0 hard-fail findings; only the documented exception classes (`.impeccable/config.json`).
- **CWV** (390, 4× CPU, slow network, 3 runs): LCP ≈ 0.53 s · CLS ≤ 0.009, flat through a full scroll · tap ≈ 50 ms.
- **End-to-end:** 7 next-day cards and the 33 others at 5–7 days. The "Morgen in huis" filter shows exactly the 7.
  The basket shows a window per line; checkout shows mixed / next correctly (re-run 2026-12-15 for NL-only delivery). The order carries
  `eta` per order and per line; the Linnenboek shows the promise, deliver-by date and next-day count, live.
- **JS off:** 40 cards, product pages open and keep their images, category filters work.
- **Reduced motion:** 0 animations, 0 hidden reveals (121 scroll-linked animations run with motion allowed).
  **Feed blocked:** amber, seeded 6°. **Feed live:** green.
- **Draft 4 re-run:** CWV LCP ≈ 0.54 s · CLS 0.008 flat through a full scroll with motion on · tap ≈ 51 ms; axe 0;
  width law pass; e2e pass; impeccable unchanged.
- **Page weight:** index.html 364 KB (49 KB gzipped) for 40 inline product pages.

## Kit learnings (carried from draft 1, for the console lead)
1. `overflow:hidden` on a section freezes `animation-timeline:view()` reveals inside it, because the
   section becomes the timeline's scroll container. Use `overflow:clip`.
2. Anchor ornaments with `top`, not `bottom`. Bottom anchors shift during streamed paint (measured
   CLS 0.129 → 0.002).
3. (new) `pkill -f "<pattern>"` run inside a shell whose own command line contains the pattern kills
   that shell (exit 144). Use a bracketed pattern such as `http.server 873[2]`.

## Photo sources
- **Supplier deck** (product photos, circles, tiles, story): the manufacturer's 2026 catalogue, supplied by the
  client. The per-product picks are recorded in the private authoring source; the images are in `img/`.
- **Burst by Shopify** (hero, Matrasbeschermer Kids):
  - https://www.shopify.com/stock-photos/photos/bedroom-side-table-light
  - https://www.shopify.com/stock-photos/photos/baby-toes
  - https://www.shopify.com/stock-photos/photos/small-feet-of-a-baby-on-a-white-sheet
  - https://www.shopify.com/stock-photos/photos/tiny-white-baby-shoes-on-white-sheet
