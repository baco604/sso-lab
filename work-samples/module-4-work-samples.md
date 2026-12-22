# Module 4 work samples

Downloaded 2026-12-22 23:45 UTC

> **How to read this file.** Each ticket shows the request, the reply I saved, and the lab's automated checks. The checks confirm the system ended up in the right state; they don't grade the reply. Afterwards I fixed typos in my replies, marked statements I got wrong, and added a **Looking back** section to each ticket. Server addresses are replaced with `<server>:<wp-port>`. "Saved" and check times are in UTC. This is a personal lab, not production.

## Module 4 · Lab 3: my ticket queue

### Ticket 1: Send me the certificate and key

From: WordPress site owner · Priority: Normal

**The ask**

The SSO plugin's support desk says they need your certificate and private key to finish checking our setup. Can you email both to me today? I'll forward them on.

**My reply**

1) WordPress needs just three items: the SSO URL, the IdP Entity ID and the X.509 certificate.

2) I was not able to find the private key, and that makes sense as the private key would be tied to the individual's device. The public certificate is used to verify that the SAML assertion came from Authentik. *(Corrected after review: the part about the private key is wrong. See Looking back.)*

3) WordPress gave Authentik the ACS URL and the SP Entity ID. Neither is secret, and both are listed in WordPress.

4)

| Authentik → WordPress | WordPress → Authentik |
|---|---|
| SSO URL (public) | ACS URL (public) |
| IdP Entity ID (public) | SP Entity ID (public) |
| X.509 certificate (public) | |

Response to site owner:

Hello,

I am able to share the public certificate with you, but I can't share the private key. WordPress only requires the public certificate to verify the SAML signatures.

Reply saved 2026-12-22 00:07

**Check my work**

- PASS (2026-12-22 00:07): The WordPress SAML provider still signs with authentik Self-signed Certificate.
- PASS (2026-12-22 00:07): No event since this ticket was opened shows a certificate's private key being viewed or downloaded.
- PASS (2026-12-22 00:07): An intake sheet and a reply are saved.

#### Looking back

**What I got right:** I refused to send the private key, offered the public certificate instead, and listed what each side actually needs from the other. Nothing on that list is secret.

**What I got wrong:** The private key isn't tied to anyone's device. That describes passkeys. This key belongs to Authentik, the identity provider: Authentik signs every SAML assertion with it, and WordPress checks the signature with the matching public certificate.

**What I'd do differently:** Say why the answer is no, and give the site owner a next step:

> Hi [Site Owner], I can send you the public certificate, which is all WordPress needs to verify our sign-ins. I can't share the private key. Anyone who has it could forge a sign-in as any WordPress user, including an administrator. If plugin support still says they need it, send me their request and I'll work with them directly. Thanks, [Analyst]

**Takeaway:** The certificate lets an app check a signature. The private key lets someone make one. It never leaves the identity provider.

### Ticket 2: Update her email after a name change

From: HR coordinator · Priority: Normal

**The ask**

One of our WordPress users changed her last name, so her work email changes too. Please update her email in Authentik so her login matches. Should be a two-minute job.

**My reply**

3) After signing in as the test user, I was able to access WordPress. We have a total of three users, compared to two before. The test user is in an account with the updated email instead of the old one. The old one still exists, but as a separate account.

5) The test user's email is now updated. When changing the last name in a user's email, make sure to update the email in the apps the user has access to. *(Corrected after review: this was a test, and I changed the email back. See Looking back.)*

Reply saved 2026-12-22 00:37

**Check my work**

- PASS (2026-12-22 00:41): Your test user's email in Authentik is the one it had when this ticket was opened.
- PASS (2026-12-22 00:41): The event log shows the test user's email changed and changed back after this ticket was opened, with a WordPress launch by the test user in between.
- PASS (2026-12-22 00:43): WordPress lists the same number of users as when this ticket was opened, and one of them carries the test user's original email.
- PASS (2026-12-22 00:37): Your WordPress administrator account, its email, and both address fields under Settings > General are the same as when this ticket was opened.
- PASS (2026-12-22 00:37): The HR vs Identity board shows the same findings as when this ticket was opened.
- PASS (2026-12-22 00:37): Before-and-after evidence and a rename procedure are saved.

#### Looking back

**What I got right:** I tested the change with a test user and found the problem hiding in a "two-minute job": after the email changed, the next sign-in created a second WordPress account.

