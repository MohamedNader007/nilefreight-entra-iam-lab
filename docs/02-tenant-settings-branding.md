# Task 2 – Tenant Settings and Company Branding

## Goal
Make the tenant look like NileFreight and lock down the default settings that let any normal user do too much.

## What I did
- Set the privacy contact and privacy statement URL in the tenant properties.
- Added company branding: banner logo, square logo, favicon, background image, sign-in text ("NileFreight staff only. Contact IT for help.") and a Privacy link in the footer.
- Changed the user settings:
  - Users can register applications → **No**
  - Users can register agent identity blueprints → **No**
  - Restrict non-admin users from creating tenants → **Yes**
  - Users can create security groups → **No**
  - Restrict access to Microsoft Entra admin center → **Yes**
  - LinkedIn account connections → **No**
- Group settings: Users can create Microsoft 365 groups → **No**
- Added `nilefreight.com` as a custom domain just to see the TXT record, then deleted it (I don't own this domain).

## Checks

| Check | Result |
|---|---|
| Sign-in page shows NileFreight branding after typing the username | ✅ |
| test.cairo1 opens the Entra admin center | ❌ Blocked – "You don't have access" |
| test.cairo1 creates a group from My Account | ❌ No "New group" button |
| Branding also shows in My Account | ✅ |
| adm-mohamed still has full access | ✅ |
| Custom domain shows the TXT record to add at the registrar | ✅ |

![Branding](images/t2-branding.png)
![User settings](images/t2-user-settings.png)
![Admin center blocked](images/t2-admin-center-blocked.png)
![Groups blocked](images/t2-groups-blocked.png)
![Custom domain](images/t2-custom-domain.png)

## Questions

**1. Why does company branding help security, not just the look?**
Users get used to seeing the NileFreight logo and background when they sign in. So if they land on a phishing page that shows the normal Microsoft page or a fake one, it looks different and they can notice. The sign-in text also tells them who to contact if something looks wrong. It's not a full protection because attackers can copy the branding, but it helps.

**2. Why did we turn off app registration and group creation for normal users?**
Least privilege. If any user can register apps, they can make an app that asks for permissions on company data, and nobody from IT reviews it. And if everyone can create groups, we end up with a lot of random groups that nobody owns and nobody cleans up, and some of them can give access to things. Only admins should create these.

**3. Does restricting the Entra admin center fully stop users from reading directory data?**
No. It only blocks the admin center portal. Users can still read directory data (users, groups, etc.) using PowerShell or Microsoft Graph. To really limit what they can read, you need other settings, like the user default permissions or guest access restrictions.

**4. What does the TXT record do when adding a custom domain?**
It proves that we own the domain. Microsoft gives a unique value (like `MS=ms...`), we add it in the DNS at the domain registrar, and then Microsoft checks it when we click Verify. Only the real owner can change the DNS, so nobody can add a domain they don't own to their tenant.
