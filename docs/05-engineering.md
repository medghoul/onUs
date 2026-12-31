# AWS architecture

Use one TypeScript codebase with separate web, request handling and background worker deployments. Start in one EU region. Frankfurt is the proposed default. Use separate development, staging and production environments with AWS CDK and reviewed deployment changes.

| Layer | Proposed technology | Responsibility |
| --- | --- | --- |
| Web | Next.js, TypeScript, next-intl, Tailwind and shadcn/ui | Use the NextOnUs design for public and role-specific pages. Cache public content only on Amplify. |
| Identity | Amazon Cognito | Federate Apple and Google only. Enforce roles and privileged checks in the application. |
| API | API Gateway HTTP API and Lambda | Validate input, identity, role, location and subscription. Apply throttles to public endpoints. |
| Records | DynamoDB On-Demand | Transactions for cards, rewards and entitlements. Use conditional writes for uniqueness. |
| Files | S3 and CloudFront | Serve approved logos. Keep exports private and time limited. Never cache personalized passes publicly. |
| Jobs | DynamoDB Streams, SQS, EventBridge Scheduler | Dispatch committed events, isolate retries and schedule reminders. Use failure queues and replay tools. |
| Integrations | Stripe, Apple, Google and Amazon SES | Separate provider adapters for billing, wallet updates, identity and marketing. |
| Operations | CloudWatch, AWS Budgets, KMS and Secrets Manager | Track latency, errors, spending, queue age and certificate expiry. Protect keys and rotate credentials. |

## A single visit through the system

Staff send the card ID and version. Redemption also requires a single-use code. Lambda validates the request. DynamoDB commits the balance, event, receipt, code use and pending update together. The counter gets a receipt immediately. A worker refreshes the pass and reports. Provider downtime does not undo the visit.

Set retention and spend alerts before the pilot. Review email volume, logs, transfer, hosting builds and paid provider fees against actual usage. A count of paying businesses alone cannot predict monthly cost.

# DynamoDB records and access

Use business-scoped keys for private records. The API derives the active business from verified membership and checks it against the route. An opaque public link resolves the published offer and any guest services the business enables. Store versioned guest settings under GUEST in the business partition, separately from balances and the program version. Key patterns below are logical examples. Replace names such as b and card with stable IDs.

| Record | Key or lookup | Fields and access pattern |
| --- | --- | --- |
| Business | B#b and PROFILE, SITE#id or USER#id | Time zone, owner, roles and sites. Index user memberships for the workspace switcher. |
| Subscription | B#b and BILLING | Trial dates, plan, limits, Stripe IDs, status, paid-through date and version. |
| Program | B#b and PROGRAM#id#v | Immutable terms by version, translations, active sites and pointer to current version. |
| Membership | B#b#P#p and USER#id | Conditionally claim one card per program and internal ID. Keep email separate. |
| Card | B#b#CARD#id and STATE | Cycle, paid count, version, terms, stamp reward and masked reference. Store birthday gifts separately. |
| Event | Same card partition and EVT#time#id | Actor, location, action, previous and new state, reversal link and receipt. Ordered by time. |
| Token or pass | Token digest or provider object ID | Bind to business, card, device registration and version. Revoke or rotate independently. |
| Reward code | Card partition and CLAIM#rewardId | Digest, member, cycle, card version, status and expiry. See page 31. |
| Consent and send | Business plus contact and channel, or campaign plus recipient | Consent evidence, withdrawals, eligibility, quota reservation and provider result. |
| Receipts and jobs | Scoped request key or provider event ID | Request hash, result and expiry. Commit pending jobs with state changes and replay safely. |

## Read paths

Index temporary code digests within each business for lookup. Index programs, references and site activity. Use paginated queries for lists and daily aggregates for dashboards. Check authoritative tenant data before writes. Store branch coordinates separately from customer preferences. See page 26.

# API surface

Version the HTTP API under /v1. B means /businesses/{businessId}. Scope responses to the caller. Use JSON for product routes and provider formats for wallets. Verify signed callbacks where supported. See pages 26, 31 and 33.

