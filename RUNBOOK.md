# RUNBOOK: SAML single sign-on to WordPress

Built in a personal lab on Authentik 2026.8.5 and WordPress with the miniOrange SAML 2.0 SSO plugin (free tier). Not production.

## What it does

It sets up SAML 2.0 single sign-on with Authentik as the identity provider and WordPress as the service provider, so a user signs in once at Authentik, clicks the WordPress tile, and lands in WordPress signed in. WordPress creates their account on that first sign-in (just-in-time provisioning).

## When to run it

**In this lab:** once.

**At a real company,** I'd open this again when:
- **A new SAML app is onboarded.** The same steps apply, with that app's own ACS URL and Entity ID.
- **The signing certificate is rotated.** The app has to receive the new IdP metadata, or every sign-in fails signature checks.
- **The plugin or the app is updated.** The ACS URL and SP Entity ID can change between versions, so they need re-reading and re-checking.
- **The app moves to a new address** (a new domain, port or HTTPS). The ACS URL and Audience change with it.

## Before you run it

1. **Read the SP values off the plugin, not out of a guide.** In WordPress, go to **miniOrange SAML 2.0 SSO > Plugin Configuration > Service Provider Metadata** and write down the **ACS URL** and the **SP Entity ID** exactly as shown. Both paths change between plugin versions, and a guide can be out of date. In my lab they were:
   - ACS URL: the site root with a trailing slash, `http://<server>:<wp-port>/`
   - SP Entity ID / Audience: `http://<server>:<wp-port>/wp-content/plugins/miniorange-saml-20-single-sign-on/`
2. **Type URLs by hand.** Copying from a PDF can slip in a line break that becomes an invisible space, and Authentik rejects the URL with a generic error.
3. **Pick a test user whose email no WordPress account uses.** The plugin matches accounts on email. If the test user shares the admin's email, SSO signs you in as the admin and creates nothing.

## Run order

**Plugin, provider, application, metadata.**

1. **Install the plugin** (WordPress). It tells you the ACS URL and SP Entity ID that Authentik needs.
2. **Create the SAML provider** (Authentik): ACS URL, Audience = SP Entity ID, the explicit-consent authorization flow, and **NameID Property Mapping = authentik default SAML Mapping: Email**.
3. **Create the application** (Authentik): slug `wordpress`, linked to the provider, **Launch URL left blank**.
4. **Download the IdP metadata** from the provider and upload it to the plugin as a Custom IDP.
5. **Bind the test user** (or a group) to the application, then test.

**Why the application comes before the metadata:** Authentik builds the SSO URL and its Entity ID from the application's slug, not from the provider. Until an application links to the provider, the provider has no Metadata tab and nothing to download.

**Why Launch URL stays blank:** if it holds the WordPress address, the tile becomes a plain link to WordPress. The user lands on the site logged out, no SSO happens, and nothing logs an error. Blank makes the tile start SSO.

## How you know it worked

- **The test user**, in a private window: signs in to the Authentik user portal (with MFA from Lab 2), clicks the **WordPress** tile, sees *Redirecting to WordPress* and clicks **Continue** on the consent screen. They land on the WordPress site already signed in, with their name in the toolbar.
- **In WordPress > Users:** a new account appears whose username and email are both the test user's email address, with the **Subscriber** role. It didn't exist before the first sign-in. In my lab, that account was `bac.tester@example.com`.
- **In Authentik > Events > Logs:** an **Authorize application** event for the test user and WordPress.

## If it goes wrong

**[WPSAMLERR011] after clicking the tile:** "username length limit exceeded." The provider's **NameID Property Mapping** is blank, so Authentik sends a long random ID that WordPress can't use as a username. Edit the provider and set it to **authentik default SAML Mapping: Email**. Also check the test user's email is under 60 characters. Before testing, the provider's **Preview** tab shows what will be sent: NameID should be the user's email.

**The tile opens WordPress but the user isn't signed in:** the application's **Launch URL** has the WordPress address in it. Clear it.

**"An error occurred while creating the provider":** read the line under the message, or open the browser dev tools Network tab, find the failed `POST /api/v3/providers/saml/` (status 400) and read its Response. It names the field, for example `{"acs_url": ["Enter a valid URL."]}` (a pasted space) or a duplicate provider name.

**Signature or certificate error at sign-in:** download the metadata again and re-upload it to the plugin, and check the provider's signing certificate is still **authentik Self-signed Certificate**.

**The tile is missing for a user:** a binding exists but doesn't cover them. Bind the user, or a group they're in, under **Policy / Group / User Bindings**.

**Wrong ACS URL (break-and-fix test, Step 9).** I broke one setting on purpose: I changed the provider's ACS URL from `http://<server>:<wp-port>/` to `http://<server>:<wp-port>/broken/`, then signed in as the test user two ways.

| | Started from the Authentik tile | Started from WordPress (*Login with Authentik*) |
|---|---|---|
| **What the user saw** | A **WordPress** page at `/broken/`: `[WPSAMLERR024] We could not process this request. Please contact your administrator with the mentioned error code.` | An **Authentik** page: *Bad Request. ACS URL of http://<server>:<wp-port>/ doesn't match Provider ACS URL of http://<server>:<wp-port>/broken/.* |
| **What the Authentik log showed** | A normal **Login** and **Authorize application: WordPress**. No failure at all. | A **Configuration error** with the same mismatch message, right after the login. |
| **Which side complained** | WordPress | Authentik |

**Why the two differ:** starting from the tile, Authentik follows its own setting, sends the assertion to the wrong address and logs a success. Only WordPress notices. Starting from WordPress, the request tells Authentik where WordPress expects the response, so Authentik catches the mismatch before sending anything.

**The lesson:** if the identity provider logs a sign-in as normal but the app shows an error, the problem is in what the IdP was told to send or where it was told to send it. Compare the provider's ACS URL with the value the plugin shows on its Service Provider Metadata tab. The only trace on the Authentik side was a **Model updated** event on WordPress SAML, which shows when the provider changed and who changed it.

**The fix:** **Applications > Providers > WordPress SAML > Edit**, put the original ACS URL back (the site root with its trailing slash) and **Save Changes**. A fresh sign-in as the test user from the tile landed in WordPress signed in again.

## Known limits

- **No single logout.** The free plugin doesn't support SAML SLO, so signing out of Authentik leaves the WordPress session open.
- **Email as NameID** works here because the free plugin builds the username from it. In production I'd use an identifier that never changes, because if a user's email changes, the app can treat them as a new person.
- **The lab runs on HTTP.** SAML assertions pass through the browser and are readable in transit without HTTPS. Production needs HTTPS.
