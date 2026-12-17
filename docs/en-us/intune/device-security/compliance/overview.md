<!-- Source: https://learn.microsoft.com/en-us/intune/device-security/compliance/overview -->
<!-- Sitemap-Last-Modified: 2026-07-02 -->

# Use compliance policies to set rules for devices you manage with Intune

Microsoft Intune compliance policies are sets of rules and conditions that you use to evaluate the configuration of your managed devices. These policies help you secure organizational data and resources from devices that don't meet those configuration requirements. Managed devices must satisfy the conditions you set in your policies to be considered compliant by Intune.

If you integrate the compliance results from your policies with Microsoft Entra Conditional Access, you can benefit from an extra layer of security. Conditional Access enforces Microsoft Entra access controls based on a device's current compliance status, helping ensure only compliant devices can access corporate resources.

Intune compliance policies are divided into three areas:

- [Compliance policy settings](#compliance-policy-settings) are tenant-wide configurations that act like a built-in compliance policy that every device receives. Compliance policy settings establish how compliance policy works in your Intune environment, including how to treat devices that aren't assigned an explicit device compliance policy.
- [Device compliance policies](#device-compliance-policies) are discrete sets of platform-specific rules and settings you deploy to groups of users or devices. Devices evaluate the rules in the policy to report a device compliance status. A noncompliant status can result in one or more actions for noncompliance. Microsoft Entra Conditional Access policies can also use that status to block access to organizational resources from that device.
- [Software compliance policies](#software-compliance-policies) are Windows-specific compliance policies that mark devices noncompliant when Intune detects restricted software in inventory. They use the same compliance and reporting framework as device compliance policies, but they evaluate software inventory instead of built-in device settings.

## Compliance policy settings

*Compliance policy settings* are tenant-wide settings that determine how Intune’s compliance service interacts with your devices. These settings are distinct from the settings you configure in a device compliance policy.

To manage the compliance policy settings, sign in to [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) and go to **Endpoint security** > **Device compliance** > **Compliance policy settings**.

Compliance policy settings include:

- **Mark devices with no compliance policy assigned as**

  This setting determines how Intune treats devices that aren't assigned a device compliance policy. This setting has two values:

  - **Compliant** \(*default*\): This security feature is off. Devices that aren’t sent a device compliance policy are considered *compliant*.
  - **Not compliant**: This security feature is on. Devices without a device compliance policy are considered noncompliant.


  If you use Conditional Access with your device compliance policies, change this setting to **Not compliant** to ensure that only devices that are confirmed as compliant can access your resources.


  If an end user isn't compliant because a policy isn't assigned to them, the [Company Portal app](https://learn.microsoft.com/en-us/intune/app-management/configuration/configure-company-portal) shows No compliance policies have been assigned.

- **Compliance status validity period \(days\)**

  Specify a period in which devices must successfully report on all their received compliance policies. If a device fails to report its compliance status for a policy before the validity period expires, the device is treated as noncompliant.

  By default, the period is set to 30 days. You can configure a period from 1 to 120 days.

  You can view details about a device's compliance with the validity period setting. Sign in to [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) and go to **Devices** > **Monitor** > **Setting compliance**. This setting has a name of **Is active** in the *Setting* column. For more information about this setting and related compliance status views, see [Monitor device compliance](https://learn.microsoft.com/en-us/intune/device-security/compliance/monitor-policy).

## Device compliance policies

Intune device compliance policies are discrete sets of platform-specific rules and settings that you deploy to groups of users or devices. Use compliance policies to:

- Define the rules and settings that users and managed devices must meet to be compliant. Examples of rules include requiring devices run a minimum OS version, not being jailbroken or rooted, and being at or under a *threat level* as specified by threat management software that integrates with Intune.
- Support [actions for noncompliance](https://learn.microsoft.com/en-us/intune/device-security/compliance/configure-noncompliance-actions) that apply to devices that don't meet the policy's compliance rules. Examples of actions for noncompliance include marking the device as noncompliant, being remotely locked, and sending a device user email about the device status so they can fix it.

When using device compliance policies:

- Some compliance policy configurations can override the configuration of settings that you also manage through device configuration policies. To learn more about conflict resolution for policies, see [Compliance and device configuration policies that conflict](https://learn.microsoft.com/en-us/intune/device-configuration/troubleshoot-device-profiles#compliance-and-device-configuration-policies-that-conflict).
- You can deploy policies to users in user groups or devices in device groups. When you deploy a compliance policy to a user, Intune checks all the user's devices for compliance. Using device groups in this scenario helps with compliance reporting.
- If you use Microsoft Entra Conditional Access, your Conditional Access policies can use the device compliance results to block access to resources from noncompliant devices.
- Like other Intune policies, compliance policy evaluations for a device depend on when the device checks in with Intune, and [policy and profile refresh cycles](https://learn.microsoft.com/en-us/intune/device-configuration/troubleshoot-device-profiles#policy-refresh-intervals). For Windows devices, Intune also supports [client-driven compliance evaluation](https://learn.microsoft.com/en-us/intune/device-security/compliance/create-policy#client-driven-compliance-evaluation-preview). With this capability, supported devices can proactively request compliance re-evaluation when local state changes are detected.

The available settings you can specify in a device compliance policy depend on the platform type you select when you create a policy. Different device platforms support different settings, and each platform type requires a separate policy.

The following topics link to dedicated articles for different aspects of device compliance policy.

- [**Actions for noncompliance**](https://learn.microsoft.com/en-us/intune/device-security/compliance/configure-noncompliance-actions) - By default, each device compliance policy includes the action to mark a device as noncompliant if it fails to meet a policy rule. Each policy can support more actions based on the device platform. Examples of extra action include:

  - **Sending email alerts** to users and groups with details about the noncompliant device. You might configure the policy to send an email immediately upon being marked as noncompliant, and then again, periodically, until the device becomes compliant.
  - **Remotely lock devices** that are noncompliant for some time.
  - **Retire devices** after they're noncompliant for some time. This action marks a qualifying device as ready to be retired. An admin can then view a list of devices marked for retirement and must take an explicit action to retire one or more devices. Retiring a device removes the device from Intune management and removes all company data from the device. For more information about this action, see [Available actions for noncompliance](https://learn.microsoft.com/en-us/intune/device-security/compliance/configure-noncompliance-actions#available-actions-for-noncompliance).

- [**Create a device compliance policy**](https://learn.microsoft.com/en-us/intune/device-security/compliance/create-policy) - With the information in the linked article, you can review prerequisites, work through the options to configure rules, specify actions for noncompliance, and assign the policy to groups. This article also includes information about policy refresh times.

  View the device compliance settings for the different device platforms:

  - [Android device administrator](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-android-administrator-settings)
  - [Android Enterprise](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-android-enterprise-settings)
  - [Android Open Source Project \(AOSP\)](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-android-aosp-settings)
  - [iOS](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-ios-ipados-settings)
  - [Linux](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-linux-settings)
  - [macOS](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-macos-settings)
  - [Windows Holographic for Business](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-settings#windows-holographic-for-business)
  - [Windows](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-settings)
  - [Windows 8.1 and later](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-8-1-settings)

    Important

    On October 22, 2022, Microsoft Intune ended support for devices running Windows 8.1. Technical assistance and automatic updates on these devices aren't available.

- [**Custom compliance settings**](https://learn.microsoft.com/en-us/intune/device-security/compliance/custom-settings) - By using custom compliance settings, you can expand on Intune's built-in device compliance options. Custom settings provide flexibility to base compliance on the settings that are available on a device without having to wait for Intune to add those settings.

  You can use custom compliance settings with the following platforms:

  - Linux

    - Ubuntu Desktop, version 24.04 LTS or 26.04 LTS
    - RedHat Enterprise Linux 9 or 10

  - macOS
  - Windows

## Software compliance policies

Important

This feature is in public preview.

Software compliance policies are a Windows-specific set of rules and settings regarding software presence on a device that you deploy to groups of users or devices. Devices evaluate the rules in the policy to report a device compliance status. A noncompliant status can result in one or more actions for noncompliance. Microsoft Entra Conditional Access policies can also use that status to block access to organizational resources from that device.

Use software compliance policies to:

- Define the rules and settings regarding software presence that users and managed devices must meet to be compliant. Examples of rules include restricting an app or AI agent from being present on a managed device.
- Support [actions for noncompliance](https://learn.microsoft.com/en-us/intune/device-security/compliance/configure-noncompliance-actions) that apply to devices that don't meet the policy's compliance rules. Examples of actions for noncompliance include marking the device as noncompliant, being remotely locked, and sending a device user email about the device status so they can fix it.

When using software compliance policies:

- You can deploy policies to users in user groups or devices in device groups. When you deploy a compliance policy to a user, Intune checks all the user's Windows devices for software compliance. Using device groups in this scenario helps with compliance reporting.
- If you use Microsoft Entra Conditional Access, your Conditional Access policies can use the software compliance results to block access to resources from noncompliant devices.
- Intune supports [client-driven compliance evaluation](https://learn.microsoft.com/en-us/intune/device-security/compliance/create-policy#client-driven-compliance-evaluation-preview) for software compliance policies. With this capability, supported devices can proactively request compliance re-evaluation when local state changes are detected.

Use the following related articles when you work with Windows software compliance and related Windows compliance scenarios:

- [**Create a software compliance policy for Windows devices**](https://learn.microsoft.com/en-us/intune/device-security/compliance/software-compliance-policy-windows)
- [**Use custom compliance settings**](https://learn.microsoft.com/en-us/intune/device-security/compliance/custom-settings)

## Monitor compliance status

Intune includes a device compliance dashboard that you use to monitor the compliance status of devices, and to drill into policies and devices for more information. These monitoring experiences apply to standard device compliance policies and Windows software compliance policies. To learn more about this dashboard, see [Monitor device compliance](https://learn.microsoft.com/en-us/intune/device-security/compliance/monitor-policy).

## Integrate with Conditional Access

When you use Conditional Access, you can configure your Conditional Access policies to use the results of your compliance policies to determine which devices can access your organizational resources. This access control is in addition to and separate from the actions for noncompliance that you include in your compliance policies.

When a device enrolls in Intune, it registers in Microsoft Entra ID. The compliance status for devices is reported to Microsoft Entra ID. If your Conditional Access policies have Access controls set to *Require device to be marked as compliant*, Conditional Access uses that compliance status to determine whether to grant or block access to email and other organization resources.

If you use compliance status with Conditional Access policies, review how your tenant configures the *Mark devices with no compliance policy assigned as* option, which you manage under [Compliance policy settings](#compliance-policy-settings).

For more information about using Conditional Access with your device compliance policies, see [Device-based Conditional Access](https://learn.microsoft.com/en-us/intune/device-security/conditional-access-integration/scenarios#device-based-conditional-access).

Learn more about Conditional Access in the Microsoft Entra documentation:

- [What is Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [What is a device identity](https://learn.microsoft.com/en-us/entra/identity/devices/overview)

### Reference for noncompliance and Conditional Access on the different platforms

The following table describes how noncompliant settings are managed when you use a compliance policy with a Conditional Access policy.

- **Remediated**: The device operating system enforces compliance. For example, the user is forced to set a PIN.
- **Quarantined**: The device operating system doesn't enforce compliance. For example, Android and Android Enterprise devices don't force the user to encrypt the device. When the device isn't compliant, the following actions take place:

  - If a Conditional Access policy applies to the user, the device is blocked.
  - The Company Portal app notifies the user about any compliance problems.

---

| **Policy setting** | **Platform** |
| --- | --- |
| **Allowed Distros** | **Linux** *\(only\)* - Quarantined |
| **Device encryption** | - **Android 4.0 and later**: Quarantined  <br>- **Samsung Knox Standard 4.0 and later**: Quarantined  <br>- **Android Enterprise**: Quarantined  <br>  <br>- **iOS 8.0 and later**: Remediated \(by setting PIN\)  <br>- **macOS 10.11 and later**: Quarantined  <br>  <br>- **Linux**: Quarantined  <br>  <br>- **Windows**: Quarantined |
| **Email profile** | - **Android 4.0 and later**: Not applicable  <br>- **Samsung Knox Standard 4.0 and later**: Not applicable  <br>- **Android Enterprise**: Not applicable  <br>  <br>- **iOS 8.0 and later**: Quarantined  <br>- **macOS 10.11 and later**: Quarantined  <br>  <br>- **Linux**: Not applicable  <br>  <br>- **Windows**: Not applicable |
| **Jailbroken or rooted device** | - **Android 4.0 and later**: Quarantined \(not a setting\)  <br>- **Samsung Knox Standard 4.0 and later**: Quarantined \(not a setting\)  <br>- **Android Enterprise**: Quarantined \(not a setting\)  <br>  <br>- **iOS 8.0 and later**: Quarantined \(not a setting\)  <br>- **macOS 10.11 and later**: Not applicable  <br>  <br>- **Linux**: Not applicable  <br>  <br>- **Windows**: Not applicable |
| **Maximum OS version** | - **Android 4.0 and later**: Quarantined  <br>- **Samsung Knox Standard 4.0 and later**: Quarantined  <br>- **Android Enterprise**: Quarantined  <br>  <br>- **iOS 8.0 and later**: Quarantined  <br>- **macOS 10.11 and later**: Quarantined  <br>  <br>- **Linux**: See *Allowed Distros*  <br>  <br>- **Windows**: Quarantined |
| **Minimum OS version** | - **Android 4.0 and later**: Quarantined  <br>- **Samsung Knox Standard 4.0 and later**: Quarantined  <br>- **Android Enterprise**: Quarantined  <br>  <br>- **iOS 8.0 and later**: Quarantined  <br>- **macOS 10.11 and later**: Quarantined  <br>  <br>- **Linux**: See *Allowed Distros*  <br>  <br>- **Windows**: Quarantined |
| **PIN or password configuration** | - **Android 4.0 and later**: Quarantined  <br>- **Samsung Knox Standard 4.0 and later**: Quarantined  <br>- **Android Enterprise**: Quarantined  <br>  <br>- **iOS 8.0 and later**: Remediated  <br>- **macOS 10.11 and later**: Remediated  <br>  <br>- **Linux**: Quarantined  <br>  <br>- **Windows**: Remediated |
| **Windows health attestation** | - **Android 4.0 and later**: Not applicable  <br>- **Samsung Knox Standard 4.0 and later**: Not applicable  <br>- **Android Enterprise**: Not applicable  <br>  <br>- **iOS 8.0 and later**: Not applicable  <br>- **macOS 10.11 and later**: Not applicable  <br>  <br>- **Linux**: Not applicable  <br>  <br>- **Windows**: Quarantined |

Note

The Company Portal app enters the enrollment remediation flow when the user signs into the app and the device doesn't successfully check in with Intune for 30 days or more \(or the device is noncompliant due to a *Lost contact* compliance reason\). In this flow, Intune attempts to initiate a check-in one more time. If that check-in doesn't succeed, Intune issues a retire command to allow the user to re-enroll the device manually.

---

## Next steps

- [Create and deploy a device compliance policy](https://learn.microsoft.com/en-us/intune/device-security/compliance/create-policy) and review prerequisites
- [Create a software compliance policy for Windows devices](https://learn.microsoft.com/en-us/intune/device-security/compliance/software-compliance-policy-windows)
- [Monitor device compliance](https://learn.microsoft.com/en-us/intune/device-security/compliance/monitor-policy)
- [Third-party device compliance partners](https://learn.microsoft.com/en-us/intune/device-security/compliance/third-party-partners)
- [Common questions, issues, and resolutions with device policies and profiles in Microsoft Intune](https://learn.microsoft.com/en-us/intune/device-configuration/troubleshoot-device-profiles)
- [Reference for policy entities](https://learn.microsoft.com/en-us/intune/developer/data-warehouse/ref-policy) has information about the Intune Data Warehouse policy entities
