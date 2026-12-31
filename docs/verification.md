# Verification scope

## M11

### Staff accounts

On 31 December 2026 all 214 API tests passed against DynamoDB Local, and all 60 web tests passed with the production build. The work is on `milestone/11-operations`, not committed or deployed.

- **Invitations by email.** API tests cover the invited address, another one, one the provider had not verified, none at all, a repeated address, sending again, five emails a day per address and an email that does not leave. The browser checks simulated the sent email and the matching sign-in.
- **Closed notice.** The Overview was checked closed, after a failed attempt to reopen and reopened.
- **API.** Tests cover a link used once, by three people at the same time, after 48 hours, replaced and cancelled. They cover access before the confirmation, every owner route refused to staff, another shop, their own card, a removal while a stamp is being saved, seats taken at the same moment, a smaller plan now or scheduled, a paused and a closed shop, and what is left after deleting the person or the shop.
- **Browser.** Headless Chrome ran against a separate local table: invite, accept, confirm, stamp, redeem and remove with two sessions. Sign-in and an older API were simulated. Layout was checked at 320, 390 and 1280 px in five languages, mixing light and dark.
- **AWS.** On 31 December 2026 an invitation by link with a Google sign-in, the confirmation, closing and reopening worked on development.
  An invitation email also arrived, sent from the shop name.
- **Email frame.** The new frame with logos and footer was checked in Chrome at 320 and 700 px, and the campaign preview in five languages. All 215 API tests pass.
- **Open.** Accepting an emailed invitation on AWS, a phone camera, and the new email frame in Gmail, Outlook and Apple Mail were not tested. Staff are not assigned to one site.

### Owner reports

On 31 December 2026 all 221 API tests passed against DynamoDB Local, and all 64 web tests passed with the production build. The API is deployed on development.

- **AWS.** The log shows new stamps and three requests answered without an error. 41 older visits and rewards were copied, and a second run found nothing left to copy. The report code then counted 40 visits and 4 rewards from the live table.
- **API.** Tests cover days in the time zone of the shop, the change to summer time, corrections, the 30-day limit for returning customers, a deleted card, Starter, invalid periods, and staff or another owner asking for a report or a history.
- **Browser.** Headless Chrome checked real stamps, a correction and a stamp by staff, the CSV file, a failed request, an empty shop and Starter. Layout was checked with sample numbers at 320, 390 and 1280 px in five languages, mixing light and dark.
- **Open.** The history of a customer was not opened on AWS. Speed with a large number of visits was not measured.

## M10

### Customer data requests

On 30 December 2026 all 198 API tests passed against DynamoDB Local, and all 59 web tests passed with the production build.

- **API.** Tests read the whole table after a deletion and look for the name, address, member and pass code. They cover another customer and another shop left alone, a stamp at the same moment, an interrupted cleanup, visits saved before this release, a closed shop, late writes, a new card after a deletion, a second device, an old sign-in, a failure at Cognito and someone who runs a business.
- **Browser.** Headless Chrome ran against a separate local table: one card, everything, failures with a retry, keyboard and deleting everything with one confirmation. Layout was checked at 320, 390 and 1280 px in five languages, mixing light and dark.
- **Open.** On AWS development, removing one card, an owner deleting all cards and the hourly job worked on 30 December 2026, before the second sign-in was removed. Removing one card without a second sign-in also worked there. Deleting a Cognito user has not run there yet. No real phone pass was checked. No backup was restored, so T23 is partial. A lawyer should review what stays.

### Closing and deleting a business

On 30 December 2026 all 198 API tests passed against DynamoDB Local, and all 59 web tests passed with the production build.

