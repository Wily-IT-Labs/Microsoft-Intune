# Lab 04 · Windows device restrictions with Microsoft Intune

**WilyTech home lab** · Windows 11 Pro · VMware Workstation · Microsoft Entra ID · Intune Settings Catalog

I tested whether a remotely configured restriction would prevent a user on PC02 from opening Control Panel. After a remote sync, Windows displayed a Restrictions dialog when I ran `control` from the Run window.

![Windows denied the Control Panel launch during the endpoint test](screenshots/06-control-panel-test.webp)

## Scope and configuration

I created [SG-Intune-Device-Restrictions](screenshots/01-group.webp) with PC02 as its only direct member. I used a device group to keep the pilot on one VM. The three administrative template settings use user scope, so the intended device assignment can affect other users who sign in to PC02.

In **Devices → Configuration**, I selected **Windows 10 and later → Settings catalog** and created [WilyTech - Windows Device Restrictions](screenshots/04-created.webp).

| Setting | Value | Evidence |
| --- | --- | --- |
| Prohibit access to Control Panel and PC settings (User) | Enabled | [Administrative templates](screenshots/02-restrictions.webp) |
| Removable Disks – Deny read access (User) | Enabled | [Storage settings](screenshots/02-restrictions.webp) |
| Removable Disks – Deny write access (User) | Enabled | [Storage settings](screenshots/02-restrictions.webp) |
| Device Password Enabled | Enabled | [Device Lock](screenshots/03-lock.webp) |
| Max Inactivity Time Device Lock | 5 minutes | [Device Lock](screenshots/03-lock.webp) |

During review, I replaced the initial Floppy Drives selections with Removable Disks to target the intended storage class.

## Validation

The [PC02 sync report](screenshots/05-sync.webp) showed one successful policy operation. I checked the endpoint separately because this summary does not identify the profile or report each setting.

| Test on PC02 | Result |
| --- | --- |
| Open Run with Win + R and enter `control` | **Passed.** Windows blocked the operation. |
| Open Settings with Win + I | Pending verification |
| Connect a test USB drive to the VM and try reading and saving a test file | Pending verification |
| Leave the VM idle for five minutes and check whether unlocking requires authentication | Pending verification |

## Follow-up

Review the profile's assignment and per-setting status in Intune. To restore Settings access after testing, disable the Control Panel restriction in the pilot profile, sync PC02 remotely and repeat the launch test.

[Microsoft Learn · Settings Catalog and assignment scope](https://learn.microsoft.com/en-us/intune/device-configuration/settings-catalog/)