| Caller | Route examples | Contract |
| --- | --- | --- |
| Public | GET /join/{code} and GET /auth/start | Show the offer and optional guest services without the Wi-Fi password. Start Apple or Google sign-in with protected return state. |
| Public | GET /join/{code}/wifi | Return enabled guest network details on demand with no storage in caches. Return 404 when disabled. |
| Owner | GET and PATCH B/guest-page | Read or replace the settings at the current guest version. Reject stale writes with 409. See [guest page](14-guest-page.md). |
| Cardholder | POST /enroll and GET /me/cards/{id} | Check session and accepted terms. Return only the member’s own card. |
| Cardholder | POST /me/cards/{id}/passes and PATCH /me/preferences | Issue or replace a pass. Update language and consent with evidence. |
| Cardholder | POST /me/cards/{id}/claims | Verify ownership. Issue a temporary code for a ready reward. |
| Owner | POST /businesses and POST B/programs/{id}/publish | Create workspace or publish a validated draft. Return version, dates and join links. |
| Team | POST B/cards/resolve and GET B/cards/{id} | Check a card, reference or claim code. Show only authorized fields. |
| Team | POST B/cards/{id}/stamps or POST B/cards/{id}/redemptions | Require version and request key. A claim code is mandatory for redemption. |
| Owner | POST B/events/{id}/reverse | Validate latest event and reason. |
| Owner | GET and POST B/team, POST B/team/{id}/link, /confirm and /remove | Validate available seats and send the invitation. Access starts when the invited address signs in, or with confirm, and ends with remove, also for a visit being saved. |
| Invited person | POST /me/invitations/view and /accept, GET /me/work | Read or use a link once. Wait for the owner. |
| Owner | POST B/campaigns/{id}/send and GET B/reports | Freeze content, reserve quota and queue work. Return job or scoped report. |
| Billing | POST B/checkout, B/portal, B/subscription, B/subscription/change and POST /stripe/events | Validate plan and price mapping. Verify raw callback signature before processing. |
| Admin | POST /admin/businesses/{id}/suspend | Require privileged identity, case and reason. Return audit ID and new state. |

## Failure responses

Return a stable code, request ID, localized guidance and a retry indication. Use 401 for missing authentication, 403 for denied actions, 404 for inaccessible records, 409 for conflicting state, 422 for invalid input and 429 for throttling. Avoid exposing another tenant’s existence.

# Reliable changes and recovery

## Commit a visit once

Require a unique request key per intent and the version that staff saw. Bind the key to business, actor, card, operation and payload hash. Check for an existing receipt before rejecting a stale version. Return the original result for an exact retry. Reject reuse with different content.

Check active membership, site, plan and program rules in the transaction. Conditionally update the card at its expected version. Consume the code and selected reward in the same transaction as the event, receipt and pending job. Only a stamp reward resets the cycle. Use a single state change for one card item. Two simultaneous attempts at the same version yield one success and one refresh request.

| Failure | Immediate behavior | Recovery |
| --- | --- | --- |
| Counter timeout | Keep the request key. Show pending confirmation. | Retry with identical data and load the saved receipt. |
| Wallet provider unavailable | Show the committed result in the web card. | Back off, queue failures for review and replay the latest version only. |
| Duplicate webhook | Verify the signature, then read the current subscription from Stripe. Repeating this read is harmless, so event IDs are not stored. | Reconcile subscription state against Stripe. Do not rely on arrival order. |
| Email status unknown | Hold the recipient record for review. | Check provider events before resending. Suppress further sends after withdrawal. |
| Database incident | Stop writes when consistency is uncertain. | Restore to a new table, reapply privacy removals and verify balances before cutover. |

## Subscription authority

Before a payment agreement exists, use the stored trial deadline. After authorization, preserve that deadline and record the Stripe subscription reference. Process signed events for checkout, invoices, changes and cancellations. An event only triggers a fresh read from Stripe, so events are not stored. A nightly job reads every subscription again and repairs any shop whose event was lost. Expiry checks run on each protected operation, independent of reminder delivery.

Store no secret, raw QR token, email or card number in application logs. Trace failures through a request ID. Use least privilege for each worker and encrypt provider credentials separately from customer records.
