# Nearby Reminders

Sofia has a free haircut waiting. As she approaches the barbershop, her phone may surface the loyalty card. She opens it to see her reward. The barber still checks the card and confirms redemption. Walking past never earns a stamp.

## Two choices before a reminder

| Screen | User action | Expected result |
| --- | --- | --- |
| S19  Nearby Reminders | Open Loyalty program, enable reminders, enter the branch name and coordinates, verify the map link and save. | Show the sites and a preview for each wallet. A branch label identifies the store. Keep offers and promotional copy out of it. The app adds one fixed, translated invitation. |
| S20  Card preference | A member opens My wallet and opts in for that business. Explain device permissions and how to switch off. | Default to off. Save the choice separately from marketing. Customers can withdraw even when the owner has paused reminders. |
| Return visit | A member approaches a participating shop with a saved native pass and suitable phone settings. | The wallet decides whether to surface the card. Opening it shows progress and the reward. All counter actions still require staff confirmation. |

## What a customer may see

**Apple Wallet** can suggest the pass on the Lock Screen. Use the branch as a location cue, followed by a short invitation in the member’s language, such as “Sharp Cuts · Porta Romana: You’re near us, come and see us!”. Apple decides when the pass is relevant.

**Google Wallet** can remind someone they saved a nearby card. Notifications and precise, always-on location access for Google Wallet are required. Google controls the wording, distance and time in the area.

**Browser wallet** shows the balance and preference. A saved browser card cannot trigger background proximity alerts. Keep enrollment and redemption available if customers decline permissions.

## Scope of this build

The console saves settings and prepares location fields for native passes. Real alerts require issuer access, pass installation and device validation. The MVP excludes tracking the owner or customer, fixed arrival radii, scheduled nearby ads and guaranteed impressions.

# Pass configuration and privacy

The store provides its location once. Only the phone needs to know where the customer is. The saved pass carries the selected branch coordinates. The NextOnUs API has no arrival endpoint.

| Step | Engineering contract | Failure behavior |
| --- | --- | --- |
| Owner settings | GET /v1/businesses returns nearby settings. PATCH /v1/businesses/{code}/nearby writes enabled, sites and version after checking ownership. | Reject invalid or duplicate points. Require 1–10 sites when enabled. Reject stale versions with 409. |
| Member choice | GET /v1/me/cards returns the member’s choices. PATCH /v1/me/cards/{code}/nearby saves optedIn, version and settingsVersion. The code identifies the business. | Check membership. Reject stale opt-ins and allow withdrawal when paused. A different business or account keeps its own preference. |
| Apple pass | Populate locations with latitude, longitude and relevantText. Use the store and branch name from the API; the web app appends the translated invitation when it builds the pass. Re-sign and refresh the pass after changes. | Omit locations on the replacement pass when ineligible. Protect the pass identifier and balance. |
| Google pass | Set merchantLocations on the member’s loyalty object only. Keep the shared class free of nearby points. | Clear the object’s list on withdrawal. Verify no class locations remain. Never use the deprecated locations field. |

## Issuance and refresh

Before production, check plan eligibility, merchant activation, site validity and the current member choice. Apply the same rules on issuance, replacement, edits, archive and opt-out. Rebuild from the latest versions. Queue affected passes, retry transient failures and surface persistent errors to support. Devices may retain old data until a refresh completes.

## Privacy and evidence

Keep shop coordinates and a dated preference per membership. Do not collect customer coordinates, movement histories or arrival events. Report saved choices and provider update results separately. An accepted update proves neither display nor a store visit.

# Nearby release checks

Test configuration against two businesses and two customers. Use physical devices for provider checks. A successful browser test cannot establish native notification behavior.

| Case | Coverage | What QA must verify |
| --- | --- | --- |
| T31 | D13 settings | Start off, add a valid store, save and reload. Reject missing, duplicate, out-of-range and eleventh points. |
| T32 | Isolation | A second owner cannot change the first business. A nonmember cannot opt in for someone else. The public join response contains no private settings. |
| T33 | Choice | With reminders enabled, the member starts off. Opt in for one business only. Check both payloads and confirm that marketing preferences and stamps do not change. |
| T34 | Revocation | Pause the program, withdraw while paused and turn it on again. The old member stays off. Reject a stale edit. Remove a site and verify provider refresh. |
| T35 | Apple device | Install a signed card on an iPhone. Inspect relevance fields and check the suggested pass if shown. Disable suggestions and test removal on refresh. |
| T36 | Android device | Save a loyalty object. Test with and without notification and precise always-on location access. Check Google’s wording if shown and confirm removal on refresh. |
| T37 | Privacy | Check all five languages and the browser fallback. Verify no geolocation request, arrival event, marketing send or automatic stamp occurs. |
| T38 | Recovery | Simulate a failed refresh, then opt out. Replay the old job. The current choice wins and balance, QR access and redemption still work. |

## Launch evidence

Record the provider, device, OS version, permissions, saved pass fields and observed result. Mark missing issuer access as blocked. Investigate absent suggestions without assuming a guaranteed radius or delivery time.

## Provider references

[Apple pass relevance](https://developer.apple.com/documentation/walletpasses/showing-a-pass-on-the-lock-screen) describes location limits and physical device testing. [Google nearby notifications](https://developers.google.com/wallet/retail/loyalty-cards/use-cases/trigger-push-notifications) covers permissions, timing and merchant locations.
