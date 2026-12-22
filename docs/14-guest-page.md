# A single guest page for QR codes and NFC tags

The owner publishes one link for the loyalty program. Guests open the same branded page whether they scan a printed QR code or tap a tag. A restaurant can share a menu, a barber can share a service price list and either can offer guest Wi-Fi and a link to Google reviews. Opening the page never awards a stamp or grants access to a member’s balance.

## Set up the page

1. Complete the first-time setup wizard and create a loyalty card. For an existing business, open **Business setup**. The first tab, **Loyalty program**, contains the card and reward rules.
2. Open **Menu & services**, **Guest Wi-Fi**, **Google reviews** or **Social networks**. Each tab has its own visibility switch. You can edit details while a service is hidden.
3. In **Menu & services**, choose **Built-in menu** to manage categories and items or **External link** to enter an HTTPS address. Switching to a link keeps the built-in menu. Saving the built-in option clears the external address. Categories and items are saved separately from the source and visibility.
4. Save changes in each tab before switching tabs. Turning off a switch and saving hides that service while keeping its settings. With all four switches off, the link opens the original loyalty flow. Check the result in a signed-out browser.
5. Open **QR code**. Download the QR image or use **Copy link** and an NFC writer app to write a URL record to a tag. Use a permanent, publicly reachable HTTPS address for physical materials. A localhost URL points to the scanning phone itself.
6. Update the page as often as needed. Changing its contents keeps the same link, QR code and tag as long as the business and host address stay the same.

| Setting | Owner supplies | Guest experience |
| --- | --- | --- |
| Menu or services | Up to 100 items with euro prices, optional categories and descriptions, or an HTTPS link to a menu or PDF | Browse by category and search the built-in list, or open the linked menu |
| Guest Wi-Fi | A dedicated WPA guest network name and password | Copy the password into Wi-Fi settings or scan the connection QR with a second device |
| Google reviews | The review link from the business’s verified Google profile or a supported Maps link | Open Google in a new tab. A Maps listing can require another tap to write a review. |
| Social networks | Instagram, Facebook, TikTok or YouTube profile links | Open a profile from the Follow us footer |
| Loyalty card | The existing loyalty program | Open the card or enroll using the existing flow |

Menu, Wi-Fi and review shortcuts work without a NextOnUs account. Google may require sign-in to submit a review. A review is voluntary and has no effect on rewards. The interface supports English, French, German, Italian and Spanish. The business’s own text stays in the language supplied.

## Protect the guest network

**Anyone with the link can read the enabled Wi-Fi password, including someone outside the shop.** Only use a guest network isolated from staff, payment terminals and business systems. Never enter an internal password. To revoke access, rotate the password on the router as well as updating the page. Removing it from the page cannot erase saved copies.

The public link and initial page response omit the password. Opening Wi-Fi requests it separately. The browser builds a Wi-Fi QR locally. This second code includes the password. Treat screenshots of it as public credentials. The app cannot connect a phone automatically. Keep request bodies, credentials and response bodies out of logs. Owner settings and the public Wi-Fi response must never be cached.

## Checks before launch

- Check the published URL from both a camera and a physical NFC tag on iOS and Android. The cloud demo checks the encoded URL and browser flow only.
- Open the actual business’s menu and review link from a signed-out browser. Confirm the right location opens and submitted reviews are never required.
- Check the menu after changing a price. Test a new customer and an existing member from the same link. Verify no additional membership or stamp appears.
- Try each disabled section. Confirm that removing Wi-Fi stops new password requests and that disabling all extras restores direct card access.
- Check that another business cannot read or change the owner settings. Reopen the editor if someone else saved a newer version.

See [engineering](05-engineering.md) for routes and [verification](verification.md) for local results. In the interactive design, S21 shows the settings, S22 the customer page, S23 the menu and S24 the Wi-Fi details. The café and network in the examples are fictional.
