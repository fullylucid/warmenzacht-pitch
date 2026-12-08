# Warmenzacht: design notes (draft 1, 2026-12-08)

## Materials at intake
- **Current site:** warmenzacht.nl was registered 2026-11-23 (SIDN; reseller Yourhosting) and serves
  only a parking page. There was nothing to extract from it.
- **`library/`:** empty. **Specimen sheet:** empty `media/` folder only.
- **Design-cue notes:** `file:///Users/zacharyrung/Downloads/valara%20screenshot.html` is a path on
  Zach's Mac, so this box cannot open it. Requested: upload it (plus its `_files/` folder, or a
  screenshot) to `library/`, or send the original URL. **When it arrives, the skin is re-derived from
  it**: every colour and type choice lives in the `:root` role tokens of `index.html`.

## The object (law 6, from-scratch clause): the site IS the Dutch linen cupboard, marked like a merklap
The client owns one thing so far: the name. *Warm en zacht* means "warm and soft". The Dutch household
object that carries that promise is the **linnenkast** (linen cupboard), with its linen **marked** in
red cross-stitch. Girls learned the letters and numerals for that marking on a **merklap** sampler:
red silk on undyed linen (examples at Museum De Lakenhal and Centraal Museum).

| Object device | Site component |
|---|---|
| Oak cupboard, doors opening onto shelves of folded linen | Oak header and footer. Hero `.kast`: the doors swing open once (the page's one hero moment), and each stack links to its product. |
| Folded stacks on a shelf | Product renders `.v-stack`, standing on an oak shelf (`.floor`) |
| Red cross-stitch on linen | Crest (a stitched W), product numbers "Nº 01", the single stitched ornament (a tulip pot plus border, reused by cropping) |
| Linen marked for the household inventory | The stitched number is the article mark. The back office is **Het Linnenboek** (the linen ledger). |
| Running stitch along a hem | `.stitch` dividers |
| Sewn-in woven label | Product spec label `.wlab`, the woven-label image view `.wlabel`, footer badges `.hallmark` |

Palette: undyed linen `#F1EBE0`/`#E7DECF`, bleached linen `#FBF8F3`, oak `#2E2219`/`#3D2D22`,
merk red `#A3302A`, wool camel `#B98A57`. Type: system serif for names, prices and headings; system
sans for everything else. No font requests.

## What is real and what is illustrative
- **Product category inferred from the name:** textiles (throws, bath, bed, living, kitchen). The
  brief says only "luxury household items". **Confirm with the client.**
- **The 8 products, prices, unit costs, stock and shipping rates are samples.** The demo credit line
  says so.
- **Product images are drawn in CSS** (8 weave patterns × folded, close-up, label, rolled and size
  views, 3–5 per product). They are honest stand-ins that show the gallery mechanics, and the client's
  photography drops into the same `.slide` slots. They are not photos and are not presented as photos.
- **Payments are test-only.** "Bestellen en betalen" ("order and pay") leads to a clearly labelled
  test-payment step. Nothing is charged.

## Live element (law 4)
The current weather in **De Bilt** (KNMI's reference station), via Open-Meteo (keyless, CORS, CC BY 4.0,
credited on the page). It shows the temperature, conditions and feels-like figure, plus a weather-driven
pick: ≤4 °C hot-water bottle, ≤12 °C Veluwe throw, ≤18 °C Wadden throw, otherwise linen. Seeded values
are in the markup, and the status line has two honest end states: green "Live · hh:mm" or amber
"Indicatieve waarden" ("indicative values"). A second live loop: orders and withdrawals placed in the
shop appear in the Linnenboek **in real time** (storage events across tabs).

## Scope coverage (brief → build)
| Brief asks | Draft 1 |
|---|---|
| Gallery of products, 3–5 pictures each | 8 products. Product pages swipe with scroll-snap, with thumbnails, prev/next and arrow keys. They also work with JS off (`:target`), including CSS-only colour switching. |
| Cart and checkout | Basket drawer (native `<dialog>`, kept in localStorage). Checkout: contact, address (postcode pattern per NL/BE/DE), standard/evening delivery, iDEAL \| Wero / card / Bancontact / Klarna, order summary with the VAT split. |
| Secure payments | Demo: test step. **Production: Mollie hosted checkout** (NL-first: iDEAL \| Wero, Bancontact, cards, Klarna). Card and bank data never touch our server (PCI SAQ-A). Payment status arrives by webhook. Stripe Checkout is the alternative if sales are card-heavy or international. |
| Back office: sales, profits, shipping, returns | `beheer/`: KPIs, revenue chart, **profit build-up** (incl. VAT → VAT → ex VAT → cost of goods → carrier → fees → gross profit), orders with status flow paid → packed → shipped (carrier + tracking) → delivered, returns flow reported → received → refunded, stock cover with reorder flags, CSV export. Shown with sample data. |
| (Dutch law) | **Herroepingsknop** (one-click withdrawal button), required since **25 June 2026**: `#ontbinden`, also linked from the order confirmation and the footer. It feeds the returns ledger. Also: prices incl. 21% VAT, 14-day cooling-off period, the order button reads "Bestellen en betalen". |

## Production path (for the graduation conversation, not built here)
Static storefront (this file) + a small server for orders: Mollie Payments API (hosted checkout +
webhooks) → an order database (e.g. SQLite/Postgres) → the Linnenboek reads that database behind a
login (Cloudflare Access or passkeys) → carrier label API (PostNL/DHL/Sendcloud) for tracking numbers →
withdrawal-button confirmation emails. Catalogue and photos from a client-editable source.

## Facts to confirm with the client before production
KvK number, VAT number, trading address, customer-service contact (all required on a Dutch webshop;
the footer currently says "volgen bij livegang", i.e. "to follow at launch") · real product list,
prices, unit costs, photos · shipping carrier and rates, free-shipping threshold, evening delivery
yes/no · returns policy (who pays return shipping) · languages (NL+EN is built) · whether "LLC" is the
right entity (a Dutch business would be a BV or eenmanszaak) · Klarna yes/no.

## Gate evidence (draft 1)
- **Width law:** pass at 390/834/1280 on store, product page, basket, checkout and back office
  (document scrollWidth == viewport). Captured in Chromium. **WebKit not run on this box; verify on
  Schyler's iPad Safari.**
- **axe-core:** 0 violations at all three widths × 5 states (store, product page, basket, checkout,
  back office).
- **impeccable 3.3.1:** 0 hard-fail findings. Review-judgment items fixed: hero eyebrow removed, wide
  tracking removed. Deliberate exceptions are documented in `.impeccable/config.json`.
- **CWV** (390, 4× CPU, slow network, 3 runs): LCP ≈ 0.43 s · CLS ≤ 0.002, flat through a full scroll
  cycle · tap-to-frame ≈ 50 ms.
- **JS off:** all 8 cards show, product pages open and stay open while switching images, category
  filters work, colour swatches recolour the gallery. Ordering needs JS, and a `<noscript>` note says so.
- **Reduced motion:** 0 running animations, 0 hidden reveals, cupboard doors at their open end state.
- **Feed blocked:** amber status, seeded 6°. **Feed live:** green status, real reading.
- **Dataviz six-check:** single series in merk red on `#FBF8F3`: all checks pass. Bars have hover and
  focus tooltips plus a table view. Light mode only (the site has no dark mode).

## Kit learnings to hand up (do not fork the standard; for the console lead)
1. **`overflow:hidden` on a section disables `animation-timeline:view()` for everything inside it**,
   because the section becomes the timeline's scroll container and never scrolls, so the reveals sit
   frozen. Use `overflow:clip` for bleed containment (§3.4); it clips without creating a scroll
   container.
2. **Anchor ornaments by `top`, not `bottom`.** A bottom-anchored engraving moves when the browser
   paints a half-parsed section on a slow connection. Measured: CLS 0.129 from one 330px engraving;
   0.002 after re-anchoring.
