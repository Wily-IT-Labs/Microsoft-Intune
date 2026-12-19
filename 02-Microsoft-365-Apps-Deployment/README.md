# Lab 02 · Deploying Microsoft 365 Apps with Intune

**WilyTech home lab** · Windows 11 Pro on VMware · Microsoft Entra ID · Microsoft Intune

I assigned Microsoft 365 Apps to a test user and verified that Word opened on PC02 with the user's business subscription. At the last check, Intune still reported **Install Pending** for one device.

## Deployment scope

| Component | Configuration |
| --- | --- |
| Target | One test user in the assigned security group `SG-Intune-M365-Apps` |
| Endpoint tested | PC02, enrolled in Intune and marked compliant |
| Application | WilyTech - Microsoft 365 Apps |
| Assignment | Required, included group, no filters |
| Office settings | Latest version, Office Open XML, shared computer activation disabled |

I targeted a user group so the assignment could follow the user to eligible managed devices. PC02 was the machine I tested. The assignment was not restricted to its device ID.

## Implementation

1. I created the [security group](screenshots/01-group.webp) and verified that the test user was its only direct member.
2. In **Apps → All apps → Create**, I selected Windows and Microsoft 365 Apps for Windows 10 and later. I used the configuration designer to [create the suite](screenshots/02-suite.webp).
3. I added the group under **Required** and checked the saved assignment in **Properties**. This requested automatic installation without requiring the user to select the suite in Company Portal.

![Required assignment showing the included security group and no filters](screenshots/03-assignment.webp)

## Troubleshooting and verification

The initial device report contained zero rows. I checked the assignment, group membership and primary user before requesting a remote sync from **Devices → Windows → PC02**.

| Observation | What it established |
| --- | --- |
| [Sync completed with one application offered](screenshots/04-sync.webp) | PC02 completed the sync cycle. An offer alone does not establish installation. |
| PC02 → All apps → Managed apps showed Required install | Intune resolved the assignment for the selected user. |
| Word and PowerPoint appeared in Start | Windows listed both apps as recently added. |
| Word → File → Account showed Microsoft 365 Apps for business | Word opened with the test account and recognized its subscription. OneDrive and SharePoint appeared under Connected Services. |

![Windows Start showing Word and PowerPoint as recently added](screenshots/05-windows.webp)

## Last recorded status

Intune showed **1 pending, 0 installed and 0 failed**. Word was usable, but the report did not establish whether the whole suite had finished installing. The cause of the pending status remained undetermined.

![Intune application overview showing one pending device](screenshots/06-report.webp)

### Remaining checks

- [ ] Open **Apps → All apps → WilyTech - Microsoft 365 Apps → Device install status**. Record the status and last update for PC02. If it remains pending, check the device details for a status message or error code.
- [ ] Document whether Word recognized the Windows account on first launch without another credential prompt. The signed-in account screen alone cannot confirm single sign-on.

Screenshots showing the user’s email address were omitted from this public portfolio.

## Microsoft Learn

[Deploy Microsoft 365 Apps for Windows](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-microsoft-365-windows) · [Sync an enrolled Windows device](https://learn.microsoft.com/en-us/intune/user-help/device-actions/sync-device-windows)
