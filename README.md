# Lab 2: Access Management Lab

**Fictional company:** Sonder Energy Services. Users are synced from the on-prem Active Directory built in [Lab 1](https://github.com/nathanngo04/ad-iam-homelab) to a Microsoft Entra ID tenant.

## Session 1: MFA basics

## Step 1: Reviewed Security Defaults
- **What I did:** Confirmed Security Defaults is enabled in the Sonder Energy Services Entra ID Free tenant.
- **Why it matters:** Security Defaults is Microsoft's free security baseline. It requires all users to register for MFA (Multi-Factor Authentication), prompts admins for MFA, and blocks legacy authentication, which can't do MFA and is a common target for password spraying. It's all or nothing, so companies with P1 licenses replace it with targeted Conditional Access policies.
- **Issues and how I fixed them:** None.

![Security defaults enabled](Screenshots/001-security-defaults.png)

## Step 2: Signed in as a synced user and registered MFA
- **What I did:** Signed in to My Account as Maria Lopez using her on-prem AD password, with DC01 powered off. Registered Microsoft Authenticator from Security info and passed a number-matching test.
- **Why it matters:** Password hash sync lets users sign in to the cloud with their AD password even when on-prem servers are down. Users self-register MFA on their own device, while IT enforces the requirement, sets allowed methods, and handles resets. Number matching blocks MFA fatigue attacks, because a push can only be approved by someone who can see the sign-in screen. Maria's profile and password are read-only in the cloud because AD is the source of authority.
- **Issues and how I fixed them:** Expected a forced MFA registration prompt at first sign-in, but none appeared. Registered manually from Security info (see Step 3).

![Maria security info](Screenshots/002-maria-security-info.png)

## Step 3: Investigated Maria's sign-in logs
- **What I did:** Reviewed Maria's sign-in logs as an admin. Her first sign-in to My Account was single-factor (password only) and briefly interrupted by the "Stay signed in?" prompt (error code 50140). Later sign-ins reused her session ("Previously satisfied"). Her sign-in to Security info required MFA, and the log showed why: the app itself requires multifactor authentication.
- **Why it matters:** Sign-in logs are the main troubleshooting tool for "why can't this user sign in?" and "why was or wasn't MFA required?" Security Defaults doesn't let admins choose when MFA is required, but sensitive actions like changing security info always need it, so a stolen password alone can't be used to add an attacker's MFA method. After MFA, a claim in the token satisfies later MFA checks in the same session.
- **Issues and how I fixed them:** New sign-ins took several minutes to appear in the logs, and refreshing too often triggered throttling. Waited instead of refreshing.

![Maria first sign-in, single-factor](Screenshots/003-maria-signin-log.png)

![Session reuse, previously satisfied](Screenshots/004-previously-satisfied.png)

![User view of number matching](Screenshots/005-mfa-number-matching.png)

![Multifactor sign-in](Screenshots/006-maria-mfa-signin.png)

![Security info app requires MFA](Screenshots/007-app-requires-mfa.png)

## Session 2: SAML SSO

## Step 4: Added a SAML app and assigned a user
- **What I did:** Added the Microsoft Entra SAML Toolkit (a Microsoft-hosted test app) from the Enterprise apps gallery and assigned Maria Lopez.
- **Why it matters:** App assignment is authorization. It controls which users can sign in to which apps (least privilege) and gives a clear list for access reviews. Group-based assignment requires a P1 license, so on Entra ID Free users are assigned individually.
- **Issues and how I fixed them:** Groups were not available for assignment (license limit). Assigned the user directly.

![SAML app assigned](Screenshots/008-saml-app-assigned.png)

## Step 5: Configured SAML in Entra (identity provider)
- **What I did:** Set the Identifier (Entity ID), Reply URL (ACS), and Sign on URL. Downloaded the signing certificate and copied the Login URL, Entra Identifier, and Logout URL for the app side. Reviewed the default claims (NameID = user.userprincipalname) and the certificate's expiration date.
- **Why it matters:** The Entity ID becomes the assertion's Audience, so a token only works for this app. Entra only sends assertions to registered Reply URLs, which stops attackers from redirecting a valid assertion to their own server. Expired signing certificates break SSO, so certificate rotation is an ongoing admin task.
- **Issues and how I fixed them:** None.

![Entra SAML configuration](Screenshots/009-saml-config-entra.png)

## Step 6: Configured the app side (service provider)
- **What I did:** Registered a Toolkit account and created a SAML configuration with Entra's Login URL, Identifier, Logout URL, and signing certificate. Updated Entra with the app-specific Sign on URL and Reply URL.
- **Why it matters:** SAML trust is two-way. The app uses Entra's public certificate to verify assertion signatures, and URLs must match exactly on both sides.
- **Issues and how I fixed them:** The first Reply URL and Sign on URL in Entra were generic. Replaced them with the app-specific values.

![SAML Toolkit configuration](Screenshots/010-saml-toolkit-config.png)

## Step 7: Tested SP-initiated SSO
- **What I did:** Started sign-in from the Toolkit (SP-initiated). Entra reused Maria's existing session, so she signed in without entering a password, and the Toolkit showed her as signed in through SAML. Captured the SAMLResponse with browser DevTools.
- **Why it matters:** Proves end-to-end SAML SSO. One sign-in to Entra gives access to multiple apps, and the app never sees the user's password.
- **Issues and how I fixed them:** None.

![SAML SSO success](Screenshots/011-saml-sso-success.png)

## Step 8: Decoded and analyzed the SAML assertion
- **What I did:** Decoded the Base64 SAMLResponse locally with PowerShell instead of an online decoder, then reviewed the Issuer, signature, NameID, Recipient, InResponseTo, validity window, Audience, claims, and AuthnInstant.
- **Why it matters:** Reading assertions is a core SSO troubleshooting skill. The signature (RSA-SHA256 with Entra's certificate) prevents tampering, the Audience and Recipient lock the assertion to one app, and the one-hour lifetime limits damage if this bearer token is stolen. AuthnInstant (10:33 PM) vs IssueInstant (11:18 PM) showed session reuse. The emailaddress claim (from AD's mail attribute) didn't match the UPN, a common SSO failure when apps match users by email.
- **Issues and how I fixed them:** VS Code had no XML formatter, so I formatted the XML with PowerShell's [xml] type.

![Assertion signature](Screenshots/012-saml-assertion-signature.png)

![Assertion claims](Screenshots/013-saml-assertion-claims.png)