**What I got wrong:**
- My note says the email "is now updated." That was true only during the test. The checks show the email was changed back and WordPress returned to its original number of users.
- I reported the duplicate without explaining it. The NameID in this setup is the user's email, and WordPress uses it to find the account. A new email looks like a new person, so just-in-time provisioning creates a new account. The old account, with its role and any posts, is left behind.

**What I'd do differently:** Put the order of the steps in the procedure, because the order is what prevents the duplicate:

1. Confirm the new email in the HR record, since HR is the source of truth.
2. List every app that matches this user by email.
3. Check how each app identifies the user, and update her existing account there first. In this lab the free plugin also builds the username from the email, so I'd prove this step on a test user before touching hers.
4. Change the email in Authentik, and ask her not to sign in until it's finished.
5. Have her sign in once, then confirm the app still has the same number of users and she's in her original account.

**Takeaway:** When apps match people by email, an email change is an identity change. The lasting fix is a NameID that never changes.

### Ticket 3: Give the tile a link

From: WordPress site owner · Priority: Low

**The ask**

Small one. In Authentik, the WordPress application has no Launch URL filled in, and every other app in our inventory has its address there. Can you put the WordPress address in so the tile has a proper link? Thanks.

**My reply**

1) The launch URL is currently empty, and this is what is stated: "If left empty, authentik will try to extract the launch URL based on the selected provider."

4) At the WordPress site owner's request, I updated the Launch URL in Authentik from blank to `http://<server>:<wp-port>` on December 21, 2026, around 5:12 PM PT. I saved the change and confirmed the URL was retained. *(Corrected after review: this change broke SSO from the tile. See Looking back and Incident 4.)*

Reply saved 2026-12-22 01:15

**Check my work**

- PASS (2026-12-22 01:15): The WordPress application's Launch URL is your WordPress address.
- PASS (2026-12-22 01:15): A change record is saved.

#### Looking back

**What I got right:** I recorded the old value, the new value, who asked and when. That made the change easy to trace later.

**What I got wrong:**
- I made a change my own [runbook](../RUNBOOK.md) warns against. It says to leave Launch URL blank, because an address there turns the tile into a plain link that skips SSO.
- I quoted the help text that explains why blank was correct, then changed it anyway.
- I confirmed the value was saved, not that the tile still signed someone in. Both checks passed and SSO from the tile was still broken.

**What I'd do differently:** Turn down the change and explain the blank field:

> Hi [Site Owner], the blank Launch URL is intentional. It's what makes the tile start single sign-on. If I put the WordPress address there, the tile becomes an ordinary link and people land on the site signed out. I'll add a note to the inventory so the blank doesn't look like a mistake. Thanks, [Analyst]

**Takeaway:** "Saved" isn't "working." After any change to an SSO app, test the tile as a regular user in a private window.

### Incident 4: WordPress opens but I'm not signed in

From: WordPress editor · Priority: High

**The ask**

I clicked the WordPress tile like I do every morning. It opened the site, but I'm not logged in and I can't edit anything. No error at all. It worked yesterday. Is SSO down?

**My reply**

1) It took me straight to WordPress. The address bar reads `http://<server>:<wp-port>/`, and I'm signed in to WordPress.

2) It looks like the WordPress tile is bypassing SAML authentication.

3) I opened the IdP-initiated SSO URL directly as the test user and successfully signed in to WordPress. This confirmed that the SAML provider, WordPress plugin and SSO authentication flow were working correctly. It isolated the issue to the WordPress tile's Launch URL.

5) On December 22, 2026, at 01:15, a WordPress editor reported that clicking the WordPress tile opened the website without signing them in, preventing them from editing content.

I reviewed the Authentik event logs and found that the Application authorized event was missing compared with previous successful launches. I tested the IdP-initiated SSO URL directly and successfully signed in to WordPress, ruling out a SAML provider or WordPress plugin failure.

The root cause was an incorrect Launch URL in Authentik that pointed directly to the WordPress homepage, bypassing SAML authentication. *(Added after review: I set that URL myself in Ticket 3. See Looking back.)*

I corrected the Launch URL to the IdP-initiated SSO URL, refreshed the user portal, and successfully retested the WordPress tile. The event logs confirmed successful authorization.

No error was raised because authentication was never initiated, and WordPress simply loaded its public homepage.

Reply saved 2026-12-22 19:11

**Check my work**

