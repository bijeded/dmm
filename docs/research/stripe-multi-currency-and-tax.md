# Stripe: multi-currency + tax collection for a Spain-based autónomo

> ## ⚠️ RETRACTED IN PART — WRONG COUNTRY
>
> **This document assumes the seller is based in Spain. That assumption was wrong.** DMM Studios operates from **Mexico**.
>
> **Do not trust anything below on tax or fees.** Every VAT, reverse-charge, VIES, Stripe Tax, AEAT and fee-table conclusion is void — including the EEA/UK/international fee figures, which do not apply to a Mexican account.
>
> **What still holds** is jurisdiction-neutral Stripe product behaviour:
> - Payment Links never expire; Checkout Session URLs die after ~24h.
> - Payment Links support `tax_id_collection`, `automatic_tax`, inline `price_data`, custom fields and `restrictions.completed_sessions.limit`.
> - Adaptive Pricing presents local currency at no cost to the seller.
> - Payment Links can be created programmatically with a per-quote amount.
>
> **Read [`stripe-mexico.md`](./stripe-mexico.md) instead.** It supersedes this document and reaches a different conclusion on the payment rail: SPEI does not work on Payment Links, and OXXO caps at 10,000 MXN unrefundable, so the "Payment Links, not Checkout Sessions" recommendation below does not survive contact with the Mexican market.
>
> Kept for the product facts and as honest history. See issue bijeded/dmm#3 for the retraction, and bijeded/dmm#17 for the reopened payment-rail decision.

Research date: **2026-08-05**. Issue: bijeded/dmm#3.
Scope: what Stripe supports *today* for (a) charging international clients in several currencies, (b) collecting client tax info at checkout — for a Spain-based sole trader selling web design/dev, quoting via an emailed HTML artifact with a payment link.

Everything below is a Stripe *product* fact with a source link unless marked **[tax advice caveat]**, which flags something a gestor/asesor fiscal must confirm.

---

## Answer in brief

