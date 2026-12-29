# Wallet delivery and recovery

Issue one personal card per member and program. The web card, Apple pass and Google object share one balance. Keep a browser fallback available during wallet outages.

## Provider responsibilities

| Surface | Enrollment and updates | Release evidence |
| --- | --- | --- |
| Apple Wallet | Sign the pass with an authorized certificate. Register devices for updates, signal changes through Apple Push Notification service and serve the latest signed pass. | Verify issuer and branding rights for each model, pass registration, renewal alarms and updates on an iPhone. |
| Google Wallet | Obtain issuer access. Create the approved loyalty class and a stable object for each card. Use a signed save link and update the object after a change. | Obtain publishing access. Test save, refresh, reissue and removal on Android. |
| Browser | Use a verified session and a responsive card with QR, reference and last update. Refresh on return to the page and on demand. | Test Safari and Chrome with a blocked popup, missing wallet and interrupted connection. |

## Visible fields and safety

Show business name, program, paid stamps, goal, reward, eligibility, support and a scannable identifier. Keep email, billing details and internal access tokens off the barcode. Use an opaque, revocable presentation token. Only signed-in staff at eligible locations can resolve it. A copied static barcode is a residual risk. Allow immediate replacement and monitor unusual activity.

## Personal cards under D14

Hide Apple’s Share button and limit the Google object to one account. Offer a link to the NextOnUs web card, where the signed-in member can request a single-use reward QR. Use the saved pass for stamps. A copy of its barcode cannot authorize redemption. See pages 30–31.

## Update behavior

Commit the loyalty event first. Queue wallet updates with the latest balance version and ignore obsolete work. Retry temporary failures. For a permanent error show the browser card and flag the failed pass for support. Removing a pass does not erase the customer’s progress.

A balance update may be silent. Nearby Reminders use store locations on saved native passes. Owners and members choose whether to enable them. The wallet decides whether to surface the card. See pages 25–27.

# Customer messaging

Owners can send promotions by email under the proposed policy. Marketing is optional. A nearby pass suggestion is separate from an owner campaign and uses no email quota.

| Message | Audience and timing | Control |
| --- | --- | --- |
| Service update | The affected cardholder after a stamp, correction or redemption | Refresh the card. Keep advertisements out of service messages. |
| Custom campaign | All opted-in members, a selected subset or a program segment | Owner previews each language, sends a test to self and confirms now or later. |
| Inactivity reminder | Opted-in customers with a previous paid visit and 30 full days since their last visit | Off by default. Send once per inactive period, up to 60 days after the visit. A return resets the rule. See page 29 for R03. |
| Birthday greeting | Eligible members who separately opted into marketing for this business | Optional, once per gift. Apply campaign limits. A skipped email leaves the gift available. |
| Trial reminder | Business owner 14, 7 and 3 days before trial end | Show the end date, action and billing status. Avoid conflicting reminders after a plan is chosen. |

## Compose and confirm

Require sender identity, subject up to 100 characters, plain body up to 1,500 characters and an optional approved HTTPS link. Include a localized unsubscribe link and business contact. Store content by language. If a translation is missing, show who will be skipped before confirmation.

Show the campaign’s time zone, eligible count, excluded count and remaining quota. Require a second confirmation before dispatch. Allow cancellation of unsent work. Scheduled content stays fixed unless the owner cancels and creates a replacement.

## Delivery rules

At send time recheck membership, consent, subscription, suppression and quotas. Deduplicate recipients across cards. Cap marketing at one email per business and recipient in seven days. Send between 09:00 and 19:00 in the customer’s known zone or the business zone. A withdrawal blocks queued mail immediately.

Record accepted, skipped, bounced and failed outcomes separately. Suppress complaints and hard bounces. Retry only transient failures with duplicate protection. Provider acceptance alone does not establish that someone received or opened an email.

# Subscription plans and limits

Businesses pay for a workspace. Cards remain free to customers. The two free months are confirmed. The founder confirmed the prices and allowances below on 2026-12-19 (P02). They are in EUR before any applicable VAT. Annual billing saves about 17% on every plan. Confirm taxes, wallet costs, support capacity and delivery costs before creating live Stripe prices.

