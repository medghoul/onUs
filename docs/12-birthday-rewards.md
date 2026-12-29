# Birthday rewards

**D15 lets a business give customers an optional birthday gift.** A café can offer an espresso, a restaurant a dessert or a barber a hair treatment. A small gift gives the customer a reason to visit while the owner controls the cost.

## A visit at Caffè Aurora

Sofia has three of five stamps. On 12 May, her card shows **Happy birthday, Sofia! Enjoy an espresso on us through 18 May.** She visits on Saturday, chooses her birthday gift and shows a single-use code. The barista confirms the espresso. Sofia still has three stamps.

| Who | Action | What NextOnUs shows |
| --- | --- | --- |
| Owner | Open **Birthday gift** in the menu and turn it on. Name the gift and add conditions if needed. | Preview the gift, eligibility, local expiry and conditions. The feature starts off. |
| Customer | In card preferences, opt in for this business and enter day and month only. | Explain the purpose, next eligible date and how to opt out. Skipping this step leaves the loyalty card fully usable. |
| Staff | Check the selected gift and terms, then scan or enter the customer’s temporary code under D14. | Confirm the specific gift and show a receipt. Keep birth details private and leave regular stamps and rewards intact. |

## Rules confirmed under P10

The founder confirmed these rules on 24 December 2026, for Pro and Business including their trials. The optional greeting email is part of [automatic emails](transactions.md#automatic-emails).

**One gift a year.** Require enrollment in birthday rewards and at least one qualifying paid visit before the birthday. Grant one gift per customer per business across all locations. Start on the birthday and include the next six local calendar days. Show the final valid date.

**Two independent rewards.** When both rewards are ready, the member chooses which one to claim. Use one benefit per visit. A gift by itself earns no stamp. A separate qualifying purchase follows the normal stamp rules. A regular redemption leaves any birthday gift available.

**Optional greeting.** Show the gift on the card even when marketing is off. Send a birthday email only when the owner enables it and the customer separately permits marketing. A missed email never cancels the gift. Wallet updates may be silent.

## How to judge the offer

Compare gifts issued, redeemed and redeemed alongside a paid visit. Ask owners to compare the cost per gift with repeat visits over the following 30 days. A redemption alone does not establish an extra sale.

# Birthday reward rules and tests

P10 is confirmed. Setup (S05), card preferences (S13), gift selection (S11) and confirmation (S07) are built. Pages 30–31 govern every reward code.

## Grant and redeem

**Issue once.** A scheduled Lambda checks the business’s local date and eligibility. Use 28 February for a 29 February birthday in a non-leap year. Write one DynamoDB record per business, member and birthday year. Save the original gift terms and expiry. Retries and date corrections cannot grant a second gift.

**Keep the deadlines separate.** A seven-day gift ends at local midnight after day seven. Check server time at confirmation. A new code can replace an expired code while the gift is valid. In one transaction consume the code and selected gift, record the receipt and queue the card refresh. Leave the stamp cycle unchanged.

**Respect customer choice.** Keep day and month private to this business. Exclude them from passes, barcodes, logs and staff views. When a customer removes the date, delete it, cancel pending greetings and stop future grants. Honor an existing gift through expiry, including if the owner pauses the offer.

**What was built differently.** A gift is valid at every location, like stamp rewards. The owner writes one text, shown as written in every language. Saved passes do not show the gift; the member claims it on the web card. While the offer is on, the join page also asks for the day and month. The customer can skip it. A date saved on or after the birthday counts from the next year. An unused gift stays valid when the owner turns the offer off, but the shop must turn it off before moving to Starter.

| ID | Coverage | Expected result |
| --- | --- | --- |
| T47 | Setup | Start disabled. Preview and enable a gift. Reject an enabled offer without a gift, an unauthorized edit and a Starter plan. |
| T48 | Privacy | Skip the birthday and use the card normally. Accept 29 February, reject 31 April and collect no year. Another business cannot read the date. |
| T49 | Eligibility | With prior opt-in and a paid visit, issue one gift. Same-day enrollment or no prior purchase gives no gift this year. |
| T50 | Calendar | Test leap years, daylight saving and 31 December. A gift issued on 31 December lasts through 6 January in the business time zone. |
| T51 | Duplicates | Retry issuance at two sites, edit the date and replace the pass. Only one gift exists for that business, member and birthday year. |
| T52 | Two rewards | At three stamps, claim the gift and retain three. With both rewards ready, redeem either one and verify the other remains available. |
| T53 | Security | Reject a static QR, an expired gift and a code for another reward. Two simultaneous confirmations produce one redemption and receipt. |
| T54 | Withdrawal | With marketing off, show the gift without sending email. Remove the date after issue. Cancel queued greetings and keep the issued gift until expiry. |
