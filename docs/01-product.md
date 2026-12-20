# NextOnUs MVP specification

NextOnUs lets a business run a digital loyalty program without asking customers to install an app. A business pays a subscription after a two-month trial. Customers join for free and keep their card in a phone wallet or browser.

## The experience to prove

A Milan barbershop offers a free sixth haircut. Sofia scans the shop’s public QR code and saves her card. Her barber scans her personal card and confirms each paid haircut. After the fifth stamp, the card shows her reward. On visit six Sofia shows a single-use reward code. The barber confirms redemption and a new cycle starts at zero.

A restaurant can offer a free lunch. Optional birthday gifts leave stamp progress intact.

## How to use this specification

| Pages | Reader | What to decide or build |
| --- | --- | --- |
| 2–3 | Founders | Review confirmed decisions and open launch choices. |
| 4–8 | Product and design | Map permissions, screens and the complete visit cycle. |
| 9–12 | Product and billing | Deliver cards, campaigns, plans and the free trial. |
| 13–15 | Operations | Review the European launch, privacy and success measures. |
| 16–19 | Engineering | Implement AWS services, DynamoDB records and API behavior. |
| 20–22 | Delivery and QA | Sequence work and run the first 24 release tests. |
| 23 | Reviewers | Verify provider requirements and regulatory guidance. |
| 24 | Identity and QA | Review Apple and Google sign-in and six additional tests. |
| 25–27 | Nearby Reminders | Configure locations, protect customer choice and test the passes. |
| 28–29 | Owners and product | Run the counter and review the three features planned next. |
| 30–31 | Security and QA | Protect personal cards and test single-use reward codes. |
| 32–33 | Birthday rewards | Set up the gift, protect customer data and test redemption. |
| 34 | Brand and domain | Review the logo, domain plan and name clearance. |

## Current state

Use sample data only. The onUs demo supports QR enrollment, manual card lookup, stamps, redemption and reminder settings. Scanning, native passes, nearby alerts, single-use codes, birthday gifts and billing remain planned.

# Confirmed decisions

Use these IDs to track work and tests. Record a date, owner and reason for every change.

| ID | Decision | Consequence for the product |
| --- | --- | --- |
| D01 | Company in Italy, European market | Support Italian business details and a country-aware billing flow. Review each selling market before activation. |
| D02 | Five languages | Launch in Italian, English, French, German and Spanish. The business and the cardholder may use different languages. |
| D03 | Multiple business types | Use a configurable stamp count, qualifying purchase and reward. Keep industry terms in templates. |
| D04 | QR enrollment and digital loyalty | Customers join from a QR code. Staff confirm qualifying visits. Support a free sixth service after five paid visits. |
| D05 | Business subscriptions | Businesses pay through Stripe. Customers do not pay NextOnUs to join, view a card or claim rewards. |
| D06 | Two free months | Give each eligible business a full two-month trial. This replaces the earlier 14-day proposal. |
| D07 | Next.js and TypeScript | Build the web experience in Next.js with TypeScript. It must work at a counter on a phone. |
| D08 | Serverless AWS and DynamoDB | Use managed AWS services for the backend. Store loyalty and business records in DynamoDB. |
| D09 | Custom owner messages | Owners can write to eligible customers of their business. The delivery channel still needs approval. |
| P02 | EUR prices, three plans | Starter, Pro and Business at €14.99, €29.99 and €59.99 a month, or €149, €299 and €599 a year (about 17% off). The trial runs on Pro. Confirmed by the founder on 2026-12-19. |
| D10 | Apple and Google only | Use Apple or Google for sign-up and sign-in. NextOnUs never asks users to create, enter or reset a password. |
| D11 | NextOnUs | Use NextOnUs in product copy. The preferred domain is next-on-us.com. See page 34. |
| D12 | Interface colors | Use the [Minimals](https://minimals.cc/) orange preset. Pair amber #FDA92D with slate #1C252E and charcoal #141A21 in the dashboard and wallet. |
| D13 | Nearby Reminders | Include optional reminders for saved wallet cards near a business location. See pages 25–27. |
| D14 | Personal cards and secure redemption | Restrict Wallet sharing. Only the signed-in cardholder can request a single-use reward code. See pages 30–31. |
| D15 | Birthday rewards | Let owners offer an optional birthday gift that preserves stamp progress. See pages 32–33. |

## Customer messages

Campaigns and birthday emails require marketing permission. Nearby Reminders use wallet relevance. The phone controls presentation. See pages 9, 10 and 25.

# Decisions awaiting approval

These defaults guide design and engineering until the named reviewers approve them.

| ID | Proposed default | Owner and decision point |
| --- | --- | --- |
| P01 | Check potential confusion with [Next On Us](https://nextonus.app/), another digital loyalty service. | Founder before launch. Review EU and Italian marks and confirm control of next-on-us.com. |
| P03 | Offer two calendar months of Pro from first publication, with no payment card required. | Founder before onboarding design. Confirm pause and redemption policy. |
| P04 | Show the offer before sign-in. D14 requires an account to own a card. Keep marketing optional. | Product and privacy lead before pilot. Review the public preview and signup flow. |
| P05 | Use direct Apple and Google integrations with a browser fallback. | Engineering before promising branded passes. Verify issuance rights and test devices. |
| P06 | Send custom email and one optional inactivity reminder. | Product before enabling campaigns. Approve quotas and country rules. |
| P07 | Use Frankfurt, DynamoDB On-Demand and AWS CDK. | Engineering before provisioning. Verify regional support, cost and transfer routes. |
| P08 | Approve the Italian invoicing process, reward templates and retention periods. | Finance and privacy leads before live sales or merchant enrollment. |
| P09 | Offer Nearby Reminders on Pro and Business, including the Pro trial. | Founder before launch. Plan eligibility is still open. Keep billing code deferred. |
| P10 | One birthday gift per business and member each year. Require a prior paid visit. Allow seven days to redeem. | Product and privacy leads before pilot. Review eligibility, duration, plan access and notices. |

## Defer until after the pilot

Page 29 reserves NextOnUs for Two, Quiet Hours and Smart Win-Back for the next release. Other referrals, cash balances, spend points, paid memberships, POS integrations, offline stamps, native apps, SMS, WhatsApp, location ads, advanced segments, white-label resale, coupon management and revenue attribution remain deferred.

## Change control

Move a proposal into the confirmed register only after recording the choice and its impact on tests, published offers and existing customers. Preserve old terms for already-earned rewards.
