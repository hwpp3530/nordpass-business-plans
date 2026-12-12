# NordPass Business plans explained: which tier fits your team, how seats are actually sold, and what only Enterprise unlocks (full comparison table)

Most teams shopping for NordPass Business should buy **Business**. It starts at five seats, adds folder and group sharing, password health monitoring, a breach scanner covering one domain, and a Vanta integration, and it is the tier NordPass labels "Most popular" on its plans page.

Two exceptions matter. If you have ten people or fewer and sign in through Google Workspace, **Teams** covers the basics. The moment you need Entra ID or Okta single sign-on, automatic user provisioning, or breach scanning across more than one domain, you are pushed to **Enterprise**, because none of that exists on Business.

One thing to settle before comparing anything: NordPass loads per-seat prices with JavaScript, so no fixed figure can be quoted here. What the page does show is the billing basis (per user, per month, charged in USD, VAT excluded) and a discount label on each tier: Teams Save 28%, Business Save 40%, Enterprise Save 33%. Your real total depends on seat count and appears at checkout. Anyone quoting you a flat number without asking your headcount is guessing.

> **Quick pick.** Business for teams of five or more that share logins by folder and want breach monitoring. Teams for a small Google Workspace shop that fits inside a 10-seat pack. Enterprise if Entra ID/Okta SSO, automated provisioning or multi-domain scanning is on your requirements list.
> 👉 [Check current NordPass Business pricing and seat counts](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## All three business plans side by side

| Plan | Best for | Seat rule | What it adds | Pricing basis | Get it |
| --- | --- | --- | --- | --- | --- |
| **Teams** | Small teams already on Google Workspace | **10-user pack only**; you cannot buy 3 or 6 seats | Password generation, secure item sharing, offline access, user activity monitoring, company-wide security settings, MFA, Google Workspace SSO | Per user/month, USD, VAT excluded. Page shows Save 28%; amount loads at checkout | [See the Teams plan](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Business** | Teams of 5+ that share credentials by group or folder and need breach and password-health monitoring | **5 users minimum**, then add seats | Everything in Teams plus group-based sharing, folder-level sharing, password strength monitoring, data breach monitoring (1 domain), Vanta compliance integration | Per user/month, USD, VAT excluded. Page shows Save 40%; amount loads at checkout | [See the Business plan](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| **Enterprise** | Companies with an identity provider, a SOC, or more than one domain to monitor | **5 users minimum** | Everything in Business plus centralized control and tracking of shared credentials, Entra ID and Okta SSO, automatic user access management via those providers, Microsoft Sentinel and Splunk integrations | Per user/month, USD, VAT excluded. Page shows Save 33%; amount loads at checkout | [See the Enterprise plan](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |

All three sit on the same xChaCha20-encrypted vault with autosave and autofill, password import, a generator, email masking, the built-in NordPass Authenticator, password history, offline mode, cross-platform apps, biometrics, MFA, locked-account recovery, an organization management panel, company-wide settings, password policy and activity log. You are not buying stronger encryption at the top tier. You are buying administration, identity integration and reporting.

## The four lines that actually separate the tiers

Most plan breakdowns list features. The four items below are the ones that decide which plan you end up on, and two of them are missing from the plan cards entirely.

**1. Seat rules are not flexible.** Teams is sold as a 10-user pack, full stop. A three-person company buys ten seats or picks a different tier. Business and Enterprise start at five, so a three-person company buys five seats. At small headcounts the two plans converge on cost in a way that surprises people: three people cost you ten seats on Teams and five on Business, and which one comes out cheaper depends on the per-seat rate that loads at checkout.

**2. Single sign-on is split in two.** Google Workspace SSO is included from Teams upward. Entra ID (formerly Azure AD) and Okta SSO appear only on Enterprise, and so does automatic user and group provisioning through those two providers. If your staff sign in with Microsoft 365 and you want that to be the login for their password vault, Business will not do it. Budget for Enterprise from the start rather than planning an upgrade later.

**3. The breach scanner has a domain ceiling.** This is the detail the plan cards omit. The full feature table lists the Data Breach Scanner as **1 domain on Business** and **up to 10 domains on Enterprise**. A company with a single brand domain is fine on Business. A group running several domains, regional sites or acquired brands hits the cap fast, and no amount of extra seats fixes it.

**4. Compliance plumbing scales with the tier.** Business connects to Vanta, which is the practical route for pulling password-management evidence into SOC 2 and ISO 27001 audit prep. Enterprise adds Microsoft Sentinel and Splunk integrations, the Activity Log API, the Sharing Hub, a CLI and a network allowlist, plus 24/7 live support, customized onboarding and training, and a dedicated customer success manager. If your security team wants vault events flowing into a SIEM rather than exported by hand, that requirement alone lands you on Enterprise.

| Requirement | Teams | Business | Enterprise |
| --- | --- | --- | --- |
| Google Workspace SSO | Yes | Yes | Yes |
| Entra ID / Okta SSO | — | — | Yes |
| User and group provisioning (Entra ID / Okta) | — | — | Yes |
| Folder-level credential sharing | — | Yes | Yes |
| Data Breach Scanner | — | 1 domain | Up to 10 domains |
| Vanta integration | — | Yes | Yes |
| Splunk / Microsoft Sentinel, Activity Log API | — | — | Yes |

## What Business actually gives you

Business is the tier where the product stops being a shared vault and starts being a managed one.

**Shared Folders** let you hand a whole set of logins, notes and payment details to a group such as marketing or finance in one move. When someone rotates a password, everyone with access gets the update automatically, which removes the classic failure mode of a spreadsheet where three people hold three different versions of the same credential.

**Security Dashboard and Password Health** grade your company's passwords against the policy you set, flag weak, reused and exposed credentials, and surface real-time alerts. The **Data Breach Scanner** watches your company email addresses and your one included domain and notifies you when they turn up in a known breach.

The **built-in Authenticator** keeps TOTP codes next to the login they belong to, and those codes can be shared along with a login, which matters for any shared account that has 2FA switched on.

Onboarding and offboarding run through groups. Add a new hire to the right group and they have the accounts they need on day one; when someone leaves, their access to company passwords is revoked in a few clicks rather than through a round of password changes.

The **Activity Log** records changes across the company vault, and the Vanta connection turns that record into audit evidence. That combination is the strongest argument for Business over Teams in a company that expects to be asked "show me" by an auditor, a client or an insurer.

👉 [Open the plans page to price Business for your seat count](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## Security credentials, and what they are worth

NordPass lists ISO 27001 certification, SOC 2 Type 2 certification, a Cure53 review and HIPAA on its business plans page, and the product is marked FIDO2-compliant. The vault uses xChaCha20 encryption. The company also states 11M+ users worldwide and 11,500+ companies on its business page.

Those are the vendor's own claims, and that is how you should read them. Certification badges are a starting point for a procurement conversation, not the end of one: if your security review requires the current SOC 2 report or the scope of the ISO certification, ask NordPass for the documents directly. What the badges do tell you is that the compliance work exists and can be produced, which is more than you can say for a spreadsheet.

On the administrative side, NordPass's own business page shows customer quotes about central account management making it easier to monitor whether staff follow the password policy, and about autofill and autosave removing the need for employees to invent and retype passwords. The company also cites G2 comparison data across ease of use, ease of admin, multi-device sync, ease of setup and quality of support. Useful context, not an independent audit.

## Questions buyers actually ask

**Can we buy Teams for five people?**
No. Teams is sold as a 10-user pack only. Five people means paying for ten seats on Teams, or moving to Business, which starts at five.

**We use Microsoft 365 and Entra ID. Can we stay on Business?**
Not if you want Entra ID as your sign-in method. Business includes SSO with Google Workspace only. Entra ID and Okta SSO, plus automatic user and group provisioning through them, are Enterprise features. Business is a good fit for Google Workspace shops and for companies with no identity provider at all.

**How many domains does the Business breach scanner cover?**
One. Enterprise raises that to ten. The plan cards do not mention this, so multi-domain companies regularly buy Business expecting coverage they do not get.

**We need audit evidence. Is Business enough?**
For most teams, yes: the Activity Log plus the Vanta integration cover the password-management slice of SOC 2 and ISO 27001 preparation. If your security team wants events pushed into Splunk or Microsoft Sentinel, or pulled programmatically through the Activity Log API, that is Enterprise.

**Why can't I see a price anywhere?**
Because the plans page loads per-seat pricing dynamically, and the amount changes with seat count and term. The fixed facts are the currency (USD), the VAT exclusion, and the discount labels currently displayed on each tier. Confirm the total on the checkout screen before you commit.

👉 [Compare Teams, Business and Enterprise with current discount labels](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## Which plan to buy, by situation

Ten people or fewer, Google Workspace, mostly single logins shared one at a time: **Teams**. Accept that you are buying a 10-seat pack and that folder sharing, password health and breach scanning are not in it.

Five people or more, no identity provider or Google Workspace only, and you want credentials organized by team with breach and password-health monitoring on top: **Business**. This is the right answer for most companies reading this page, and it is where the Vanta integration and the audit trail live.

Any headcount, Microsoft Entra ID or Okta in use, multiple domains to scan, or a security team that wants vault activity in a SIEM: **Enterprise**. The SSO and provisioning gap is the one that cannot be worked around, and the 10-domain scanner is the second.

Two things to check before you pay. Price your actual headcount rather than the number of people who "really" need it, because the minimums (10 on Teams, 5 on Business and Enterprise) set the floor, and confirm whether VAT applies to your billing country. Then confirm which SSO provider your company actually uses and which tier carries it, since that single line decides between Business and Enterprise more often than any feature list.

👉 [Price NordPass Business for your team size](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)
