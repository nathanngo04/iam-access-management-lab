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