# 01 — Discovery and Architecture

Read this before scoping a new site, redesigning an existing one, or converting a static design into a CMS theme.

## 1. Intake

Ask only what changes the build. Everything else can be inferred, inspected, or defaulted.

### Business

- What is the one action a visitor should take?
- What happens after that action (lead, order, booking, download, contact)?
- How will success be measured (conversion, leads, revenue, calls, signups)?
- Who maintains the site after launch?
- What is the deadline and the approval chain?

### Audience and content

- Primary language(s), direction (LTR/RTL), and locale.
- Device mix and connection quality.
- Required pages and content types.
- Who writes copy, supplies images, and approves translations?
- Are there regulated, age-restricted, or policy-sensitive products?
- What content must be migrated, and what can be rewritten?

### Technical

- Domain, hosting, DNS, SSL, email, and existing CMS.
- Required integrations: payments, shipping, tax, CRM, ERP, newsletter, analytics, chat, booking.
- Existing analytics, SEO rankings, URLs, and backlinks that must be preserved.
- Security/compliance requirements: privacy, cookies, consent, retention, accessibility.
- Budget for plugins, licenses, fonts, images, and ongoing maintenance.

### Brand

- Logo files, brand colors, typography, photography, illustration, and tone.
- Reference sites: what exactly is liked (layout, color, motion, density)?
- What must not be copied from references?
- Dark mode, light mode, or both? Is there a brand color that must survive both?

## 2. Audit an existing site

### Crawl and inventory

- Export all URLs, status codes, titles, meta descriptions, H1s, canonicals, and redirects.
- Map templates: home, archive, single, category, search, cart, checkout, account, legal, 404.
- Inventory content types, taxonomies, products, variations, media, forms, and menus.
- List third-party scripts and their purpose. Remove anything without an owner.

### Experience

- Test the primary flow on a real phone, not only in devtools.
- Test keyboard-only navigation and visible focus.
- Test empty, loading, error, and success states.
- Check RTL/LTR mirroring, long text, and Persian/Arabic numerals.
- Check dark/light contrast, images, and brand color behavior.

### Performance

Record baseline metrics before changing anything:

- LCP, CLS, INP (or TBT as a lab proxy).
- Total page weight, image weight, font weight, JS weight.
- Number of requests and third-party origins.
- Cache headers and compression.
- Mobile Lighthouse score.

### SEO and migration

- Preserve high-value URLs or create 301 redirects.
- Keep titles, descriptions, canonicals, schema, sitemap, and robots coherent.
- Do not launch a redesign with `noindex` left on.
- Verify analytics and conversion tracking after migration.

## 3. Choose the platform

| Requirement | Best default | Avoid |
|---|---|---|
| Brochure site, no editor, maximum speed | Static HTML/CSS/JS | WordPress for a 5-page site with no editing |
| Blog + custom design + client editing | Classic WordPress theme | Page-builder lock-in for a bespoke design |
| Non-technical editors need layout control | WordPress block theme | Hard-coded classic templates |
| Physical products, payments, shipping | WooCommerce or Shopify | Custom cart built from scratch |
| Subscriptions, global tax, hosted checkout | Shopify or managed commerce | A fragile plugin stack |
| Multi-channel/content hub | Headless CMS + front end | A monolithic CMS forced into every channel |
| Existing site, new visual design | Child theme | Rebuilding content and losing SEO |

### Classic vs block theme

- **Classic theme:** best when the design is bespoke, the template structure is known, and the developer controls the markup. Use a child theme for a redesign of an existing theme.
- **Block theme:** best when the client wants to edit layouts, the design system is componentized, and `theme.json` can drive tokens.
- **Hybrid:** a classic theme with block patterns for selected sections is often the pragmatic answer.

## 4. Architecture deliverables

Produce these before writing production code:

1. **Sitemap** — every page and its parent.
2. **Template map** — which template renders which URL.
3. **Content model** — post types, taxonomies, fields, relationships, required/optional.
4. **Commerce model** — product types, attributes, variations, categories, coupons, shipping zones, tax, order statuses.
5. **URL map** — old URL → new URL, with redirects.
6. **Integration map** — provider, credentials owner, sandbox/production, failure behavior.
7. **Non-functional requirements** — performance, accessibility, security, SEO, i18n.
8. **Risk log** — unknown content, plugin conflicts, gateway approval, legal review, hosting limits.

### Template map example

```text
/                         front-page.php
/shop/                    archive-product.php
/product-category/.../    archive-product.php + tax query
/product/.../             single-product.php
/cart/                    page-cart.php + WooCommerce cart
/checkout/                page-checkout.php + WooCommerce checkout
/my-account/              page-account.php + WooCommerce account
/about/                   page-about.php
/contact/                 page-contact.php
/search/                  search.php
/404                     404.php
```

## 5. Commerce data model

Decide before importing demo data:

- **Product type:** simple, variable, grouped, external.
- **Attributes:** global (`pa_flavor`, `pa_nicotine`) vs custom (per-product).
- **Variations:** which combinations exist, price, stock, SKU, image.
- **Categories:** one primary category per product; avoid duplicate taxonomies.
- **Reviews:** real comments with rating; moderation policy.
- **Coupons:** code, type, amount, expiry, usage limit, product/category restrictions.
- **Shipping:** zones, methods, free-shipping threshold, flat rate, local pickup.
- **Tax:** inclusive/exclusive, rates, display in cart/checkout.
- **Orders:** statuses, emails, stock reduction, notes, refunds.
- **Currency:** code, symbol, decimals, thousand separator, Persian digit display.

Do not hardcode product cards in PHP templates. Render from WooCommerce objects so prices, stock, sales, and variations stay correct.

## 6. Non-functional budgets

Set explicit targets:

| Area | Target |
|---|---|
| LCP (mobile) | ≤ 2.5 s |
| CLS | ≤ 0.1 |
| INP | ≤ 200 ms |
| Initial JS | ≤ 200 KB compressed for a content site |
| Hero image | ≤ 250 KB, responsive `srcset` |
| Fonts | 1–2 families, 2–3 weights, self-hosted |
| Accessibility | WCAG 2.2 AA for core flows |
| Mobile width | No horizontal overflow at 320–390 px |
| Critical flows | 100% pass before launch |

## 7. Scope control

Write down what is **not** included:

- Copywriting, photography, translation, legal text.
- Payment gateway merchant approval and live credentials.
- Email deliverability/SMTP setup.
- Ongoing SEO, ads, content, or maintenance.
- Third-party API costs and subscriptions.
- Content policy approval for regulated products.

When scope grows, offer a trade-off: remove something, extend the timeline, or add a phase. Do not silently absorb it.

## 8. Exit gate

Before design or code:

- [ ] Primary conversion and success metric are explicit.
- [ ] Sitemap and template map are approved.
- [ ] Content model and commerce model are documented.
- [ ] Platform decision is justified.
- [ ] URL/redirect map exists for migrations.
- [ ] Integrations and credential owners are known.
- [ ] Performance/accessibility/security budgets are agreed.
- [ ] Out-of-scope items are written down.
- [ ] Risk log has an owner for each risk.
