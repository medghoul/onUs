# Roles and business boundaries

Each business has its own locations, programs, cards, consent records and subscription. An owner may run multiple businesses. A staff member must select a business and an assigned location before scanning.

| Action | Owner | Staff | Customer | Platform admin |
| --- | --- | --- | --- | --- |
| Publish or archive a program | Yes | No | No | No |
| Configure the shared guest page | Yes | No | No | No |
| Invite or remove staff | Yes | No | No | No |
| View or edit billing | Yes | No | No | Status only |
| Confirm a paid visit | Yes | Assigned site | No | No |
| Redeem an earned reward | Yes | Assigned site | No | No |
| Reverse an error with a reason | Yes | No | No | No |
| View a balance | Own business | Presented card | Own card | No |
| Configure nearby locations | Yes | No | No | No |
| Choose nearby reminders | No | No | Own card | No |
| Manage marketing consent | No | No | Own card | No |
| Send campaigns | If entitled | No | No | No |
| Suspend a workspace | No | No | No | Audited |

In M11 staff work for the whole business. Assigning a person to one site waits until sites exist as records of their own.

## Account lifecycle

Owners continue with Apple or Google and create a location. A staff invitation reserves a role and sites for 48 hours. Bind it to the signed-in person only after confirming the intended recipient. The owner enters a name and an email address, and NextOnUs sends the invitation. Whoever signs in with that address, verified by Google or Apple, gets access at once. For any other address, such as Apple’s hidden one, the owner confirms the person, so a forwarded link opens nothing. The owner can also create a link and pass it on. A replacement cancels the old link. Revoke permissions immediately, including for open sessions.

Customers can recover a card through the original provider and decline marketing. Staff see only a display name, masked reference, reward and balance. They cannot browse contact lists or export customer records, correct a visit or add stamps to their own card.

## Support access

Admins use a restricted Apple or Google login with a mandatory second factor. They can inspect service status and retry failed jobs by identifier. Require a reason and case number for suspension or restoration. Record the actor, time, target and outcome. Exclude routine impersonation and direct balance edits.

# Owner and staff screens

Each screen needs an initial, loading, empty, success and recoverable error state where applicable. Keep user input on validation failure. Hide unavailable actions and enforce permissions again on the server.

| Screen | Primary interaction | Completion or exception |
| --- | --- | --- |
| S01  Public site | Compare prices, choose language, see an example and start setup. | Display VAT treatment, trial terms, privacy, terms and support before signup. |
| S02  Account | Continue with Apple or Google for first or returning access. | Resume an invitation or setup. On cancellation, retain context and offer retry. |
| S03  Business setup | Enter trading name, country, time zone, language, contact and first location. | Save draft. Show the next missing detail. No trial clock yet. |
| S04  Overview | View joins, visits, rewards, trial status and recent activity by date and location. | A new workspace shows setup tasks and a clearly marked sample card. |
| S05  Card editor | Choose the card color and preview it live. Set other branding, terms, translations, stamp goal and optional birthday gift. | Preview mobile and wallet views. Validate before publication. |
| S06  QR code and NFC | Download the QR image or copy the shared URL for a tag. | Open the customer view and check the destination. |
| S07  Counter | Tap Scan card and allow the camera, or enter the reference. See page 28. | Require a temporary code for redemption. Show the receipt and balance. |
| S08  Members | Search by card reference. Open activity and reward history. | Mask personal details. Allow reasoned corrections and privacy requests. |
| S09  Team and sites | Invite users, change assignments and archive a location. | Show remaining plan limits. Block removal of the last active site. |

## Guest page

After creating a card, owners manage guest services in **Business setup**. See [the setup guide](14-guest-page.md) for link sharing and network precautions.

| Screen | Primary interaction | Completion or exception |
| --- | --- | --- |
| S21  Business setup | Choose a menu source and manage Wi-Fi, Google reviews and social profiles in separate tabs. | Save visibility per tab, then open S06. |
| S22  Guest page | Open the loyalty card, menu, Wi-Fi, Google reviews or social profiles. | With no extras, go directly to the loyalty flow. |
| S23  Menu | Search items and filter by category. | A linked menu or PDF opens directly. |
| S24  Guest Wi-Fi | Copy the password or show a connection code for another phone. | If disabled since opening the page, ask staff for help. |

## Counter conditions

Make the counter usable with one hand at 360 px width. If camera access fails, offer manual entry immediately. Lock submission during a request. If the connection drops, verify the last receipt before allowing another action.

# Customer and operations screens

The customer sees the merchant’s name and reward terms before sharing any details. A customer never needs a paid account or a staff login.

