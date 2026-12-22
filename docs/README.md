# NextOnUs MVP handoff

[Implementation milestones and branch rules](implementation.md)

**Guest page update.** See [QR and NFC setup](14-guest-page.md) for owner settings and the customer flow. The updated repositories and design include this feature. The v1.9 Word and PDF editions predate it.

Review draft v1.9. This is a specification for the production product. The prototype is a separate demonstration with local data. No production service has been provisioned and no acceptance case has been marked as passed.

## Read the specification

| Source | Pages in the PDF | Focus |
| --- | --- | --- |
| [Product](01-product.md) | 1–3 | Scope, confirmed decisions and open proposals |
| [Experience](02-experience.md) | 4–8 | Roles, screens, enrollment and reward cycle |
| [Wallet and billing](03-wallet-and-billing.md) | 9–12 | Pass updates, campaigns, plans, trial and subscriptions |
| [Operations](04-operations.md) | 13–15 | Languages, Italy, privacy, measurement and targets |
| [Engineering](05-engineering.md) | 16–19 | AWS design, records, API and failure handling |
| [Release](06-release.md) | 20–23 | Delivery stages, acceptance cases and reference links |
| [Authentication](07-authentication.md) | 24 | Apple and Google sign-in rules and tests T25 to T30 |
| [Nearby Reminders](08-nearby.md) | 25–27 | Owner settings, member choice, provider fields and tests T31 to T38 |
| [Counter guide](09-counter.md) | 28 | How owners use a phone to look up a card, stamp or redeem |
| [Next release](10-roadmap.md) | 29 | NextOnUs for Two, Quiet Hours and Smart Win-Back |
| [Personal cards and secure redemption](11-card-security.md) | 30–31 | Wallet restrictions, single-use codes and checks T39 to T46 |
| [Birthday rewards](12-birthday-rewards.md) | 32–33 | Owner setup, optional member details, gift rules and tests T47 to T54 |
| [Brand and domain](13-brand.md) | 34 | Name, logo, domain plan and prelaunch checks |
| [Guest page](14-guest-page.md) | Addendum | Menu, Wi-Fi, Google reviews, social profiles and loyalty access from a QR code or NFC tag |

## Changes in this edition

D11 replaces the earlier working name onUs with **NextOnUs**. The founder prefers **next-on-us.com**. See [the brand guide](13-brand.md) for the logo comparison and P01 checks. A similarly named loyalty provider already operates at [nextonus.app](https://nextonus.app/). Registration, trademark clearance and DNS remain unconfirmed.

The ZIP includes the updated onUs-repos.zip and NextOnUs-Design.zip. The projects keep their paths onUs/onUs-web-app and onUs/onus-api. The Next.js console displays NextOnUs. Earlier screenshots and the v1.9 PDF and Word files document the original branding review. The 54 acceptance checks are unchanged.

Open preview.html in the design package and choose S04. Switch between Desktop and Mobile, or use the sun and moon control to change the theme. Use S05 to choose the card color and check the preview. S02 and S10 show the Apple and Google sign-in buttons. The product walkthrough uses sample data. The console uses the local demo API.

## Birthday rewards in v1.8

D15 adds optional birthday gifts to the MVP specification. The owner chooses the offer and the customer chooses whether to share a day and month with that business. A gift uses the D14 claim code and leaves the stamp cycle intact. Marketing consent remains separate. P10 proposes one gift per year, a prior paid visit and seven days to claim it. Plan access remains open.

The [interface guide](interface.md) covers the four affected screens. The [transaction examples](transactions.md) cover annual issuance and redemption. Open preview/birthday.html from the extracted package to compare available, redeemed and expired gifts with fictional data. The console and API do not issue birthday gifts yet.

## Security in v1.7

D14 makes cards personal in the MVP. Staff can stamp the usual saved pass after checking a qualifying purchase. A reward requires a fresh, single-use code issued through the authenticated cardholder’s web card. A screenshot of the regular barcode or knowledge of the permanent reference cannot authorize redemption. A live code remains sensitive until consumed or expired.

Pages 30–31 cover Apple and Google sharing controls, remaining risks and eight new tests. The 60-second lifetime is a pilot proposal. The [transaction examples](transactions.md) describe issuing a code and redeeming it safely. The code samples are specifications. None of the new controls are implemented in the demo.

## Previous updates

The counter guide covers S07, S11 and the fallback when the camera is unavailable. The Next.js demo supports manual lookup. Scanning a personal QR code from a customer’s phone is planned for the MVP. T03 covers both paths.

On 14 December 2026 the founder reserved R01 to R03 for the release after the MVP. Backlog entries B19 to B21 are separate from the MVP tests. The roadmap examples, pilot checks and success measures are proposals.

## Earlier decisions

D13 adds Nearby Reminders to the MVP. The repositories implement configuration, per-card preferences and pass field preparation. Native delivery still requires issuer setup and device testing. P09 leaves commercial availability open. See the [verification record](verification.md) for what was tested locally.

D12 records the Minimals orange preset for the dashboard and wallet. The [interface guide](interface.md) maps the amber and charcoal palette to controls, text and loyalty cards in both color modes. The preview folder includes the dashboard, desktop and mobile reminder settings and a customer wallet.

D10 confirms Apple and Google as the only sign-up and sign-in providers. It replaces the previous password reset and email code paths. P04 proposes when cardholders sign in. Email can still serve billing, invitations and optional communications. The release checklist now contains 54 cases.

## Use the working files

1. Review the [decision register](decisions.csv). D01 to D15 capture the brief. P01 to P10 are proposals. R01 to R03 record the next release selection. Add an approver, decision date and rationale before changing a proposal’s status. Keep a record of superseded decisions.
2. Assign the [delivery backlog](backlog.csv) in dependency order. Begin issuer, tax and privacy checks immediately. The screen and test identifiers refer to the numbered chapters.
3. Use the [transaction examples](transactions.md) when designing counter and subscription tests. The sample identifiers are fictional.
4. Copy the [acceptance checklist](acceptance.csv) for each build. Record Pass, Fail or Blocked with environment, owner, date, actual result and a link to sanitized evidence. Keep unexecuted tests marked Not run. Never include a real card code or personal details.
5. Update the numbered Markdown files when the team approves a change and keep the PDF and Word editions synchronized for each release. After reflow, review the page guide against the final PDF.
