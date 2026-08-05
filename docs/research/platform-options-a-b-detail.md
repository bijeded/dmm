# Platform research: Options A & B — staying on WordPress, and site builders

Research date: **2026-08-05**. Issue: bijeded/dmm#2. All pages fetched live on 2026-08-05.

This document covers **Options A and B only**. Options C (headless CMS + custom front end) and D (full custom app) are covered separately.

---

# OPTION A — Stay on WordPress

## i18n

| Plugin | Tier | Price | Notes |
|---|---|---|---|
| WPML | Multilingual Blog | €39/yr, 1 prod site | no Advanced Translation Editor, no String Translation |
| WPML | Multilingual CMS | €99/yr, 3 prod sites | ATE, String Translation, Translation Mgmt, page-builder + WooCommerce support, 90k AI credits |
| WPML | Multilingual Agency | €199/yr, unlimited | 180k AI credits |
| Polylang Pro | 1 site | €99/yr | 3 sites €198, 5 €297, 25 €495; renewals 50% off; staging/local domains don't count |
| TranslatePress | Personal | €99/yr (listed €8.25/mo), 1 site, 50k AI words | SEO add-on bundled |
| TranslatePress | Business | €199/yr, 3 sites, 200k words | + DeepL, translator accounts, multiple domains |
| TranslatePress | Developer | €349/yr, unlimited, 500k words | |

