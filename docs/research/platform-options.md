# Platform options for the DMM Studios rebuild

Research for [#2](https://github.com/bijeded/dmm/issues/2). **No winner is picked here** — that is [#11](https://github.com/bijeded/dmm/issues/11)'s job.
Facts gathered August 2026 from vendor docs and current pricing pages; prices are list prices and exclude VAT unless noted.

## The constraints, restated as platform tests

| # | Constraint | What it actually demands of a platform |
|---|---|---|
| C1 | Bilingual ES/EN, Spanish primary | Per-locale URLs, `hreflang`, per-locale editing of *both* pages and blog posts |
| C2 | CMS-editable content + blog | Owner edits without touching code or a deploy pipeline |
| C3 | Quote generator with **persisted, retrievable** quotes | Server-side pricing logic + a real datastore + an admin view of past quotes |
| C4 | Stripe checkout + payment links | Server-side API call at quote time (`POST /v1/payment_links`), webhook to mark paid |
| C5 | Transactional HTML email | A sending domain with SPF/DKIM and an HTML-templated quote artifact |
| C6 | SEO best practices | Control of titles/meta/canonicals/sitemaps/schema; clean break on URLs is allowed |
| C7 | Hosting already at Ionos + Hostinger | Ideally reuse; anything needing a Node runtime constrains which |
| C8 | Solo maintainer, spare time, low predictable cost | Small surface area, few moving parts, no per-seat/per-locale metering surprises |

C3 + C4 are the discriminators. Everything on this list can do a bilingual blog; not everything can run server-side pricing logic and keep the result.

### Hosting reality check (applies to every option)

- **IONOS Deploy Now** builds with Node at build time but **provides no Node.js runtime and no SSR** — it serves static output and PHP. ([IONOS docs](https://docs.ionos.space/docs/faq/), [supported technologies](https://www.ionos.com/help/hosting/deploy-now/deploy-now-supported-technologies-and-scope-of-customer-service/))
- **IONOS managed WordPress**: ~$1/mo intro on a 12-month term, then $6 / $10 / $15 per month depending on tier. IONOS announced a 2026 price adjustment affecting some existing customers. ([review](https://www.experte.com/wordpress-hosting/ionos), [pricing guide](https://allaboutcookies.org/ionos-pricing-guide))
- **Hostinger shared/WordPress**: ~$2.69/mo on a 2-year term, **renewing near $10.99/mo**. ([Hostinger pricing](https://www.websitebuilderexpert.com/web-hosting/hostinger-pricing/))
- **Hostinger VPS (KVM)**: KVM1 from ~$4-6.49/mo promo, **renewing $11.99**; KVM2 renews $14.99. This is the only asset already owned that can host a long-running Node process. ([VPS pricing](https://smarthostfinder.com/hostinger-vps-pricing/), [Node on Hostinger VPS](https://www.brandrums.com/blog/host-nodejs-app-hostinger-vps-2026/))

**Consequence:** the existing PHP hosting fully covers option A. Options B and C need either the Hostinger VPS or an external host (Vercel/Netlify/Fly). IONOS Deploy Now can only serve the *static* half of a headless build — the quote API would have to live elsewhere.

### Shared services (same cost on every option)

- **Stripe (Spain)**: 1.5% + €0.25 domestic EEA cards; +3.25% for international cards; +2% currency conversion. No monthly fee. Payment Links are creatable via API (`POST /v1/payment_links` with `line_items`), which is exactly the "instant price → emailed link" flow the map settled on. ([Stripe payment-link API](https://docs.stripe.com/api/payment-link/create), [ES fees](https://www.feecalcpro.com/calculators/stripe-fee-calculator-spain/))
- **Transactional email**: Resend free 3,000/mo (100/day, 1 domain), Pro $20/mo; Postmark free tier only 100/mo, Basic $15/mo; Brevo free 300/day, Starter $25/mo. Quote volume for a solo agency sits comfortably inside a free tier. ([Resend pricing](https://coldletter.com/blog/resend-pricing/), [Postmark](https://www.emailsoftwareinsights.com/reviews/postmark/pricing/), [Brevo](https://smtpedia.com/brevo-pricing/))
- Existing SMTP is already in place, so email is not a differentiator — but a shared-host SMTP relay is a deliverability risk for HTML quote artifacts that an API sender avoids.

---

## Option A — Stay on WordPress

Two sub-variants that behave very differently.

### A1. Plugins only

- **Quote generator + datastore (C3/C4)**: Gravity Forms' calculation engine handles multi-variable pricing (quantity × tier × region × discount) with conditional logic natively, and every submission is persisted as an entry — retrievable quotes come free. Elite is $259/yr unlimited sites; the Stripe add-on is bundled in the paid tiers. Cheaper alternatives exist (Cost Calculator Builder Pro from $59 one-site; Stylish Cost Calculator; Formidable) but with thinner Stripe/logic stories. ([Gravity Forms quote calculator](https://www.gravitykit.com/gravity-forms-quote-calculator/), [review/pricing](https://formester.com/blog/gravity-forms-review/), [plugin roundup](https://www.wpbeginner.com/showcase/best-calculator-plugins-for-wordpress/))
- **Caveat**: stock form-Stripe add-ons do a *checkout on the form*, not "email a link and let them pay later". Emailing a Stripe **Payment Link** created per quote generally needs a small custom hook (`gform_after_submission` → Stripe API), so pure-plugin rarely stays pure.
- **i18n (C1)**: Polylang free is genuinely usable; Polylang Pro €99/yr/site. WPML Multilingual CMS €99/yr for 3 sites, bundling String Translation, ACF Multilingual and AI translation. WPML translates plugin strings (incl. form fields) more reliably out of the box; Polylang Pro's Elementor gap is documented. ([Polylang vs WPML](https://translatepress.com/polylang-vs-wpml-comparison/), [WPML comparison](https://wpml.org/home/best-wordpress-translation-plugin/wpml-vs-polylang/))
- **Blog/SEO (C6)**: strongest of all four options. Native blog, mature SEO plugins, sitemaps/schema/hreflang solved by the i18n plugin.
- **Hosting (C7)**: perfect fit — runs on either existing account, zero new infrastructure.
- **Cost**: hosting $6–11/mo + i18n ~€99/yr + forms $59–259/yr → roughly **€250–450/yr all-in**.
- **Solo burden (C8)**: lowest build effort, highest *ongoing* effort — core/plugin/PHP updates, plugin-conflict risk, security surface, and licence renewals that silently gate updates. Multiplied by every plugin in the stack.

### A2. WordPress + custom code (child theme / small plugin)

- Quote logic in a purpose-built plugin: custom post type or custom table for quotes, `wp_mail`/API for the HTML artifact, Stripe PHP SDK for the payment link, a webhook endpoint for paid status.
- Buys exact control of the pricing formula and the stored quote shape without a form-builder licence; costs real PHP work and self-owned security responsibility on a public endpoint.
- i18n/blog/SEO/hosting identical to A1. Cost drops to hosting + i18n plugin (~**€150–230/yr**).
- Best framing: A1 for content and forms, A2 for the quote engine only — a hybrid is the realistic shape of "stay on WordPress".

## Option B — Headless CMS + custom front end

- **Shape**: hosted CMS (Sanity / Contentful / Storyblok) → Astro or Next.js front end → serverless function for the quote → separate DB (Postgres/Supabase/Turso) for persisted quotes.
- **Quote generator (C3/C4)**: fully bespoke, so the formula and the stored record are exactly what the spec says. But it is **three systems** (CMS, app, DB) plus Stripe and the email API — five vendors for one site.
- **i18n (C1)**: Astro has first-class built-in i18n routing (`i18n: { locales: ['es','en'], defaultLocale: 'es', routing: { prefixDefaultLocale, redirectToDefaultLocale, fallbackType } }` plus `getRelativeLocaleUrl()` helpers). Locale handling on the CMS side is where cost bites: Contentful meters locales, Sanity does not.
- **CMS cost**: Sanity free tier is generous (3 non-admin users, 500K CDN API req/mo, 10GB dataset, 2 datasets), Growth $15/user/mo. Contentful free is fine for prototyping but the next paid step is a **$300/mo** cliff — effectively disqualifying for a solo agency. ([Sanity pricing](https://nayankyada.com/blog/sanity-cms-pricing-in-2026-free-plan-growth-and-when-you-need-enterprise), [CMS pricing comparison](https://sitegrade.io/en/blog/sanity-vs-contentful-vs-hygraph-headless-cms-pricing-2026/))
- **Blog/SEO (C6)**: excellent — static output, full control of head tags, best Core Web Vitals of the four.
- **Hosting (C7)**: **partial misfit.** The static site can go on IONOS Deploy Now, but Deploy Now has no Node runtime, so the quote endpoint must move to Vercel/Netlify functions or the Hostinger VPS. Either way, the site is split across hosts or the existing hosting goes unused.
- **Cost**: €0–15/mo CMS + €0–20/mo hosting + DB. Free tiers can carry it, at the price of depending on other people's free tiers.
- **Solo burden (C8)**: no security patching, but the highest *integration* burden — dependency upgrades on the front end, schema drift between CMS and code, and content edits that require a rebuild/deploy the owner must trust.

## Option C — Full custom app with embedded CMS

- **Shape**: one Node app that is both the site and the admin. **Payload 3** is the strongest current fit: MIT-licensed, runs *as a Next.js plugin* so the admin panel and front end are a single app and content queries are local DB reads — no separate CMS server, no CORS. Strapi 5 is the alternative but wants a separate long-running Node server (~2GB RAM), a DB and a process manager. ([Payload vs Strapi](https://unfoldcms.com/blog/payload-vs-strapi-2026), [comparison](https://starterpick.com/guides/payload-cms-v3-vs-strapi-v5-2026))
- **Quote generator (C3/C4)**: best fit of all four. Quotes are just another Payload collection — persisted, listable and editable in the same admin the owner already uses for pages, with a Next.js route handler for the Stripe payment link and the webhook. Pricing rules can themselves be a CMS collection, which directly addresses the map's open "pricing maintenance over time" item.
- **i18n (C1)**: field-level — `localization: { locales: ['es','en'], defaultLocale: 'es', fallback: true }` plus `localized: true` on any field; query with `locale: 'es'`. Localization works across all official DB adapters. Cleanest bilingual authoring model of the four.
- **Blog/SEO (C6)**: full control, equal to option B; needs the SEO plumbing (sitemap, hreflang, schema) hand-built rather than plugin-installed.
- **Hosting (C7)**: needs a Node runtime + Postgres/Mongo → **Hostinger VPS (KVM2, ~$15/mo renewal) is the natural home**; IONOS Deploy Now cannot host it. Self-hosting means the maintainer also owns OS patching, TLS renewal, backups and uptime.
- **Cost**: most predictable — one VPS, no per-seat/per-locale metering, software free. **~€180/yr** plus domain/email.
- **Solo burden (C8)**: highest build effort by a distance, and there is no plugin ecosystem to fall back on. Lowest *content* friction once built. Bus-factor of one: nothing works unless the maintainer keeps the app's dependencies current.

## Option D — Site builders (Webflow et al.)

- **Quote generator + datastore (C3/C4): the blocking problem.** Webflow **sunset Logic on 27 June 2025** — no new flows, existing ones disabled — and **User Accounts ended 29 January 2026**. There is no native server-side computation or form-to-CMS write anymore. A quote generator means custom JS on the page plus a third-party automation layer (Zapier/Make) or an external function, and the "persisted, retrievable quotes" requirement lands in a spreadsheet or a third-party DB outside the platform. ([Logic sunset](https://help.webflow.com/hc/en-us/articles/36045959707667-Logic-sunset), [sunset list](https://help.webflow.com/hc/en-us/articles/36046081578515-Feature-sunsets-deprecations))
- Client-side pricing JS also means the formula is publicly readable and trivially tampered with — acceptable only if the server re-computes before creating the Stripe link, which reintroduces a backend.
- **i18n (C1)**: works, but **metered per locale**: Localization Essential $9/mo *per locale* (≤3), Advanced $29/mo *per locale* (≤10, adds localized URLs and automatic visitor routing). Localized URLs — an SEO requirement here — sit in the Advanced tier.
- **Blog/SEO (C6)**: good. Native CMS collections, clean markup, solid meta control.
- **Hosting (C7)**: **worst fit** — Webflow hosts everything itself. The Ionos and Hostinger accounts become dead weight (still useful for email/domain).
- **Cost**: Premium site plan $25/mo annual (20,000 CMS items, 40 collections) + localization $9–29/mo per locale + Zapier/Make for automation ≈ **$45–75/mo, ~€500–800/yr** — the most expensive option and the one most exposed to unilateral repricing and feature sunsets. ([Webflow pricing 2026](https://www.memberstack.com/blog/new-webflow-pricing-in-2026-what-every-plan-costs-and-how-to-choose), [breakdown](https://litextension.com/blog/webflow-pricing/))
- **Solo burden (C8)**: lowest maintenance of all — nothing to patch — but the platform changes under you on its own schedule, as Logic and User Accounts demonstrated.

---

## Comparison at a glance

| | A. WordPress | B. Headless + custom FE | C. Custom app + embedded CMS | D. Webflow |
|---|---|---|---|---|
| Quote logic | Plugin calc engine, or custom PHP | Bespoke function | Bespoke, native to the app | Client-side JS + external service |
| Quote persistence | Form entries / custom table | Separate DB to run | A CMS collection | Outside the platform |
| Stripe payment link | Custom hook on submit | Straightforward | Straightforward | Needs external glue |
| i18n | Polylang/WPML, mature | Astro i18n + CMS locales | Field-level, `localized: true` | Metered per locale |
| Blog + SEO | Strongest ecosystem | Excellent, hand-rolled | Excellent, hand-rolled | Good, built in |
| Fits Ionos/Hostinger | Yes, either, as-is | Split: static Ionos + Node elsewhere | Hostinger VPS only | No |
| Running cost/yr | ~€150–450 | ~€0–400 (free-tier dependent) | ~€180, most predictable | ~€500–800 |
| Build effort | Low | High | Highest | Lowest |
| Ongoing effort | High (patching, licences) | Medium (integration drift) | Medium (own the server) | Lowest (but vendor-driven change) |
| Main risk | Plugin sprawl and security surface | Five vendors for one site | Bus factor of one, no ecosystem | Feature sunsets + repricing |

## Open questions for the decision ticket (#11)

1. **Where does the quote datastore live?** This single answer eliminates D outright and forces B into a split-hosting shape. Worth settling before the platform.
2. **Is the Hostinger VPS actually available**, or is it shared hosting only? C is unbuildable on existing infrastructure otherwise.
3. **How often will pricing rules change?** Frequent changes favour a platform where rules are CMS-editable (C, or A with a custom table) over hard-coded ones.
4. **Tolerance for free-tier dependency** (B) versus licence renewals (A) versus self-hosted ops (C).
5. **Does the owner want to edit content without a deploy step?** A, C and D say yes natively; B depends on the CMS/rebuild wiring.
