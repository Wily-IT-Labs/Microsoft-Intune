# Lab 01 — Windows Device Enrollment

## Objective
Join a Windows 11 virtual machine to Microsoft Entra ID, troubleshoot missing Intune enrollment, enroll it manually, and verify successful management and synchronization.

## Environment
- Organization: WilyTech (lab tenant)
- Endpoint: PC02, Windows 11, VMware Workstation
- Test user: Ana Garcia
- Microsoft Entra ID and Microsoft Intune

## Implementation and troubleshooting
1. Joined PC02 to Microsoft Entra ID and signed in with the organizational account.
2. Ran `dsregcmd /status`: AzureAdJoined = YES, DomainJoined = NO, DeviceAuthStatus = SUCCESS, TpmProtected = YES. Confirmed PC02 in Entra device inventory.
3. Observed that Intune initially listed zero devices and Windows showed only the Entra connection, not MDM management.
4. Checked MDM discovery and Primary Refresh Token using `dsregcmd /status | findstr /i "MdmUrl AzureAdPrt"`. MDM URL was present and AzureAdPrt was YES. These values do not prove MDM enrollment.
5. Investigated DeviceManagement-Enterprise-Diagnostics-Provider/Admin events with PowerShell. Events 75 and 76 were not observed during the investigation. Event 813 showed PolicyManager activity; event 844 reported a bad enrollment during a policy merge. Registry enrollment entries were also inspected. The exact root cause was not established.
6. Initiated manual MDM enrollment using the Windows enrollment URI. A bare URI entered in CMD was not recognized; the correct launch syntax is `start "" "ms-device-enrollment:?mode=mdm"` (or use Windows Run with the URI). Completed the enrollment wizard with the organizational account.
7. Verified separate Entra ID and MDM connections under Settings > Accounts > Access work or school. Opened MDM Info and verified successful synchronization.
8. Refreshed Intune All devices and confirmed PC02 was managed by Intune.

## Diagnostic commands
```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-DeviceManagement-Enterprise-Diagnostics-Provider/Admin'
    Level=2,3
} -MaxEvents 10 | Format-List TimeCreated,Id,Message

Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Enrollments' |
    Get-ItemProperty |
    Select-Object PSChildName,UPN,ProviderID,EnrollmentState,EnrollmentType |
    Format-Table -AutoSize
```

## Results
| Check | Observed result |
|---|---|
| Entra join | Successful, cloud-only |
| Device authentication | SUCCESS |
| MDM enrollment | Successful via manual enrollment |
| Device synchronization | Successful |
| Intune inventory | PC02, Managed by Intune |
| Ownership | Personal |
| Compliance | Compliant (as displayed) |

## Scope and limitations
Manual enrollment resolved the observed missing-device symptom. Automatic enrollment was not demonstrated to be repaired. No custom compliance policy was validated, and corporate ownership was not configured in this lab. Screenshots are selectively redacted for public portfolio use.

## Evidence
- [Entra Join Status](screenshots/01-entra-join-status.png)
- [Entra Device Inventory](screenshots/02-entra-device-inventory.png)
- [Intune Before Enrollment](screenshots/03-intune-before-enrollment.png)
- [Entra Only Connection](screenshots/04-entra-only-connection.png)
- [Mdm Discovery And Prt](screenshots/05-mdm-discovery-and-prt.png)
- [Mdm Event 844](screenshots/06-mdm-event-844.png)
- [Uri Command Error](screenshots/07-uri-command-error.png)
- [Mdm Registration](screenshots/08-mdm-registration.png)
- [Enrollment Setup](screenshots/09-enrollment-setup.png)
- [Entra And Mdm Connections](screenshots/10-entra-and-mdm-connections.png)
- [Mdm Management](screenshots/11-mdm-management.png)
- [Successful Sync](screenshots/12-successful-sync.png)
- [Intune Managed Device](screenshots/13-intune-managed-device.png)
