# Apple and Google sign in

**D10 applies to both new and returning users.** Show “Continue with Apple” and “Continue with Google” in all five languages. The first successful sign-in creates an account. Later visits reopen it. NextOnUs offers no password, email code or magic link for account access.

## Identity and recovery

P04 proposes a public preview. D14 requires a signed-in owner to save or recover a card and generate reward codes. A saved pass works for stamps without a new login. Wallet choice is independent of the sign-in provider. Marketing remains optional.

Map the validated Cognito issuer and subject to an internal user ID. Never merge accounts by email. For the pilot, return through the original provider and use its recovery process if locked out. Treat a different provider as a separate account. An Apple relay address is valid. For an invitation mismatch, hold access for owner confirmation of the intended person.

## Email address

Save the address that Google or Apple shares, and update it at each sign-in. Use it to fill in the offers form. It is not a consent, and it never identifies or merges an account.

In Cognito, map `email` to `email` and `email_verified` to `email_verified` for Google and for Apple. Unmapped addresses arrive as unverified or not at all. The mapping takes effect at the next sign-in. Existing sessions keep working.

Apple may share a relay address. Register the sending domain with Apple before writing to it, or Apple drops the emails.

## Engineering controls

Allow only the two social providers in Cognito. Disable local registration and password flows. Use authorization code flow with PKCE. Check state, nonce, token signature, issuer, audience and expiry. Restore only approved return paths. End the application session on logout.

Grant roles through membership checks. Require separate enrollment and an additional app security check for privileged access, including an independent second factor for admins. Cognito delegates federated authentication to the provider.

## Release tests

| ID | Coverage | Expected result |
| --- | --- | --- |
| T25 | D10 entry | Try both providers for sign-up and return. Each reopens its own account. Local login and password reset are unavailable. |
| T26 | D10 identity | Test Apple relay, a changed email and two providers with matching email. Keep cards tied to the original identity. |
| T27 | D10 errors | Cancel sign-in, then retry from a QR. Reject altered state or a replayed callback. No unintended card or trial appears. |
| T28 | P04 recovery | Recover with the original provider on a new device. Keep the same stamps. Wallet choice stays independent of sign-in. |
| T29 | D10 invites | Try an expired, reused or mismatched invitation. Grant no role automatically. A confirmed invite works once. |
| T30 | D10 access | Deny admin access without the extra check. Sign out and confirm that the old session cannot access private data. |

Provider setup and controls are described in [AWS federation](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html), [Cognito MFA](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html), [Apple web setup](https://developer.apple.com/help/account/capabilities/configure-sign-in-with-apple-for-the-web/) and [Google identity](https://developers.google.com/identity/openid-connect/openid-connect).