| Allowance | Starter | Pro | Business |
| --- | --- | --- | --- |
| Monthly | €14.99 | €29.99 | €59.99 |
| Annual | €149 | €299 | €599 |
| Active locations | 1 | 3 | 10 |
| Staff seats excluding owner | 2 | 10 | 30 |
| Active programs | 1 | 5 | 15 |
| Loyalty cards | Unlimited | Unlimited | Unlimited |
| QR, branding and wallets | Included | Included | Included |
| Basic reports and reward updates | Included | Included | Included |
| Custom campaigns per month | None | 4 | 12 |
| Marketing emails per month | 0 | 2,000 | 10,000 |
| Inactivity reminder | No | Optional | Optional |
| Nearby Reminders (P09) | Excluded | Included | Included |
| Birthday gifts (P10) | Excluded | Included | Included |
| Reporting and support | Standard | Filters and CSV | Filters, CSV and priority support |

## Counting usage

Count pending invitations against seats and active sites against the location cap. Count marketing sends per recipient, including inactivity reminders, once per accepted delivery request. A retry uses the same quota reservation. Reset campaign and recipient allowances on the first day of each month in the business time zone. Show the next reset and any skipped recipients. Never charge unexpected overages.

## Trial allowances and plan changes

Run the trial on the plan chosen at publication (P03). Pro and Business trials include one verified sender, 200 marketing emails per month and test sends only until verification. Use the chosen plan’s normal location and seat limits. If an owner chooses Starter, show which sites, staff and programs need archiving before the change. Preserve balances. Keep at least one place to honor each outstanding reward.

# Trial and subscription lifecycle

Require a plan choice at first publication, then start the two-month clock. Let the owner draft a program without entering payment details. Save the original time zone and precise end instant once for the business. Adding a location or republishing cannot restart the trial.

Show the trial end notice on Overview and Billing from 14 days before the deadline, matching the first reminder email.

## Two calendar months

Add two months to the local start time and clamp to the last valid day of the target month. A publication on 31 December 2026 at 10 AM in Rome expires on 28 February 2027 at 10 AM in Rome. For a daylight-saving gap, shift forward by the gap. For a repeated time, use the earlier occurrence. Store the UTC instant and display the local deadline.

| State or transition | Access and billing behavior |
| --- | --- |
| Draft to trial | The first successful publication starts one trial. A duplicate request returns the same dates. |
| Plan chosen early | Collect explicit authorization in Stripe. Show total, tax, interval and first charge date. Preserve remaining free time. |
| Trial ends without a plan | No charge. Pause joins, new stamps, new gifts and campaigns. Keep card viewing, earned reward redemption, export and billing available. |
| Payment confirmed | Enable the chosen limits after a verified billing event. A late subscriber resumes existing cards without a new trial. |
| Payment failure | Show recovery and authentication steps. Allow seven days for a failed renewal or a failed first charge after the trial, counted from its invoice, then restrict access. Retries and later invoices do not extend the seven days. A checkout started after the trial grants no access until it is paid. |
| Downgrade or cancellation | Schedule at period end. A change from yearly to monthly on the same plan also waits. Check lower limits before downgrade and keep new Nearby settings within the scheduled plan. Let the owner drop a scheduled change. After cancellation apply the same restricted access as expiry. |
| Refund or dispute | A refund alone changes nothing. A dispute alerts the NextOnUs team and the shop stays open until someone decides. To end access, cancel the subscription in Stripe. |
| Upgrade or suspension | Preview prorated cost on the Stripe page and apply higher limits after payment. A declined payment keeps the current plan. During the trial an upgrade applies at once and the first charge stays on the trial end date. A security suspension overrides normal access and triggers support review. |

## Protect the merchant

Let owners update billing details, manage payment methods and review invoices through the Stripe portal. Canceling a scheduled conversion before the deadline prevents the charge. When billing status is unclear, reconcile with Stripe before retrying payment. Never grant access based on a browser redirect alone.
