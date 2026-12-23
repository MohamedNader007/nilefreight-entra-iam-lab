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
| 1 | Users, admin roles and Admin Units | Users and identities | ⏳ |
| 2 | Licensing and dynamic groups | Users and identities | ⏳ |
| 3 | Guests and external collaboration | Users and identities | ⏳ |
| 4 | Cloud Sync from the AD lab | Users and identities | ⏳ |
| 5 | MFA and authentication methods | Authentication and access | ⏳ |
| 6 | SSPR, smart lockout and password protection | Authentication and access | ⏳ |
| 7 | Conditional Access baseline | Authentication and access | ⏳ |
| 8 | Risk-based policies | Authentication and access | ⏳ |
| 9 | Global Secure Access | Authentication and access | ⏳ |
| 10 | App registration and consent | Workload identities | ⏳ |
| 11 | SAML SSO for an app | Workload identities | ⏳ |
| 12 | Managed identities and Key Vault | Workload identities | ⏳ |
| 13 | Defender for Cloud Apps | Workload identities | ⏳ |
| 14 | Access packages and terms of use | Governance | ⏳ |
| 15 | Access reviews | Governance | ⏳ |
| 16 | PIM for Entra roles and Azure resources | Governance | ⏳ |
| 17 | Lifecycle Workflows and Graph PowerShell JML | Governance | ⏳ |
| 18 | Logs, KQL and Secure Score | Governance | ⏳ |
| 19 | Final README and exam review | — | ⏳ |

## Layout

Folders get added as the tasks need them.

| Folder | What's in it | Added in |
|--------|--------------|----------|
| `docs/` | One write-up per task | Every task |
| `docs/images/` | Screenshots for the docs | Every task |
| `policies/` | Conditional Access policies exported as JSON | Task 7 |
| `runbooks/` | Break-glass and lockout recovery steps | Task 7 |
| `scripts/` | Graph PowerShell: JML from `hr_feed.csv` and reports | Tasks 4, 17, 18 |
| `reports/` | Access review and sign-in report results | Tasks 15, 18 |
