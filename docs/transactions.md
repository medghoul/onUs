# Implementation examples for the counter and trial

These examples turn pages 8, 12, 19 and 30–33 into test fixtures. Field names, IDs and error codes are proposed. All IDs are fictional. Use the same version counter across stamps, redemptions and corrections.

## Fifth stamp

The authenticated staff screen receives a card with four stamps, a five-stamp goal, cycle 2 and version 12. The cashier checks the sale, confirms and submits one intent. The server derives the actor and business permissions from the session.

```http
POST /v1/businesses/shop1/cards/card8/stamps
Content-Type: application/json
Idempotency-Key: 8fa274e1-c77a-4de5-8e95-68ea2915c0ca

{"locationId":"site2","expectedVersion":12}
```

```json
{
  "receiptId":"event91",
  "action":"STAMP",
  "cardId":"card8",
  "cycle":2,
  "version":13,
  "count":5,
  "goal":5,
  "reward":{"id":"reward2","status":"READY"},
  "nextAction":"REQUEST_CLAIM_CODE"
}
```

Repeat the request after a simulated timeout. After checking current access, return the original receipt without changing the state. A key reused with changed content returns 409. A new stamp request at version 13 returns REWARD_PENDING. A stamp endpoint never consumes a reward.

## Sixth visit and personal stamp reward code

**Issue.** From the signed-in customer’s web card, verify ownership, available reward and current version. An ordinary Wallet pass, screenshot or reference is never sufficient. Check eligibility even if the trial has ended, as an earned reward can still be valid. These placeholders are fictional. The lifetime is an example.

```http
POST /v1/me/cards/card8/claims
Content-Type: application/json
Cache-Control: no-store

{"rewardId":"reward2","expectedVersion":13}
```

```json
{
  "claimCode":"EXAMPLE-ONLY-NOT-VALID",
  "expiresInSeconds":60,
  "rewardId":"reward2"
}
```

Set Cache-Control to no-store on the response. Show the code as a QR and accessible text. Generate a high-entropy random value and keep only its digest server-side. Rate-limit creation and verification. Each issue replaces the previous code in a conditional write against the current reward. A request to replace a lost pass, a revocation or a reversal invalidates outstanding codes. Never send live codes to logs, analytics or browser URLs.

**Verify.** The authorized staff console can use POST /v1/businesses/shop1/cards/resolve to check the scanned or typed claim code against the current business, eligible site and card. Treat ordinary presentation tokens, card references and claim codes as separate inputs. No lookup spends a reward. Display masked card details and the benefit for confirmation.

**Confirm.** Submit a separate request with the current claim code. Check it again inside the redemption transaction. A successful response contains the new cycle, count and consumed reward.

```http
POST /v1/businesses/shop1/cards/card8/redemptions
Content-Type: application/json
Idempotency-Key: 7ce84c20-8519-4763-8bbb-ac2b38fe14c7

{"locationId":"site2","expectedVersion":13,"rewardId":"reward2","claimCode":"EXAMPLE-ONLY-NOT-VALID"}
```

```json
{
  "receiptId":"event92",
  "action":"REDEEM",
  "cardId":"card8",
  "cycle":3,
  "version":14,
  "count":0,
  "goal":5,
  "consumedRewardId":"reward2",
  "reward":null,
  "nextAction":"STAMP"
}
```

If another terminal sends a distinct intent based on version 13, return HTTP 409 with a refresh instruction. Reload the current card before enabling any new action. If terms changed, require acceptance before the next stamp.

## Birthday gift example under D15

P10 is confirmed. Support one enabled birthday offer per business, attached to one loyalty program. Staff see eligibility and terms. Access to the saved date belongs to the member and the service that determines eligibility.

