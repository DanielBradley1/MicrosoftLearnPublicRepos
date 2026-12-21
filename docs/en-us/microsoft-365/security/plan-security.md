<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/security/plan-security?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Microsoft 365 Security overview

Modern organizations operate in a complex environment of cloud services, devices, identities, and data. Protecting this environment requires an integrated approach that spans security operations, data governance, identity, and endpoint management.

Microsoft Security provides a unified platform that helps organizations prevent, detect, and respond to threats; protect sensitive data; and manage identities, devices, and access across multicloud and multiplatform environments.

This article introduces and summarizes the core security workloads and capabilities in Microsoft 365 at a high level. Use the summaries in the following sections to orient yourself. For more information on the respective Microsoft 365 security products, follow the links in each section to dedicated security documentation maintained by Microsoft Security, where you can continue deeper exploration.

## The Microsoft Security platform

Microsoft Security sits at the center of a unified platform with capabilities that extend across three pillars:

- **Security** capabilities focus on protecting against threats and enabling security operations through integrated detection, investigation, and response capabilities.
- **Compliance & Privacy** capabilities focus on protecting sensitive data, managing risk, and meeting regulatory requirements.
- **Identity & Management** capabilities focus on securing access and managing devices and endpoints. These capabilities also support Zero Trust by continuously validating identity and access.

Microsoft Security solutions are designed to work across:

- **Multiplatform environments** \(Windows, macOS, iOS, Android, Linux\). For example, [Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint) delivers unified threat prevention, detection, and response capabilities across Windows, macOS, Linux, iOS, and Android devices, so security teams can manage and investigate threats from a single, centralized experience.
- **Multicloud environments** \(Microsoft Azure and third-party clouds\). For example, [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) provides a unified cloud-native application protection platform \(CNAPP\) that delivers visibility into security posture, applies consistent policies, and protects workloads across cloud providers and on-premises resources.

This integrated approach helps your organization reduce complexity, improve visibility, and respond more quickly to evolving threats.

## Built-in security capabilities in all Microsoft 365 plans

All Microsoft 365 plans include foundational security capabilities that help protect users, email, and collaboration workloads, as described in the following table:

