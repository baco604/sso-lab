# sso-lab: SAML Single Sign-On from Authentik to WordPress

SAML 2.0 single sign-on between an identity provider (Authentik) and WordPress: one sign-in at Authentik, one click on the WordPress tile, and the user lands in WordPress with an account that didn't exist five minutes earlier.

**Where I built it:** In a personal lab environment, not in production.

## What it does

| Piece | Role |
|---|---|
| **Authentik** | Identity provider (IdP). Authenticates the user (password plus MFA from my [MFA lab](https://github.com/baco604/authentik-mfa-lab)) and sends a signed SAML assertion. |
| **WordPress + miniOrange SAML 2.0 SSO plugin (free tier)** | Service provider (SP). Trusts Authentik's signature and signs the user in. |
| **Just-in-time (JIT) provisioning** | WordPress creates the user's account on their first SAML sign-in. |
| **User binding** | Only the users I bind to the application see the WordPress tile in Authentik. |

## How I built it

The order matters: **plugin, provider, application, metadata.**

1. **Installed the plugin** and read the two SP values off its Service Provider Metadata tab: the **ACS URL** (where Authentik posts the assertion) and the **SP Entity ID** (the Audience). I read them off the plugin rather than a guide, because both change between plugin versions.
2. **Created a SAML provider in Authentik** with that ACS URL and Audience, the explicit-consent authorization flow, and **NameID mapped to Email**. Left blank, NameID makes WordPress reject the login with `[WPSAMLERR011]`.

![The WordPress SAML provider in Authentik, assigned to the WordPress application, with its Audience and ACS URL](screenshots/01-authentik-saml-provider.png)
*The provider: assigned to the WordPress application, with the Audience (SP Entity ID) and ACS URL from the plugin. Server addresses are blurred.*

3. **Created the application** (slug `wordpress`) and linked it to the provider, with **Launch URL left blank**. A Launch URL turns the tile into a plain link, so the user lands on WordPress logged out and nothing logs an error.

![The Authentik applications list, with WordPress linked to the WordPress SAML provider](screenshots/03-authentik-application.png)
*The application, linked to its SAML provider. Authentik builds the IdP metadata from this application's slug, which is why it has to exist before the metadata step.*

4. **Downloaded Authentik's IdP metadata** and uploaded it to the plugin as a Custom IDP, so the SSO URL, Entity ID and signing certificate came across in one file instead of being copied by hand.

![The plugin's IDP Configuration, filled in from Authentik's metadata](screenshots/02-plugin-idp-configuration.png)
*The plugin's view of Authentik after the metadata upload: Entity ID, SAML Login URL and the X.509 certificate.*

5. **Bound my test user to the application.** Once one binding exists, only the users it covers see the tile.

![The WordPress application's Policy / Group / User Bindings, with the test user bound](screenshots/04-authentik-user-binding.png)
*Access is limited to the bound test user.*

## Testing

In a private window, I signed in to the Authentik user portal as the test user (with MFA), clicked the **WordPress** tile and clicked **Continue** on the consent screen. I landed on the WordPress site already signed in. Authentik logged an **Authorize application** event, and WordPress had created the account on the spot:

![WordPress Users, showing the test user created automatically as a Subscriber](screenshots/05-wordpress-jit-user.png)
*The JIT-created account: username and email are both the test user's email, with the Subscriber role. The admin's email is blurred.*

## The bug I caused on purpose: a wrong ACS URL

To learn what a broken integration looks like, I changed the provider's ACS URL to end in `/broken/` and signed in two ways.

**Starting from the Authentik tile**, WordPress showed the error, and Authentik logged a normal sign-in with no failure at all:

![WordPress showing WPSAMLERR024](screenshots/06-break-test-a-wordpress-error.png)
*Authentik sent the assertion to the wrong address and recorded a success. Only WordPress noticed.*

**Starting from WordPress** (*Login with Authentik*), Authentik caught the mismatch itself and logged a **Configuration error**:

![Authentik's Bad Request page naming both ACS URLs](screenshots/07-break-test-b-authentik-bad-request.png)
*This time WordPress told Authentik where it expected the response, so Authentik refused before sending anything.*

**What I took from it:** when the IdP logs a sign-in as normal but the app shows an error, the problem is in what the IdP was told to send or where it was told to send it. I restored the original ACS URL and confirmed the tile sign-in worked again. The full write-up is in the [RUNBOOK](RUNBOOK.md).

## What I'd change for a real company

- **Bind groups, not individual users**, so access follows group membership.
- **Use an identifier that never changes as the NameID.** Email works here because the free plugin builds the username from it, but if a user's email changes, the app can treat them as a new person.
- **Plan for single logout.** The free plugin doesn't support SAML SLO, so signing out of Authentik leaves the WordPress session open.
- **Rotate the signing certificate on a schedule**, and update every app's metadata when it changes.
- **Run on HTTPS.** SAML assertions pass through the browser, and without HTTPS they're readable in transit.

## Work samples

After the build, I worked the lab's help desk ticket queue: a request for the SAML private key, an email change that created a duplicate WordPress account, and a tile that stopped signing people in because of a change I made. My replies, the lab's automated checks, and what I'd do differently are in [Module 4 work samples](work-samples/module-4-work-samples.md).

## How this maps to enterprise IAM platforms

I built this in Authentik. Other platforms use different names for the same ideas. This is a concepts map, not a claim of hands-on experience with each one.

| What I built | Microsoft Entra ID | Okta |
|---|---|---|
| Authentik as IdP, WordPress as SP | Enterprise application with SAML single sign-on | A SAML 2.0 app integration |
| ACS URL and Audience (SP Entity ID) | Reply URL and Identifier (Entity ID) | Single sign-on URL and Audience URI |
| IdP metadata uploaded to the plugin | Federation Metadata XML | The app's Identity Provider metadata |
| NameID mapped to Email | Unique User Identifier (Name ID) sourced from user.mail | Name ID format and Application username (email) |
| Binding the test user to the app | Assignment required, then the user or group assigned | Assign the app to people or groups |
| WordPress creating the account on first sign-in | SAML JIT, done by the app (the alternative is SCIM provisioning) | Same idea, done by the app (the alternative is SCIM) |
