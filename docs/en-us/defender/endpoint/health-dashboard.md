<!-- Source: https://learn.microsoft.com/en-us/defender-endpoint/health-dashboard -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Microsoft Defender for Endpoint health dashboard overview

The health dashboard in the Microsoft Defender portal shows the health of devices in your organization. Use it to check whether Microsoft Defender for Endpoint is onboarded, communicating, up to date, and running.

The updated experience lets you:

- Review unified data from endpoint detection and response \(EDR\) and Microsoft Defender Antivirus components.
- Assess overall health, component status, and 30-day trends in one dashboard.
- Investigate devices that need attention, review remediation recommendations, and export device lists.

Access requires a supported plan and the Security Reader role.

[![Screenshot of the Endpoint Security overview with the Health at a glance card and scope filter.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/overview.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/overview.png)

## Prerequisites

To open the health dashboard, you need:

- Microsoft Defender for Endpoint Plan 1 or Plan 2.
- The Security Reader role in the Microsoft Defender portal.

### Devices included

The health dashboard includes devices seen by the Defender for Endpoint service in the past 30 days. The **Overall health** card and the onboarding card in the **Inventory** section include onboarded devices and discovered devices that aren't onboarded. The rest of the dashboard includes only onboarded devices.

For onboarded devices, the dashboard supports these operating systems:

- Windows 10.
- Windows 11 \(including Azure Virtual Desktop\).
- Windows Server 2016 through Windows Server 2025.
- macOS.
- Linux.

Mobile devices aren't included.

Important

The health dashboard is currently in public preview.

## Dashboard layout and scope

The dashboard opens with a summary of overall device health. Other cards report on individual aspects of endpoint health.

In the Microsoft Defender portal, the dashboard is available under **Endpoints** > **Health dashboard**. Use **Scope filter** to limit the view to specific device groups or operating systems.

[![Screenshot of the scope filter with device group and operating system selections.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/scope-filter.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/scope-filter.png)

| Card | What it reports |
| --- | --- |
| Overall health state | A single health state for each device, based on communication and component versions. |
| Inventory | Onboarding status of onboarded and discovered devices. |
| Communication | Whether devices are reaching the Defender for Endpoint service. |
| Antivirus service health | Microsoft Defender Antivirus mode and recent scan results. |
| Update status | Update status of security intelligence, the security engine, the security platform, and the client version \(Windows only\). |

Cards show the current distribution of device states and trends for the last 30 days. Selecting a bar or pie-chart segment opens the device list for the selected state.

Only the **Overall health** card has a **See definitions** control, which opens a flyout explaining its chart colors and health states.

## Overall health state

The overall health state summarizes a device's communication and component update status. The dashboard evaluates **Unknown**, **Degraded**, and **Healthy**, in that order, and assigns the first state whose conditions the device meets.

| State | Meaning |
| --- | --- |
| Unknown | The device hasn't communicated in the last seven days, isn't onboarded, or hasn't reported enough data to determine a state. |
| Degraded | The device has impaired communication, or at least one component is out of date. |
| Healthy | The device is communicating normally. Its security intelligence, security engine, and security platform are up to date, as is its client version on Windows devices. |

[![Screenshot of the Health at a glance card with the Overall Health chart and See definitions button.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/overall-health.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/overall-health.png)

## Inventory

The **Inventory** card shows the onboarding status of onboarded and discovered devices. To keep the trend chart readable, it groups some statuses.

| Chart group | What it includes |
| --- | --- |
| Onboarded | Onboarded. |
| Pending action | Pending action. |
| Failed | Devices where deployment failed, for example because Defender components couldn't be installed or initialized. |
| Other discovered devices | Can be onboarded, Insufficient information, and Unsupported. |

The device list shows each device's individual status, so a status in the list can differ from its group name in the chart.

For help with deployment failures, see [Troubleshoot the Microsoft Defender deployment tool](https://learn.microsoft.com/en-us/defender-endpoint/defender-deployment-tool-windows#troubleshooting).

[![Screenshot of the onboarding status trend with Onboarded, Pending action, Failed, and Other discovered devices groups.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/inventory.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/inventory.png)

The operating systems and platforms chart shows the distribution of Windows devices, Windows servers, and Linux servers.

[![Screenshot of the operating system and platform distribution for Windows devices, Windows servers, and Linux servers.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/operating-systems.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/operating-systems.png)

## Communication

The **Communication** card shows whether devices are reaching the Defender for Endpoint service.

| Status | Meaning |
| --- | --- |
| Active | The device communicated with the service in the last seven days. |
| Impaired communication | The device is communicating, but at least one communication channel with the service is impaired. |
| Inactive | The device hasn't communicated with the service for more than seven days. |

An inactive device might no longer be in use, have been reinstalled or renamed, have been offboarded, or have stopped sending signals. For troubleshooting guidance, see [Fix unhealthy sensors in Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/fix-unhealthy-sensors).

[![Screenshot of current communication status and communication trends for the last 30 days.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/communication.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/communication.png)

## Antivirus service health

The **Antivirus service health** card reports Microsoft Defender Antivirus mode and recent quick and full scan results.

### Antivirus mode

Devices that haven't communicated within the last seven days remain in the antivirus mode chart under **Others**, with their mode shown as **Unknown**.

| Mode | Meaning |
| --- | --- |
| Active | Microsoft Defender Antivirus is the primary antivirus app. It scans files, remediates threats, and reports detected threats in your organization's security reports and the Windows Security app. |
| Passive | Microsoft Defender Antivirus isn't the primary antivirus app on the device. |
| Disabled | When disabled, it doesn't scan files or remediate threats. Microsoft doesn't recommend disabling or uninstalling Microsoft Defender Antivirus. |
| Others | Devices with an **Unknown** mode, including those that haven't checked in within seven days. This group also includes devices in [endpoint detection and response in block mode](https://learn.microsoft.com/en-us/defender-endpoint/edr-in-block-mode). |

### Scan results

Quick scans and full scans are reported separately. Each scan has an outcome: **Completed**, **Cancelled**, or **Failed**.

Scan charts exclude devices with no scan data. The scan device list excludes devices with no recorded scan end time.

[![Screenshot of antivirus mode distribution and separate quick scan and full scan outcomes.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/protection-mode-scan-results.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/protection-mode-scan-results.png)

## Update status

The **Update status** section evaluates security intelligence, the security engine, the security platform, and the client version independently. Each component has one of three states: **Up to date**, **Out of date**, or **Unknown**.

The seven-day window in the following tables includes timestamps exactly seven days old.

Important

On Windows devices, viewing update status in the health dashboard requires client \(`MsSense.exe`\) version `10.8210.*` or later. For general requirements, see [Prerequisites](#prerequisites).

On older Windows editions, the Microsoft Defender for Endpoint sensor \(`MsSense.exe`\) version is **tied to the OS build and can't be upgraded independently**.

**Windows 10 2016 LTSB \(1607\)** uses `MsSense.exe` version `10.1407.*`. To meet the client version requirement, upgrade Windows to a newer supported build.

If the client requirement isn't met, antivirus **engine** or **platform** fields might appear as **Unknown** in the health dashboard. This is expected behavior.

Windows Server 2016 devices must be onboarded using the modern unified solution package. For more information, see [New functionality in the modern unified solution for Windows Server 2012 R2 and 2016](https://learn.microsoft.com/en-us/defender-endpoint/onboard-server#functionality-in-the-modern-unified-solution-for-windows-server-2016-and-windows-server-2012-r2).

[![Screenshot of Update status for security intelligence, security engine, security platform, and client version for Windows.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/update-status.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/update-status.png)

### Security intelligence

Security intelligence update status depends on **Last seen** and **Security intelligence publish time**, Microsoft's release date for the security intelligence version on the device.

**Last seen** is the last time the device was seen by the Defender for Endpoint service. If a device was last seen more than seven days ago, its update status is **Unknown**, regardless of the installed version.

| Last seen | Security intelligence publish time | Update status |
| --- | --- | --- |
| > 7 days ago | > 7 days ago | Unknown |
| <= 7 days ago | > 7 days ago | Out of date |
| > 7 days ago | <= 7 days ago | Unknown |
| <= 7 days ago | <= 7 days ago | Up to date |

### Security engine

Security engine update status compares the installed engine version with the most recent monthly release. Engine updates are typically released through Windows Update, with a three-day grace period from the release date.

| Last seen | Security engine version | Update status |
| --- | --- | --- |
| <= 7 days ago | At or above the most recent monthly release. | Up to date |
| <= 7 days ago | Below the most recent monthly release. | Out of date |
| > 7 days ago | Any version. | Unknown |

### Security platform

Security platform update status compares the installed platform version with the most recent monthly release. Platform updates are typically released through Windows Update, with a three-day grace period from the release date.

| Last seen | Security platform version | Update status |
| --- | --- | --- |
| <= 7 days ago | At or above the most recent monthly release. | Up to date |
| <= 7 days ago | Below the most recent monthly release. | Out of date |
| > 7 days ago | Any version. | Unknown |

For current release versions, see [Monthly platform and engine versions](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-releases#microsoft-defender-antivirus-releases).

### Client version

Client version update status is available for Windows devices only. It indicates whether the Defender for Endpoint client on each device is current.

| Last seen | Client version | Update status |
| --- | --- | --- |
| <= 7 days ago | Most recently released version. | Up to date |
| <= 7 days ago | Not the most recent version. | Out of date |
| > 7 days ago | Any version. | Unknown |

For devices seen by the service in the past seven days, the device list shows the device name, client version, update status, and **Last seen**.

## Device details and remediation

Select a bar or pie-chart segment to open the device list for that state directly.

Select **View more details** to open state explanations and recommendations. That view also includes a button to open the device list. For unhealthy states, the recommendations include remediation steps and links to related documentation.

[![Screenshot of security engine definitions and guidance for Out of date and Unknown states.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/engine-definitions.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/engine-definitions.png)

The device list provides the data behind the selected state. Use **Export** to work with the data outside the portal.

[![Screenshot of the security engine device list with version, update status, Last seen, and Export.](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/engine-device-details.png)](https://learn.microsoft.com/en-us/defender-endpoint/media/health-dashboard/engine-device-details.png)

## Device counts and trends

The health dashboard includes devices seen by the Defender for Endpoint service in the past 30 days. Counts are expected to differ from device inventory, which retains records for 180 days.

## Related content

- [Device health reports in Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/device-health-reports).
- [Microsoft Defender Antivirus health report](https://learn.microsoft.com/en-us/defender-endpoint/device-health-microsoft-defender-antivirus-health).
- [Manage Microsoft Defender Antivirus updates and apply baselines](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-updates).
