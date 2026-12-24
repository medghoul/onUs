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

The proposed rules below illustrate P10. They do not set a price or require payment integration. Support one enabled birthday offer per business, attached to one loyalty program. Staff see eligibility and terms. Access to the saved date belongs to the member and the service that determines eligibility.

1. **Configure.** An authorized owner updates the offer under their business. Store its program, eligible sites, translated gift, terms, enabled flag and version. Keep issued terms unchanged. Pausing an offer or subscription stops new grants. Existing gifts remain usable through the agreed deadline.
2. **Enroll.** The signed-in member can save a valid day and month for that business or remove the preference. Exclude the birth year. Keep promotional consent independent. A correction updates the next eligible occurrence without changing any issued gift. A member can take part without a marketing email address.
3. **Issue.** Schedule a Lambda with EventBridge. Query due preferences by business date and time zone. Recheck the active program, entitlement, participation and a qualifying paid visit before the birthday. Use the original local birthday year even for delayed jobs or a window crossing New Year. Skip expired windows. Reconcile missed jobs inside the original window without extending the deadline.
4. **Deduplicate.** Create one conditional key per business, internal member and birthday year. Exclude site, program version, pass ID and corrected date from the key. Atomically save the gift ID, approved terms, status, local deadline, UTC expiry and pending refresh. Use the same gift ID for a separately permitted greeting. A grant retry cannot trigger a second email. Recheck opt-in, marketing consent, current validity, quota and local sending hours before dispatch. Suppression leaves the gift intact.
5. **Claim.** Reuse the D14 claim and redemption routes with the selected gift ID. Bind the code to this card, business, member and gift. Check the site, terms, expiry and staff permissions again at confirmation. A newer card version may require a fresh code. The gift survives normal stamp actions. Reject a stamp reward code used for a birthday gift or vice versa.

With the business in Europe/Rome, an eligible 12 May 2027 birthday runs from local midnight on 12 May to just before midnight on 19 May. The end instant is exclusive. A successful response for a customer with three stamps could look like this.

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
