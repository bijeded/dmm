# Stripe for a Mexico-based seller: currency, fees, payment methods and tax

Research for [#15](https://github.com/bijeded/dmm/issues/15). Supersedes the Spain-based pass in
[#3](https://github.com/bijeded/dmm/issues/3) — nothing from that pass is carried over. No EU/VAT/VIES
material applies here.

Seller: DMM Studios, solo web design / development / AI agency, **based in Mexico**. Clients: Mexican
plus international (US especially). Quote flow is built on **Payment Links** because they never expire.

Sources are live Stripe documentation and Stripe support pages, fetched August 2026. Every claim below
is either linked to a primary Stripe source or explicitly marked as unverified.

---

## TL;DR — the four things that change the design

1. **A Mexican Stripe account settles only in MXN.** Multi-currency settlement is not available in
   Mexico. There is no USD balance and no USD payout. Quoting in USD does not get you USD.
2. **Adaptive Pricing is effectively dead for this account.** It requires the price currency to be one
   of your settlement currencies; MXN is the only one. So prices must be in MXN, and Adaptive Pricing
   then converts *outward* for foreign buyers at their cost — which is actually the good outcome.
3. **SPEI does not work with Payment Links.** Bank transfers are explicitly unsupported on Payment
   Links. OXXO *is* supported on Payment Links but is capped at **10,000 MXN**, which is below most
   project quotes. So the quote link is realistically **cards only**.
4. **Stripe does not issue CFDI for your sales.** Stripe issues a CFDI only for *its own fees to you*.
   Client-facing CFDI must go through a PAC, entirely outside Stripe (or via a marketplace app such as
   Facturapi). Stripe Tax computes IVA; it does not timbra anything.

---

## 1. Availability and settlement

Stripe is live in Mexico ([stripe.com/newsroom — Stripe launches in Mexico](https://stripe.com/newsroom/news/stripe-launches-mexico)).

### Settlement currency

**Multi-currency settlement is available in AE, AU, CH, EU, GB, HK, LI, NO, SG, US only.** Mexico is
not on the list ([docs.stripe.com/payouts/multi-currency-settlement](https://docs.stripe.com/payouts/multi-currency-settlement)).

> "Stripe automatically converts all incoming funds into your default currency."
> — [docs.stripe.com/payments/currencies/settlement-payouts](https://docs.stripe.com/payments/currencies/settlement-payouts)

Consequence: **everything lands in MXN.** You cannot hold or be paid out in USD on a Mexican Stripe
account. Any charge presented in a non-MXN currency is converted to MXN by Stripe, and that conversion
carries the 2% currency-conversion fee (see §2).

Stripe support states the constraint even more tightly for domestic rails:

> "Stripe accounts in Mexico can only charge Mexican cards in MXN" … "can only receive transfers in MXN currency."
> — [support.stripe.com — Supported payment methods in Mexico](https://support.stripe.com/questions/supported-payment-methods-in-mexico)

**If USD banking is a real requirement**, the only routes are outside Stripe-MX: a foreign entity with
its own Stripe account (a different business, with its own tax consequences), or a non-Stripe USD
receiving account. Both are entity/tax questions → **flag for [#16](https://github.com/bijeded/dmm/issues/16)**.

### Payout timing

From [docs.stripe.com/payouts](https://docs.stripe.com/payouts):

| Item | Mexico |
| --- | --- |
| Initial payout speed (first payout) | **7 calendar days** |
| Standard payout speed | **3 business days** |
| Minimum payout amount | 10 MXN |
| Bank detail required | **CLABE**, 18 characters |
| Schedule restrictions | None — manual, daily, weekly or monthly all available |

Mexico has no mandatory-daily-payout restriction (unlike Brazil and India). Payouts falling on a
weekend or holiday move to the next business day.

OXXO settles on its own slower clock (§4).

---

## 2. Fees on a Mexican account

From [stripe.com/mx/pricing](https://stripe.com/mx/pricing):

| Item | Fee |
| --- | --- |
| Domestic cards (Mexican-issued) | **3.6% + 3.00 MXN** per successful charge |
| International cards | **+0.5%** on top of the domestic rate → 4.1% + 3.00 MXN |
| Currency conversion (when required) | **+2%** |
| Bank transfers and local payment methods (incl. OXXO, SPEI) | **4% + 3.00 MXN** |
| Dispute | 150.00 MXN |
| Meses sin intereses (3-month) | **from 5%** additional |

Note how much higher this is than the EU/US baseline — the Spain pass's ~1.5% + €0.25 numbers are
void and misleading. Budget **~4.1–6.1%** all-in for an international card payment (4.1% + 2% FX if
the buyer's currency is not MXN).

### IVA on Stripe's own fees

Stripe's published Mexican prices **exclude IVA**. IVA is charged on top:

> "value-added tax (Impuesto al Valor Agregado in Spanish, referred to as IVA) applies to all Stripe
> fees at the prevailing standard rate" … "applied in addition to Stripe's product and service fees."
> — [support.stripe.com — Taxes on Stripe fees for Mexico based businesses](https://support.stripe.com/questions/taxes-on-stripe-fees-for-mexico-based-businesses)

So a 3.6% headline fee is **3.6% × 1.16 ≈ 4.18%** in cash terms (the IVA is creditable if you are
registered and receive the CFDI — see below).

**Mexico-specific administrative requirement:** to get a deductible CFDI for those fees you must
upload a **Constancia de Situación Fiscal** to the Stripe Dashboard. Since 1 April 2023 Stripe issues
monthly IVA invoices (CFDI 4.0) to qualifying accounts. Without the document:

> "Stripe will include your fees in a monthly global invoice issued to the general public"
> — [support.stripe.com — Accounts from Mexico: update your tax information](https://support.stripe.com/questions/accounts-from-mexico-update-your-tax-information-and-upload-your-constancia-de-situación-fiscal-in-order-to-keep-on-receiving-your-monthly-cfdi-invoices)

i.e. a *factura al público en general*, from which you cannot claim the deduction or the IVA credit.
**Action item regardless of what the spec decides: upload the Constancia.**

---

## 3. Pricing in MXN vs USD, and Adaptive Pricing

### The binding constraint

> "Adaptive Pricing requires the currency for your prices to be one of your settlement currencies."
> — [docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing)

MXN is the only settlement currency available to this account (§1). Therefore:

- **Price in MXN → Adaptive Pricing works.** It is *always on for Payment Links* and cannot be turned
  off there ("Adaptive Pricing is always enabled for Payment Links",
  [docs.stripe.com/payment-links/api](https://docs.stripe.com/payment-links/api)). A US client sees
  the quote converted to USD automatically, and pays in USD.
- **Price in USD → Adaptive Pricing does not apply.** The Checkout page presents the original
  currency, and Stripe converts USD→MXN at settlement, charging you the **2% conversion fee**.

### Who pays for the conversion

| Approach | Seller cost | Buyer cost |
| --- | --- | --- |
| Price in MXN, Adaptive Pricing converts | **0%** | 2–4% baked into the presented exchange rate |
| Price in USD, Stripe converts at settlement | **2%** | Their own bank's FX, if any |

> "You pay 0% / Your customers pay 2–4% … You don't directly pay any additional Stripe fees for
> Adaptive Pricing, as all such fees are paid for by your customers."
> — [adaptive-pricing docs](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing)

Refunds under Adaptive Pricing use the original exchange rate, so a refund costs you nothing extra.

### Recommendation

**Denominate the catalogue and the quote in MXN.** It is the only option that keeps Adaptive Pricing
alive, costs the seller nothing on FX, and matches the currency the money actually lands in. The
downside is real and should be stated in the spec: a US client sees a peso-denominated quote converted
at a rate carrying a 2–4% spread, and the peso amount is what is contractually owed, so **FX risk on a
long project sits with the buyer, not you** — the inverse of quoting in USD.

If a USD-denominated *presentation* is wanted for sales reasons, the honest way to do it is to compute
the USD headline number yourself in the quote artifact at a rate you choose, with a stated validity
window, while the Payment Link itself stays in MXN. That gives a USD-looking quote with none of the 2%
settlement conversion cost. (This is a spec/UX decision, not a Stripe capability.)

Testing note: append `+location_XX` to the prefilled email to preview what a buyer in country `XX`
sees — `?prefilled_email=test+location_US@example.com` on the Payment Link URL.

---

## 4. Mexican payment methods, and what actually works on Payment Links

A Mexico-based account can accept: Visa / Mastercard / Amex credit and debit, virtual cards, OXXO,
SPEI bank transfer, Meses Sin Intereses, Google Pay and Apple Pay
([support.stripe.com](https://support.stripe.com/questions/supported-payment-methods-in-mexico)).

### Product-support matrix (the load-bearing table)

| Method | Payment Links | Checkout Sessions | Invoicing | Notes |
| --- | --- | --- | --- | --- |
| Cards (MXN) | ✅ | ✅ | ✅ | Domestic debit has high decline rates |
| **OXXO** | ✅ | ✅ | ❌ | **Max 10,000 MXN**, min 10 MXN, MXN only, domestic only |
| **SPEI / bank transfer** | ❌ **not supported** | ✅ | ✅ | MXN only |
| Meses Sin Intereses | via card settings | ✅ | — | From 5% extra |

### OXXO detail

From [docs.stripe.com/payments/oxxo](https://docs.stripe.com/payments/oxxo):

- Product support explicitly lists **✓ Payment Links, ✓ Checkout**, and **✗ Invoicing, ✗ Billing,
  ✗ Adaptive Pricing**.
- Presentment currency **MXN only**; **domestic only, no cross-border**.
- **Transaction limits: minimum 10.00 MXN, maximum 10,000.00 MXN.** This is the killer — most web
  build quotes will exceed it, so OXXO is only usable for small add-ons or deposits under ~10k MXN.
- Voucher expires after 5 days by default (configurable 1–7 via `expires_after_days`).
- Settlement is slow: payments made Tue–Thu settle the following Monday; Fri–Mon settle the following
  Wednesday. Confirmation arrives by the next business day after the customer pays in store.
- **OXXO payments cannot be refunded** and cannot be disputed. If you want to refund an OXXO payment
  you must credit the customer by some other process you build yourself.
- Some MCCs are prohibited for OXXO. Notably **6538 "Software" is prohibited**. Web design/development
  is normally 7372 or 7379, not 6538, but **the account's MCC should be checked** before assuming OXXO
  is available. *Unverified: which MCC Stripe will assign to this business.*

### SPEI detail

From [docs.stripe.com/payments/bank-transfers](https://docs.stripe.com/payments/bank-transfers):

- MXN bank transfers are supported for MX business locations, via the `customer_balance` payment method
  type. The customer gets a virtual CLABE and pushes funds from their own bank.
- The product-support table is unambiguous: **Payment Links — "No admitido"**, and the page closes with
  "Las transferencias bancarias no admiten Payment Links ni transferencias internacionales."
- Supported on **Checkout** (requires setting `customer` on the session), **Invoicing**, and
  **Subscriptions**.
- MX accounts get *domestic* transfers only; international/SWIFT inbound is US-only.
- Unreconciled funds sit in a customer cash balance; Stripe auto-returns after 75 days, sweeps at 90.

### Design implication for the quote flow

This is a genuine conflict with the settled constraint "quote flow uses Payment Links because they
never expire". For a typical project quote above 10,000 MXN, **a Payment Link can only be paid by
card**, at 3.6%+ (domestic) or 4.1%+ (international) plus IVA. SPEI — the cheapest, most natural rail
for a Mexican B2B client paying tens of thousands of pesos — is unreachable from a Payment Link.

Options for the spec to weigh (all are decisions, not findings):

1. **Card-only Payment Link.** Simplest, honours the never-expires constraint, costs ~4.2% inc. IVA.
2. **Payment Link + a manual SPEI instruction block in the quote email.** Client transfers directly to
   the business CLABE outside Stripe; you reconcile by hand. Zero Stripe fee, no automation.
3. **Stripe Invoicing alongside the Payment Link.** Stripe hosted invoices *do* support SPEI, and
   hosted invoice pages do not expire the way Checkout Sessions do. This is the only route that gets
   SPEI *inside* Stripe. Costs Stripe Invoicing fees. Worth a follow-up ticket.
4. **Checkout Session generated on demand** from a long-lived quote URL — i.e. keep the never-expiring
   artifact at your own tokenized URL (already planned per #4) and mint a fresh Checkout Session when
   the client clicks "pay". This gets SPEI *and* sidesteps the 24h expiry problem, at the cost of
   needing server code. **This looks like the strongest option** and directly revisits the #3
   Payment-Links-vs-Checkout conclusion, which was reached without knowing SPEI is Payment-Links-hostile.

---

## 5. Tax: IVA, Stripe Tax, RFC and CFDI

### What Stripe Tax does for Mexico

Mexico is the **one exception** in Latin America where Stripe Tax gives full support to a locally
established business, not just remote sellers:

> "In this region, your business needs to be a remote seller with no physical presence … The only
> exception to this rule is if your business is in Mexico, where full support is available."
> — [docs.stripe.com/tax/supported-countries/latin-america-and-caribbean/mexico](https://docs.stripe.com/tax/supported-countries/latin-america-and-caribbean/mexico)

- Tax type: **VAT (IVA)**. Registration threshold: **1 transaction**.
- "When both your business and your customer are in Mexico, Stripe calculates Mexican VAT unless the
  sale is exempt or zero-rated."
- IVA is collected on sales to **both individuals and business customers** — there is no EU-style
  reverse charge that zeroes out B2B. A Mexican business client is charged the 16%.
- **Limitation:** Stripe Tax "doesn't support the reduced VAT rates that apply in the Northern or
  Southern Border Region of Mexico." If you sell to a client in a border-region rate zone, Stripe will
  apply the standard rate.
- Stripe Tax works on Payment Links via `automatic_tax[enabled]=true`
  ([docs.stripe.com/payment-links/customize](https://docs.stripe.com/payment-links/customize)). It
  collects the billing address to determine the rate.

*Unverified from a Stripe primary source in this pass:* that the standard rate Stripe applies is 16%.
The Stripe pages say "Mexican VAT" without naming the rate. 16% is the LIVA standard rate but I could
not extract the statute text (the diputados.gob.mx LIVA PDF would not parse). **Confirm with the
contador ([#16](https://github.com/bijeded/dmm/issues/16)).**

### Collecting the client's RFC

Supported. From [docs.stripe.com/invoicing/customer/tax-ids](https://docs.stripe.com/invoicing/customer/tax-ids):

| Country | Enum | Description | Example | Impact on tax calculation |
| --- | --- | --- | --- | --- |
| MX | `mx_rfc` | Mexican RFC number | `ABC010203AB9` | **No** |

Two things to note:

1. **"Impact in Tax Calculation: No"** — supplying an RFC does *not* suppress or change the IVA Stripe
   Tax charges (unlike an EU VAT number, which triggers reverse charge). It is stored and displayed
   only. This matches §5's "collected on sales to both individuals and business customers".
2. **Stripe does not validate RFCs.** Automatic government-database validation exists for AU ABN, EU
   VAT and GB VAT only. RFC gets **format validation at entry** and nothing more: "Si la validación
   automática no está disponible, debes verificar estas ID manualmente." You are responsible for
   accuracy.

Tax ID collection is supported on Payment Links — "To display a customer's tax ID and legal business
name on invoices, enable tax ID collection on your Payment Links"
([payment-links/customize](https://docs.stripe.com/payment-links/customize)). Payment Links can also
collect **business names** (`name_collection[business][enabled]`), billing addresses, phone numbers,
and up to N **custom fields** (text / numeric / dropdown). Between `tax_id_collection`,
`name_collection` and `billing_address_collection` you can capture everything a PAC needs *except*
**régimen fiscal** and **uso de CFDI**, which have no native Stripe field — those would go in a
**custom field dropdown**.

### CFDI — the important negative result

**Stripe does not issue CFDI for your sales to your clients. Full stop.**

The only CFDI Stripe produces is the monthly one for **its own fees charged to you** — that is the
whole content of the two Mexico support articles ("monthly IVA invoices (version 4.0)", Constancia de
Situación Fiscal requirement). Nothing in Stripe Invoicing, Stripe Tax, Checkout or Payment Links
timbra a CFDI with the SAT.

Concretely: a Stripe "invoice" PDF is a commercial receipt, not a *comprobante fiscal*. It has no UUID,
no sello digital, no certificate. It will not satisfy a Mexican client who needs to deduct the expense,
and it will not satisfy SAT.

**So CFDI must be issued through a PAC, entirely outside Stripe.** The two shapes available:

1. **Manual / your existing facturación process.** Client pays via Stripe; you separately issue the
   CFDI through whatever PAC you use. Zero integration work, ongoing manual step per sale.
2. **A PAC integration driven off Stripe webhooks.** [Facturapi](https://marketplace.stripe.com/apps/facturapi)
   is listed on the Stripe App Marketplace and advertises "SAT-compliant CFDI invoicing and payments in
   Mexico" automated off Stripe workflows. *Unverified:* its exact trigger surface (whether it fires on
   a raw `payment_intent.succeeded` / `checkout.session.completed` from a Payment Link, or only on
   Stripe Invoicing objects) and its pricing — the marketplace page did not render for fetching. **This
   needs a direct look at facturapi.io docs before the spec commits to it.**

Also unresolved and firmly in contador territory: the **CFDI complemento de pago (REP)** obligation
when a quote is paid in instalments or after the CFDI was issued, and whether the CFDI should be
*Ingreso* at quote-acceptance or at payment (PUE vs PPD). → **[#16](https://github.com/bijeded/dmm/issues/16)**.

---

## 6. Retenciones — the biggest gap between "quoted" and "collected"

**Stripe has no concept of Mexican retenciones.** There is no withholding field, no `retencion` line
item, and Stripe Tax computes IVA *charged*, never IVA *withheld*. Any retención is a settlement
between you and your client that happens on the CFDI, not on the Stripe charge.

The mechanics under Mexican law, which **I could not verify from a primary source in this pass** — the
LIVA/LISR PDFs on diputados.gob.mx did not parse and I will not assert statute from memory — but which
determine the answer:

- Whether a **persona moral** client must withhold IVA when receiving *servicios personales
  independientes* from a **persona física**, and at what fraction of the IVA.
- Whether a matching **ISR retención** applies on professional-services payments from a persona moral
  to a persona física.
- Whether either applies at all when the **seller is a persona moral** (commonly: no).

The decisive variable is therefore **whether DMM Studios invoices as a persona física con actividad
empresarial / servicios profesionales, or as a persona moral**, plus the régimen (RESICO changes the
retención picture again). This is exactly the "depends on the owner's tax regime rather than on Stripe"
case. → **[#16](https://github.com/bijeded/dmm/issues/16), and it should be the first question asked.**

### Why the spec has to care, even before the contador answers

If retenciones apply, the client legally pays you **less than the CFDI total**, while **Stripe will
have charged the full amount** — Stripe knows nothing about the withholding. Two incompatible flows:

- **Card / Payment Link:** the client cannot withhold. They pay 100% through Stripe. The retención then
  has to be squared up afterwards, which is messy and may not be permissible depending on the answer.
- **SPEI / manual transfer:** the client transfers the net-of-retención amount, which is the normal
  Mexican B2B behaviour, and the CFDI records the retención. This *works naturally* — and it is
  precisely the rail that Payment Links do not support (§4).

**This is the strongest argument in this entire document for not making Payment Links the only path for
Mexican business clients.** If retenciones apply to this business, a card-only Payment Link is
structurally wrong for B2B domestic sales. Consumer/small clients and foreign clients are unaffected.

---

## 7. Exporting services to foreign clients

The commercially attractive case: services provided from Mexico and *aprovechados en el extranjero*
(consumed abroad) are **exported services**, taxed at **IVA 0%** rather than 16%. 0%-rated is much
better than exempt — it still lets you credit input IVA (including the IVA on Stripe's fees).

**Marked unverified.** I could not extract the LIVA text (art. 29) from the primary source, and Stripe's
docs say nothing about Mexican export-of-services rules — Stripe Tax's Mexico page only covers
cross-border sales *of goods into* Mexico, not services *out of* Mexico. The specific things the
contador must pin down (**[#16](https://github.com/bijeded/dmm/issues/16)**):

- Which conditions make web design / development / AI work qualify as *aprovechamiento en el
  extranjero* — in particular whether the deliverable being a website serving Mexican end-users
  disqualifies it.
- What SAT accepts as **evidence of export**: presumably the contract, the CFDI issued to a foreign
  recipient with RFC genérico `XEXX010101000`, and proof of payment received from abroad. Whether
  Stripe's payout is acceptable proof of foreign-origin payment is doubtful, since **the funds arrive
  from Stripe's Mexican entity in MXN**, not from the foreign client (§1). This is a real risk created
  by the MXN-only settlement constraint and should be raised explicitly with the contador.
- Whether the 0% rate needs to be reflected in Stripe at all, or only on the CFDI.

**What Stripe will do meanwhile:** Stripe Tax's Mexico rules are written for sales *into* Mexico. For a
foreign customer it will not apply Mexican IVA, and it may attempt to apply the *destination country's*
tax if you have registered there. **You should not register Stripe Tax in foreign jurisdictions
casually** — registering creates the obligation Stripe then collects on. Keep Stripe Tax registrations
to Mexico unless the contador says otherwise.

### Practical consequence for pricing

If domestic sales carry 16% IVA and export sales carry 0%, the **same headline price means different
net revenue** unless the quote is explicit. The quote generator must decide whether catalogue prices
are IVA-inclusive or IVA-exclusive, and it must branch on client country. Recommendation: hold prices
**IVA-exclusive** internally, and let Stripe Tax add IVA at checkout via `automatic_tax` — Stripe Tax
supports both behaviours via the price's `tax_behavior`, and exclusive avoids the price silently
changing meaning across borders.

---

## 8. Summary of open questions

### For the contador ([#16](https://github.com/bijeded/dmm/issues/16))

1. **Persona física vs persona moral, and régimen** — determines everything about retenciones. Ask first.
2. Do Mexican business clients withhold IVA and/or ISR on these services under our regime, and at what rates?
3. Confirm the standard IVA rate applied (16%) and whether any border-region client is plausible.
4. Do our services qualify for IVA 0% export treatment, and what evidence does SAT require?
5. Is a Stripe MXN payout from Stripe's Mexican entity acceptable evidence of payment from a foreign client?
6. CFDI mechanics: PUE vs PPD, complemento de pago, timing relative to quote acceptance.
7. Which PAC, and can it be driven off Stripe webhooks?

### For the spec

1. **MXN or USD denomination** — the research recommends MXN with an optional computed USD display (§3).
2. **Payment Links vs on-demand Checkout Sessions** — #3's conclusion was reached without knowing SPEI
   is unsupported on Payment Links. Option 4 in §4 revisits it and looks strongest.
3. **IVA-inclusive vs IVA-exclusive catalogue prices** (§7).
4. Whether OXXO is offered at all given the 10,000 MXN ceiling (§4).
5. Which extra fields the Payment Link / Checkout must collect for the PAC: RFC, razón social, régimen
   fiscal, uso de CFDI, código postal fiscal (§5).

### Housekeeping, do now regardless

- Upload the **Constancia de Situación Fiscal** to the Stripe Dashboard, or Stripe's fee CFDIs go into
  a global public invoice and become non-deductible (§2).
- Check the **MCC** Stripe assigns the account — MCC 6538 "Software" is prohibited for OXXO (§4).

---

## Appendix: sources

- [stripe.com/mx/pricing](https://stripe.com/mx/pricing) — Mexican fee table
- [docs.stripe.com/payouts](https://docs.stripe.com/payouts) — payout speeds, CLABE
- [docs.stripe.com/payouts/multi-currency-settlement](https://docs.stripe.com/payouts/multi-currency-settlement) — MX excluded
- [docs.stripe.com/payments/currencies/settlement-payouts](https://docs.stripe.com/payments/currencies/settlement-payouts)
- [docs.stripe.com/currencies](https://docs.stripe.com/currencies) — MXN minimum charge 10 MXN
- [docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing) — settlement-currency requirement, 0% seller / 2–4% buyer
- [docs.stripe.com/payments/oxxo](https://docs.stripe.com/payments/oxxo) — limits, product support, no refunds
- [docs.stripe.com/payments/bank-transfers](https://docs.stripe.com/payments/bank-transfers) — SPEI, Payment Links unsupported
- [docs.stripe.com/payment-links/api](https://docs.stripe.com/payment-links/api) — Adaptive Pricing always on
- [docs.stripe.com/payment-links/customize](https://docs.stripe.com/payment-links/customize) — tax IDs, names, custom fields, automatic_tax
- [docs.stripe.com/tax/supported-countries/latin-america-and-caribbean/mexico](https://docs.stripe.com/tax/supported-countries/latin-america-and-caribbean/mexico) — Stripe Tax MX
- [docs.stripe.com/invoicing/customer/tax-ids](https://docs.stripe.com/invoicing/customer/tax-ids) — `mx_rfc`
- [support.stripe.com — Supported payment methods in Mexico](https://support.stripe.com/questions/supported-payment-methods-in-mexico)
- [support.stripe.com — Taxes on Stripe fees for Mexico based businesses](https://support.stripe.com/questions/taxes-on-stripe-fees-for-mexico-based-businesses)
- [support.stripe.com — Accounts from Mexico: update your tax information](https://support.stripe.com/questions/accounts-from-mexico-update-your-tax-information-and-upload-your-constancia-de-situación-fiscal-in-order-to-keep-on-receiving-your-monthly-cfdi-invoices)
- [marketplace.stripe.com/apps/facturapi](https://marketplace.stripe.com/apps/facturapi) — listing exists; contents unverified

**Could not verify from a primary source:** the LIVA/LISR statute text (retención rates, art. 29 export
conditions) — diputados.gob.mx serves these only as PDFs that did not parse. The Facturapi marketplace
listing did not render. Everything depending on these is flagged for #16 rather than asserted.
