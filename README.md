# Scheduled Active Directory Security Group Maintenance with PowerShell

**Automating security group cleanup through Windows Task Scheduler**  
Microsoft Software & Systems Academy (MSSA) | Automating Administration with Windows PowerShell (AZ-040)

![Illustrated cover for scheduled Active Directory group maintenance](images/ad-automation-cover.jpg)

## Overview

In this lab, I configured a scheduled PowerShell task to remove disabled user accounts from an Active Directory security group. The work combined **Task Scheduler**, **Windows PowerShell**, and **Active Directory Users and Computers (ADUC)**, with checks for both task execution and the resulting group membership.

### Lab scenario

An organization may disable an employee's account when access is no longer needed, while leaving that account in departmental security groups. The account cannot sign in normally, but obsolete memberships can complicate access reviews and may become relevant if the account is later reactivated.

The IT requirement was to regularly identify disabled users in the **Managers** group and remove their unnecessary membership without having an administrator repeat the cleanup manually.

I used the **provided lab script** and configured its scheduled task. I did not write, modify, or review the script's internal logic. This test covered one disabled account.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | `Adatum.com` |
| Server | `LON-DC1` (domain controller) |
| Test account | Adam Hobbs |
| Target security group | `Managers` |
| Automation | Windows PowerShell 5.1 and Task Scheduler |
| Script | `DeleteDisabledUserManagersGroup.ps1` |

![Conceptual workflow showing a scheduled PowerShell task removing a disabled user's Managers group membership](images/ad-automation-workflow.jpg)

*The diagram shows the workflow. The screenshots record the task run and the membership check.*

## 1. Prepare the Test Account

Using ADUC on `LON-DC1`, I located **Adam Hobbs** in the Managers organizational unit and disabled the account to simulate an employee who no longer required access.

Before the scheduled task ran, I checked that the account still belonged to the **Managers** security group. This established a specific condition to test: the account should remain disabled while its Managers membership is removed.

Disabling the account had left its group memberships in place, which gave me a clear before-and-after check.

## 2. Configure the Scheduled PowerShell Task

I created a Task Scheduler task named:

**`Remove Disabled User from Managers Security Group`**

| Setting | Configuration |
|---|---|
| Trigger | Daily; first test scheduled about five minutes ahead |
| User session | Run whether the user is logged on or not |
| Privileges | Run with highest privileges |
| Program | `PowerShell.exe` |
| Concurrent execution | Stop an existing task instance |

The task used the following PowerShell execution arguments:

```powershell
-ExecutionPolicy Bypass E:\Labfiles\Mod11\DeleteDisabledUserManagersGroup.ps1
```

The path pointed to the existing cleanup script supplied for the lab. Task Scheduler provided a way to run it on a schedule without keeping an interactive PowerShell window open.

I used Task Scheduler history to check whether the script ran, then ADUC to check whether it changed the account's membership.

The lab used elevated privileges and `-ExecutionPolicy Bypass` for the launched PowerShell process. I would review the permissions and execution policy before using the task outside this lab.

## 3. Verify Task Execution

After the first scheduled run, I opened **Task Scheduler Library → History** and reviewed the recorded events for the task.

![Task Scheduler history showing Event ID 102 and successful completion of the scheduled cleanup task](images/01-scheduled-task-completion.png)

The history showed **Event ID 102 (Task completed)**, along with action start and completion events. With the task run confirmed, I moved to ADUC to check the account.

## 4. Verify the Active Directory Change

I returned to ADUC and opened **Adam Hobbs → Properties → Member Of**.

![Active Directory Users and Computers showing Adam Hobbs no longer belongs to the Managers security group](images/02-ad-membership-verification.png)

The account's memberships showed **Domain Users**, but **Managers** was no longer listed.

The task had removed the disabled account from Managers while leaving Domain Users in place.

---

## Results

| Check | Observed outcome |
|---|---|
| Task schedule | Daily task configured and initial run completed |
| Task history | Event ID 102 confirmed task completion |
| Group membership | `Managers` no longer appeared for Adam Hobbs |
| Remaining membership | `Domain Users` remained listed |

The scheduled task completed, and the account's membership changed as expected. I tested one account; I did not measure time savings or repeat the process across multiple account states.

## What I learned

I learned to check the task history and the directory separately. A script can finish without making the intended change, so both checks belong in the workflow.

This was also different from an interactive PowerShell background job: Task Scheduler could start the script according to its configured trigger, even without an open user session.

Before using a similar process in production, I would review the script's logic, limit the scheduled task's permissions, add logging and error handling, and validate behavior across multiple account states. Script signing and safer execution-policy practices would also deserve attention.

**Skills practiced:** Windows PowerShell · Task Scheduler · Active Directory Administration · Security Group Maintenance · Scheduled Automation · Task History Verification · Access Governance