- **API.** Tests move the clock past 30 days and then read the whole table. They cover the customers' names and addresses, another shop left alone, reopening, a plan resumed or an invoice opened after closing, an interrupted deletion, a failure at Cognito, an owner with cards elsewhere and a business without a program.
- **Browser.** Headless Chrome ran against a separate local table: closing by keyboard, both dates, reopening after a failure, the notice on the customer's card, the owner's wallet and the support link. Refusals and waiting states were simulated. Layout was checked at 320, 390 and 1280 px in five languages, mixing light and dark.
- **AWS.** On 31 December 2026, with `CLOSURE_DAYS=0` on development, an owner closed, reopened and closed a trial business. While closed, changes were refused. The next hourly job deleted it with no failures. Only the coded consent proof and the removal markers stayed, plus the owner’s sign-in, because that person works in another shop.
- **Open.** The invoice check was tested only with a stand-in for Stripe. Deleting an owner’s Cognito user has not run on AWS.

### Birthday gifts

On 24 December 2026 all 119 API tests passed against DynamoDB Local, and all 46 web tests passed with the production build. The work is on `milestone/10-consent-campaigns`, not committed or deployed. See T47 to T54 in [acceptance.csv](acceptance.csv).

- **API.** Tests cover the calendar, leap years, New Year and the clock change, two jobs at once, a changed date, two confirmations at once, gift and stamp reward codes used for each other, undo until the deadline, plan limits and one failing member.
- **Browser.** Headless Chrome ran against a separate local table. A member claimed a gift, the counter redeemed it with three stamps kept, and an undo gave it back. Saving, changing and deleting a date, 29 February, the owner screen and the block on Starter were checked. Layout was checked in light and dark at 320, 390 and 1280 px, and in five languages.
- **Join page.** A customer joined with a birthday, without one, and at a shop with no gift, where the question is hidden. A day without a month was stopped.
- **Customer or owner.** With simulated API answers, a signed-in customer with a card who opened `/sign-in` or a dashboard address landed on **My wallet**. A new owner, and one who had started, still reached business setup.
- **Open.** The hourly job runs on AWS without failures, but no birthday has come up there yet. No phone camera scanned a gift code. The birthday email is covered under automatic emails.

### Customer email and consent

On 25 December 2026 all API tests passed against DynamoDB Local, and all 52 web tests passed with the production build. Not committed or deployed.

- **API.** Tests cover confirmation, a second click, two clicks at once, expired and replaced links, a change of address, withdrawal, the proof records, sending limits, Starter, a closed business, a failed send, and that owners and passes never receive the address.
- **Browser.** Headless Chrome ran the whole flow against a separate local table: request, resend limit, confirmation while signed out and by keyboard, stop, and an old link after stopping. Opening the link alone sent nothing, and the token was in no request address. Layout was checked at 320, 390 and 1280 px in five languages, mixing light and dark.
- **Open.** No real email was sent. That needs a verified SES domain, `EMAIL_FROM` and a deploy. Check the sender name, spam placement and the button in Gmail, Apple Mail and Outlook. A lawyer should review the consent words, the notice and how long proof is kept.

### Sign-in address for offers

On 29 December 2026 all 177 API tests passed against DynamoDB Local, and all 58 web tests passed with the production build. Not committed, and this change is not deployed.

- **API.** Tests cover consent at once for a verified address, the proof with its source, no consent from saving alone, an unverified, changed or blocked address, another address by link, and a refused email that puts the earlier choice back.
- **Browser.** Headless Chrome ran against a separate local table with a simulated provider address: filled in, unticked box, capitals, saving by keyboard without an email, another address by link, stop, and an account without a saved address. Layout was checked at 320, 390 and 1280 px in five languages, mixing light and dark. The earlier email checks passed again.
- **AWS.** The Google provider maps `email` and `email_verified` in the development pool. The domain is verified in Amazon SES, which is still in its sandbox. It refused two confirmation emails to addresses that are not verified there.
- **Open.** No real sign-in has saved an address yet. Apple is not set up in the development pool. A lawyer should confirm the consent without a link.

### Trial reminders

On 25 December 2026 all 142 API tests passed against DynamoDB Local. Tests cover the three steps, repeated and simultaneous runs, a missed day, a paying or closed shop, a missing address, a failed email, the end date in another time zone and shops from before the reminders. Not committed or deployed. No real email was sent.

