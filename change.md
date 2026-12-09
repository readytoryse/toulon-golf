# Toulon Golf – Theme Change Log

Base theme: **Symmetry 6.0.3** (Clean Canvas), heavily customized.
Baseline commit: `5af540a theme setup` (pulled from live store).

Rule: **every file we touch gets an entry in the Change Log below** before it is pushed.
At deploy time, only the files listed here should go to the live theme.

---

## 1. Deploy checklist

- [ ] Pull latest from live first (`shopify theme pull --theme <live-id>`) and diff against this repo – the client/apps may have edited the theme in the customizer since our baseline.
- [ ] Push to an **unpublished/duplicate theme** first, test, then publish or push to live.
- [ ] Push only the changed files: `shopify theme push --theme <id> --only <file> --only <file> ...` (list from the Change Log).
- [ ] Never push `config/settings_data.json` or `templates/*.json` / `sections/*-group.json` unless the change log says so – they hold the live customizer content and would overwrite the client's edits.
- [ ] Never use `--nodelete`-less full push to live (a full push deletes files on live that aren't in the repo, e.g. app-generated files).
- [ ] Do not push compiled assets `assets/styles.css`, `assets/custom.css`, `assets/swatches.css` (see R1).
- [ ] After deploy: check home, collection, product (putter, bundle, small-batch, apparel), cart drawer, cart page, search, putter-fit quiz, mobile menu.
- [ ] Mark the entries below as **Deployed** with date + theme ID.

---

## 2. Review findings (baseline, 2026-12-09)

Status: `Open` = not yet decided, `Planned` = will do, `Done` = changed (see Change Log), `Won't fix`.

### Deploy risks (fix/handle first)

| ID | Finding | File(s) | Status |
|----|---------|---------|--------|
| R1 | Compiled copies exist next to their Liquid sources: `styles.css` + `styles.css.liquid`, `custom.css` + `custom.css.liquid`, `swatches.css` + `swatches.css.liquid`. The `.css` files are pull artifacts (0 Liquid tags, and `styles.css` is already out of sync in size). Pushing them can conflict with / shadow the `.liquid` versions. Edit only the `.liquid` files; add the `.css` files to `.shopifyignore` (or delete them). | `assets/` | Open |
| R2 | No `.shopifyignore`. Suggest ignoring `config/settings_data.json`, compiled CSS (R1) and `change.md` so a push can't overwrite customizer data. | repo root | Open |
| R3 | `config/settings_data.json` and all `templates/*.json` are a snapshot of live content as of the baseline – they go stale as soon as the client edits anything. | `config/`, `templates/` | Open |

### Bugs / cleanup

| ID | Finding | File(s) | Status |
|----|---------|---------|--------|
| B1 | Debug `console.log('formData', formData)` left in add-to-cart flow. | `assets/theme.js:5166` | Open |
| B2 | Typo in body class: `prdouct-{{ product.handle }}` (rename only if no CSS/JS depends on the misspelled class – check `styles.css.liquid`, `theme.js` first). | `layout/theme.liquid` | Open |
| B3 | Products with metafield `seo.hidden = 1` are redirected to home via `<meta refresh>` + JS in `<head>`. Works, but it's a soft redirect (SEO/UX) – a 301 URL redirect in admin or a `noindex` is cleaner. | `layout/theme.liquid:24` | Open |
| B4 | Fonts are loaded from hardcoded store-file CDN URLs (`cdn.shopify.com/s/files/1/0840/6732/0125/...`) – these break if the files are deleted from Settings > Files or the theme is moved to another store. Many duplicate formats (eot/ttf/otf/woff/woff2) for the same weights. | `snippets/font-face.liquid`, `snippets/bundle-select.liquid:53` | Open |
| B5 | Google Ads gtag hardcoded in `<head>` (`AW-16741978654`) – loads render-blocking-ish before `content_for_header`; could move to Shopify Customer Events / Google & YouTube app. | `layout/theme.liquid:13` | Open |
| B6 | Dead commented-out code (simpleParallax jsDelivr script, old font_face block). | `layout/theme.liquid` | Open |
| B7 | Deprecated `img_url` filter still used widely (~110 places). Works, but `image_url` + `image_tag` is current. Low priority, only touch when editing a file anyway. | many sections/snippets | Open |

### Possibly unused files (verify before deleting – some are loaded via Section Rendering API / JS)

- Sections not referenced by any template/layout: `compact-messages`, `contact-form`, `content-img-section`, `featured-blog`, `featured-product`, `map`, `newsletter`, `product-list`, `product-mini-recommendations`, `product-template-product-list`, `scrolling-banner`.
  (`predictive-search`, `store-availability` are fetched by JS – keep.)
- Snippets not rendered anywhere: `article-block-small`, `custom-accordian-item`.
- Assets not referenced: `arrow-line.png`, `blank.gif`, `block-cross.png`, `flexslider-leftright.png`, `giftcard.v.1.0.js`, `gravatar_def.png`, `helvetica_bold.woff2`, `ico-checkout-lock-contrasty.png`, `link-sq.png`, `Gotham-*.svg` (SVG fonts, ~660 KB), `simpleParallax.js` (only in a comment).

Status: **Open** – unused files are harmless; delete only on request, and never remove them from live via a full push.

---

## 3. Change Log

Add one row per change. Keep newest at the top.

| # | Date | Change | Files | Review ID | Push needed? | Status |
|---|------|--------|-------|-----------|--------------|--------|
| 2 | 2026-12-09 | Tag-based pre-order: new Theme settings > Pre-order group; message under ATC on PDP (main + bundle product) for products tagged `pre-order`; hidden line item property sent with ATC, so it shows in cart drawer, cart page, checkout and order email; dynamic "Buy now" button hidden for these products; branded styles | `config/settings_schema.json`, `snippets/preorder-check.liquid` (new), `snippets/preorder-message.liquid` (new), `sections/main-product.liquid`, `sections/bundle-product.liquid`, `snippets/cart-item.liquid`, `assets/styles.css.liquid` | – | Yes | Ready |
| 1 | 2026-12-09 | Added this change log (repo only) | `change.md` | – | No | Done |

<!--
Template row:
| 2 | YYYY-MM-DD | Short description | `path/a.liquid`, `assets/x.js` | B1 | Yes | In progress / Ready / Deployed (theme #id, date) |
-->

### Files to push in next deploy

- `config/settings_schema.json`
- `snippets/preorder-check.liquid`
- `snippets/preorder-message.liquid`
- `sections/main-product.liquid`
- `sections/bundle-product.liquid`
- `snippets/cart-item.liquid`
- `assets/styles.css.liquid`

Also manual (not in theme): order confirmation email edit – see section 4.

---

## 4. Pre-order – setup notes

**How it works**
1. Tag the product `pre-order` (tag is set in Theme settings > Pre-order, not case-sensitive).
2. PDP shows the heading + message from Theme settings > Pre-order under the Add to cart button.
3. Add to cart sends the line item property `Pre-order: <Property value>` (both from settings). It shows in cart drawer, cart page, checkout and the order (admin + emails).
4. The dynamic checkout ("Buy it now") button is hidden for pre-order products, so every pre-order goes through the cart with the property.
5. The old template-suffix logic (`product.preorder` template + "Show pre-order label") is untouched and still works on its own.

Note: `assets/theme.js` (`ajaxProductAdded` handler) already copies every line item property into cart attributes as `<property>@<product title>`, so the order's "Additional details" will also list `Pre-order@<product>`. Existing behaviour for all properties – left as is.

**Order confirmation email** (Settings > Notifications > Order confirmation > Edit code)

Default Shopify template: find the line item loop (`{% for line in subtotal_line_items %}`), and right after the product title / variant title block add:

```liquid
{% assign preorder_note = line.properties['Pre-order'] %}
{% if preorder_note != blank %}
  <p style="margin:6px 0 0;padding:6px 10px;background:#f5f5f5;border-left:2px solid #000;color:#000;font-size:13px;line-height:1.4;">
    <strong style="text-transform:uppercase;letter-spacing:0.06em;">Pre-order:</strong> {{ preorder_note }}
  </p>
{% endif %}
```

Optional order-level note (e.g. above the order summary):

```liquid
{% assign has_preorder = false %}
{% for line in line_items %}{% if line.properties['Pre-order'] != blank %}{% assign has_preorder = true %}{% endif %}{% endfor %}
{% if has_preorder %}
  <p style="padding:12px 16px;background:#f5f5f5;border-left:3px solid #000;color:#000;">
    Your order contains pre-order items. They will ship as soon as they are in stock.
  </p>
{% endif %}
```

If the "Property name" setting is changed from `Pre-order`, change `'Pre-order'` in the email code to match. Check the default template does not already print `line.properties` (newer templates do) – if it does, remove that or skip the first snippet to avoid showing it twice.
