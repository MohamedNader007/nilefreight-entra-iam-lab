# Task 3 – Users, Groups, Custom Security Attributes and Licenses

## Goal
NileFreight is starting a new cloud-only **Digital** team. Create them in bulk, put them in groups automatically, license them through a group, and tag them with a sensitive cost center that only the right admins can see.

The team is cloud-only on purpose: the AD users will be synced in Task 6, so creating Sales or Finance users here would make duplicates later.

## What I did
- **Bulk create:** 8 Digital users from a CSV (department, job title, city, usage location `EG`). I left Hana with no usage location on purpose. The CSV in [`data/t3-digital-users.csv`](../data/t3-digital-users.csv) has the password column removed.
- **Groups:**
  - `GG-Digital-Leads`: assigned security group (Omar and Salma), owner adm-mohamed
  - `DYN-Digital-All`: dynamic security group, rule `user.department -eq "Digital"`, owner adm-mohamed
  - `Digital Team`: dynamic Microsoft 365 group, same rule, owner Omar
- **Naming policy:** prefix `NF-` for Microsoft 365 groups. Tested with test.cairo1 (turned user group creation on just for the test, then back off).
- **Expiration policy:** 180 days, only for `Digital Team`.
- **Group-based licensing:** Entra ID P2 assigned to `DYN-Digital-All` from the Microsoft 365 admin center.
- **Migration test:** gave Youssef a direct license too, then removed it.
- **Custom security attributes:** attribute set `NileFreight`, attribute `CostCenter` (string, predefined values only: `CC-100 Digital`, `CC-200 Operations`). Assigned `CC-100 Digital` to Karim and Mariam.
- **Delete and restore:** deleted Ali and restored him.

## Checks

| Check | Result |
|---|---|
| Bulk create | ✅ 8 users created |
| `DYN-Digital-All` members | ✅ All 8 Digital users |
| M365 group created by test.cairo1 | ✅ Got the `NF-` prefix |
| M365 group created by adm-mohamed | No prefix (admins are exempt) |
| Direct license to Hana (no usage location) | ❌ Blocked – "invalid usage location" |
| Group license | ✅ 8/100 assigned, Hana inherited it and got `EG` |
| Youssef with direct + group license | ✅ Shows both, counts as 1 license |
| Youssef after removing the direct license | ✅ Still licensed (inherited) |
| adm-mohamed (Global Admin) creates an attribute set | ❌ Greyed out until I got the attribute roles |
| helpdesk.cairo opens Karim's custom security attributes | ❌ "You don't have access" |
| Ali after restore | ✅ License and groups back, audit log shows Delete user + Restore user |

![Bulk create results](images/t3-bulk-results.png)
![Dynamic group rule](images/t3-dynamic-group-rule.png)
![Dynamic group members](images/t3-dynamic-group-members.png)
![Naming policy](images/t3-naming-policy.png)
![Admin-created group gets no prefix](images/t3-naming-admin.png)
![Expiration policy](images/t3-expiration.png)
![Direct license blocked](images/t3-license-direct-blocked.png)
![Group license](images/t3-license-group.png)
![License migration](images/t3-license-migration.png)
![Custom security attributes denied](images/t3-csa-denied.png)
![Custom security attribute assigned](images/t3-csa-assigned.png)
![Custom security attribute hidden](images/t3-csa-hidden.png)
![Deleted user](images/t3-deleted-user.png)
![Restored user](images/t3-restored-user.png)
![Restore audit log](images/t3-restore-audit.png)

## What I learned
- Group licenses are assigned from the Microsoft 365 admin center now. Entra admin center only shows them.
- The naming policy doesn't apply to admins, only to groups created by normal users.
- When a user is deleted, their UPN is changed to start with the object ID, so the name is free. It comes back on restore.
- The audit log showed Ali's whole life in the tenant: created by the bulk job, added to the groups and to AU-Alexandria by the dynamic rules (from Task 1), licensed, deleted, restored.

## Questions

**1. When do you use an assigned group, and when a dynamic group?**
Assigned group when I want to add users, devices, etc. by hand, for example when they have no common attribute between them. Dynamic group when I want to add them based on a rule, for example all users with a specific department.

**2. Why use group-based licensing instead of direct licenses? What happened with Hana?**
It's easier to assign a license to a group than direct. With direct I have to assign it one by one. With a group, all the members inherit the license from the group, new members get it automatically, and people who leave the group lose it. In Hana's case, I couldn't assign the license direct because her usage location was blank. When I assigned it to a group she was a member of, she inherited the license and her usage location was set to the tenant's location, which was EG.

**3. Why use custom security attributes instead of a normal field like Department? Why couldn't the Global Admin create them at first?**
Because custom security attributes are for sensitive stuff that others can't see, like a clearance level or a cost center. A normal field like Department can be read by anyone in the tenant. Even a Global Admin can't see or create them by default. They need the Attribute Definition Administrator role to create them and the Attribute Assignment Administrator role to assign them.

**4. What happens when you delete a user, and how long do you have to restore them?**
It goes to the Deleted users section and I have 30 days to restore it before it gets permanently deleted. When I restored Ali, his license and groups came back.

**5. Why didn't you upload the CSV with the passwords to GitHub?**
Security best practice. The repo is public, so anyone could see the passwords. The CSV with the password column was only used for the bulk create in Entra ID, and the version on GitHub has it removed.
