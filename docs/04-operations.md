# European launch and Italian billing

An Italian business can serve a German-speaking visitor without changing the owner dashboard language. Store language preferences separately from currency, billing country and time zone. Use the same card and balance in every language.

| Locale | Join action | Example reward |
| --- | --- | --- |
| Italian  it | Salva la carta | Dopo cinque tagli a pagamento, il sesto è gratis. |
| English  en | Save card | After five paid haircuts, the sixth is free. |
| French  fr | Enregistrer la carte | Après cinq coupes payantes, la sixième est offerte. |
| German  de | Karte speichern | Nach fünf bezahlten Haarschnitten ist der sechste kostenlos. |
| Spanish  es | Guardar tarjeta | Tras cinco cortes de pago, el sexto es gratis. |

## Translation and accessibility

Use an explicit preference first, then a supported browser language, then the business default. The public website falls back to English. Localize forms, plural forms, errors, terms, wallet fields, emails and supported Stripe surfaces. Clearly label merchant content in its original language if no translation exists. Hold marketing sends with missing translations.

Use locale-aware dates, decimal separators and currency. Show the zone on deadlines. Target WCAG 2.2 AA with keyboard navigation, visible focus, screen-reader status updates, 200% zoom, sufficient contrast and text equivalents for stamp icons. Test every locale on a narrow phone.

## Finance checklist before charging

Collect the legal name, address, country, billing email and relevant tax ID. For Italy support Partita IVA, Codice Fiscale, codice destinatario and PEC where required. Restrict tax details to billing roles.

Have an Italian accountant review domestic sales, intra-EU business customers, invalid VAT numbers, non-EU sales, refunds and credit notes. Verify tax registrations and VAT evidence before enabling a market. Test applicable FatturaPA submission through Sistema di Interscambio and handle rejections. A Stripe receipt alone cannot confirm fiscal delivery.

# Privacy and merchant obligations

Treat these controls as a launch checklist for professional review. The business determines its loyalty offer and audiences. Document which party controls each data use, including NextOnUs’s own account and billing records.

| Area | Proposed operational control | Evidence for launch |
| --- | --- | --- |
| Collection | Use account ID and locale. Name and email are optional. D15 accepts day and month only by choice. Exclude birth year, GPS and payment card data. | Field inventory and purpose for each field |
| Notices | Show the business and platform contacts, terms and privacy notice before enrollment. Record versions. | Five reviewed language versions |
| Marketing | Keep consent optional, unchecked and specific to business and channel. Log text version, time, source and withdrawal. | Consent receipt and immediate suppression test |
| Rights | Reverify identity, scope requests to the right merchant and track access, correction, export and deletion requests. | Dated case, encrypted export and completion record |
| Providers | Review agreements, subprocessors, transfer mechanisms and incident responsibilities. Use EU storage where available. | Signed agreements and transfer map |
| Rewards | Check Italian prize promotion rules and local restrictions for each template, especially regulated goods. | Reviewed merchant terms and eligible markets |

## Birthday preferences

Explain the purpose before asking. Record the member’s choice per business. Allow correction, export and removal. Keep marketing consent separate. Review lawful basis, notices and retention before launch. See pages 32–33.

## Retention and deletion proposal

Use one-day export links, 30 days for redacted operational logs and 90 days for campaign delivery detail. Review dormant cards after 24 months. Never erase earned value just because a subscription ends. Agree a notice and wind-down process with merchants before launch.

Delete or anonymize personal fields and disable wallet credentials on an approved erasure request. Explain the effect on rewards before confirmation. Retain only justified suppression, fraud or statutory accounting records under an approved schedule. Make sure a backup restore reapplies deletions. Privacy and finance reviewers must approve the schedule before collection.

# Measurement and service targets

The pilot should show whether merchants can enroll returning customers and run a busy counter without help. Define one business day by the location’s configured time zone and use consistent windows for comparisons.

| Measure | Definition | Use |
| --- | --- | --- |
| Activation | Businesses with a first real stamp within seven days of publishing divided by published businesses observed for seven days | Identify onboarding problems. |
| Return rate | Cards with a second paid visit on a later day within 30 days of the first, divided by cards with 30 days of observation | Compare repeat visits by program. |
| Reward use | Stamp rewards redeemed within 30 days divided by stamp rewards observed for 30 days | Review difficult or unclear offers. |
| Trial conversion | Businesses paying by seven days after trial end divided by businesses whose trial ended at least seven days ago | Assess willingness to pay. |
| Monthly recurring revenue | Sum monthly fees and one twelfth of annual fees after recurring discounts. Exclude trials, VAT and one-time fees. | Track subscription revenue. |

Exclude test accounts and reversed events. Display denominators, reporting window and last refresh. Owners see their own joins, visits, rewards and repeat rates. Admins see aggregate subscriptions, cancellations, revenue and service health. Report trial conversions only after a full cohort matures.

## Proposed pilot targets

At ten visit submissions per second for 15 minutes, aim for a 95th percentile below 1.5 seconds for the server response, excluding camera time. Require zero duplicate receipts with different outcomes and zero cross-business disclosures. Aim for 99% of wallet update requests to reach the provider within five minutes while providers are healthy.

Start with five to ten Italian businesses across at least two service types. Observe the first live visit at each. Investigate every failed redemption, compare setup time and collect reasons for canceling. A higher return rate alone does not establish that the loyalty card caused the increase.