### Campaigns

On 25 December 2026 all 161 API tests passed against DynamoDB Local, and the development stack packaged. On 26 December they passed again, with all 58 web tests and the production build. Not committed or deployed.

- **API.** Tests cover simultaneous jobs, withdrawal before and during sending, the unsubscribe link, one email a week, sending hours and the clock change, cancellation, monthly and trial limits, a changed plan, a closed business, refused, uncertain and postponed emails, a job that runs out of time, bounces, complaints, test emails and unsafe content.
- **Browser.** Headless Chrome ran against a separate local table with the real sending job: write, reload a draft, test, check, send with a lost answer and one retry, results, schedule, cancel, unsubscribe signed out and by keyboard, and one-click unsubscribe. Starter, a missing support email, an older API and a failed load were checked. Layout was checked with very long texts at 320, 390 and 1280 px in five languages, mixing light and dark.
- **Open.** No real email was sent. Bounces and complaints were simulated and need a check with the Amazon SES mailbox simulator after the deploy.

On 29 December 2026 the first campaign on AWS stopped with the reason "closed" and sent nothing. The shop was older than the owner record that the job needs. Scheduling a campaign or turning on an automatic email now creates that record. A new test covers it, and all 178 API tests, 58 web tests and 47 browser checks passed. The review also explains when no subscriber has a reward ready, checked in five languages. This fix is not deployed yet.

### Automatic emails

On 27 December 2026 all 174 API tests passed against DynamoDB Local, all 58 web tests and the production build passed, and the development stack packaged. Not committed or deployed.

- **API.** Tests cover 30 full days, one email per absence, a return, an undone visit, a visit at the last moment, 60 days, one greeting per gift, a deleted date, a used gift, a paused offer, the weekly limit shared with campaigns, the monthly limit, Starter, closure, an ended trial, failed and uncertain emails and a bounce.
- **Browser.** Headless Chrome turned both on, also by keyboard and after a conflict or a failed save. The jobs then ran with the clock moved forward: one greeting, a reminder in each customer's language, no repeats, and a working unsubscribe link. Layout was checked at 320, 390 and 1280 px in five languages, mixing light and dark. The campaign checks were repeated, because both now share the sending code.
- **Open.** No real email was sent, and the hourly job has not run on AWS.

## M09

On 24 December 2026 all 105 API tests passed against DynamoDB Local, and the development stack packaged with the nightly check and its alarms. Tests cover lost events, a check where one shop fails, disputes and refunds with a simulated Stripe. After the deploy that day, two manual runs of the nightly job on AWS each checked one shop, with no changes and no failures. The schedule is enabled. A sandbox dispute then reached the API, was logged and set off the alarm, which published to the alert topic in under two minutes. The first scheduled run, on 25 December at 03:00 UTC, checked one shop with no changes and no failures.

| Check | Result | Scope |
| --- | --- | --- |
| Checkout, plan change, scheduled downgrade, keep plan | Passed live | Stripe sandbox with the deployed development API, 23 and 24 December. |
| Failed renewal, failed first charge, declined upgrade | Passed | Stripe test clocks and API tests. Not tried in the deployed app. |
| T17 repeated, late and unsigned events | Passed | API tests. |
| T18 limits | Partly passed | Nearby and locations here. Staff seats were added in M11. |
| T14 reminder emails | Passed locally | Built in M10. No real email sent yet. |
| T22 tax, e-invoices and credit notes | Open | Waiting for the accountant. |

## M08

On 23 December 2026, API 80d0390 passed 76 tests against DynamoDB Local, lint, type checking and OpenAPI validation. Web d63b489 passed 39 tests, lint, type checking, five-language validation and the production build. See the M08 rows in [acceptance.csv](acceptance.csv).

