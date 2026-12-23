# Task 0 - Tenant Setup

## Goal
Get a Microsoft Entra tenant for NileFreight with my own admin account and two break-glass accounts before building anything.

## What I did
- Made a new Outlook account just for the lab and signed up for an Azure free account with it.
- Renamed the tenant to Nile Freight.
- Created adm-mohamed and gave it Global Administrator.
- Created bg-admin01 and bg-admin02, both Global Administrator.
- Left the Entra ID P2 trial off for now.

## Check
Roles and administrators > Global Administrator shows 4 accounts: the signup account, adm-mohamed, bg-admin01 and bg-admin02.

![Global Administrator assignments](images/t0-global-admins.png)

## Questions

**What is a tenant?**
A tenant is the company's own copy of Entra ID. It's like the domain in my AD lab (ad.nilefreight.com), but Microsoft runs it in the cloud. All users, groups, apps and policies in it belong only to NileFreight.

**Why adm-mohamed and not the signup account?**
The account I signed up with is a personal Microsoft account from outside the tenant. It's better to work with an account that lives inside the tenant. Same idea as adm-mohamed.nader in the AD lab.

**What are break-glass accounts?**
Emergency accounts I can use if I lock myself out, for example with a wrong Conditional Access policy. They will be excluded from Conditional Access. There are two in case one stops working, and they are cloud-only so they still work if AD or the sync is down.
