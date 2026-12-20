# Lab 03 · Windows device compliance and Conditional Access

**WilyTech home lab** · Microsoft Intune · Microsoft Entra ID · Windows 11 Pro · VMware

I configured six security checks for a Windows endpoint and created a Conditional Access policy in **Report-only** mode. After troubleshooting an empty policy report, I confirmed that PC02's device overview showed **2 of 2 policies compliant**.

![PC02 overview showing two compliant policies out of two](screenshots/09-pc02-summary.webp)

## What I configured

I [created a security group](screenshots/01-group.webp) for the pilot and assigned the Windows policy to it. Using a dedicated group kept the compliance assignment separate from the Microsoft 365 application deployment in Lab 02.

| Setting | Configuration |
| --- | --- |
| Intune policy | WilyTech - Windows Device Compliance Policy |
| Platform | Windows 10 and later |
| Included group | SG-Intune-Device-Compliance |
| Filters and exclusions | None |
| Action | Mark device noncompliant immediately after Intune detects a violation |

[View assignment](screenshots/05-assignment.webp) · [View noncompliance action](screenshots/04-action.webp)

### Security checks

Under **Compliance settings → System Security**, I selected **Require** for each of the following checks.

| Area | Requirements |
| --- | --- |
| [Device security](screenshots/02-device-security.webp) | Firewall, antivirus and antispyware |
| [Microsoft Defender](screenshots/03-defender.webp) | Defender Antimalware, current security intelligence and real-time protection |

I left TPM and the minimum Defender version unconfigured. This policy evaluates the endpoint's security state. A separate configuration profile can manage those settings.

## Troubleshooting an empty compliance report

1. **Check the scope.** The [policy report](screenshots/07-empty-report.webp) showed zero devices. I verified that the group assignment was active and had no filters.
2. **Inspect the device.** Under **PC02 → Device compliance**, I opened the default policy. Its assignment check returned **65001 (Not applicable)**. The activity and enrolled-user checks both passed.
3. **Check connectivity.** I found the virtual machine powered off during troubleshooting. I brought it back online and checked the device overview again.
4. **Compare the results.** The overview subsequently showed two compliant policies. The earlier error could have reflected an older evaluation. The summary alone does not establish the cause of 65001 or confirm that the individual error cleared.

![Default policy details showing the assignment error and two passing checks](screenshots/08-default-policy-65001.webp)

## Conditional Access

I created **CA-Require-Compliant-Device-M365** in Microsoft Entra ID to evaluate a proposed device compliance requirement for Microsoft 365. I left it in **Report-only** mode.

![Entra policy list showing the new policy in Report-only mode](screenshots/06-report-only.webp)

The policy list confirms the name and mode. I did not test a noncompliant sign-in, verify the policy decision in sign-in logs, or enforce a block. The device summary documents Intune compliance, while an access decision would require separate sign-in evidence.

## References

- [Windows compliance settings in Intune](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-settings)
- [Monitor compliance policy results](https://learn.microsoft.com/en-us/mem/intune/protect/compliance-policy-monitor)
- [Conditional Access report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