- **Local integration.** Two owners and two members used the production web build and a separate local table. Checks covered location validation, ownership, public join responses, opt-in for one business, pause, withdrawal, resume and stale edits (T31 to T34).
- **Refresh and recovery.** The real queue code and database ran with a simulated Google provider. Removing a site updated the pass. After a failed refresh and an opt-out, the retry sent no locations and the current balance. QR lookup and redemption worked during the outage (T38).
- **Browser.** Headless Chrome covered the owner dialog and member wallet in five languages, light and dark, at 320, 390 and 1280 px. No overflow, page error, external request or geolocation call occurred. This build had no Google Maps key, so it used the coordinate fields. The map was checked separately on the development server.
- **Open checks.** T09, T10, T35, T36, T40 and T41 need an iPhone and Android phone, live providers and a public HTTPS origin. T34 and T38 need a repeat with live providers. Enlarged text was not checked.

## M07

On 22 December 2026, API 99769d1 passed 73 tests against DynamoDB Local. Web a59a157 passed 29 tests, lint, type checking, five-language validation and the production build. See the M07 rows in [acceptance.csv](acceptance.csv). Earlier prototype notes below describe historical builds.

- **AWS development.** Deployed the API in eu-central-1. Public join returned HTTP 200. The service layer ran directly against development DynamoDB with synthetic owner and member records. Five stamps earned a reward. Undo restored four stamps and linked the original and compensating ledger events. After another stamp, two concurrent redemption requests produced one winner. Its retry returned the same receipt, also visible on the member card, with zero stamps in cycle two. Reversing redemption restored five stamps in cycle one. The consumed code failed and a fresh code was issued. All 27 synthetic records were removed. The authenticated correction endpoint still needs a hosted session check.
- **Local integration.** See onUs-api/test/integration/loyalty.test.ts and contract.test.ts for ownership, retry, expiry, replay, the 24-hour correction limit and request validation. Chromium with a simulated camera covered QR lookup, replacement, manual entry, offline blocking, redemption and reversal. Mocked hosted-mode checks covered denied camera access and missing members.
- **Open checks.** Use an iPhone and Android phone with isolated accounts. Swap scanner roles, deny camera access and enter a fresh reward code manually. Race one code across two terminals and verify one receipt, a refresh for the loser and matching wallet progress. Verify staff removal during an open session once assignments are implemented. The current owner-only API checks business ownership on each action. Cross-business rejection alone does not verify staff revocation.

## Guest page

### M06 follow-up, 22 December 2026

- The Google review URL from the local guest endpoint prompted for Google sign-in. Its Place ID resolved in Google Maps to the intended business and street address. No review was submitted.
- In Chromium with mock data at 320, 425 and 1440 pixels, switching to an HTTPS menu and back retained the categories and visibility settings. HTTP links were rejected.
- Physical checks remain open. On both iOS and Android, tap the programmed NFC tag and compare the destination with the printed QR. Check that the same business opens without adding a stamp. On site, join the guest network from a phone using the Wi-Fi shortcut, confirm the network name and load a page with mobile data disabled. Record device, OS and outcome only. Omit passwords and Wi-Fi QR images.

### Earlier browser checks

In separate Chromium sessions, an owner created a card, configured a café and saved a menu, Wi-Fi and a Google link. The decoded QR URL matched the NFC link. A guest searched and filtered the menu, copied the password, opened the loyalty flow and returned to the existing card. Decoding the Wi-Fi QR confirmed the special characters survived. The Google destination was checked without posting a review. The mobile editor accepted a linked menu, rejected an unrelated review domain and restored direct enrollment with all extras off.

The guest checks covered five languages, light and dark themes and widths from 320 to 1440 pixels. Automated accessibility scans reported no violations on the tested owner, guest, menu and Wi-Fi views. Local tests do not establish physical NFC reception, a real network connection or access to a verified Google listing. No AWS resources were deployed.

## Loyalty card color

