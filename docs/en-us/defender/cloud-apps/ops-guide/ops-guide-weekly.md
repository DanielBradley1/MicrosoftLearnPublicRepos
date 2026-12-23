<!-- Source: https://learn.microsoft.com/en-us/defender-cloud-apps/ops-guide/ops-guide-weekly -->
<!-- Sitemap-Last-Modified: 2026-06-14 -->

# Weekly operational guide - SaaS security in Microsoft Defender

This article lists weekly operational activities that we recommend you perform with Microsoft Defender.

## Review SaaS security posture management

**Where**: In the [Microsoft Defender portal](https://security.microsoft.com), select **Secure Score**.

**Persona**: Security and Compliance administrators, SOC analysts

SaaS Security Posture Management \(SSPM\) capabilities in Defender enable you to get deeper visibility, automatically identify SaaS app misconfigurations, and help you remediate those misconfigurations to improve your organizational security.

Defender SSPM features contribute to Microsoft Secure Score so that security teams can review SaaS security posture alongside other security recommendations.

To view Secure Score recommendations per product, in Microsoft Defender XDR, select **Secure Score** > **Recommended actions**, and group the list by **Product**.

## Check app connectors, log collectors, and SIEM agent health

**Where**: In the [Microsoft Defender portal](https://security.microsoft.com), select **Settings > Cloud apps**.

**Persona**: Security and Compliance administrators, SOC analysts

System alerts are raised when a connector, agent, or log collector fails and it's impossible to send a notification to a Defender administrator. We recommend checking for system alerts regularly to monitor the health of your app connectors, log collectors, and SIEM agents.

If you're using a SIEM agent, system alerts can be sent directly to your SIEM system. In Microsoft Defender XDR, select **Settings > Cloud apps > System > SIEM Agents**, and [configure your SIEM agent](https://learn.microsoft.com/en-us/defender-cloud-apps/siem). In the **Data Types** section, select **Alerts**, and make sure the **Alert type filter** contains system alerts.

We also recommend reviewing the following settings to ensure that they're correct and up to date:

| Status to check | Where to check in the Defender portal |
| --- | --- |
| **App connectors** | **Settings > Cloud apps > Connected apps > App Connectors** |
| **Conditional Access App Control apps** | **Settings > Cloud apps > Connected apps > Conditional Access App Control apps** |
| **Automatic log upload** | **Settings > Cloud apps > Cloud Discovery > Automatic log upload** |
| **API tokens** | **Settings > Cloud apps > System > API tokens** |

For more information, see:

- [Connect apps to get visibility and control with SaaS security in Microsoft Defender](https://learn.microsoft.com/en-us/defender-cloud-apps/enable-instant-visibility-protection-and-governance-actions-for-your-apps)
- [Protect apps with SaaS security conditional access app control in Microsoft Defender](https://learn.microsoft.com/en-us/defender-cloud-apps/proxy-intro-aad)
- [Configure automatic log upload for continuous reports](https://learn.microsoft.com/en-us/defender-cloud-apps/discovery-docker)
- [Managing API tokens](https://learn.microsoft.com/en-us/defender-cloud-apps/api-authentication)

## Track new changes in Microsoft Defender XDR

**Where**: In the Microsoft 365 admin center, select **Health > Message center**

**Persona**: Security administrators

The Microsoft 365 **Message center** helps you to keep track of upcoming changes, including new features, planned maintenance, or other important announcements that might affect your Defender environment.

For more information, see [Track new and changed features in the Microsoft 365 Message center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/message-center).

## Review the governance log

**Where**: In the [Microsoft Defender portal](https://security.microsoft.com), under **Cloud apps**, select **Governance log**.

**Persona**: Security and Compliance administrators

The Governance log provides a status record of each task that you configure Defender to run, including both manual and automatic tasks. These tasks include tasks configured in policies, governance actions that you set on files and users, and any other action you set Defender to take.

For more information, see [Governing connected apps](https://learn.microsoft.com/en-us/defender-cloud-apps/governance-actions).

## Related content

[SaaS security operational guide in Microsoft Defender](https://learn.microsoft.com/en-us/defender-cloud-apps/ops-guide/ops-guide)
