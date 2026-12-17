# Personal cards and secure redemption

**D14 applies to every MVP plan.** Each card belongs to one signed-in NextOnUs customer at one business and program. The customer can show a saved card for stamps without signing in again. Spending a reward requires a temporary code from that customer’s authenticated web session.

## What the customer shows

| At the counter | Customer action | Staff action |
| --- | --- | --- |
| Paid visit | Show the usual Wallet or browser card. | Look up the card, verify the qualifying purchase and confirm one stamp. |
| Free visit | Open NextOnUs in the browser. Select a gift or stamp reward, tap **Claim reward** and show the temporary QR. Sign in with the original provider if prompted. | Scan the temporary code. Check the business, card and reward. Tap **Redeem reward** and wait for a receipt before applying the benefit. |
| Expired code | Request a fresh code. The earned reward stays available. | Discard the old code. If offline, wait for a connection and check the last receipt before retrying. |

## Wallet sharing controls

**Apple Wallet.** Set **sharingProhibited** to true on the signed pass. This hides the Share button on supported versions of iOS. It cannot stop screenshots or other ways of copying the pass.

**Google Wallet.** Set **multipleDevicesAndHoldersAllowedStatus** to **ONE_USER_ALL_DEVICES** on the loyalty class. The first Google account to save the object can use it across its devices. Deliver save links privately to the signed-in member. The NextOnUs account that owns the card still controls redemption.

## What can still be shared

A photo of the ordinary QR can identify a card, so people could still pool stamps. Require a real purchase and a staff check. A screenshot of a live claim code could also work before it expires or is used. A short validity period limits that risk. Never treat a scan as proof of physical identity.

Family and group cards are outside the MVP. The future **NextOnUs for Two** invitation shares one benefit only. It never gives the guest access to the member’s card, account or claim code.

## Provider references

See the [Apple pass fields](https://developer.apple.com/documentation/walletpasses/pass), [Google loyalty class](https://developers.google.com/wallet/reference/rest/v1/loyaltyclass) and [Google holder settings](https://developers.google.com/wallet/reference/rest/v1/MultipleDevicesAndHoldersAllowedStatus). Verify the settings on physical devices before release.

# Reward verification and release tests

The customer requests a code in the web card (S11). Staff validate and confirm it in the counter (S07). Creating or scanning a code never consumes the reward.

## Server checks

**Issue.** Verify the signed-in customer owns the card and the reward is ready. Generate an unpredictable, single-use code. Store its digest, expiry, member, business, card, cycle, version and reward. Invalidate the previous code on reissue. A 60-second lifetime is proposed for pilot testing.

**Redeem.** Verify staff access, site and current eligibility. Check the expiry against server time. Consume the code and selected reward and write the receipt in one DynamoDB transaction. Reset stamps only for a stamp reward. A birthday gift leaves the cycle intact. An exact authorized retry returns the saved receipt. A different request cannot reuse the code.

**Recover.** Revoke pending codes on pass replacement, account revocation or reward reversal. Preserve any valid reward when a code expires. Rate-limit issuance and verification. Keep raw codes out of logs, URLs, analytics and permanent wallet barcodes.

| ID | Coverage | Expected result |
| --- | --- | --- |
| T39 | Ownership | An anonymous visitor or a different customer cannot issue a claim. The original owner can recover the card and request a new code. |
| T40 | Apple Wallet | Inspect the signed pass and verify that Share is hidden on a supported iPhone. A copied card QR cannot redeem a reward. |
| T41 | Google Wallet | Save the object on two devices with the same account. Verify a second account cannot save that object. |
| T42 | Regular visit | Stamp a qualifying purchase using the saved card. The ordinary QR and permanent reference both fail as redemption credentials. |
| T43 | Expiry | Reissue a code and try the old one. Try the replacement at expiry. Both fail and the customer keeps the reward. |
| T44 | Scope | Change the business, card or reward, revoke staff access or replace the pass. Reject each invalid attempt without spending the reward. |
| T45 | One use | Confirm the same code on two terminals. One redemption succeeds. An exact retry after a timeout returns that receipt and no extra benefit. |
| T46 | Fallback | Deny camera access. Enter the current temporary code and confirm once. Offline, block redemption. Check logs for exposed codes. |
