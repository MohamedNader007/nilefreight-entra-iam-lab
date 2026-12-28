# NileFreight Entra ID IAM Lab

Microsoft Entra ID lab for NileFreight, the same fictional 250-person company from my
[Active Directory IAM lab](https://github.com/MohamedNader007/nilefreight-ad-iam-lab).
I'm building it task by task while studying for the SC-300 exam, using Microsoft Learn
and the official SC-300 labs.

The AD lab is the on-prem side, this repo is the cloud side, and Cloud Sync connects the two.

> Work in progress

## Tenant
- One Entra tenant: Nile Freight (Azure free account)
- Admin account: adm-mohamed (cloud-only)
- Break-glass accounts: bg-admin01 and bg-admin02 (cloud-only, Global Administrator)

## Progress

| # | Task | SC-300 area | Status |
|---|------|-------------|--------|
| 0 | [Tenant setup and break-glass accounts](docs/00-tenant-setup.md) | Setup | ✅ Done |
| 1 | [Built-in and custom roles, Administrative Units](docs/01-roles-admin-units.md) | Users and identities | ✅ Done |
| 2 | [Tenant settings and company branding](docs/02-tenant-settings-branding.md) | Users and identities | ✅ Done |
| 3 | [Users, groups, custom security attributes and licenses](docs/03-users-groups-csa-licenses.md) | Users and identities | ✅ Done |
| 4 | Device join and registration | Users and identities | ⏳ |
| 5 | Guests, external identity providers and cross-tenant access | Users and identities | ⏳ |
| 6 | Entra Connect Sync from the AD lab (PHS, PTA, seamless SSO) | Users and identities | ⏳ |
| 7 | Entra Cloud Sync and the on-prem to cloud leaver test | Users and identities | ⏳ |
| 8 | Authentication methods (Authenticator, TAP, passkeys, WHfB) | Authentication and access | ⏳ |
| 9 | SSPR, password protection and smart lockout | Authentication and access | ⏳ |
| 10 | Conditional Access baseline | Authentication and access | ⏳ |
| 11 | Advanced Conditional Access (session, CAE, auth context, protected actions) | Authentication and access | ⏳ |
| 12 | ID Protection: user, sign-in and workload identity risk | Authentication and access | ⏳ |
| 13 | Global Secure Access and Private Access to FS01 | Authentication and access | ⏳ |
| 14 | Managed identities, service principals and gMSA | Workload identities | ⏳ |
| 15 | App registrations, API permissions, app roles and consent | Workload identities | ⏳ |
| 16 | Enterprise apps: SAML SSO, app collections and App Proxy | Workload identities | ⏳ |
| 17 | Defender for Cloud Apps | Workload identities | ⏳ |
| 18 | Entitlement management and access packages | Governance | ⏳ |
| 19 | Access reviews | Governance | ⏳ |
| 20 | PIM for Entra roles, Azure resources and groups | Governance | ⏳ |
| 21 | Lifecycle Workflows and Graph PowerShell JML | Governance | ⏳ |
| 22 | Logs, KQL, workbooks and Secure Score | Governance | ⏳ |
| 23 | Final README and exam review | — | ⏳ |
