# Task 1 - Roles and Administrative Units

## Goal
Give the helpdesk password reset rights only for their own city, and give HR a custom role that can edit job info only. Same idea as AD Task 12 (helpdesk delegation), but in the cloud.

## What I did
- Activated the Microsoft Entra ID P2 trial (custom roles and administrative units need P1 or higher).
- Created 7 cloud test users with City and Department set: two in Cairo, two in Alexandria, a helpdesk user for each city and an HR officer.
- Created AU-Cairo and AU-Alexandria with dynamic membership based on City, for example `user.city -eq "Cairo"`. The users showed up after a few minutes, not right away.
- Gave helpdesk.cairo the Helpdesk Administrator role scoped to AU-Cairo, and helpdesk.alex the same role scoped to AU-Alexandria. Both are Active, not Eligible, because the helpdesk uses them every day.
- Created a custom role, NileFreight HR Profile Editor, with only `microsoft.directory/users/jobInfo/update`, and gave it to hr.officer for the whole tenant.
- Removed the custom role from hr.officer, tested, then gave it back.

![Administrative units](images/t1-admin-units.png)
![Scoped role](images/t1-scoped-role.png)
![Custom role](images/t1-custom-role.png)

## Checks

| Signed in as | Tried | Result |
|---|---|---|
| helpdesk.cairo | Reset password of test.cairo1 | Worked |
| helpdesk.cairo | Reset password of test.alex1 | Denied |
| helpdesk.cairo | Reset password of adm-mohamed | Denied |
| helpdesk.alex | Reset password of test.alex1 | Worked |
| hr.officer | Change Department of test.alex1 | Worked |
| hr.officer | Reset password of test.alex1 | Denied |
| hr.officer (role removed) | Change Department of test.alex1 | Denied |

![Denied reset](images/t1-denied.png)
![Role removed](images/t1-role-removed.png)

## Questions

**What is an administrative unit, and how is it different from an OU in AD?**
It's a logical group of things like users, groups and devices. Grouping similar staff together makes it easier to administer them. It's quite similar to an OU in AD, but a user can be in more than one AU, and AUs are only for delegating admin rights, not for things like GPOs.

**Why scope the helpdesk role to an AU instead of the whole tenant?**
To follow the principle of least privilege, so the helpdesk gets only the role and scope they need to do their job.

**Why a custom role for HR instead of a built-in one?**
There wasn't a built-in role that fits what HR needs, which is updating job information for users only, so I created a custom role to fill the gap.

**What happened when helpdesk.cairo tried to reset adm-mohamed's password, and why?**
It got an insufficient privilege error. The helpdesk can only reset passwords for normal users and some lower admins in their scope, not for admins with higher privileges.
