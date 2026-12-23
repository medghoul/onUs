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

## Birthday gift on a personal card

- **S05 · Owner.** Start disabled. Let the owner choose one program for the business, name the gift and set participating locations and terms. Preview the card and optional greeting in Italian, English, French, German and Spanish. Confirm before enabling.
- **S13 · Preferences.** Use optional day and month controls with a clear skip action. Let the member edit or remove this information for the selected business. Explain the eligibility date before saving. Keep the promotional email choice separate.
- **S11 · My card.** Show the gift name, conditions and last local day to claim. Keep the stamp count visible. If both rewards are available, let the member choose one before generating a claim code. Show redeemed and expired states in text.
- **S07 · Counter.** Show the selected reward, terms and resulting stamp count. Use **Redeem birthday gift** for the annual gift. Show the unchanged stamp balance on the receipt. Staff never need to see the member’s birthday.

See [D15 and the proposed rules](12-birthday-rewards.md). Customer copy must distinguish the gift’s expiry date from the short lifetime of a single-use code.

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
