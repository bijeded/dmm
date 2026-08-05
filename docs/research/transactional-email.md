# Research: transactional email for the HTML quote artifact

- **Question:** How should the HTML quote artifact be delivered by email — via the SMTP account already in use for the DMM Studios domain, or a dedicated transactional email provider?
- **Issue:** [bijeded/dmm#4](https://github.com/bijeded/dmm/issues/4) (parent: #1; related platform research: #2)
- **Date researched / prices verified:** 2026-08-05
- **Status:** research only — no decision. Decision lives in a separate ticket (#13 is blocked by this).

Settled context (not re-litigated): a handful of quotes/week; solo operator; Stripe payment link in the email;
quotes must be **stored and retrievable**, not fire-and-forget; bilingual ES/EN (ES primary), international
recipients; existing hosting on Ionos + Hostinger with domain email/SMTP already in place.

---

## 1. Deliverability & reputation: human mailbox SMTP vs dedicated service

**The core structural problem.** Mailbox SMTP (Ionos Mail Basic/Business, Hostinger Mail, Google Workspace) is
designed for a human typing messages. It gives you no bounce/complaint event stream, no per-message log API, no
suppression list, and — critically — it mixes automated mail with the mail you send by hand from the same
address and the same reputation.

**Hard sending limits on the existing stacks** (all well above a handful of quotes/week, so *volume* is not the
constraint — the constraint is observability and blast radius):

| Provider | Documented limit | Source |
|---|---|---|
| IONOS Mail Basic / Mail Business | 50/hr (contract 0–7 days) rising to **500 emails/hour** after 30 days; exceeding returns `450 Mail send limit exceeded` | [ionos.com/help — mass mailing limits](https://www.ionos.com/help/email/general-topics/what-are-the-mass-mailing-limits/) |
| Hostinger Email | **1,000/day** (Business Starter), **3,000/day** (Business Premium), 100/day trial/legacy; 100 recipients per message; per-mailbox, rolling 24h | [hostinger.com/support — parameters and limits of Hostinger Mail](https://www.hostinger.com/support/4625828-parameters-and-limits-of-hostinger-email/) |
| Hostinger shared hosting PHP `mail()` / SMTP from scripts | 10/min, 100/day (PHP mail); sending disabled automatically on breach | [hostinger.com/support — PHP mail limitation](https://www.hostinger.com/support/11393648-php-mail-limitation-explained-how-to-improve-email-delivery-with-smtp/) |
| Google Workspace | **2,000 messages/day** (500 on trial); 100 recipients per message *via SMTP*; 10,000 total recipients/day; lockout up to 24h on breach | [Google Workspace — Gmail sending limits](https://knowledge.workspace.google.com/admin/gmail/gmail-sending-limits-in-google-workspace) |

**What actually goes wrong at low volume:**

- **Shared IPs either way.** Ionos/Hostinger/Workspace outbound IPs are shared across all their customers, and
  so are the free/entry tiers of every transactional provider (dedicated IPs start at $15/mo on SES Managed
  Dedicated IPs — [SES pricing](https://aws.amazon.com/ses/pricing/) — and are a Pro-tier feature on
  SendGrid, [Twilio SendGrid pricing](https://www.twilio.com/en-us/products/email-api/pricing)). At a handful
  of sends/week a dedicated IP would be actively *harmful*: there is no volume to warm or sustain it. So
  "shared vs dedicated IP" is not a differentiator here — both realistic options are shared-IP.
- **Bounce and complaint handling is the real gap.** Mailbox SMTP gives you a bounce message in a human inbox
  and nothing machine-readable. Transactional providers give webhooks/suppression: e.g. Postmark inbound +
  event webhooks ([Postmark inbound parsing](https://postmarkapp.com/developer/user-guide/inbound/parse-an-email)),
  SES account-level suppression list ([SES sandbox/production docs](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html),
  which notes AWS requires you to "have a process in place for handling bounce and complaint notifications"
  before granting production access). For a quoting workflow, "did the quote actually land?" is a business
  question, not a nicety — an unnoticed hard bounce is a lost deal.
- **Blast radius on the human mailbox.** If automated mail from `hola@` gets marked as spam by a few
  recipients, the reputation damage attaches to the same address and domain used for ordinary client
  correspondence. Splitting sending onto a provider (and ideally a subdomain — see §2) isolates that.
- **Not verifiable from a primary source:** neither Ionos nor Hostinger publishes an SLA, a delivery log
  retention policy, or a feedback-loop/complaint interface for their mailbox SMTP. Treat "you cannot observe
  deliverability" as the working assumption unless proven otherwise in the control panel.

**Bottom line for this section:** at ~5 sends/week no option is disqualified on *limits*. The mailbox-SMTP
option is weak on *observability, bounce handling, and reputation isolation*, not on capacity.

---

## 2. SPF / DKIM / DMARC on the existing domain

Adding a provider alongside existing mailbox mail is a well-trodden path, but there are four specific traps.

**SPF 10-lookup limit.** RFC 7208 §4.6.4: *"SPF implementations MUST limit the total number of those terms to
10 during SPF evaluation… If this limit is exceeded, the implementation MUST return 'permerror'"*
([RFC 7208](https://www.rfc-editor.org/rfc/rfc7208.html)). Each `include:` costs a lookup, and nested includes
count too. Existing Ionos/Hostinger/Workspace includes plus a provider include can approach the ceiling.
`permerror` means SPF effectively fails — and if DKIM alignment isn't also in place, DMARC fails with it.
Mitigation: send from a **subdomain** with its own SPF record (see below), which sidesteps the root record
entirely.

**DKIM selectors do not collide.** RFC 6376: *"To support multiple concurrent public keys per signing domain,
the key namespace is subdivided using 'selectors'"*, and *"All DKIM keys are stored in a subdomain named
`_domainkey`"* ([RFC 6376](https://www.rfc-editor.org/rfc/rfc6376.html)). So a provider's selector (its own
`selector._domainkey.example.com`) coexists cleanly with the mailbox host's selector. Multiple senders on one
domain is a solved problem for DKIM — unlike SPF, there is no shared budget.

**DMARC alignment.** RFC 7489 defines identifier alignment as the RFC5322.From domain matching an
SPF- or DKIM-validated domain; **relaxed** mode (the default) requires only the same organizational domain, so
`quotes.example.com` in the DKIM `d=` aligns with a `From:` at `example.com`, while **strict** mode requires an
exact FQDN match. The `sp=` tag sets a separate policy for subdomains and *"applies only to subdomains of the
domain queried and not to the domain itself"* ([RFC 7489](https://www.rfc-editor.org/rfc/rfc7489.html)).
Practical consequence: if the root domain is (or will be) at `p=reject`, verify that the provider's DKIM
signature aligns before flipping anything, and be aware that a permissive `sp=` weakens subdomain protection.

**Subdomain vs root.** Resend explicitly recommends the subdomain pattern: *"We recommend sending your emails
from one or more subdomains (e.g., `updates.example.com`) instead of your root domain to isolate your sending
reputation and to clearly communicate your intent"*
([Resend domains docs](https://resend.com/docs/dashboard/domains/introduction)). Note Resend uses 1024-bit DKIM
keys per the same page — acceptable to Google (minimum 1024, 2048 recommended) but worth knowing. A quoting
subdomain such as `presupuestos.` / `quotes.` gets its own SPF, its own DKIM selector, and its own reputation,
and leaves the human mailbox untouched.

**Do the 2024+ Gmail/Yahoo bulk-sender rules apply here? Mostly no — but the baseline does.**

- Google's requirements for **all senders**: SPF *or* DKIM, valid forward and reverse DNS (PTR), TLS on
  transmission, spam rate under 0.3%, RFC 5322-compliant formatting
  ([Google sender guidelines](https://support.google.com/a/answer/81126)).
- The **stricter bulk-sender tier** (SPF *and* DKIM *and* DMARC, DMARC alignment, one-click unsubscribe)
  triggers at **5,000+ messages/day to personal Gmail accounts** — orders of magnitude above a handful of
  quotes per week, so it does **not** bind at this volume.
- Yahoo mirrors this: all senders must *"Implement SPF or DKIM at a minimum"* and keep spam rate below 0.3%;
  bulk senders additionally need both plus `p=none` DMARC and one-click unsubscribe
  ([Yahoo sender best practices](https://senders.yahooinc.com/best-practices/)).
- **However:** the one-click-unsubscribe requirement is scoped to *"marketing and subscribed messages"* in both
  policies. A quote sent to someone who requested it is transactional and out of scope. Doing the full
  SPF+DKIM+DMARC set anyway is cheap and is the right default regardless of thresholds.

---

## 3. Provider free tiers and low-volume pricing — verified 2026-08-05

At ~20–25 emails/month, **every provider below is free or effectively free**. The differentiators are log
retention, custom-domain requirements, and inbound/webhook features — not price.

| Provider | Free tier | First paid tier | Custom domain | Log/data retention | Inbound / webhooks | Source |
|---|---|---|---|---|---|---|
| **Resend** | 3,000 emails/mo, **100/day**, 1 domain | Pro $20/mo (50k) | Required to send from own domain | **30 days** (all standard tiers) | Webhooks; inbound available | [resend.com/pricing](https://resend.com/pricing) |
| **Postmark** | **100 emails/mo**, no expiry (Developer tier) | Basic $15/mo (10k), overage $1.80/1k | Required (domain signature) | **45 days**, extendable to 365 days from $5/mo (Pro/Platform) | Inbound parsing **Pro/Platform only**; event webhooks | [postmarkapp.com/pricing](https://postmarkapp.com/pricing), [inbound docs](https://postmarkapp.com/developer/user-guide/inbound/parse-an-email) |
| **Amazon SES** | No standing free tier; new AWS accounts get up to **$200 credits over 12 months**. Sandbox by default: verified recipients only, 200 msg/24h, 1 msg/s | Essentials **$0/mo base + $0.16 per 1,000** (≈ $0.004/mo at this volume) | Verified domain strongly recommended | Retention is whatever you build (CloudWatch/S3) | Inbound $0.10/1k; SNS/EventBridge notifications; Mail Manager $0.15/1k | [SES pricing](https://aws.amazon.com/ses/pricing/), [sandbox docs](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) |
| **SendGrid (Twilio)** | **60-day trial only**, 100/day — not a permanent free tier | Essentials $19.95/mo (50k) | Domain authentication supported | **3 days** searchable activity (Free/Essentials), 7 days Pro | Inbound Parse; event webhooks | [Twilio SendGrid pricing](https://www.twilio.com/en-us/products/email-api/pricing) |
| **Mailgun** | **100 emails/day**, 1 inbound route | Basic $15/mo (10k) | Required | **1 day** (Free & Basic), 5 days Foundation, 30 days Scale | Inbound routing; webhooks | [mailgun.com/pricing](https://www.mailgun.com/pricing/) |
| **Brevo** | **300 emails/day** (~9,000/mo), transactional included, no expiry | Paid tiers by volume | Supported | Not verified from primary source | Transactional API + SMTP relay; webhooks | [Brevo free plan limits (help centre)](https://help.brevo.com/hc/en-us/articles/208580669-FAQs-What-are-the-limits-of-the-Free-plan), [brevo.com/pricing](https://www.brevo.com/pricing/) — *pricing page did not render for automated fetch; figures from Brevo's own help centre* |
| **MailerSend** | **500 emails/mo**, 1 domain, 1 template, 1 webhook, 100 API req/day | Hobby $5.60/mo (5k) | Required (a test domain is provided) | **1 day** on Free/Hobby, 7 days Starter, 30 days Professional | Inbound routing not shown as included on any listed tier; 1 webhook on Free | [mailersend.com/pricing](https://www.mailersend.com/pricing) |
| **Loops** | 1,000 contacts, **4,000 sends/mo**, Loops branding footer required | Paid by contact count; transactional included at no extra fee | Supported | Not published on pricing page | Transactional API | [loops.so/pricing](https://loops.so/pricing) |
| **Scaleway TEM** | **300 emails free per organization** (Essential, pay-as-you-go) | €0.25 per 1,000 beyond free tier; Scale €80/mo (100k) | Required (domain verification) | Not published on pricing page | — | [scaleway.com/en/pricing](https://www.scaleway.com/en/pricing/managed-services/#transactional-email) |

**Reading the table for this use case:**

- **Disqualified by the constraints:** *SendGrid* — its free offer is a 60-day trial, so a permanent zero-cost
  setup is impossible; the first real tier is $19.95/mo for volume 2,000× what's needed. *Loops* — the free
  tier mandates Loops branding in the footer, which is wrong on a client-facing price quote, and its pricing
  model is contact-based (marketing-shaped), not transactional.
- **Postmark's 100/mo free tier** comfortably covers ~25 quotes/month, but leaves no headroom if the same
  account also sends contact-form notifications, receipts, and password resets. Worth sizing against total
  app email, not just quotes.
- **Log retention is the sleeper issue.** Mailgun and MailerSend retain **1 day** on their free tiers, and
  SendGrid 3 days. If the answer to "did the client receive the quote three weeks ago?" must come from the
  provider, that rules those out — Resend (30d) and Postmark (45d) are the strong ones. **But** the stated
  constraint is that quotes are stored and retrievable *in the platform's own datastore*, which makes provider
  retention a debugging convenience rather than the system of record. Don't over-weight it.
- **SES is the cheapest steady state by a wide margin** (~$0.004/month at this volume) but carries the most
  setup: sandbox exit request, bounce/complaint handling you must build, and no built-in UI for browsing
  message history. It trades recurring cost for one-time and ongoing operator effort — directly against the
  "solo operator, spare time" constraint.

---

## 4. HTML email rendering constraints that shape the quote artifact

The quote is a document with a price, line items, and a CTA — i.e. exactly the layout email is worst at.

**Table layout is non-negotiable, because of Outlook's Word engine.** Microsoft's own documentation states
Outlook *"uses the HTML parsing and rendering engine from Microsoft Office Word"* and enumerates unsupported
CSS: **`float`, `display`, `position`, `background-image`, `background-position`, `background-repeat`,
`max-width`, `min-width`, `overflow`, `z-index`, `text-shadow`, `table-layout`** are all on the unsupported
list, and `form`, `input`, `button`, `script`, `iframe`, `object` are unsupported HTML elements
([Microsoft — Word HTML and CSS rendering capabilities in Outlook](https://learn.microsoft.com/en-us/previous-versions/office/developer/office-2007/aa338201(v=office.12))).
That single document explains most of email's weirdness: no positioning, no background images, no forms
in-message, and `<table>` as the only reliable layout primitive.

**Flexbox and grid are not reliable.** Can I Email records `display: flex` at ~83% ("78.05% + 4.88%"), with
Outlook 2007–2013 among the non-supporters
([caniemail — display:flex](https://www.caniemail.com/features/css-display-flex/)). For a document that must
render identically for an international client base on unknown clients, that residual is not acceptable —
nested tables with `align`/`valign` and explicit widths remain the safe construction.

**Dark mode is partial and destructive.** `@media (prefers-color-scheme)` sits at **41.86%** support; Yahoo!
Mail rewrites the query into invalid syntax, AOL filters it out, HEY converts it to `@media (false)`, and
Outlook.com/Outlook for Mac inject `data-ogsc`/`data-ogsb` attributes when recolouring
([caniemail — prefers-color-scheme](https://www.caniemail.com/features/css-at-media-prefers-color-scheme/)).
Practical rule: assume some clients will forcibly invert your colours. Avoid pure-white logo PNGs on
transparent backgrounds, don't encode meaning in colour alone (a red "total due" that inverts to pink is a
problem), and test the price block against inversion.

**Image blocking / no web fonts.** Images may be blocked by default; **the price, the currency, the totals and
the client's name must be live HTML text, never baked into an image.** Every `<img>` needs a meaningful `alt`
attribute (`alt` is a supported attribute per the Microsoft table above). Web fonts are unsupported in the
Word engine — specify a font stack ending in a system font and design for the fallback, not the webfont.

**Gmail's ~102KB clipping threshold** is universally reported by email tooling vendors but **could not be
verified from a Google primary source** — Google does not document the exact byte figure in its help centre.
Treat it as a real operational constraint of unconfirmed precision: keep the total HTML well under ~100KB.
This is a genuine risk for a quote with many line items, and it argues for keeping the email a *summary* that
links out.

**CTA buttons.** Because `background-image` and `padding` behave inconsistently in the Word engine, the
standard technique is a table-cell button with `bgcolor` plus a padded `<a>`, optionally wrapped in a
VML `<v:roundrect>` inside `<!--[if mso]>` conditional comments for rounded corners in Outlook. VML is the
Microsoft-specific vector markup the Word engine understands; a plain `background-color` + `border-radius`
button degrades to a square in Outlook, which is cosmetically acceptable — the VML path is optional polish, not
a correctness requirement. Do **not** attempt a `<button>` or `<form>`: both are unsupported elements
([Microsoft, as above](https://learn.microsoft.com/en-us/previous-versions/office/developer/office-2007/aa338201(v=office.12))).

**Accessibility & bilingual.** Set `lang="es"` (or `en`) on the root element, use `role="presentation"` on
layout tables so screen readers skip them, use real `<th>` for the line-item table's headers, and keep the
Stripe CTA's link text descriptive ("Pagar presupuesto #1234" rather than "click here"). Send a **plain-text
alternative** (`multipart/alternative`) — it is required for good deliverability practice and it is what some
clients and accessibility setups actually render. The plain-text part must contain the price and the payment
URL.

**Should the "view / pay online" link carry the real content? — the key design question.**
Every constraint above (clipping, blocked images, dark-mode inversion, Word CSS, no interactivity, no reliable
web fonts) points the same way: the email should be a short, robust, table-based **summary** — client name,
quote reference, total, validity date, one prominent CTA — and the canonical, fully-designed, bilingual,
paginated quote should live at a URL on the site, where the Stripe payment flow also lives. This also satisfies
the "quotes must be stored and retrievable" constraint by construction: the email links to the stored record
rather than *being* the record. The tradeoff to weigh in the decision ticket: a link-only email is slightly
more friction for the client, and a URL with a quote total in it needs an unguessable token (not a sequential
ID) since it is emailed in cleartext.

---

## 5. How each option is driven from the platform candidates (issue #2)

| Platform | Mailbox SMTP path | Provider path | Notes |
|---|---|---|---|
| **WordPress (plugins or custom code)** | Native `wp_mail()` / PHP `mail()` — on Hostinger shared hosting this is capped at **10/min, 100/day** and sending is auto-disabled on breach ([Hostinger](https://www.hostinger.com/support/11393648-php-mail-limitation-explained-how-to-improve-email-delivery-with-smtp/)) | WP Mail SMTP supports API mailers for **Brevo, Mailgun, SendGrid, Postmark, Amazon SES, Resend, MailerSend, Google Workspace** plus generic SMTP, and its Pro tier logs every sent email with resend capability ([wordpress.org/plugins/wp-mail-smtp](https://wordpress.org/plugins/wp-mail-smtp/)) | Lowest-effort pairing: swap the mailer in a settings screen, no code. API mailers beat SMTP here — they avoid host-level port/rate restrictions entirely. |
| **Headless CMS + custom front end** | Not really available — there's no PHP host to relay through; you'd be opening an SMTP connection from a serverless function to a mailbox account, with credentials in env vars and no bounce feedback | Provider REST API called from a serverless function (Vercel/Netlify/Cloudflare route). All providers here ship official SDKs | Cleanest pairing. Quote record written to the CMS/DB, then the provider API called with the rendered HTML; provider webhook updates delivery status on the stored record. |
| **Full custom app with embedded CMS** | Same as above — possible but pointless | Same as above, plus you own the storage layer outright and can consume **inbound** email (Postmark inbound parsing, SES inbound at $0.10/1k) to thread client replies onto the quote record | Most control, most build time. Inbound-parsing features only pay off in this pairing. |
| **Webflow** | Not possible for a custom-designed quote — Webflow's native form notifications are fixed-format, and there is no server-side code in a standard Webflow site | Two routes: (a) an external serverless function that Webflow forms/webhooks post to, which then calls the provider API; (b) **Webflow Cloud**, which deploys Next.js (via the OpenNext Cloudflare adapter) or Astro (via `@astrojs/cloudflare`) with real **API routes and server-side rendering** — subject to a 100MB request body limit, a 20-second request timeout, and Request/CPU-minute quotas pooled per site plan ([Webflow Cloud docs](https://developers.webflow.com/webflow-cloud/intro), [framework customization](https://developers.webflow.com/webflow-cloud/environment/framework-customization)) | Webflow Cloud materially changes the old "Webflow can't do server-side" assumption and deserves checking in the #2 decision. Quote *storage* still needs an external datastore or Webflow Cloud object storage. |

Cross-cutting: **on every platform, provider-API integration is easier than SMTP integration** — no
long-lived connection, no port blocking, no credentials for a real human mailbox sitting in an app's
environment variables, and delivery events arrive as webhooks you can write onto the stored quote.

---

## 6. Open questions / what to verify before deciding

1. **Total app email volume, not just quotes.** Contact-form notifications, Stripe receipts, reminders, and
   password resets all share the quota. Postmark's 100/mo free tier and Resend's 100/day cap are only
   comfortable once this number is known.
2. **Where is the domain's DNS actually hosted** — Ionos or Hostinger? Check the current SPF record's real
   lookup count (`include:` chains resolve recursively) before assuming a provider include fits under the
   RFC 7208 limit of 10.
3. **Is there an existing DMARC record, and at what policy?** If `p=` is already `quarantine`/`reject`,
   verify the provider's DKIM alignment on a test send before going live.
4. **Subdomain naming** — a Spanish-language subdomain (`presupuestos.`) vs a neutral one (`mail.`, `quotes.`)
   for a bilingual, international audience. Cosmetic but irreversible-ish once reputation accrues.
5. **Brevo's current paid pricing** could not be read from the live pricing page by automated fetch; the free
   tier (300/day) is confirmed from Brevo's help centre. Verify paid tiers manually if Brevo is shortlisted.
6. **Gmail's ~102KB clipping threshold** is not documented by Google in a primary source. If the quote email
   might approach that size, test empirically rather than trusting the number.
7. **Retention as system of record.** Confirm the platform stores the full rendered quote itself; if so,
   provider log retention (1 day on Mailgun/MailerSend free) drops from blocking to merely annoying.
8. **Does the operator want a UI for browsing sent mail?** Postmark and Resend have good dashboards; SES has
   essentially none without building it. This is the main hidden cost of SES's near-zero price.
9. **Stripe integration seam** — whether the payment link is generated at quote-creation time or the email
   links to a page that creates the Stripe session on demand. Affects whether the emailed URL must stay valid
   indefinitely, and therefore how the token is scoped/expired.
