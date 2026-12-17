# NextOnUs interface notes

The [Minimals dashboard](https://minimals.cc/) informed the sidebar, typography, spacing and summary cards. The illustrations and templates were built for NextOnUs. The walkthrough uses a sample café. The Next.js demo starts with a barbershop and uses the records available from its local API.

| Role | Color |
| --- | --- |
| Main actions | #FDA92D |
| Secondary accents | #FED680 |
| Warm background | #FEF4D4 |
| Warm text | #793908 |
| Main text | #1C252E |
| Dark surface | #141A21 |

The desktop dashboard keeps the counter and join QR code in view. On the mobile dashboard, tap the QR icon in the header to open the shop code. The running console includes a QR shortcut in the bottom bar. The mockup shows sample visit charts. The console displays actual demo balances and recent visits.

## Loyalty card color

The owner chooses a background when creating a loyalty program and can change it later under **Edit card**. The editor previews the selection before saving. Choose Charcoal, Ocean, Forest, Plum, Cherry or Honey. For a brand color, use **Custom color** or enter a six-digit hex value such as `#155B4A`. Card text adapts to the background. The merchant’s selection stays the same when the app theme changes.

The API stores `cardColor` on the versioned program. The default is charcoal (`#141A21`) for older cards. A saved color applies to the public join screen and all customer web cards on their next load. Changing color preserves the QR link, membership, stamp balance and rewards. The prototype simulates this behavior for the current page session. Native wallet passes remain planned.

## Design guidance

The following sources were used in the design project. No skills need to be installed to view the prototype.

- [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/a998fdd65285114bf17fd79e608201307db60550)
- [Frontend Design](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0)
- [Web Design Guidelines](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97)