Sources: [wpml.org/purchase](https://wpml.org/purchase/), [polylang.pro/downloads/polylang-pro](https://polylang.pro/downloads/polylang-pro/), [translatepress.com/pricing](https://translatepress.com/pricing/).

- **hreflang**: Polylang states it emits hreflang automatically for translated pages, converting `en_ZA`→`en-ZA`, with a filter to customize — [polylang.pro article](https://polylang.pro/hreflang-tag-attributes-and-polylang-everything-you-need-to-know/). The article does not distinguish free vs Pro, and the pricing page has no full free-vs-Pro table — **could not verify** whether hreflang is Pro-gated. Free Polylang per that page covers posts/pages/media/categories/tags, menus, widgets, language switcher; Pro adds DeepL MT, ACF Pro integration, XLIFF import/export, WooCommerce sync, premium support.
- For an ES-primary + EN two-language brochure/blog site, **free Polylang is the plausible zero-cost path**; WPML CMS (€99/yr) is the only one whose feature set is explicitly built around page builders + string translation.

## Quote generator + datastore

Plugin routes (all verified pricing):

- **Gravity Forms** — Basic $59/yr (1 site), Pro $159/yr (3 sites), Elite $259/yr (unlimited). Vendor states conditional logic, **calculations, and the Stripe add-on are available across all tiers** (the tier table lists Stripe under Pro's add-on bundle, so read Pro as the safe tier). [gravityforms.com/pricing](https://www.gravityforms.com/pricing/)
- **Formidable Forms** — Basic $79/yr (1 site, currently $39.50 intro), Plus $199 (3), Business $399 (7), Elite $599 (unlimited). Calculations/conditional logic from Basic, but **Basic's payment collection carries a 3% Formidable transaction fee; Stripe with no added fee starts at Business ($399/yr)**. Plus adds "Formidable Views" (front-end display of stored entries) — relevant if you want to render saved quotes. [formidableforms.com/pricing](https://formidableforms.com/pricing/)
- **Cost Calculator Builder (StylemixThemes)** — free version on wordpress.org; PRO Individuals $59/yr or $149 lifetime (1 site), Freelancers $119/yr / $299 lifetime (10), Agencies $299/yr / $749 lifetime (unlimited). PRO adds conditional logic, multi-step forms, Stripe/PayPal/Razorpay, PDF invoices, WooCommerce. [stylemixthemes.com pricing](https://stylemixthemes.com/cost-calculator-plugin/pricing/)

**Persistence**: all three store submissions/entries in WordPress's own MySQL tables, so quotes are inherently retrievable and exportable — no extra service. The custom-code route (own plugin + `$wpdb` custom table or a private CPT) is fully supported by the platform and costs €0 in licences; you own the schema, the quote-token URL, and the email template. WordPress ships MySQL + PHP on any of the hosting below, so no new infra.

## Stripe

- **Payment Links can be created programmatically.** `POST /v1/payment_links` requires `line_items`; each line item accepts **`price_data` to generate a Price inline** (`currency`, `unit_amount`, `product_data.name`), so an arbitrary per-quote amount needs no pre-created Product/Price. Supports `metadata` (copied to the resulting Checkout Session — use it to carry your quote ID), `after_completion.redirect`, `restrictions.completed_sessions.limit` (e.g. limit to 1 use), `inactive_message`, `tax_id_collection`, `custom_fields`. Max 20 line items. [docs.stripe.com/api/payment-link/create](https://docs.stripe.com/api/payment-link/create)
- **Fees (Spain)**: EEA standard cards **1.5% + €0.25**; EEA premium cards **2.8% + €0.25**; UK cards 2.5% + €0.25; other international 3.15% + €0.25; +2% if currency conversion. No setup fee, no monthly fee, no minimums; Radar Lite included. **Payment Links and Checkout are included at the same rates, no extra monthly fee.** Optional custom checkout domain $10/mo. [stripe.com/es/pricing](https://stripe.com/es/pricing)
- **WooCommerce Stripe gateway is free**, supports 23 payment methods (cards, Apple/Google Pay, Klarna, iDEAL, Bancontact, SEPA DD…), Radar, and explicitly supports **SCA required in the EEA**. [woocommerce.com/products/stripe](https://woocommerce.com/products/stripe/) — note WooCommerce is only needed if you want a cart; for a quote→pay flow the Payment Links API alone is sufficient and avoids Woo entirely.

## Transactional email

- **Postmark**: free developer plan $0 — **100 emails/month**, never expires. Basic **$15/mo for 10,000 emails**, overage $1.80/1,000, unlimited daily. Monthly billing only, USD. [postmarkapp.com/pricing](https://postmarkapp.com/pricing)
- **Resend**: free **100 emails/day / 3,000 per month**. Pro from **$20/mo (50k)**, USD, monthly. [resend.com/pricing](https://resend.com/pricing)
- **SendGrid (Twilio)**: no permanent free tier anymore — free trial is **100 emails/day for 60 days**; Essentials from **$19.95/mo**, Pro from $89.95/mo. [twilio.com email-api pricing](https://www.twilio.com/en-us/products/email-api/pricing)
- Practical read: at solo-agency quote volume, **Resend free (3k/mo) or Postmark free (100/mo) covers it**, sent via any SMTP/API plugin. Host mailboxes (Ionos/Hostinger include email accounts) can send SMTP but no primary-source deliverability guarantee for shared-host SMTP was found — flag as unverified.

## Blog & SEO

- **Yoast SEO Premium**: **$118.80/yr ex VAT, 1 site**. Bundles Local/News/Video SEO, Google Docs add-on seat, redirect manager, internal-link suggestions, multi-keyphrase (5), AI meta drafting. Free version = basic guidance. [yoast.com](https://yoast.com/wordpress/plugins/seo/)
- **Rank Math**: PRO **€7.99/mo billed annually** (renews €8.99), unlimited *personal* sites, 500 keywords; Business €24.99/mo (100 client sites); Agency €54.99/mo (500 sites). Free tier includes schema generator, analytics integration, core on-page tools. [rankmath.com/pricing](https://rankmath.com/pricing/)
- Blog is native (posts, categories, RSS, sitemaps) at zero cost.

## Hosting fit

- **Hostinger (ES, WordPress hosting)**: Premium **€2.59/mo on a 48-month term** (regular €11.99) — 3 sites, 20 GB SSD, free domain 1 yr, weekly backups, 2 mailboxes. Ilimitado €3.59/mo/48mo (reg. €18.99) — unlimited sites, 50 GB NVMe, daily backups, unlimited mail. Cloud Startup €7.99/mo/48mo (reg. €25.99), 100 GB NVMe. PHP/MySQL versions and one-click-install specifics **unverified**. [hostinger.com/es/hosting-wordpress](https://www.hostinger.com/es/hosting-wordpress)
- **IONOS**: `ionos.es/hosting/wordpress-hosting` returns **404**; the `.com` page lists Start $5/mo (reg. $9), Grow $1/mo first year (reg. $14), Boost $12/mo (reg. $19) — USD, 25/50/75 GB SSD, 1/5/10 mailboxes, free domain 1 yr, SSL, unlimited traffic, **automatic WordPress updates**, 24/7 support. **Euro/ES pricing not verified**; note IONOS published a 2026 price adjustment notice. [ionos.com/hosting/wordpress-hosting](https://www.ionos.com/hosting/wordpress-hosting)
- Both are standard PHP/MySQL shared hosts — **the already-paid hosting is fully reusable under Option A; €0 incremental**.

## Solo maintenance burden

- **WordPress release cadence**, from wordpress.org's own version table: 6.7 (Nov 2024), 6.8 (Apr 2025), 6.9 (Dec 2025), **7.0 "Armstrong" (20 May 2026)**, 7.0.1 (9 Jul 2026); planned **7.1 on 19 Aug 2026** and **7.2 on 10 Dec 2026**. Between majors there are frequent maintenance/security points — 6.9 alone had 6.9.1–6.9.4 between Feb and Mar 2026. So ~2–3 majors/year plus several patch releases. [wordpress.org versions](https://wordpress.org/documentation/article/wordpress-versions/)
- Security posture: WordPress states older branches receive **critical security fixes via auto-updates**, and that plugin authors bear first-line responsibility for plugin vulnerabilities. Practical implication: core patching is largely automatic; **the plugin surface is the maintenance liability**, and each paid plugin above is an annual renewal you must not let lapse (lapsed licence = no security updates). [wordpress.org/about/security](https://wordpress.org/about/security/)
- **PHP support timeline** (php.net): 8.2 active ended 31 Dec 2024, **security ends 31 Dec 2026**; 8.3 active ended 31 Dec 2025, security to 31 Dec 2027; 8.4 active to 31 Dec 2026, security to 31 Dec 2028; 8.5 active to 31 Dec 2027, security to 31 Dec 2029. Anything custom-coded should target 8.4/8.5 — **PHP 8.2 goes EOL in under 5 months**. [php.net/supported-versions](https://www.php.net/supported-versions.php)

## Running cost (Option A, annual)

Floor: €0 licences (free Polylang + free Rank Math + custom-coded calculator + free Resend + free WooCommerce Stripe plugin) on already-paid hosting. Realistic plugin-driven build: Gravity Forms Pro $159 + WPML CMS €99 + Rank Math PRO ~€96/yr ≈ **$159 + €195/yr**, plus Stripe's per-transaction 1.5% + €0.25 (EEA standard cards).

---

# OPTION B — Site builders

All Webflow figures from [webflow.com/pricing](https://webflow.com/pricing), fetched 2026-08-05. **All prices USD, per site, plus tax.** Webflow **restructured its plans on 13 May 2026** — CMS and Business plans were merged into a single **Premium** plan and CMS items raised to 20,000. Anything you remember about "CMS $23/mo" is stale.

## Webflow — plan tiers (both layers)

**Site plans** (per site):

| Plan | Price | Key limits |
|---|---|---|
| Starter | Free | webflow.io domain, 2 static pages, 50 CMS items, 20 Collections, 1 GB bandwidth, 50 form submissions, no custom code |
| Basic | **$15/mo billed yearly** | custom domain, 300 static pages, 10 GB bandwidth, unlimited form submissions, custom code, **no CMS** |
| Premium (new) | **$25/mo billed yearly** | CMS: **20,000 items / 40 Collections**, code components, site search, form file upload, 50 GB–2.5 TB bandwidth tiers |
| Team (new) | **$2,500/mo, annual contract required** | includes Localize (2 locales), 5 full + 5 limited seats, AEO agents, governance |
| Enterprise | custom | |

**Workspace plans** (separate from site plans): Starter free (1 full seat, 2 staging sites, **no custom code on staging**); **Core $19/mo billed yearly** (10 staging sites, custom code, code export, Shared Libraries); **Growth $49/mo**. Freelancer/agency track: Starter free, **Freelancer $16/mo**, **Agency $35/mo** (both billed yearly). A solo owner can stay on the free Starter Workspace; note custom code on *staging* sites requires Core+, though custom code on a paid Site plan is available from Basic.

**Ecommerce plans** (separate again): Standard **$29/mo billed yearly** (500 ecommerce items, **2% Webflow transaction fee on top of Stripe**), Plus $74/mo (0% fee), Advanced $212/mo.

## Localization

Webflow Localize is a **paid add-on on top of a Site plan**, priced by locale count:

- **Localize Essential — from $9/mo** (up to 3 locales): AI translation 10k words/locale/month, CMS + static page localization, **localized SEO titles/descriptions**, **locale subdirectories (`site.com/es/`)**, **auto-generated localized sitemap including hreflang tags**, style localization, customizable locale selector, per-locale publishing control.
- **Localize Advanced — from $29/mo** (up to 10 locales): adds asset localization, **localized/custom URL slugs**, **automatic visitor routing**, 50k words/locale/month, formality & tone.
- Element-visibility-per-locale, draft-per-locale static pages, and custom glossary are **Enterprise only**.
- For ES+EN (one secondary locale) **Essential at $9/mo is sufficient and does give hreflang + `/es/` subdirectory + per-locale meta**.
- ⚠️ Whether the Localize add-on is purchasable on Basic as well as Premium is ambiguous on the page — **unverified**.

## CMS limits & blog

Starter 50 items / 20 Collections; **Basic has no CMS at all** (so a blog forces Premium); Premium **20,000 items / 40 Collections**, 100 fields and 20 reference fields per Collection, RSS feeds, scheduled publishing, per-item and multi-item publishing, dynamic custom code with CMS data. CMS management API 120 RPM on Premium.

## Custom logic, quote calculator, persistence

- **Webflow Logic is dead.** Announced 11 Dec 2024, **sunset 27 June 2025**: Logic disabled on all sites, no new flows, forms previously connected to Logic reverted to standard Webflow forms; Webflow redirected users to Zapier/Make. **User Accounts was sunset in the same announcement**, with User Accounts APIs deprecated per the developer changelog, 29 Jan 2026.
- **The real answer for a custom calculator is Webflow Cloud**, now a first-class part of the platform. It deploys **Next.js 15+ (OpenNext/Cloudflare adapter) or Astro 5+ from a GitHub repo onto a Cloudflare Workers edge runtime**, mountable to staging or your custom domain. [developers.webflow.com](https://developers.webflow.com/webflow-cloud/bring-your-own-app). Caveats stated in the docs: edge runtime with **limited API support** (use `fetch`, avoid axios and Node-only clients), **npm only** (no yarn/pnpm), **no custom build commands**, env vars runtime-only (not at build), and Webflow overrides your cache headers.
- **Persistent arbitrary records: yes.** The pricing table grants each site **D1 (SQLite), KV, and R2** — unlimited databases, with quotas: Basic **100 MB D1 storage / 10M reads / 500k writes**, Premium **200 MB / 20M / 600k**, then $2 per 500 MB, $2 per 50M reads, $2 per 1M writes. Also 5 apps (Basic) / 15 apps (Premium), 1M/2M requests per month, 15/30 CPU minutes, then $2 per 1M requests and $2 per 5 CPU hours. **So a persisted quotes table is achievable natively — but you are writing and maintaining a Next.js/Astro app, i.e. the same custom code as Option A's custom plugin, in a more constrained runtime.**
- **Form submissions**: Starter 50/site; **Basic, Premium and all Ecommerce plans: unlimited**, downloadable as CSV, with customizable notification emails. Adequate for lead capture, not for structured quote records.
- Custom code embeds: not available on Starter; available Basic and up; "dynamic custom code" (CMS data inside embeds) is Premium-only.

## Stripe

- Webflow's native Stripe support is **inside Webflow Ecommerce only** — an Ecommerce Site plan ($29/$74/$212 per month billed yearly) with Stripe, PayPal, Apple Pay, automatic tax. **Standard carries a 2% Webflow transaction fee on top of Stripe's fees**; 0% starts at Plus ($74/mo).
- There is **no native way to mint an arbitrary per-quote payment link** from Webflow. Two viable paths: (a) call the Stripe Payment Links API yourself from a Webflow Cloud route (works, same code as Option A), or (b) a third-party app (Foxy, Memberstack et al.) — **pricing/capability not verified**.
- Country coverage: Webflow's own blog says **34 countries could accept payments via Stripe** in Webflow Ecommerce. **Spain's inclusion in that list is not confirmed — flag as unverified.** This does not affect the Payment Links API route, which is Stripe-side and Spain is fully supported there.

## SEO controls

From the plan table: SEO metadata control, alt text, Open Graph, canonical tags, sitemap generation, crawler access controls, robots.txt & LLMs.txt, schema markup support — **available on all site plans including Starter** (some flagged "must have a paid Workspace plan to access on a Starter site"). **301 redirects require a paid Site plan.** CMS item indexing control is Premium-only. Search re-indexing on Premium: auto 12h / manual hourly.

## Hosting fit

**Webflow is a closed hosting platform** — sites publish to Webflow's own CDN or, on the free tier, `*.webflow.io`; a custom domain requires a paid Site plan. There is no way to deploy a Webflow site onto Ionos or Hostinger. Code export exists (Workspace Core $19/mo) but **explicitly cannot export CMS/dynamic content**, so it is not an escape hatch for a CMS-driven site. **Consequence: the already-paid Ionos and Hostinger hosting becomes sunk/wasted spend for the website itself** (it could still serve mailboxes and domains). Same is true of Squarespace and Framer.

## Running cost (Option B, USD/month)

Minimum viable Webflow build for this brief — Premium site plan $25 + Localize Essential $9 = **$34/mo ≈ $408/yr billed yearly**, on a free Starter Workspace, *before* any Stripe/quote-app work. Add Ecommerce Standard $29/mo (+2% transaction fee) if using native checkout → $63/mo. Webflow Cloud overages ($2 units) on top if the calculator gets traffic. Compare Option A's floor of €0–~€300/yr on hosting you already own.

## Solo maintenance burden

No core/plugin/PHP patching, no security surface you own — that is Webflow's main advantage. Counterweights, all from Webflow's own pages: **the platform sunset two major features (Logic, User Accounts) within 18 months**, and **repriced/restructured every plan on 13 May 2026**. Any custom quote logic lives in a Next.js/Astro repo you maintain anyway, under edge-runtime constraints, so the "no code to maintain" benefit does not extend to the configurator.

## Secondary comparators

- **Squarespace** — plan **prices are rendered client-side and were not present in the fetched HTML — numeric prices unverified.** Verified from the page: four tiers, "Free for 14 days. Pay annually to save up to 36%"; online-store transaction fee **2% on the entry plan, 0% on the three higher tiers**; digital content/membership fee 7%/5%/1%/0%; **unlimited "Pay Links" to collect payments on every tier** (Squarespace Payments only) and no invoice transaction fees; contributors 2 on entry, unlimited above; **code injection and "Code block (advanced)" are gated to higher tiers** — that gating is the blocker for a custom configurator. Blog, SEO tools, 24/7 support on all tiers. **Multilingual: no native localization feature appears anywhere in the plan comparison — Squarespace does not offer built-in multilingual; unverified beyond its absence from the feature list.**
- **Framer** — [framer.com/pricing](https://www.framer.com/pricing/): Free $0; **Basic $10/mo** (1,000 CMS items base); **Pro $30/mo** (2,500 base, up to 40,000 with add-ons); Enterprise custom. Seats: **$20/mo per additional editor, $10/mo per content editor**, viewers free. **Localization: $20 per locale/month**, up to 20 locales, AI translation consuming workspace credits, available on Basic and Pro. Framer's docs confirm: per-locale text/images/design, **localized slugs and redirects**, hiding CMS items and pages per locale, a `Set Locale` component action, translated page paths, and **Automatic Locale** redirect based on browser language + device timezone. At $20/locale it is the most expensive per-language of the three. **Framer's hreflang emission and any Stripe/custom-backend capability not verified.**

---

## Explicitly unverified / flagged

1. Whether hreflang is free-Polylang or Pro-only (no free-vs-Pro table published).
2. IONOS Spain (€) WordPress prices — `ionos.es/hosting/wordpress-hosting` 404s; only USD `.com` figures obtained; a 2026 price adjustment is announced.
3. Hostinger PHP/MySQL versions and one-click-install specifics.
4. Squarespace's actual numeric plan prices (JS-rendered).
5. Squarespace multilingual support (absent from feature list, but no positive statement found).
6. Whether Webflow Localize add-on is purchasable on Basic, or Premium-and-up only.
7. Whether Spain is among the 34 Stripe-enabled countries for Webflow Ecommerce.
8. Foxy / Memberstack pricing and capability (not fetched).
9. Shared-host (Ionos/Hostinger) SMTP deliverability for transactional mail — no primary-source claim found either way.
10. Framer hreflang output and any server-side/custom-backend story.
