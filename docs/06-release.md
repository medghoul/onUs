# Build sequence and release gates

Begin the wallet and fiscal reviews alongside the first engineering work. Issuer approval and invoice testing can block a commercial release even when the counter works. Use sample records and test credentials until live processing is approved.

| Stage | Work and owner | Exit evidence |
| --- | --- | --- |
| 1  Foundation | Engineering sets up environments, identities, DynamoDB, secrets, audit and isolation. | An owner can invite and revoke staff. A second business cannot read or change the first. |
| 2  Counter | Product and engineering deliver setup, enrollment, card scanning, reference lookup and rewards. | Two devices complete five paid visits and a single-use reward claim. Retry and correction tests pass. |
| 3  Wallets | Verify issuer rights, signed updates, token replacement and nearby settings. | Test sharing controls, pass refresh and nearby settings on iPhone and Android. Keep the web card available during a provider outage. |
| 4  Billing | Finance and engineering approve prices, trial, tax, invoice handling and webhooks. | Stripe test clocks cover renewal, expiry, failure and cancellation. Reconcile a test invoice and credit note. |
| 5  Campaigns | Review translations, birthday gifts, consent, sending quotas and retention. | A withdrawal blocks queued mail. All five language journeys pass review. |
| 6  Pilot | Operations trains staff, checks dashboards, runs a restore drill and confirms support contacts. | QA records evidence for all 54 cases. Owners sign off on the remaining known limitations. |

## Launch decision

Require a passing report for every release case, documented provider and fiscal clearance, a named incident lead and a tested rollback. Block launch on any lost balance, unauthorized access, duplicate charge or marketing send without permission. Treat other unresolved issues as explicit release decisions with an owner and due date.

## Stop and recover

Disable only the affected feature when safe. Pause writes for uncertain balances, stop campaign dispatch for consent failures and suspend new checkouts for billing errors. Preserve receipts and timestamps. Roll back to a compatible application version, reconcile pending events and verify representative cards before reopening.

# Product acceptance tests

Run with two unrelated businesses, an owner, an assigned employee and a cardholder. Each row describes an action and the result QA must observe. Record actual results separately. These are specifications for future tests.

| ID | Coverage | Action and expected result |
| --- | --- | --- |
| T01 | D03 setup | Publish a barbershop and a café with different goals. Each join page shows only its own terms, logo and goal. |
| T02 | D04 public QR | Scan a public code repeatedly, then return with the same provider account. One card exists for the program and no stamp was awarded. |
| T03 | D04 paid visits | Scan twice without changing the balance. Deny camera access and enter the reference. Confirm five paid visits for five stamps and one reward. |
| T04 | D04 redemption | Redeem with a single-use code on visit six. The receipt shows zero stamps and a new cycle. Replaying the request grants nothing extra. |
| T05 | D08 concurrency | Send two distinct redemptions for the same version from two devices. One succeeds and one requests a refresh. |
| T06 | D08 retry | Drop the response after a stamp commits. Reuse its key and payload. The receipt ID and balance match the committed event. |
| T07 | Correction | Reverse the latest fifth stamp with a reason. The unused reward closes, four stamps remain and history retains both events. |
| T08 | Permissions | Remove a staff assignment with an open session. The next scan fails. A different business cannot resolve that card either. |
| T09 | P04 recovery | Recover the same card on another phone. Replace the old pass. The old token stops resolving and the balance survives. |
| T10 | P05 wallets | Save on iPhone and Android. Stamp with a pass and redeem through the web card. Both balances update. Test wallet provider downtime. |
| T11 | D02 languages | Complete enrollment, scanning and recovery in all five languages. Check long labels, keyboard, screen reader and 200% zoom. |
| T12 | D03 terms | Change the goal mid-cycle and rotate the public QR. The old link closes. Existing members retain their original terms through redemption. |

# Commercial and operational tests

Use Stripe test mode, controlled recipients, nonproduction keys and simulated failures. Attach a sanitized receipt, screenshot, event trace or signed review as evidence for each case.