1. **Configure.** An authorized owner updates the offer under their business. Store the gift, conditions, enabled flag and version. The gift is valid at every site and its text is not translated. Keep issued terms unchanged. Pausing an offer or subscription stops new grants. Existing gifts remain usable through the agreed deadline.
2. **Enroll.** The signed-in member can save a valid day and month for that business or remove the preference. Exclude the birth year. Keep promotional consent independent. A correction updates the next eligible occurrence without changing any issued gift. A member can take part without a marketing email address.
3. **Issue.** Schedule a Lambda with EventBridge. Query due preferences by business date and time zone. Recheck the active program, entitlement, participation and a qualifying paid visit before the birthday. Use the original local birthday year even for delayed jobs or a window crossing New Year. Skip expired windows. Reconcile missed jobs inside the original window without extending the deadline.
4. **Deduplicate.** Create one conditional key per business, internal member and birthday year. Exclude site, program version, pass ID and corrected date from the key. Atomically save the gift ID, approved terms, status, local deadline, UTC expiry and pending refresh. Use the same gift ID for a separately permitted greeting. A grant retry cannot trigger a second email. Recheck opt-in, marketing consent, current validity, quota and local sending hours before dispatch. Suppression leaves the gift intact.
5. **Claim.** Reuse the D14 claim and redemption routes with the selected gift ID. Bind the code to this card, business, member and gift. Check the site, terms, expiry and staff permissions again at confirmation. A newer card version may require a fresh code. The gift survives normal stamp actions. Reject a stamp reward code used for a birthday gift or vice versa.

The development API stores these records:

| Record | Key | Purpose |
| --- | --- | --- |
| Offer | `SHOP#code` / `BIRTHDAY` | Settings and owner. |
| Saved date | `USER#actor` / `BIRTHDAY#code` | Day, month, version and when it was saved. Private to the member. |
| Calendar | `BIRTHDAY#MM-DD` / `SHOP#code#id` | Finds the members due on a day. Written and removed with the saved date. |
| Gift | `SHOP#code` / `GIFT#cardId` | The latest gift only. The ledger keeps every redemption. |

An hourly Lambda (`birthdayGifts`) covers the last seven days and the next one, which reaches every time zone. A conditional write on the latest gift, its birthday year and a 180-day gap prevent a second gift. Redemption uses `POST /businesses/{code}/cards/{id}/gifts`.

With the business in Europe/Rome, an eligible 12 May 2027 birthday runs from local midnight on 12 May to just before midnight on 19 May. The end instant is exclusive. The planned receipt for a customer with three stamps looked like this. The API returns the updated card instead, with the event `Gift redeemed`.

```json
{
  "receiptId":"event120",
  "action":"REDEEM",
  "rewardType":"BIRTHDAY",
  "consumedRewardId":"gift47",
  "expiresAt":"2027-05-18T22:00:00Z",
  "cardId":"card8",
  "cycle":2,
  "version":15,
  "count":3,
  "goal":5
}
```

Consume the temporary code and gift, advance the card version and record the receipt, event and pending refresh in one DynamoDB transaction. Keep the current stamp count, cycle and any available stamp reward. The gift itself earns no stamp. A qualifying paid purchase needs separate staff confirmation. A reversal under the normal correction rules restores the original gift only within its original validity window. Never issue a second annual grant as a correction.

## Customer email and consent

Google or Apple shares the customer's address at sign-in. The API saves it with the account and updates it at every sign-in. Saving it gives no consent and never links two accounts. The wallet fills it in for each business, next to an empty box.

- **Verified sign-in address.** Ticking the box and saving gives consent at once. No email is sent. The proof has the source `sign-in`.
- **Any other address**, or one the provider has not verified. The API saves it as unconfirmed and emails a link.

Only a press on the button behind that link gives consent, so a mail scanner that opens links cannot. The link works for 48 hours, on any device and without a sign-in. The token follows `#` in the address and never reaches a server log. The database keeps only its hash.

