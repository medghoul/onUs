# NextOnUs interface guide

## Brand and ownership

Write **NextOnUs** with capital N, O and U. Use **next-on-us.com** for the preferred domain. The [brand guide](13-brand.md) explains the proposed addresses and the review required under P01 before public launch. The Next.js interface uses NextOnUs. The repository and API identifiers remain unchanged.

![NextOnUs on white and charcoal](brand-preview.png)

Keep the existing amber symbol and Public Sans lettering together in the dashboard and browser header. Use slate #1C252E text on white or white text on charcoal #141A21. In the 320 px browser preview, 22 px lettering and an 8 px gap after the mark left room for language and theme controls. Test all five languages and enlarged text before shipping.

Let the merchant’s name, logo and reward lead on the loyalty card. Use NextOnUs as a secondary credit where space allows. For small icons, compare a solid dark amber #B66816 against the current mark at 16, 24 and 32 px on both backgrounds. Give icon-only links an accessible name.

## Loyalty card color

The owner chooses a background when creating a loyalty program and can change it later under **Edit card**. The editor previews the selection before saving. Choose Charcoal, Ocean, Forest, Plum, Cherry or Honey. For a brand color, use **Custom color** or enter a six-digit hex value such as `#155B4A`. Card text adapts to the background. The merchant’s selection stays the same when the app theme changes.

The API stores `cardColor` on the versioned program. The default is charcoal (`#141A21`) for older cards. A saved color applies to the public join screen and all customer web cards on their next load. Changing color preserves the QR link, membership, stamp balance and rewards. The prototype simulates this behavior for the current page session. Native wallet passes remain planned.

## Design direction