| ID | Coverage | Action and expected result |
| --- | --- | --- |
| T13 | D06 timing | Publish on 31 December 2026 in Rome. Expire on 28 February 2027 at the same local time. Verify month length and daylight-saving transitions separately. |
| T14 | D06 eligibility | Retry publication, add a site and republish. All views show the same deadline. Reminder jobs run once at 14, 7 and 3 days. |
| T15 | P03 expiry | Let the trial expire without payment details. No charge occurs. Joins, stamps and campaigns pause. An earned reward remains redeemable. |
| T16 | D05 conversion | Authorize a paid plan early. No fee is collected before expiry. Confirm the first paid invoice activates exactly the chosen plan. |
| T17 | D05 billing events | Replay a signed event, deliver an older event late and submit an invalid signature. Access matches current Stripe state with no duplicate payment. |
| T18 | P02 limits | Attempt a third Starter staff seat and a downgrade with excess locations. Both are blocked until limits are respected. Cards remain intact. |
| T19 | D05 recovery | Fail a renewal. Verify the seven-day grace period, restriction, recovery and cancellation at period end. No additional trial starts. |
| T20 | D09 consent | Queue a custom email, then withdraw consent. The recipient is skipped. Another eligible recipient receives the chosen language once. |
| T21 | P06 automation | Advance 30 days after a paid visit. Send one reminder. Repeat the job and test a full quota. No duplicate or over-limit send occurs. |
| T22 | D01 fiscal | Verify domestic, eligible EU and invalid VAT cases with finance. Test an invoice rejection, correction, refund and credit note. |
| T23 | P08 privacy | Export one customer, approve erasure and restore a backup in isolation. Other merchants stay private and deleted data stays suppressed. |
| T24 | D07 and D08 | Load-test the deployed web and API flow at the target rate. Verify latency, alarms, failed-job replay, audit records and rollback. |

# Technical and regulatory references

Use these primary sources to check implementation details before launch. The project decisions, commercial prices, usage limits and pilot targets in this document come from the brief or from the proposed product design.

## Wallet delivery and subscriptions

| Source | What to verify |
| --- | --- |
| [Apple developer terms](https://developer.apple.com/support/terms/apple-developer-program-license-agreement/) | Review Attachment 5 for pass distribution, signing rights, branding and support obligations. |
| [Apple pass updates](https://developer.apple.com/documentation/walletpasses/adding-a-web-service-to-update-passes) | Confirm device registration, update signals, credentials and retrieval of revised passes. |
| [Google issuer setup](https://developers.google.com/wallet/retail/loyalty-cards/getting-started/issuer-onboarding) | Check demo restrictions and publishing access before issuing passes to real customers. |
| [Google notifications](https://developers.google.com/wallet/retail/loyalty-cards/use-cases/trigger-push-notifications) | Review notification limits, user settings and Google-controlled lock-screen behavior. |
| [Stripe trials](https://docs.stripe.com/billing/subscriptions/trials) | Verify supported trial settings and end behavior for the selected API version. |
| [Stripe webhooks](https://docs.stripe.com/webhooks) | Implement signature checks, event deduplication, asynchronous processing and retries. |
| [DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) | Check transaction limits, conditional writes, retries and conflict behavior. |

## Italy and Europe

| Source | What to verify |
| --- | --- |
| [Italian ministry guidance](https://www.mimit.gov.it/it/mercato-e-consumatori/concorrenza-e-commercio/manifestazioni-a-premio) | Check whether each type of reward falls under promotional prize rules or an exclusion. |
| [Italian eInvoicing](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing+in+Italy) | Confirm the applicable invoice route and requirements for the Italian business. |
| [EU VAT guidance](https://europa.eu/youreurope/business/taxation/vat/cross-border-vat/index_en.htm) | Verify cross-border services, reverse-charge treatment and exceptions. |
| [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) | Review data roles, retention, lawful bases, rights, incident handling and transfers. |
| [ePrivacy Directive](https://eur-lex.europa.eu/eli/dir/2002/58/oj/eng) | Check direct marketing rules and each country’s implementation before sending. |