| Record | Key | Purpose |
| --- | --- | --- |
| Sign-in address | `USER#actor` / `SIGN_IN_EMAIL` | The address from Google or Apple, whether they verified it, and when it was saved. |
| Choice | `USER#actor` / `EMAIL#code` | The confirmed address and the one waiting for its link. An address nobody confirms expires with the link. |
| Subscriber | `SHOP#code` / `SUBSCRIBER#cardId` | The mailing list. Written on confirmation and deleted on withdrawal, in the same write. |
| Proof | `SHOP#code` / `CONSENT#cardId#time#id` | Confirmed or withdrawn, with time, source, language, text version and address. Never overwritten, except that deleting the card replaces the address with its hash. |
| Link | `EMAIL_LINK#hash` / `MEMBER` | Finds the member and business. Expires after 48 hours. |
| Limits | `SENT#ADDRESS#hash` and `SENT#MEMBER#actor` / `CONFIRMATIONS` | At most 5 confirmation emails a day per address and 10 per member, one minute apart per card. |

A confirmed address stays in use until its replacement is confirmed. Withdrawal works at any time, also when the business is closed, paused or on Starter. Campaigns must read the subscriber list at send time. Starter has no email allowance, so its customers are not asked. The words next to the checkbox are `news.accept` in the web messages. A test ties them to the version number in the proof. Raise the number in both repositories when they change.

When the provider refuses the confirmation email, the earlier choice is put back, so the wallet never asks for a link that was not sent. Without a clear answer the email may have left, so its link stays valid.