| Screen | Primary interaction | Completion or exception |
| --- | --- | --- |
| S10  Join | View the offer by QR. Accept terms and continue with Apple or Google to save. | Open the existing card or create one. Explain a closed or invalid program. |
| S11  My card | View stamps, remaining visits, terms, last update and personal QR. | Select a ready reward, then issue a single-use code for it under D14. |
| S12  Save to wallet | Add to Apple Wallet or Google Wallet, or bookmark the web card. | On provider failure, keep the web card usable and allow a retry. |
| S13  Preferences | Manage language, birthday, consent, account recovery and privacy requests. | Confirm sensitive actions with fresh verification. Show request status. |
| S14  Campaigns | Owner writes a message, selects audience, previews, tests and schedules. | Confirm recipient count and quota. Show sent, skipped and failed totals. |
| S15  Billing | Owner selects plan and cadence, enters invoicing details and opens Stripe. | Show trial end, first charge, renewal, invoices and cancellation status. |
| S16  Settings | Owner edits profile, support contacts, language and security settings. | Reverify sensitive changes. Show a separate closure confirmation. |
| S17  Admin overview | Inspect trial conversions, recurring revenue, incidents and provider errors. | Filter by date and plan. Mark stale metrics with a timestamp. |
| S18  Business support | Find workspace by ID, inspect entitlements and review an incident. | Retry a job or suspend with a reason. Show the audit record. |

## Recovery example

If a customer changes phones, they sign in with the same Apple or Google account. Recovery stays available when new joins pause. Return the same balance. Let them replace a lost pass, invalidate its old presentation token and issue a new one. Explain how to remove the old pass.

# Publishing and enrollment

## Define the offer

The owner chooses a business template or starts blank. Require the program name, reward description, number of paid visits, default language and support contact. The first setup does not ask for the qualifying purchase or reward conditions. The owner can add either one later on the loyalty card. Both stay optional and customers only see what is filled in. Cards have no location list until one shared Shops list exists. Until then, only Nearby Reminders locations count toward the plan limit. Accept 1 to 9 paid visits for the pilot. Preview the resulting reward visit number before saving.

| Template | Qualifying event | Reward shown on the card |
| --- | --- | --- |
| Barbershop | Five paid haircuts | Sixth haircut free |
| Restaurant | Nine qualifying lunches | Tenth lunch free up to the stated value |
| Café | Five paid coffees | Sixth eligible coffee free |
| Custom service | Four paid appointments | 50% off the next eligible appointment |

Allow a PNG or JPEG logo up to 2 MB. Validate the file content, re-encode it, strip metadata and check contrast. Supply a fallback icon. Show text alongside stamp graphics. Describe exclusions, any price cap and where to redeem.

## Publish once

Save edits privately until the owner confirms the preview, terms, trial date and sites. Create a version and public join link per participating site. Links use random identifiers and contain no customer information. Draft previews cannot create real cards. Rotation disables the old link and warns that printed copies need replacing.

Cosmetic changes can update existing passes. Save material terms as a new version. Existing cards finish their current cycle under the original terms. Before starting another, show the new terms for acceptance. Archive closes new enrollment while existing cycles remain serviceable under the applicable subscription.

## Enroll without awarding a stamp

Show the offer before sign-in. When the customer selects Save, use the existing session or offer Apple and Google. Return to the scanned program after authentication. Store one card per business, program and internal customer ID across eligible sites. A repeat scan with the same account retrieves that card. Record the terms version separately from optional marketing consent. Only authorized staff can confirm a purchase.

# Visit and reward rules

The staff member checks the purchase, scans the customer’s card and confirms the action. The service checks the live balance and returns a receipt. Staff apply the benefit at their till. These rules cover stamp rewards. Birthday gifts follow pages 32–33.

| State before action | Allowed action | Result for five required stamps |
| --- | --- | --- |
| New card | Join or view | Zero stamps. The first paid visit requires confirmation. |
| Collecting, 0 to 3 | Confirm one qualifying purchase | Add exactly one stamp. Show the remaining count. |
| Collecting, 4 | Confirm the fifth purchase | Balance becomes 5. Create one available reward for this cycle. |
| Stamp reward ready | Verify the single-use code and confirm redemption | Consume the stamp reward and reset to zero. Keep any birthday gift. |
| Stamp reward ready | Customer defers redemption | Keep the reward. No extra stamps accrue until redemption. |
| Any state | Duplicate request or stale screen | Replay the saved receipt or request a fresh scan. Never convert a stamp into a redemption. |

## Prevent mistakes at the counter

Use separate buttons and separate API actions for a paid stamp and a redemption. Display the business, masked card reference and expected result before confirmation. The ordinary QR and permanent reference identify a card. For redemption, scan or type the temporary code from the signed-in member’s web card. See pages 30–31.

Require a fresh confirmation for a second genuine purchase. Flag a second stamp within five minutes and require an owner override with a reason. Decline an offline write and show the last confirmed state. Check eligibility on the server even when a wallet displays an old balance.

## Correct a mistake

An owner may reverse the latest eligible event within 24 hours with a reason. Append a compensating event. Reversing the fifth stamp withdraws an unused reward. A reversed redemption restores the reward only if no later activity exists. Require a fresh claim code. Escalate earlier or disputed events to support for review. Preserve the audit trail.