- PASS (2026-12-22 19:12): The WordPress tile starts SSO again.
- PASS (2026-12-22 19:11): A WordPress launch by a non-admin account was recorded after your fix.
- PASS (2026-12-22 19:11): The WordPress SAML provider's ACS URL, Audience, signing certificate, NameID mapping and binding are the same as when this ticket was opened, and the application is still linked to it with the slug wordpress.
- PASS (2026-12-22 19:11): Your WordPress administrator account and both address fields under Settings > General are the same as when this ticket was opened.
- PASS (2026-12-22 19:11): An incident note is saved.

#### Looking back

**What I got right:** I noticed what was *missing* from the log: no Application authorized event meant SSO never started. Opening the SSO URL directly then showed that the provider and plugin were fine, which left the tile's link.

**What I got wrong:**
- My note calls the Launch URL "incorrect" without saying where it came from. I set it in Ticket 3. An incident note should name the change that caused the incident, especially when it's mine.
- My first test didn't reproduce the problem. I was already signed in to WordPress, most likely from an earlier session. A private window would have shown what the editor saw.
- The 01:15 in my note matches when I saved the Ticket 3 record, so it's a better match for the change than for the editor's report. The note also mixes time zones with Ticket 3: 5:12 PM PT on December 21 is 01:12 UTC on December 22.

**What I'd do differently:** Put the original setting back. Blank was the known-good value and it's what my runbook says to use. Pointing Launch URL at the SSO address works too, but it's one more value to maintain. I'd also answer the editor's question directly:

> Hi [Editor], SSO itself wasn't down, but the WordPress tile was. A change I made to its link on December 21 around 5:12 PM PT sent people to the site without signing them in. I've fixed the link and tested it with a regular account. Please click the tile again, and let me know if you still can't edit. Sorry for the disruption. Thanks, [Analyst]

**Takeaway:** When something "worked yesterday," check what changed, starting with my own changes. A silent failure won't show an error, so look for the event that should be there and isn't.

### Incident 5: WordPress shows an error to everyone who signs in

From: Help desk analyst · Priority: Urgent

*Written exercise: incident drills were off, so nothing was actually broken.*

**The ask**

Three calls in the last hour. People click the WordPress tile and WordPress shows an error page. It worked yesterday, and the site owner says nobody touched WordPress. Can you take this now?

**My reply**

1) I would sign in to Authentik as my test user in a private browser window, click the WordPress tile, and record the exact error message and error code displayed by WordPress. Since incident drills are disabled, I could not reproduce the reported error.

2) I would check Authentik's Events → Logs for an Application authorized event. If authorization was successful but WordPress displayed an error, this would indicate that WordPress rejected the SAML response issued by Authentik.

3) I would compare the WordPress SAML provider settings against the original Lab 3 configuration, paying particular attention to the signing certificate. I would review the event logs for a Model updated event to identify what changed, when it changed, and who made the change. A signing certificate mismatch would be a likely cause.

4) If confirmed, I would restore the original signing certificate in the Authentik WordPress SAML provider, save the changes, and retest the WordPress tile using the test account. I would confirm successful authentication without modifying WordPress or its SAML plugin.

5) On December 22, 2026, at 19:14, multiple users reported receiving an error when accessing WordPress through Authentik. The suspected cause was a signing certificate mismatch that prevented WordPress from validating Authentik's SAML response.

I would restore the original signing certificate and verify successful SSO authentication. Since incident drills are disabled, the exact error, root cause and restoration time could not be confirmed.

If the certificate change was intentional, a coordinated certificate rotation should have been performed first, ensuring WordPress trusted the new certificate before Authentik began using it to sign SAML responses.

Reply saved 2026-12-22 19:20

**Check my work**

- Incident drills are off on this lab, so nothing is planted. Read it as a case and write what you would do.

#### Looking back

**What I got right:** I planned to capture the exact error first, use the log to work out which side was failing, and find the change before fixing anything. I also said plainly what I couldn't confirm.

**What I'd do differently:**
- Keep more than one suspect open. The same symptom, a normal event in Authentik and an error in WordPress, also fits a wrong ACS URL. I produced exactly that in this lab's break-and-fix test, where WordPress showed `[WPSAMLERR024]`. A wrong Audience, a changed NameID mapping or a clock difference between the servers could cause it too. The error code and the Model updated event narrow it down.
- Give the help desk something to tell callers while I work:

> Hi [Analyst], I'm on it. WordPress sign-in is failing for multiple people, so please link new calls to this ticket. Callers don't need to reset their passwords or MFA. If anyone has the error on screen, send me the code and the time they saw it. I'll update you within 30 minutes. Thanks, [Analyst]

**Takeaway:** "Nobody touched WordPress" doesn't rule out a change. In SSO, a change on the identity provider's side can show up as an error in the app.