The Cognito user pool must map `email` and `email_verified` from each provider. See [authentication](07-authentication.md#email-address). Without the mapping, customers type an address and confirm it by link.

Emails stay off until `EMAIL_FROM` is set in the API environment. The address must be on a domain verified in Amazon SES in the same region. Links use `WEB_ORIGIN`. The sender name is the business. Replies go to its support email.

## Customer data requests

| Request | Endpoint |
| --- | --- |
| Delete one card | `POST /me/cards/{code}/delete` with `cardId` |
| Delete everything | `POST /me/data/delete` with `confirm` |

Neither asks for a new sign-in. The screen asks once before deleting.

Deleting works at any time, also when the shop is closed or paused. Repeating it is safe. The card ID stops an old screen from deleting a card saved later.

**First write.** One transaction deletes the membership, card, pass, barcode, claim, gift, birthday, nearby choice, email choice, mailing list entry and email links. It fails and is tried again if a stamp or a new choice arrived in between. After it, nobody can stamp, scan or email the card. Every write that adds a personal record checks the membership, so a slow request cannot bring one back.

**Cleanup.** Next, the same request cleans the history. The `removals` Lambda repeats it every hour at 35 minutes past if it was interrupted.

| Record | What happens |
| --- | --- |
| Visit events | Kept without the note of a correction, because the shop may have written a name in it. |
| Activity for reports | Kept. It holds the card ID, the action and the time. |
| Receipts | Deleted, because they repeat the card with its name. |
| Consent proofs | Kept with a hash instead of the address. |
| Saved phone passes | `WALLET#serial` / `SOURCE` loses the member. The next pass update marks the pass as no longer valid. |
| Email limits, campaign deliveries | Hold no name or address. They expire by themselves, after at most 90 days. |

| Record | Key | Purpose |
| --- | --- | --- |
| Queue | `REMOVAL_QUEUE` / `SHOP#code#cardId` | Cleanups that are not finished. |
| Log | `REMOVALS` / `SHOP#code#cardId` or `USER#actor` | Internal IDs and time only. Kept for 36 days, one more than a backup can be restored. |
| Totals | `SHOP#code` / `REMOVED` | Rewards used on deleted cards, so the shop's total does not drop. |
| Unsubscribe index | `SHOP#code` / `UNSUBSCRIBE#cardId#hash` | Finds the unsubscribe links of a card. Links replaced before this record existed are not found. They hold internal IDs only. |

**Everything.** For someone without a business, the API signs out other devices, deletes all cards and everything under `USER#actor`, and deletes the user in Cognito, which has its own copy of the address. Last, it deletes the link to the provider account and ends the session, so a failure before that can be repeated. Signing in again creates a new person. The API role may only delete users in its own pool.

## Reports

`SHOP#code` / `ACTIVITY#time#cardId#version` holds every join, stamp, reward, gift and correction in the order of time. It is written in the same transaction as the event or the new card, so the two cannot differ. A report reads one range of it and counts in memory. Nothing is stored about the result.

- Days are whole days in the time zone of the business, today included.
- A corrected stamp or reward is left out on its own day.
- The return rate looks at cards whose first stamp was at least 31 days ago, for as many days as the period. It counts those with another stamp on a later day within 30 days.
- Visits saved before this record existed were copied into it once on development, on 31 December 2026. Older join dates were never saved, so those customers do not count as new.
- There is no filter by location. Stamps do not record one, and owners no longer enter locations.

## Closing and deleting a business

| Request | Endpoint | Refused with |
| --- | --- | --- |
| Close | `POST /me/closure` with `confirmName` | `SUBSCRIPTION_ACTIVE`, `INVOICE_UNPAID` |
| Reopen | `POST /me/closure/reopen` | Conflict once deletion has started |

Closing asks Stripe for the current subscription and open invoices, because the saved copy can be older. It writes the closure for the owner and the shop, and a queue entry, in one transaction. `deletesAt` is 30 days later.

The hourly `removals` Lambda deletes businesses that are due:

1. **Check again.** If a subscription renews or an invoice is open, save `waiting` and stop. The next run checks again.
2. **Mark.** Set `deleting`, only if the closure is still the same one. From here the business cannot be reopened.
3. **Cards.** Delete each customer's card in the same way as a customer request.
4. **Shop.** Delete what the shop's records point to, then the records. This order lets an interrupted run find the rest.
5. **Owner.** Without cards elsewhere, sign out every device, delete the Cognito user and the link to the provider account. Last, one transaction deletes the owner's records, the closure and the queue entry, and writes the log.

| Record | Key | Purpose |
| --- | --- | --- |
| Queue | `CLOSURE_QUEUE` / `USER#actor` | Closed businesses and their date. |
| Member | `SHOP#code` / `MEMBER#cardId` | Finds the customer behind a card. |
| Log | `REMOVALS` / `SHOP#code` | Internal IDs and time only, for 36 days. |

`CLOSURE_DAYS` sets the wait. Production accepts only 30. On development, 0 deletes at the next hourly run. The value counts when the business is closed, so a later change does not move an existing date.

**Limits.** Cards saved before the member record existed are found only if the customer chose to receive emails. For the others the shop is deleted, but the customer's own link to the card, and a birthday if they gave one, stay until they delete their data. Only development has such cards. After deletion the same person can start a new trial. No email warns the owner or the customers before the deletion.

## Trial reminders to the owner

A daily Lambda (`trialReminders`, 08:00 UTC) emails the support address of the business 14, 7 and 3 days before the trial ends. The first one matches the notice in the dashboard. The email shows the exact end in the time zone of the trial and links to Billing. It is a service message, so it needs no marketing consent and uses no email quota.

| Record | Key | Purpose |
| --- | --- | --- |
| Owner | `SHOP#code` / `OWNER` | Finds the owner of a business, also for the reply address of customer emails. |
| Trial end | `TRIAL#YYYY-MM-DD` / `SHOP#code` | Finds the trials that end on a UTC day without reading every business. |
| Last reminder | `SHOP#code` / `TRIAL_REMINDER` | The step already sent. Saved before the email, so two runs cannot both send it. |

A failed email puts the earlier record back, and the next run tries again. A missed step is skipped once the next one is due. No reminder goes to a closed business or to an owner who has added a payment method. A business without a support email counts as `unreachable` in the log. Businesses published before these records existed get them the next time their settings are saved, or when the owner schedules a campaign or turns on an automatic email. The job does nothing until payments and emails are both on.

## Email campaigns

An owner writes the message in one or more languages, previews who gets it, sends a test to the support address and schedules it. The content cannot change afterwards. The `campaigns` Lambda runs every five minutes and sends what is due between 09:00 and 19:00 at the business.

| Record | Key | Purpose |
| --- | --- | --- |
| Campaign | `SHOP#code` / `CAMPAIGN#id` | Content, status, start and final totals. The client chooses the ID, so a repeated request creates nothing new. |
| Queue | `CAMPAIGN_QUEUE` / `SHOP#code#id` | Campaigns that are scheduled or being sent. |
| Usage | `SHOP#code` / `EMAIL_USAGE#YYYY-MM` | Campaigns and emails used in a month at the business. |
| Delivery | `CAMPAIGN#id` / `TO#cardId` | Outcome for one recipient, without the address. Kept for 90 days. |
| Last email | `SHOP#code` / `LAST_EMAIL#hash` | Allows one email a week per address, counting campaigns and automatic emails. Removed when Amazon SES refuses the email. Expires after seven days. |
| Unsubscribe | `UNSUBSCRIBE#hash` / `MEMBER` | Finds the member from the token in an email. The token can only stop emails. |
| Blocked | `BLOCKED#hash` / `ADDRESS` | An address that does not exist or reported spam. Applies to every business. |

Each email is claimed before it leaves. One write creates the delivery, sets the last email and checks that the subscriber still exists with the same address. A withdrawal, a second job or a recent email makes that write fail. An email already handed to the provider cannot be called back.

- **Refused** by the provider: counted as failed and given back to the allowance.
- **Not accepted yet**, for example because of a rate limit: the claim is undone and the email is tried again.
- **No clear answer**: counted as unknown, uses the allowance and is never sent again.

A campaign takes one of the month's campaigns when it is scheduled. Canceling before the start gives it back. Emails are counted when they are sent, and customers over the limit are skipped. The trial allows 200 emails a month until the owner adds a payment method. A campaign stops when the business closes, pauses or moves to Starter, or three days after its start.

Amazon SES reports bounces and complaints through SNS to the `emailEvents` Lambda. A permanent bounce or a complaint withdraws the consent, with its own source in the proof, and blocks the address. A temporary bounce changes nothing.

Every campaign email carries an unsubscribe link and the header for the unsubscribe button in mail apps. The link opens `/unsubscribe` in the web app, which asks for one press. The mail app posts to `/unsubscribe/one-click` without cookies. Opening that address only leads to the page, because scanners open links too. Deploy the web app before the first campaign is sent.

## Automatic emails

An owner can turn on two emails: a birthday greeting and a reminder for customers who stay away. Both start off. The texts are ours, in five languages, and follow the campaign rules: consent, one email a week per address, 09:00 to 19:00 at the business, the monthly allowance and the unsubscribe link. The `automaticEmails` Lambda runs every hour at 20 minutes past, after the birthday gifts.

| Record | Key | Purpose |
| --- | --- | --- |
| Settings | `SHOP#code` / `AUTOMATIC` | The two switches and their version. |
| Shops | `AUTOMATIC_EMAILS` / `SHOP#code` | Businesses with at least one switch on, written with the settings. |

- **Nothing is queued.** Each run reads the current state, so a visit, a withdrawal or a deleted date cancels the email. The claim also checks the card version, so a stamp added at the last moment wins.
- **Birthday greeting.** Goes out while the gift is valid and unused, the date is still saved and the offer is on. The gift ID is the delivery ID, so each gift gets one email. After a recent campaign it waits until the week is over, if the gift is still valid.
- **Reminder.** Goes out between 30 and 60 days after the last visit, to customers with at least one paid visit. An undone visit does not count. Card ID and visit time give the delivery ID, so each absence gets one email. The upper limit keeps old customers from getting an email the day the owner turns it on.
- **Allowance.** Automatic emails use the monthly emails but no campaign. When they run out, a later run tries again while the email still makes sense.

Both stop while the business is closed, paused, on Starter or without a support email. The switches keep their state. Turning one off is always possible.

## DynamoDB transaction outline

1. Authorize the actor for the business and location. Look up an existing receipt with a strongly consistent read. Compare the normalized request hash.
2. For a new operation, use TransactWriteItems with condition checks for current access, location and subscription. Validate program version and the permitted action. An expired trial may still allow a redemption.
3. For redemption, conditionally consume the current claim in the same transaction. Match the digest, member, business, card, cycle, version and reward. Require the active code to be unused and unexpired at server time. DynamoDB TTL is for eventual cleanup only. Reject a missing, invalid, expired or reused code without changing the balance. Update the card once with its version, expected cycle and reward condition. Write a new immutable event, a conditional receipt and a pending wallet update in that transaction. Use one operation per distinct item.
4. After a conflict, read the receipt again. An exact match means the first attempt succeeded. If no match exists, return a conflict or bounded retry according to the reason. Do not retry a stale business action as a new intent.
5. Consume the pending job through the stream. Load the newest card state before updating providers, serialize writes per pass and ignore older acknowledged versions. Reconcile missed jobs from pending records. Store a processed marker per consumer and event so replay cannot double-count activity.

## Trial date fixtures

All local times below use Europe/Rome. Compute the end from the original publication in a single two-month addition. The entitlement is active at the start instant and inactive at the end instant unless another entitlement applies.

| First publication | Expected end | Reason |
| --- | --- | --- |
| 31 December 2026, 10 AM | 28 February 2027, 10 AM | Short month |
| 31 December 2027, 10 AM | 29 February 2028, 10 AM | Leap day |
| 31 January 2027, 10 AM | 31 March 2027, 10 AM | Avoid two sequential month clamps |
| 28 January 2027, 02:30 | 28 March 2027, 03:30 | Local time falls in a daylight-saving gap |
| 31 August 2027, 02:30 | 31 October 2027, 02:30 CEST | First occurrence of the repeated local time |

## Stripe reconciliation

Implemented in M09: a signed event only names a customer. The API then reads that customer's subscription from Stripe and saves it under a version check, so repeated, late or unordered events cannot restore old state. Returning from checkout triggers the same read. Prices are found by lookup key (`pro_month`), which is the same in the sandbox and in the live account. Starting a checkout expires the customer's other open pages, and an open subscription blocks a second one.

A paid shop changes plan on a Stripe page opened for that one change, after the API checks the limits. The API creates the portal settings for this page once per set of prices. The default portal settings keep plan changes off, because Stripe cannot check Nearby usage. A bigger plan starts once its payment succeeds. A smaller plan, or monthly instead of yearly, becomes a subscription schedule for the period end. The API reads the start date from that schedule and releases the schedule when the owner keeps the current plan. A sandbox test clock confirmed renewal failure, first charge failure, a declined upgrade and a downgrade taking effect on 2026-12-23.

The `billingCheck` Lambda runs at 03:00 UTC. It lists every customer with a subscription, including ended ones, and applies the same read and save to each shop. It logs `payments.checked` with the number of shops checked and changed. A change means an event was lost. If one shop fails, the others are still checked, then the run is marked as failed, which repeats it and raises an alarm.

A refund is ignored on purpose, because only the subscription decides access. `charge.dispute.created` logs `payments.disputed` with the dispute reference and raises an alarm. It changes nothing else, and Stripe keeps charging the subscription. Keep automatic cancellation after a dispute off in the Stripe billing settings. Answer the dispute in Stripe, and cancel the subscription there to end access. The webhook endpoint must include `charge.dispute.created`. Alarms reach a person only after an email address is subscribed to the `ApiAlerts` topic.

The restricted key needs write access to Customers, Checkout Sessions, Customer portal and Subscriptions (which covers schedules), and read access to Prices and Invoices. Confirm this list with a restricted key before production.

Stripe needs 48 hours before a delayed first charge. A shop that pays in its last 50 hours of trial is first charged 50 hours after opening the payment page.

Keep a unique Stripe customer mapping per business and an allowlist of price IDs by plan, currency, interval and environment. Simultaneous checkout tabs must resolve to one pending purchase. Before charging, display the actual price, applicable tax, renewal terms and trial end. Do not extend the trial if the customer authorizes near expiry. If Checkout cannot represent the exact deadline, use a supported setup flow for later billing with explicit consent.

During the free period use the recorded trial entitlement. A zero-value trial invoice or completed browser redirect cannot prove paid conversion. Verify event signatures against raw payloads, and reconcile the subscription, invoice period, expected customer and price using provider state. Never charge again solely because a webhook was delayed.