The visual reference is [Minimals](https://minimals.cc/). Its [layout](https://docs.minimals.cc/layout/) and [palette](https://docs.minimals.cc/colors/) inform the design. The existing demonstration uses its own HTML, CSS and JavaScript. No paid template source or artwork is included. The Next.js and TypeScript production architecture remains unchanged.

| Area | NextOnUs behavior |
| --- | --- |
| Navigation | Use a collapsible sidebar on desktop. On mobile, give common actions a bottom bar and use the drawer for the full menu. Group membership and rewards separately from card setup. |
| Header | Show the business name, demo status, customer search and light or dark mode. Ctrl K or Command K opens customer search. Escape closes the active dialog. |
| Overview | Place Add stamp at the top. Show total customers, outstanding stamps and available rewards as interactive totals with distinct text and illustrations. |
| Card preview | Show example progress. Use the actual member card in the confirmation dialog. Keep redemption separate from stamping. |
| Enrollment | Show a high contrast QR on a white field in both modes. Keep display and download actions available. |
| History | Show the last event per customer and progress toward the next reward. Preserve the member reference and last activity on phones. |
| Customer wallet | Keep the customer page free of staff actions. Present the business identity, progress, reward and browser storage limits. |

## Counter on a staff phone

The [counter guide](09-counter.md) covers the planned **Scan card** action and the existing **Add stamp** demo. Keep the public enrollment QR in its own view. From the counter, open the camera only on request, stop it after a successful read or cancellation and keep **Enter reference** accessible without camera permission. Decode the personal QR on the device and send only its opaque token for lookup. Do not retain camera frames.

Show the business and location, masked reference, name and current balance. Require a deliberate confirmation before updating the card. Show the resulting receipt before returning to the scanner. Keep redemption separate from stamping and disable repeat taps while a request is pending.

## Claiming a reward under D14

Keep the personal card QR visible for normal visits. When a reward is ready, show **Claim reward** on the web card. After checking the customer’s session, show the business, reward, temporary QR, equivalent text code, expiry and **Get new code** action. Close the code view after use. Explain that requesting a replacement invalidates the previous code and preserves the reward. Never include a live code in a wallet link.

On the counter, keep **Enter reward code** separate from **Enter reference**. A permanent reference can locate a card. Enable redemption only after the temporary code is verified. For a failed check, show a clear retry or recovery action without exposing another member’s details. Support screen readers, large type and all five languages. See the [security requirements](11-card-security.md).

## Customers and owners share one sign-in

A person can be a customer, an owner or both. Someone with a loyalty card and no business opens **My wallet** from any dashboard address. A small link under the cards starts business setup. A person with no card and no business goes to business setup.

## Birthday gift on a personal card

- **S05 · Owner.** Start disabled. Open it from the menu, next to Nearby Reminders. Let the owner name the gift and add conditions if needed, and preview what the customer sees. On Starter, explain that Pro and Business include it.
- **S13 · Preferences.** Use optional day and month controls with a clear skip action. Let the member edit or remove this information for the selected business. Explain the eligibility date before saving. Keep the promotional email choice separate. Offer the same choice on the join page while the business has a gift.
- **S11 · My card.** Show the gift name, conditions and last local day to claim. Keep the stamp count visible. If both rewards are available, let the member choose one before generating a claim code. Show redeemed and expired states in text.
- **S07 · Counter.** Show the selected reward, terms and resulting stamp count. Use **Redeem birthday gift** for the annual gift. Show the unchanged stamp balance on the receipt. Staff never need to see the member’s birthday.

See [D15 and the proposed rules](12-birthday-rewards.md). Customer copy must distinguish the gift’s expiry date from the short lifetime of a single-use code.

## Offers by email on a personal card

- **S13 · Preferences.** Show **Offers by email** under each card in **My wallet**, separate from the birthday and nearby choices. Fill in the address from Google or Apple and start with an empty box. If the provider verified it, say that no confirmation is needed and save at once with **Get offers**. For any other address, use **Send the link**. After sending, show where the link went and offer to send it again, change the address or delete it. Once confirmed, show the address and **Stop emails**. Hide the section on Starter, unless an address is already saved.
- **Confirmation page.** `/confirm-email` asks for one press before anything is saved. It uses the language of the email, unless the device already has one. Explain an expired link and how to get a new one.
- Join stays short. The email question appears on the card after joining, not in the join form.

## Your data in the wallet

- **S13 · Preferences.** Show **Remove this card** at the end of each card and **Your data** once below them, with **Delete my data**. Hide **Your data** from an owner without cards, because there is nothing to delete.
- **Before deleting.** List what is lost, name the shops, say what the shop keeps and that it cannot be undone. Say that a business account stays open when there is one. This one confirmation is enough, without a new sign-in.
- **Afterwards.** After one card, stay in the wallet. After everything, say that the person is signed out and lead to the home page.

## Closing a business

- **S16 · Advanced.** List the steps in order: settle the plan and invoices, what stops at once, 30 days to reopen, then deletion. If a plan or an invoice is in the way, say which one and link to Billing.
- **While closed.** Show both dates and **Reopen business**, in Settings and on the Overview. The Overview then hides setup steps, the QR code and **Add stamp**. If the deletion is waiting, show the reason instead of the date, with a link to Billing. Billing keeps a link to invoices after a plan has ended.
- **Customers.** Show on the card that the business has closed and when the card will be deleted.
- **Owner's wallet.** The button reads **Delete my cards**, so nobody takes it for deleting the business.

## Team and staff counter

- **S09 · Owner.** Open **Team** from the menu at `/dashboard/team`. Ask for a name and an email address and send the invitation. **Create a link instead** needs only a name. Show the link once with **Copy link** in both cases, and say so when the email could not be sent. List people with their state, and put those waiting for a confirmation first, with the email address they used. When all seats are taken, lead to Billing instead of showing the form.
- **Invitation.** `/join-team` names the shop and what the person will do, and says which email address the owner will see, or that access starts at once. Nothing happens before **Accept invitation**. The token stays after # and in the tab, so it survives the sign-in and never reaches a server log.
- **S07 · Staff.** `/dashboard/work` shows one thing at a time: **Scan card**, or the number on the card or a reward code. After a scan show the card and one action. No customer list, correction or settings. Say why when stamps are paused, the card is their own or the access has ended.

## Reports

- **S04 · Owner.** Open **Reports** from the menu at `/dashboard/reports`. Show new customers, visits, rewards used and customers who came back, then the visits per day. Use weeks for 90 days. Keep every day in a table under the chart, for keyboards and screen readers.
- Always show the return rate with its numbers, such as 12 of 40. Without customers to observe, show a dash and say when it appears. Say how things are counted and when the numbers were read.
- Starter shows the last 30 days. Pro and Business choose 7, 30 or 90 days and download a CSV file.
- Do not count visits per person on the team. In Italy, monitoring staff has its own legal rules.
- **S08 · History.** The dialog of a customer has **Show history** with the latest 50 events and who confirmed each. Someone who left the team appears as **No longer on the team**.

## Emails

- All emails share one frame: a white card with centered text, and the NextOnUs mark with links to Privacy and Support below it.
- Emails from a business show its logo, or its first letter without one. The trial reminder comes from NextOnUs and shows our mark.
- Logos travel inside the email, so they need no public address. Keep the campaign preview in the web app close to this frame.

## Email campaigns

- **S14 · Owner.** Open **Email campaigns** from the menu at `/dashboard/campaigns`. Show the month's allowance, when it starts again and the latest campaigns with their status. On Starter, lead to Billing. Without a support email, lead to Settings, because customers reply to that address.
- **Write.** Choose who gets it, write one or more languages, add a link if needed and pick a time at the business. Show the email next to the form as the owner types. Keep the draft until the tab closes. Name the languages that have only a subject or only a text.
- **Check.** Before sending, show how many customers get it, who does not and why, the start, the languages and the emails left that month. Block the button with a reason when nobody would get it, also when no subscriber has a reward ready, or an allowance is used up. Say that the text cannot change afterwards.
- **Results.** Show totals and reasons, never who got the email. Canceling asks once more and explains that sent emails cannot be called back.
- **Automatic emails.** Below the campaigns, show a switch for the birthday greeting and one for the reminder after 30 days, each with its rule, an example in five languages and this month's number. Save at once and move the switch back if saving fails. Without a birthday gift, lead to that screen.
- **Unsubscribe page.** `/unsubscribe` works like the confirmation page: one press, no sign-in, in the language of the email. Name the shop and say that the card and stamps stay.

## Baseline styles

Use Public Sans with a sans-serif fallback. Give panels 16 px corners and buttons 8 px corners. Use soft shadows on white panels and keep the primary action visible on mobile. Show text alongside icons for status.

## Amber and charcoal palette

The [Minimals color reference](https://minimals.cc/components/foundation/colors/) shows these primary colors when the orange preset is selected in Settings. The dashboard, dialogs, loyalty card and browser wallet share the variables in `style.css`.

| Color | Hex | Use in NextOnUs |
| --- | --- | --- |
| Amber | `#FDA92D` | Logo, primary buttons, earned stamps and progress bars |
| Light amber | `#FED680` | Links in dark mode, logo highlights and the gift outline |
| Cream | `#FEF4D4` | Customer initials and the unlocked reward |
| Dark amber | `#B66816` | Keyboard focus and selected icons on white |
| Deep amber | `#793908` | Small links and labels on white or cream |
| Slate | `#1C252E` | Body text on white, text on amber buttons and panels in dark mode |
| Charcoal | `#141A21` | Loyalty card and dark page background |
| Cool gray | `#637381` | Secondary labels on white |
| White | `#FFFFFF` | Light page and panel backgrounds, light text on the card and the QR background |

Use amber at 8% opacity over white or 12% over charcoal behind the selected navigation item. Keep QR codes black on white in both modes. Use cyan for the stamp illustration and new membership status. Reserve green for successful redemption.

## Verification

Check 360 px and 390 px phones, a tablet and a wide desktop in light and dark modes. Exercise the drawer, keyboard navigation, search, QR display and redemption. Confirm that number and badge changes match the underlying members. Test long translated strings and up to nine stamps plus the reward before release. The console supports all five languages. The clickable design is in English. Native pass issuance remains future work.

## Template licensing

The [MUI Store listing](https://mui.com/store/items/minimal-dashboard/) includes a Next.js TypeScript edition. The [MUI Store license](https://mui.com/store/license/) specifies Extended for a sold end product with paying users. If the team later adopts actual template code, review the then-current license, included assets and any limits on card design tools before distribution. The team has not purchased a license or changed the frontend framework.

## Nearby Reminders

In the Next.js console, select **Loyalty program → Nearby Reminders**. S19 starts off. The map starts with a pin at the saved business address. Owners search, click the map or drag the pin. Coordinates stay available under **Enter coordinates** and open when the map cannot load. Use the site label for branch identification. The lock screen preview shows the Apple reminder text. Google writes its own message, so the Google preview says so. Explain that neither a browser nor a saved setting confirms native delivery.

S20 belongs to the individual card in **My wallet**. Keep the member choice separate from campaign permissions and show a way to turn it off even if the shop pauses the feature. Use localized names for settings and controls, a visible label for each coordinate, and text alongside every status. The [nearby specification](08-nearby.md) covers the provider limits, data fields and release checks.
