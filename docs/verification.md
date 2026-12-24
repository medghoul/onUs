# Verification scope

## M09

On 24 December 2026 all 105 API tests passed against DynamoDB Local, and the development stack packaged with the nightly check and its alarms. Tests cover lost events, a check where one shop fails, disputes and refunds with a simulated Stripe. After the deploy that day, two manual runs of the nightly job on AWS each checked one shop, with no changes and no failures. The schedule is enabled. A sandbox dispute then reached the API, was logged and set off the alarm, which published to the alert topic in under two minutes. The first scheduled run is still to be confirmed.

| Check | Result | Scope |
| --- | --- | --- |
| Checkout, plan change, scheduled downgrade, keep plan | Passed live | Stripe sandbox with the deployed development API, 23 and 24 December. |
| Failed renewal, failed first charge, declined upgrade | Passed | Stripe test clocks and API tests. Not tried in the deployed app. |
| T17 repeated, late and unsigned events | Passed | API tests. |
| T18 limits | Partly passed | Nearby and locations. Staff seats are not built. |
| T14 reminder emails | Open | Planned with M10. |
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

The specification and sample card show the planned behavior. The sample uses a fictional café and a fixed balance. It never saves a date, sends email or grants a real reward. T47 to T54 remain unexecuted. Verify with synthetic dates in a test environment, two branches, two unrelated businesses and a customer who has both reward types ready.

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