All eleven API tests passed against DynamoDB Local. The color test checked creation, invalid colors, stale edits, compatibility with clients that omit the color and preservation of stamps. Browser checks covered all six presets, custom sRGB and hex input, invalid input, canceling an edit, persistence on reload, enrollment and a subsequent color change on a customer web card with an earned stamp. We checked the editor in all five languages and both themes. The prototype was tested on desktop and at 320 and 390 pixels on mobile.

## Responsive design checks

The clickable design covers 46 desktop layouts and 47 phone layouts including the mobile menu. Chromium checks exercised 343 desktop links and 196 mobile links, tested light and dark modes and checked for overflow and overlapping targets. The design is in English.

The Next.js production build passed TypeScript, lint and seven unit tests. Browser checks covered widths from 320 to 1440 pixels in the five supported languages. The two sign-in states used simulated authentication responses. The local demo verified enrollment, five paid visits and redemption on the sixth visit. These checks do not establish live OAuth or native wallet behavior.

## Brand preview in v1.9

In a local Chromium session the browser displayed NextOnUs in place of onUs using the existing mark and styles. The English desktop sidebar at 1366 px, mobile menu at 360 px and web wallet at 390, 360 and 320 px accommodated the name. The 320 px header left about 52 px between the name and controls. The v1.9 screenshots used a temporary text change in the browser. The subsequent interface update uses NextOnUs in the Next.js app and preserves card records.

The brand review shows the same symbol on white and charcoal at 16, 24 and 32 px. Confirm favicon contrast, translations and accessibility on real devices. The browser check does not establish native Apple or Google Wallet behavior, trademark clearance, domain control or live DNS.

## Birthday rewards in v1.8

The specification and sample card show the planned behavior. The sample uses a fictional café and a fixed balance. It never saves a date, sends email or grants a real reward. T47 to T54 were first run in M10, above. Verify with synthetic dates in a test environment, two branches, two unrelated businesses and a customer who has both reward types ready.

## Personal card security in v1.7

D14 is a specification change. The demo continues to allow a staff member to redeem after manual lookup. It has no production identity binding, native pass sharing controls or single-use code validation. Checks T39 to T46 remain unexecuted. Run them with isolated accounts, test rewards and real wallet devices. Exclude live barcodes, temporary codes and personal identifiers from evidence.

## Nearby Reminders verification

The 14 December 2026 development checks used two independent browser sessions, the Next.js production build and DynamoDB Local. The acceptance checklist remains the production release record. Neither the local tests nor the screenshots establish delivery on a phone.

| Check | Result | Scope |
| --- | --- | --- |
| API integration | Eight tests passed | Five previous loyalty checks plus three for branch validation, per-member wallet fields, pause and withdrawal. |
| Console | Three tests passed | Customer filtering, lookup and consistent translation keys in five languages. The type check, lint and build also passed. |
| Browser | Passed | Store save, reload, duplicate detection, both wallet previews, five languages, member opt-in and withdrawal during a pause. The QR flow, five stamps and sixth visit redemption still work. |
| Infrastructure | Template generated | CDK synthesized the API stack locally. No AWS resources were deployed. |
| Native delivery | Blocked | Apple signing and pass refresh, Google issuance and patching, and permission tests on physical devices remain open. |
| Commercial eligibility | Pending | P09 is a pricing proposal. The demo has no plan enforcement. |

Reproduce the owner flow with a fresh workspace and the member flow in a second browser profile. Use fictional names and test branch coordinates. The store and cardholder can both disable reminders. Confirm the card remains usable and a withdrawal survives reactivation. For launch, follow T31 through T38 and retain evidence per provider.

## Manual lookup in the v1.6 documentation

On 14 December 2026 a Chromium session at 390 × 844 opened Add stamp in the Next.js demo. Searching by name and then by the six-character card reference returned the same sample member. The card at three stamps offered Confirm visit · Add stamp. The card at five offered Redeem reward and reset. The check stopped at the confirmation screens. The preview folder includes all three dialogs. Camera access, personal QR decoding and native pass scans remain untested and unimplemented.