| Built-in protection | Description |
| --- | --- |
| **[Anti-malware protection](https://learn.microsoft.com/en-us/defender-office-365/anti-malware-protection-about)** | Anti-malware protection is integrated across services, providing consistent defense for email and stored content.  <br>- Scan attachments and files across Microsoft 365 workloads  <br>- Block known malware and suspicious content  <br>- Help prevent malicious files from reaching users |
| **[Anti-spam protection](https://learn.microsoft.com/en-us/defender-office-365/anti-spam-protection-about)** | Anti-spam protection relies on continuously updated threat intelligence to reduce risk across the organization.  <br>- Identify and filter spam and bulk email  <br>- Detect phishing attempts and malicious links  <br>- Help protect against spoofed or impersonated senders |
| **[Anti-phishing protection](https://learn.microsoft.com/en-us/defender-office-365/anti-phishing-protection-about)** | Anti-phishing protection helps protect your organization against phishing threats.  <br>- Spoof intelligence and sender controls to manually allow or block senders  <br>- Policies to manage spoof detection behavior, unauthenticated sender indicators, and actions for messages that fail DMARC checks  <br>- Enhanced email authentication \(SPF, DKIM, DMARC\) combined with advanced signals to detect and block spoofed messages |

Built-in capabilities in Microsoft 365 provide a foundational level of protection that all organizations can build upon. For more information, see [Built-in security features for all cloud mailboxes](https://learn.microsoft.com/en-us/defender-office-365/eop-about).

## Baseline security mode

Baseline security mode in Microsoft 365 is a set of recommended, secure-by-default security configurations that you can manage centrally in the [Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin-center/admin-center-overview?view=o365-worldwide). It helps protect your organization by addressing common risks, such as unsafe user practices, insecure accounts, and misconfigured collaboration settings across core services. These services include Microsoft 365 apps, SharePoint and OneDrive, Teams, Exchange Online, and Microsoft Entra. By bringing together settings that were previously scattered or available only through PowerShell, Baseline security mode gives administrators a unified way to review, enable, and manage baseline protections.

Baseline security mode is flexible and deployable in phases. You can evaluate each setting individually, run impact reports to understand how changes might affect users or dependencies, and then enable settings gradually. This approach allows your organization to move toward a strong baseline security posture without disrupting business operations, while still ensuring consistent protection and improved resilience against threats.

For more information, see [Baseline security mode settings](https://learn.microsoft.com/en-us/microsoft-365/baseline-security-mode/baseline-security-mode-settings).

## Advanced security capabilities in Microsoft services

Depending on the services your Microsoft 365 plan includes, advanced security capabilities are available, as summarized in the following table:

| Pillar | Service | Capabilities |
| --- | --- | --- |
| **Security** | **[Microsoft Defender](https://learn.microsoft.com/en-us/defender/)**  <br>A unified security platform that helps organizations prevent, detect, and respond to threats across endpoints, identities, email, applications, and cloud environments. | - Protection against malware, phishing, and other cyber threats across devices and workloads  <br>- Integrated threat signals across domains to build a comprehensive view of attacks  <br>- Recommendations to continuously improve an organization's security posture |
| **Security** | **[Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview)**  <br>A cloud-native SIEM solution integrates with Microsoft Defender to provide a unified security operations experience, helping organizations correlate signals and respond more efficiently to threats. | - Data collection and analysis across users, devices, applications, and infrastructure  <br>- Threat detection using analytics and AI  <br>- Ability to investigate and respond to incidents at scale |
| **Compliance & Privacy** | **[Microsoft Purview](https://learn.microsoft.com/en-us/purview/purview)**  <br>A platform that combines data security, governance, and compliance solutions into a single platform that helps organizations secure data across hybrid and multicloud environments. | - Data loss prevention \(DLP\)  <br>- Information protection  <br>- Sensitivity labeling  <br>- Insider risk management  <br>- Data lifecycle management  <br>- eDiscovery  <br>- Auditing |
| **Compliance & Privacy** | **[Microsoft Priva](https://learn.microsoft.com/en-us/privacy/priva/priva-overview)**  <br>Part of the Microsoft Purview family, Microsoft Priva focuses on [privacy risk management](https://learn.microsoft.com/en-us/privacy/priva/risk-management). Microsoft Priva enables organizations to proactively manage privacy risks and meet evolving privacy regulations. | - Identification and reduction of privacy risks, such as data overexposure  <br>- Insight into how personal data is collected and used  <br>- Automated subject rights requests |
| **Identity & Management** | **[Microsoft Entra](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra)**  <br>A comprehensive identity and access management solution that supports secure access from any location and helps enforce least-privilege access. | - Authentication and multi-factor authentication  <br>- Conditional Access  <br>- Identity governance and lifecycle management  <br>- Secure access to cloud and on-premises resources |
| **Identity & Management** | **[Microsoft Intune](https://learn.microsoft.com/en-us/intune/fundamentals/what-is-intune)**  <br>A cloud-based endpoint management solution that helps organizations manage both corporate-owned and personal devices and control access to resources based on device compliance. | - Mobile device and application management \(MDM/MAM\)  <br>- Device compliance and policy enforcement  <br>- Integration with Microsoft Defender and Conditional Access |

For more information about these and other security services, see the following articles:

- [Microsoft security services](https://learn.microsoft.com/en-us/security/zero-trust/security-platform)
- [Discover, protect, and govern AI apps and data](https://learn.microsoft.com/en-us/security/security-for-ai/) \(if you're planning to use AI tools in your environment\)

## Unified protection across your environment

Microsoft Security services work together as a unified platform that brings together prevention, detection, investigation, and response capabilities across your organization. Through the Microsoft Defender portal, services such as Microsoft Defender XDR, Microsoft Sentinel, and Microsoft Defender for Cloud integrate into a single experience. Security teams can monitor and protect identities, endpoints, email, and cloud workloads from one location. This unified approach helps correlate signals across services, reduce complexity, and provide end‑to‑end visibility into threats across your environment.

For more information, see [Unified security operations in the Microsoft Defender portal](https://learn.microsoft.com/en-us/unified-secops/overview-unified-security).

## Next steps

To continue learning:

- [See learning paths and other resources at Microsoft Security](https://learn.microsoft.com/en-us/security/)
- [Learn more about built-in protection for all cloud maiboxes](https://learn.microsoft.com/en-us/defender-office-365/eop-about)
- [Baseline security mode settings](https://learn.microsoft.com/en-us/microsoft-365/baseline-security-mode/baseline-security-mode-settings)
- [Planning guidance for unified security operations in the Microsoft Defender portal](https://learn.microsoft.com/en-us/unified-secops/overview-plan)
