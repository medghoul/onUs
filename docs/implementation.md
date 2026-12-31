# NextOnUs implementation roadmap

The [backlog](backlog.csv) defines scope. The [release gates](06-release.md) and [acceptance log](acceptance.csv) define evidence. The [guest addendum](14-guest-page.md) adds work beyond T01–T54. Use the supplied desktop, mobile and dark SVGs plus [interaction targets](../NextOnUs-Design/interactions.json) for each screen. The design includes 46 desktop layouts and 47 mobile layouts, counting variants.

## How we review

Start each milestone from the user-approved baseline on a fresh branch named below in each affected repository. Keep the same name across repositories. Never stage, commit, amend, push, merge, deploy or change AWS settings during implementation. Leave the diff and untracked files for the user to review. Stop at that handoff. Wait for the user to decide how to handle the changes before starting another branch. If a working tree contains unresolved edits, preserve them and ask how to proceed.

Each handoff lists affected repositories, changed screens and endpoints, checks run, evidence, and remaining gaps. Update test results only with build-specific evidence. Run API checks against DynamoDB Local, web tests, lint and type checks for affected code. For shared contracts verify OpenAPI and the web consumer together. For UI work compare light and dark states at 320, 390 and 1280 px, keyboard navigation, enlarged text, and all five locales. Verify loading, empty, denial and retry states where relevant.

## Starting point

The current code has hosted sign-in redirects, owner and member views, enrollment, stamps, redemption and nearby settings. The handoff describes features from a different snapshot. The checked-out API lacks the documented card color and guest settings. The verification notes are prior evidence. Recheck all acceptance cases on the integrated build. Keep repository names, API identifiers, existing QR URLs and cookies stable during rebranding.

## Milestones

| Branch | Scope and dependencies | Review gate |
| --- | --- | --- |
| milestone/01-brand-sign-in | API, web and docs. B01, B03, S02. NextOnUs branding, Google and Apple sign-in, PKCE, verified identity, session revocation, wallet recovery and private business registration before optional program creation. | Five translations, both themes, mobile and desktop. Preserve join context. Verify T25–T28 and logout from T30 with live providers before acceptance. |
| milestone/02-identity-access | API and web. B02, S09/S16. Staff invitations, access revocation, per-site roles, administrator MFA and audit. | Two businesses cannot access each other. Verify T08, T24, T29 and remaining T30 access checks. |
| milestone/03-workspace | Web. Finish B03 and S01/S04/S16, mobile menu and workspace shell. Confirm public, terms, privacy and support destinations. | Responsive navigation, theme and language persistence. Dashboard uses real data with honest empty states. T11. |
| milestone/04-program | API and web. B06, S03/S05. Version program terms and trial start. Add six card presets, custom hex and accessible contrast. | Default older cards to charcoal. Verify stale writes, cancellation, reload and existing balances. T01, T12–T14 plus color checks. |
| milestone/05-enrollment | API and web. B07, S06/S10/S11/S13. Stable join links, QR download, recovery, enrollment and web cards. | Reopening a link preserves membership. No stamp from a public scan. T02, T09, T26, T28. |
| milestone/06-guest-page | API and web. S21–S24 and S22-review. Connect owner editor, menu or service list, Wi-Fi, reviews and QR/NFC to the same link. | Test all eight toggle combinations, disabled data removal, safe links, old QR continuity, NFC on a second device and no balance disclosure. Record separate guest evidence. |
| milestone/07-counter | API and web. B08/B22, S07/S08/S11 variants. Camera and manual lookup, stamps, corrections, single-use claims and receipts. | Five paid visits and one reward on two devices. Test concurrent claims, replay, expiry, camera denial and missing members. T03–T08, T39, T42–T46. |
| milestone/08-wallets-nearby | API and web. B05/B09/B17/B18, S12/S19/S20. Signed passes, replacement, updates, nearby preferences and fallback. | Real iPhone and Android tests, pass sharing restrictions, provider outage and opt-out. T09–T10, T31–T38, T40–T41. |
| milestone/09-billing | API and web. B10–B12, S15. Trial limits, Stripe checkout and portal, verified webhooks, invoices and downgrade. | Test clocks, duplicate events, failed payments, cancellation, refund and credit note reconciliation. T13–T19, T22. |
| milestone/10-consent-campaigns | API and web. B13/B14/B23, S13/S14 and gift variants. Privacy requests, consent, birthday eligibility, independent gift claims and sending limits. | Withdrawal cancels queued sends. Repeated jobs issue one gift. Stamps survive redemption. T20–T21, T23, T47–T54. |
| milestone/11-operations | API and web. B15, S04/S17/S18, plus staff accounts from M02 (B02, S09). Reports, privileged access, support audit, monitoring and incident procedures. | Reconcile metrics with ledger and billing. Verify second factor, tenant boundaries and recovery. T08, T17, T24, T29. |
| milestone/12-pilot | All repositories. B16. Run full release matrix, accessibility and device checks, restore drill and rollback rehearsal. | Evidence for T01–T54 plus guest and color cases. Document owners, blockers and sign-off before launch. |

Begin B04 brand, domain, privacy and fiscal review and B05 issuer approvals alongside M01. Keep open proposals in [decisions.csv](decisions.csv) pending owner approval. Do not print permanent links before domain verification. Defer B19–B21 (NextOnUs for Two, Quiet Hours and Smart Win-Back) until the pilot, per [post-MVP roadmap](10-roadmap.md).