1. **Multi-currency: solved, and you barely have to do anything.** Price everything in EUR (your settlement currency) and let **Adaptive Pricing** present local currency in 150+ countries. It is **always on for Payment Links**, no code, and **you pay 0%** — the 2–4% conversion fee is baked into the rate the customer sees. ([Adaptive Pricing](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing))
2. **Tax ID collection: solved on Payment Links too.** `tax_id_collection[enabled]=true` plus `tax_id_collection[required]=if_supported` exists on **both** Checkout Sessions and Payment Links. ([Payment Link create](https://docs.stripe.com/api/payment_links/payment_links/create), [Collect tax IDs](https://docs.stripe.com/tax/checkout/tax-ids))
3. **Stripe Tax calculates and reports; it does not file for you** outside the US. EU filing is via partners (Marosa, Taxually) at extra cost. ([File and remit](https://docs.stripe.com/tax/filing))
4. **B2B reverse charge is automatic** when an EU customer outside Spain gives a valid-format `eu_vat` number. A Spanish customer giving a Spanish `es_cif`/NIF gets **no** reverse charge (correct — domestic sale, 21% IVA). ([EU tax](https://docs.stripe.com/tax/supported-countries/european-union))
5. **Stripe validates format synchronously, government databases asynchronously** (VIES for EU VAT, plus AU ABN and GB VAT). Reverse charge is applied on *format* match, before/regardless of VIES confirming. That risk is yours. ([Collect tax IDs → Validación](https://docs.stripe.com/tax/checkout/tax-ids))
6. **Build the quote flow on Payment Links created via the API**, one per quote, with an inline `price_data` amount. It does everything a Checkout Session does for this use case *and* survives being sat in an inbox for a week — a Checkout Session URL expires after 24h.
7. **Product tax code**: `txcd_10701200` "Website Design" exists. Whether your work is an *electronically supplied service* is the one genuinely load-bearing question here and it is **[tax advice caveat]** territory (see §5).
8. Spanish account fees: EEA cards **1,5% + 0,25 €**, UK **2,5% + 0,25 €**, international **3,15% + 0,25 €**, +**2%** when conversion happens. ([stripe.com/es/pricing](https://stripe.com/es/pricing))

---

## 1. Presentment vs settlement currency

Stripe distinguishes three currencies ([Accepted currencies](https://docs.stripe.com/currencies)):

- the **customer's payment method** currency,
- the **charge / presentment** currency,
- the **settlement** currency — what your bank account accepts.

Your "integration currency" is what you set on the Price or PaymentIntent. It is what shows in the Dashboard and **it is the currency Stripe Tax uses to record liability in its reports** — worth knowing when reconciling with your modelo 303/349.

If the charge currency ≠ your settlement currency, Stripe converts, and a conversion fee applies. A Spain-based account settles in **EUR** by default; Stripe supports enabling additional settlement currencies in some countries by attaching a bank account per currency, with fees charged in that currency ([Settle in additional currencies](https://docs.stripe.com/payments/currencies/settlement-payouts), [Payouts](https://docs.stripe.com/payouts)).

> **Not confirmed from a primary source:** the exact list of *additional* settlement currencies available specifically to an ES account. The docs describe the mechanism generically and point at the Dashboard's [payout settings](https://dashboard.stripe.com/settings/payouts). Check the Dashboard rather than trusting a list. For a solo agency there is almost certainly no reason to hold anything but EUR.

You can charge in 135+ currencies and receive in your preferred one ([Accepted currencies](https://docs.stripe.com/currencies)).

## 2. Multi-currency prices: Adaptive Pricing vs `currency_options`

### Adaptive Pricing (recommended)
Stripe picks the presentment currency by ML from the session, converts at a rate guaranteed 24h, and handles everything ([docs](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing)).

- **Always enabled for Payment Links** — not togglable. Configurable for Checkout in [payment settings](https://dashboard.stripe.com/settings/adaptive-pricing).
- Requires your price currency to be one of **your settlement currencies** (EUR — fine).
- **You pay 0%; customers pay 2–4%** embedded in the exchange rate.
- Refunds: refund in EUR, customer receives their original amount at the original rate. No FX loss for either side.
- `presentment_details.presentment_amount` / `presentment_currency` land on `checkout.session.completed` — useful for your records.
- **Does not apply** to sessions using `capture_method=manual`, custom (pay-what-you-want) amounts, Elements+PaymentIntents, or currencies already listed in a price's `currency_options`.
- Test by passing `prefilled_email=test+location_FR@example.com` on the Payment Link URL.

### Manual `currency_options`
Set fixed amounts per currency on a Price: `currency_options[usd][unit_amount]=1200` ([Manual currency prices](https://docs.stripe.com/payments/checkout/localize-prices/manual-currency-prices)). Stripe explicitly **recommends Adaptive Pricing instead**, to avoid FX-fluctuation risk. Manual prices override Adaptive Pricing for those currencies.

Gotcha if you ever combine manual prices with Stripe Tax: `tax_behavior` must be specified **per currency**, or Checkout silently falls back to the default currency.

**Verdict for DMM:** quote in EUR, do nothing, get Adaptive Pricing free.

## 3. Stripe Tax

What it does: calculates tax per transaction from your business location, your registrations, the customer location, the product tax code, and whether the customer is a VAT-registered business ([EU tax](https://docs.stripe.com/tax/supported-countries/european-union)). It also **monitors thresholds** and emails you when you're approaching a registration obligation ([monitoring](https://docs.stripe.com/tax/monitoring)).

What it does **not** do: file. Outside the US, filing is via partners — **Marosa** (EU VAT) and **Taxually** (global); TaxJar does US only ([File and remit](https://docs.stripe.com/tax/filing)).

For a Spain-based business ([EU tax → Businesses based in the EU](https://docs.stripe.com/tax/supported-countries/european-union)):

- **Domestic registration** in ES is the baseline. Add it under [Locations](https://dashboard.stripe.com/tax/locations).
- **"Small seller" option**: if total EU sales are **under 10 000 EUR/calendar year**, and the sales are digital products or goods, and to **individuals** in other EU countries — no registration elsewhere needed; Spanish VAT applies. Stripe tracks you against the 10 000 EUR line if you tick this. Note this threshold concerns **B2C** only; B2B EU sales are reverse-charged regardless.
- Over the threshold: either register per country, or register for **Union OSS** in Spain and file one return ([EU OSS](https://vat-one-stop-shop.ec.europa.eu/one-stop-shop_en)).
- Spain is fully supported as both a business location and customer location, with **all product tax codes** ([Supported countries](https://docs.stripe.com/tax/supported-countries)).

**[tax advice caveat]** Whether *your* specific services fall in the OSS/digital-services regime at all depends on §5. If you're only doing bespoke B2B work for businesses, OSS may never come into play, because B2B cross-border services are reverse-charged and go on the **modelo 349** instead. Confirm with a gestor.

Pricing: **Tax Basic** = 0,5% per transaction (no-code integrations) or **0,45 € per transaction** (API integrations); **Tax Complete** from **80,00 €/month** on an annual contract ([stripe.com/es/pricing](https://stripe.com/es/pricing)). For a low-volume agency doing a handful of quotes a month, Tax Basic API pricing (€0.45/txn) is negligible.

## 4. Collecting and validating customer tax IDs

Enable on a Checkout Session **or Payment Link**:

```
tax_id_collection[enabled]=true
tax_id_collection[required]=if_supported
```

`required=if_supported` forces the customer to provide a tax ID **if their billing country is in the supported list**; default is `never` ([changelog 2024-09-30](https://docs.stripe.com/changelog/acacia/2024-09-30/requiring-customer-tax-id-checkout-session-paymentlink), [Payment Link create](https://docs.stripe.com/api/payment_links/payment_links/create)).

Behaviour ([Collect customer tax IDs](https://docs.stripe.com/tax/checkout/tax-ids)):

- Checkout **shows/hides the field based on the customer's country** (shipping address if present, else billing). Only **one** tax ID per customer.
- It collects **business** tax IDs only. Stripe's own disclaimer: you must ensure only business IDs are entered.
- If a Customer already has a saved tax ID, the form **isn't shown at all**, even with collection enabled.
- Results land in `checkout.session.completed` → `customer_details.tax_ids[]` as `{type, value}`, e.g. `{"type":"eu_vat","value":"FRAB123456789"}`.

### `customer_update`
Only relevant when you pass an existing `customer`/`customer_account`:

| Param | Effect |
|---|---|
| `customer_update[name]=auto` | saves the legal entity name typed at checkout onto the Customer |
| `customer_update[address]=auto` | uses/saves the checkout **billing** address (replaces saved ones) |
| `customer_update[shipping]=auto` | same for shipping; requires `shipping_address_collection` |

With `automatic_tax` and a *new* customer, Checkout saves the address automatically and no `customer_update` is needed ([Collect taxes in Checkout](https://docs.stripe.com/payments/checkout/taxes)).

### Types relevant to you
From the supported-types table ([source](https://docs.stripe.com/tax/checkout/tax-ids)); "affects tax" = Stripe Tax will *not* apply tax when this ID is given:

| Country | Enum | Example | Affects tax calc |
|---|---|---|---|
| ES | `eu_vat` | `ESA1234567Z` | **Yes** |
| ES | `es_cif` (Spanish NIF, ex-CIF) | `A12345678` | **No** |
| any EU | `eu_vat` | `DE123456789` | Yes |
| GB | `gb_vat` | `GB123456789` | Yes |
| GB (NI) | `eu_vat` | `XI123456789` | Yes |
| CH | `ch_vat` | `CHE-123.456.789 MWST` | Yes |
| NO | `no_vat` | `123456789MVA` | Yes |
| CA | `ca_gst_hst` | `123456789RT0002` | Yes |
| AU | `au_abn` | `12345678912` | Yes |
| US | — | — | *see below* |

**`us_ein` is not in the Checkout supported-types table.** US sales tax exemption isn't driven by an EIN the way EU VAT is by a VAT number, so don't design around collecting one. (For a Spanish seller invoicing a US business this is largely moot — see §5.)

Note the ES row: a Spanish client entering `es_cif` correctly does **not** suppress IVA, because a domestic sale is a domestic sale. An `eu_vat`-format ES number would; Stripe additionally states a **domestic** tax ID never triggers reverse charge ([EU tax → Reverse charge](https://docs.stripe.com/tax/supported-countries/european-union)).

### Validation — read this carefully
> "Stripe verifies that the tax IDs provided have the correct format, but not that they're valid." Stripe then performs **asynchronous** validation against government databases for **EU VAT (VIES)**, **UK VAT**, and **AU ABN**. ([Collect customer tax IDs → Validación](https://docs.stripe.com/tax/checkout/tax-ids))

And the important consequence:

> "If you use Stripe Tax and your customer provides a tax ID, Stripe Tax applies reverse charge or zero-rating per applicable law **as long as the tax ID matches the required number format, regardless of its validity**."

So: a customer can type a well-formed but bogus VAT number, get zero-rated at checkout, and VIES can come back `unverified` minutes later. **You are liable.** Practical mitigations: listen for tax-ID verification status changes, and don't fulfil until the ID verifies — or, for a quote flow, simply get the VAT number *before* generating the quote and validate it yourself against VIES server-side, then hard-code the tax treatment into the quote.

## 5. Reverse charge, exports, and place of supply

### EU cross-border B2B
Stripe applies reverse charge automatically when an EU customer in a different country provides an EU VAT number; the invoice must state the reverse charge and shows no tax amount ([EU tax → Reverse charge](https://docs.stripe.com/tax/supported-countries/european-union)).

Two documented limits:
- **No domestic reverse charge.** Spain→Spain B2B is always taxed at Spanish rates by Stripe.
- **No per-country eligibility conditions.** "Stripe assumes that all services sold to customers with a business tax ID are eligible for reverse charge." If a destination country has extra conditions, Stripe won't model them. **[tax advice caveat]**

### How Stripe decides where a service is supplied
Stripe's own summary ([EU tax → Sales of services](https://docs.stripe.com/tax/supported-countries/european-union)):

- **Digital goods / electronically supplied services** → taxable in the **customer's** country. Stripe uses a single prioritised address rather than the two-pieces-of-evidence test, but retains all evidence on the Customer.
- **Services that can be delivered remotely** → customer's country for **businesses** and for **individuals outside the EU**; **seller's country** for individuals in other EU countries.
- **Other services** (`txcd_20030000` General – Services) → seller's country for individuals, customer's country for businesses.

### Is "web design" an electronically supplied service?
This is the crux, and Stripe cannot answer it for you.

- Stripe ships **`txcd_10701200` "Website Design — a service to design a website or webpage"**, alongside `txcd_10701100` Website Hosting, `txcd_10701300` Website Data Processing, `txcd_10103001` SaaS – business use, and `txcd_20060000` Professional Services ([Tax codes](https://docs.stripe.com/tax/tax-codes)).
- **[tax advice caveat]** Under EU law an *electronically supplied service* must be essentially automated with minimal human intervention (Implementing Regulation 282/2011, Art. 7; Annex I). Annex I explicitly lists "website supply, web-hosting, distance maintenance of programmes and equipment", but the Regulation equally explicitly says services **are not** electronically supplied where the internet is only a means of communication — bespoke, human-delivered design/dev work usually lands there. **Bespoke custom web design for a client is very likely a general B2B service (place of supply = customer, reverse charge), not an ESS**, while a templated self-serve site builder or hosting subscription plausibly is an ESS. Which PTC you assign changes Stripe's calculation, so pick it with your gestor, and don't assume `txcd_10701200` is automatically right just because it says "website design".
- Practically for B2B it usually doesn't matter — both routes land on "customer's country / reverse charge". It matters for **B2C in other EU countries** (ESS → their VAT rate + OSS; general remote service → Spanish IVA at 21%) — exactly the case the small-seller 10 000 EUR rule governs.

### Non-EU
- **Export of services to a non-EU customer** is generally outside the scope of Spanish IVA. Stripe's remote-service rule already gives "customer's country" for non-EU individuals and all businesses. **[tax advice caveat]** — verify against AEAT before wiring in any "no VAT for non-EU" assumption; use of/enjoyment rules can pull some supplies back into Spain.
- **UK, Switzerland/Liechtenstein, Norway** are supported by Stripe Tax with **all product tax codes** in both directions (business location and customer location), unlike most non-EU countries which are digital-products-only ([Supported countries](https://docs.stripe.com/tax/supported-countries), [Tax in Europe](https://docs.stripe.com/tax/supported-countries/europe)). Stripe collects `gb_vat`, `ch_vat`, `no_vat` at checkout and each suppresses tax when provided.
- **[tax advice caveat]** UK/CH/NO each have their own registration triggers for foreign suppliers of digital services (notably: no de-minimis threshold for non-established sellers of B2C digital services in the UK; Norway's VOEC scheme; Switzerland's global-turnover test). **I could not confirm current threshold figures from a Stripe primary source** — Stripe's Europe page just says "different rules determine when and how you need to register" and points at the per-country registration links. Do not encode any threshold number without checking the tax authority directly. B2B sales to those countries are generally reverse-charged to the buyer.

## 6. Payment Links vs Checkout Sessions — the actual decision

This is the practical fork for an emailed quote. Verified against [Create a payment link](https://docs.stripe.com/api/payment_links/payment_links/create) and [Create a payment link (guide)](https://docs.stripe.com/payment-links/api).

| Capability | Payment Link | Checkout Session |
|---|---|---|
| `tax_id_collection[enabled]` | ✅ | ✅ |
| `tax_id_collection[required]=if_supported` | ✅ | ✅ |
| `automatic_tax[enabled]` (Stripe Tax) | ✅ | ✅ |
| One-off arbitrary amount via inline `price_data` | ✅ (up to 20 line items) | ✅ |
| Custom fields | ✅ **max 3** (text / numeric / dropdown), each optional-able, with `default_value` | ✅ same limit |
| Custom text (submit, after-submit, ToS) — 1200 chars | ✅ | ✅ |
| Prefill customer email | ✅ via `?prefilled_email=` URL param ([customize](https://docs.stripe.com/payment-links/customize#customize-checkout-with-url-parameters)) | ✅ `customer_email` / `customer` |
| Prefill name / address / **tax ID** | ❌ not supported | ❌ (but you can attach an existing Customer that already has them) |
| Attach a specific existing Customer up-front | ❌ — only `customer_creation: always \| if_required` | ✅ `customer` / `customer_account` |
| Reconciliation key | ✅ `?client_reference_id=` (≤200 chars) + `metadata` copied to sessions | ✅ |
| Adaptive Pricing | ✅ **always on, can't disable** | ⚙️ Dashboard toggle |
| Post-purchase invoice PDF | ✅ `invoice_creation[enabled]` + `invoice_data` (footer, custom fields, `account_tax_ids`) | ✅ |
| Usage cap | ✅ `restrictions[completed_sessions][limit]` — set to **1** for a single quote | n/a |
| Deactivate manually | ✅ `active=false` + `inactive_message` (≤500 chars) shown to the customer | expire via API |
| **Time-based expiry** | ❌ **no `expires_at` field exists on Payment Links** | ✅ `expires_at`, and sessions expire automatically after **24 hours** |
| Lifetime of the URL | indefinite until deactivated | ~24h |

The decisive rows: **Checkout Session URLs expire in ~24 hours**, which is fatal for a quote that sits in an inbox over a weekend. Payment Links live until you kill them, and `restrictions.completed_sessions.limit = 1` makes each link single-use. The only real losses versus Checkout Sessions are (a) you can't pre-attach a Customer or prefill their address/VAT number, and (b) no built-in expiry date — you must deactivate links yourself (a cron/scheduled job flipping `active=false` after your quote validity window, with a friendly `inactive_message`).

Also note **`name_collection`** on Payment Links: `name_collection[business][enabled]=true` collects a business name — pair with tax ID collection for a proper B2B invoice.

Payment Links themselves carry **no extra Stripe fee**; standard processing fees apply. Turning on post-purchase invoicing costs **0,4%** per invoice (capped ~2 USD) ([stripe.com/es/pricing](https://stripe.com/es/pricing)).

## 7. Fees for a Spanish account

From [stripe.com/es/pricing](https://stripe.com/es/pricing), fetched 2026-08-05:

| Item | Fee |
|---|---|
| EEA standard cards | **1,5% + 0,25 €** |
| EEA premium cards (commercial/corporate) | **2,8% + 0,25 €** |
| UK cards | **2,5% + 0,25 €** |
| International (non-EEA/non-UK) cards | **3,15% + 0,25 €** |
| Currency conversion | **+2%** |
| Adaptive Pricing | 0% to you; **2–4% to the customer**, embedded in the rate ([source](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing)) |
| Stripe Tax Basic | **0,5%/txn** (no-code) or **0,45 €/txn** (API) |
| Stripe Tax Complete | from **80,00 €/month**, annual contract |
| Payment Links | no additional fee |
| Post-purchase invoice (Invoicing Starter) | **0,4%** per paid invoice |

Stripe defines the **EEA card** set to include GB, TR, IS, NO, LI, MC, SM, VA, Gibraltar, Channel Islands etc. ([Accepted currencies → EEA card pricing](https://docs.stripe.com/currencies)) — but the pricing page prices **UK cards separately at 2,5%**, so treat the docs list as a regional definition and the pricing page as authoritative on rates.

> **Not confirmed:** a separate acquiring **"cross-border fee"** line for ES accounts. The only cross-border figure I found on stripe.com/es (1% + 0,30 €) sits in the **Issuing** section and is not a card-acceptance fee. Assume international-card + conversion are the two surcharges that apply to you, and confirm on your own Dashboard's pricing page.

## Recommendation

**Build the quote flow on Payment Links created via the API, one link per quote.**

Concretely:

1. Configurator computes a EUR total → server creates a Payment Link with inline `price_data` (currency `eur`, `unit_amount`, `product_data.name` = "Diseño web — <client>", `tax_behavior=exclusive`, and the PTC your gestor signs off on).
2. Set on every link:
   - `automatic_tax[enabled]=true`
   - `tax_id_collection[enabled]=true`, `tax_id_collection[required]=if_supported`
   - `name_collection[business][enabled]=true`
   - `billing_address_collection=required`
   - `restrictions[completed_sessions][limit]=1`
   - `invoice_creation[enabled]=true` (gives the client a real PDF factura)
   - `metadata[quote_id]` for reconciliation
   - `inactive_message` = "Este presupuesto ha caducado — escríbenos para uno nuevo."
3. Email the artifact with `…?prefilled_email=<client>&client_reference_id=<quote_id>`.
4. Scheduled job flips `active=false` past your quote validity window — this is your expiry, since Payment Links have none.
5. Webhook on `checkout.session.completed` → read `customer_details.tax_ids`, `presentment_details`, mark the quote paid.

**Client handling:**

- **Spain** — 21% IVA, always. Their NIF via `es_cif` won't (and shouldn't) remove it.
- **EU B2B** — require the VAT number; reverse charge applies automatically; report on modelo 349. **Validate the number against VIES yourself before sending the quote**, because Stripe zero-rates on format alone and settles the real check asynchronously.
- **EU B2C** — Spanish IVA while you're under the 10 000 EUR small-seller line (register the small-seller option in Stripe so it tracks you); revisit only if you cross it or if your offering shifts toward something genuinely automated/ESS.
- **Non-EU (UK, CH, NO, US, CA, AU…)** — treat as export of services, no Spanish IVA, collect their tax ID where Stripe supports it (`gb_vat`, `ch_vat`, `no_vat`, `ca_gst_hst`, `au_abn`) so Stripe suppresses tax and the invoice looks right. Don't build a US EIN flow.
- **Currency** — do nothing. Price in EUR, Adaptive Pricing localises for free.

Don't over-buy: **Tax Basic** at €0.45/API-transaction is right for this volume. Skip Tax Complete and filing partners until EU B2C volume actually justifies OSS.

## Open questions / needs human confirmation

1. **[tax advice caveat, highest priority]** Is DMM's work an *electronically supplied service* or a general B2B service? Determines the PTC (`txcd_10701200` vs `txcd_20060000`/`txcd_20030000`) and the EU B2C treatment. Ask a gestor.
2. **[tax advice caveat]** Does DMM currently need a **VAT-ROI / VIES** registration in Spain to issue reverse-charge invoices to EU businesses at all? (Spain requires ROI registration for intra-EU operations — Stripe assumes you have it.)
3. **[tax advice caveat]** Non-EU export treatment under AEAT use-and-enjoyment rules — confirm no Spanish IVA is genuinely due.
4. **Unconfirmed from Stripe primary source:** current UK/CH/NO registration thresholds for a Spanish supplier. Check HMRC / ESTV / Skatteetaten directly.
5. **Unconfirmed:** exact additional settlement currencies available to an ES account (check Dashboard), and whether a distinct acquiring cross-border fee applies (check your own pricing page).
6. **Decide:** do you *want* Stripe Tax at all initially, or hand-set 21%/0% per quote from your own logic? Stripe Tax's value here is threshold monitoring and reporting more than calculation.
7. **Design decision:** Payment Links can't prefill a client's VAT number. If you already have it (repeat client), you either accept them retyping it, or switch that path to a Checkout Session with a pre-attached Customer and accept the 24h expiry.

## Sources checked

Stripe (primary):
- [Adaptive Pricing](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing)
- [Manual currency prices](https://docs.stripe.com/payments/checkout/localize-prices/manual-currency-prices)
- [Accepted currencies](https://docs.stripe.com/currencies)
- [Settle in additional currencies](https://docs.stripe.com/payments/currencies/settlement-payouts) · [Payouts](https://docs.stripe.com/payouts)
- [Collect customer tax IDs with Checkout](https://docs.stripe.com/tax/checkout/tax-ids) (incl. full supported-types table + validation section)
- [Collect taxes in Checkout](https://docs.stripe.com/payments/checkout/taxes)
- [Tax in the European Union](https://docs.stripe.com/tax/supported-countries/european-union)
- [Tax in Europe (outside EU)](https://docs.stripe.com/tax/supported-countries/europe)
- [Countries supported by Stripe Tax](https://docs.stripe.com/tax/supported-countries)
- [Product tax codes](https://docs.stripe.com/tax/tax-codes)
- [File and remit](https://docs.stripe.com/tax/filing)
- [Create a payment link — API reference](https://docs.stripe.com/api/payment_links/payment_links/create)
- [Create a payment link — guide](https://docs.stripe.com/payment-links/api)
- [Track a payment link (URL parameters)](https://docs.stripe.com/payment-links/url-parameters)
- [Changelog: requiring customer tax ID](https://docs.stripe.com/changelog/acacia/2024-09-30/requiring-customer-tax-id-checkout-session-paymentlink)
- [stripe.com/es/pricing](https://stripe.com/es/pricing)

EU (for tax framing, cited rather than fetched — verify with a gestor):
- [EU One Stop Shop](https://vat-one-stop-shop.ec.europa.eu/one-stop-shop_en)
- Council Implementing Regulation (EU) 282/2011, Art. 7 + Annex I (definition of electronically supplied services)
- [VIES VAT number validation](https://ec.europa.eu/taxation_customs/vies/)

Also queried: Context7 `/websites/stripe` for `tax_id_collection` / `customer_update` / VIES — consistent with the live docs above.
