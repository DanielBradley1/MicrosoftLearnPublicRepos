<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/foundations/microsoft-365-platform-overview?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# What is Microsoft 365?

Microsoft 365 is a cloud platform that combines productivity apps, collaboration experiences, identity services, endpoint management, security controls, and compliance capabilities into a single tenant-based environment. As an IT admin, you don't manage servers and datacenter infrastructure. You manage how Microsoft 365 is configured, secured, and experienced by people in your organization.

This article provides the architectural and operational overview of Microsoft 365: how the platform is structured, what services it includes, what admins control, and how to approach management work across the lifecycle.

## Platform architecture

Microsoft 365 operates as two layers with distinct ownership boundaries.

![Diagram showing the Microsoft 365 architecture: Microsoft's global platform layer containing services such as Teams, Exchange Online, SharePoint, Defender, Intune, and Entra ID, and the organizational tenant layer containing users, devices, policies, and data.](https://learn.microsoft.com/en-us/microsoft-365/foundations/media/microsoft-365-platform-overview/m365-service-boundary-reference.svg?view=o365-worldwide)

| Layer | Owned and operated by | What it contains |
| --- | --- | --- |
| **Microsoft's global platform** | Microsoft | Datacenter infrastructure, service availability, platform updates, compliance certifications, and the underlying global network |
| **Your tenant** | Your organization | Users, groups, devices, policies, configurations, and organizational data |

Microsoft secures and runs the underlying platform. Your organization controls tenant configuration, access, security posture, and service governance.

## Your tenant and control plane

A **tenant** is your organization's dedicated, isolated instance of Microsoft 365. It includes:

- A unique tenant ID and primary domain \(for example, *contoso.onmicrosoft.com* and custom domains\)
- Your user accounts, groups, and roles
- Devices and app registrations
- Policies and service configurations
- Organizational data

All admins in your organization operate against the same tenant. The Microsoft 365 admin center and specialized admin portals are management surfaces for that shared environment.

## Service categories in Microsoft 365

Microsoft 365 capabilities are delivered through services. Which services are available in your tenant depends on your purchased plan and assigned licenses. For full plan and licensing guidance, see [Microsoft 365 subscription models](https://learn.microsoft.com/en-us/microsoft-365/commerce/plan-subscription-model-reference?view=o365-worldwide).

### Productivity apps

| Service | Description |
| --- | --- |
| **Microsoft 365 Apps** | Always up-to-date desktop apps including Word, Excel, PowerPoint, Outlook, and OneNote \(plus Access and Publisher on PC\). |
| **Web apps** | Browser-based app experiences that don't require local installation. |
| **OneDrive** | Personal cloud storage and file synchronization for each user. |

### Communication and collaboration

| Service | Description |
| --- | --- |
| **Microsoft Teams** | Chat, meetings, calling, and team collaboration workspaces. |
| **Exchange Online** | Enterprise email, calendaring, and contacts. |
| **SharePoint Online** | Team sites, intranet content, and document collaboration. |
| **Viva suite** | Employee experience capabilities for communications, insights, learning, and engagement \(included in select plans or available as add-ons\). |

### Security and compliance

| Service | Description |
| --- | --- |
| **Microsoft Defender** | Threat protection across endpoints, email, identities, and cloud apps. |
| **Microsoft Purview** | Data governance, information protection, compliance, and eDiscovery capabilities. |
| **Microsoft Intune** | Cloud endpoint management, app protection, and device compliance enforcement. |

### Identity and access

| Service | Description |
| --- | --- |
| **Microsoft Entra ID** | Identity platform for authentication, SSO, user and group management, and conditional access integration. |
| **Microsoft Entra ID P1/P2** | Advanced identity governance, risk-based policies, and privileged access capabilities in higher tiers or add-ons. |

### AI and automation

| Service | Description |
| --- | --- |
| **Microsoft 365 Copilot** | AI assistance across Microsoft 365 apps and experiences \(add-on licensing\). |
| **Power Platform** | Low-code tools for apps, workflow automation, and analytics. |

## How Microsoft 365 services are delivered

Microsoft 365 services are cloud-native and Microsoft-managed:

- No on-premises infrastructure required for core service hosting
- Continuous updates and security fixes from Microsoft
- Global accessibility across supported device platforms
- Compliance certifications maintained by Microsoft for the platform baseline

For authoritative technical scope and feature availability by service, see [Microsoft 365 and Office 365 service descriptions](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-service-descriptions-technet-library).

## The role of the IT admin

In Microsoft 365, the IT admin role shifts from infrastructure maintenance to identity, policy, security, and experience design.

| Admin responsibility | What it means in practice |
| --- | --- |
| **Identity** | Manage user accounts, groups, and administrative roles through Microsoft Entra. |
| **Access** | Apply license assignments and access policies that define who can use which services and under what conditions. |
| **Devices** | Enroll and manage endpoints through Intune, then enforce compliance requirements before access is granted. |
| **Configuration** | Configure workload settings such as Teams policies, Exchange mail flow, SharePoint governance, and retention settings. |
| **Security** | Monitor and respond to incidents across identity, endpoints, collaboration, and data using Defender and Purview capabilities. |
| **Experience** | Shape user experience through defaults, collaboration settings, and organization-wide service controls. |

## Security as a foundational model

Microsoft 365 is designed around Zero Trust principles:

- Verify explicitly
- Use least privilege
- Assume breach

Admins operationalize this model in the tenant by implementing:

- Multifactor authentication and conditional access
- Device compliance and app protection policies
- Data protection and data loss prevention controls
- Threat detection and incident response workflows

Microsoft secures the platform infrastructure, and your organization secures tenant configuration and operations.

## Admin centers and management surfaces

The **Microsoft 365 admin center** is the primary portal for organization-wide administration. Specialized portals provide deeper controls for specialized service domains. The following table offers an example of where Microsoft 365 services may be administered, based on scope.

| Portal | Primary management scope |
| --- | --- |
| [Microsoft 365 admin center](https://admin.microsoft.com) | Users, licenses, billing, org settings, and service health |
| [Microsoft Entra admin center](https://entra.microsoft.com) | Identities, groups, access policies, and app registrations |
| [Microsoft Intune admin center](https://intune.microsoft.com) | Device enrollment, compliance, app deployment, and endpoint policies |
| [Microsoft Purview portal](https://compliance.microsoft.com) | Information protection, retention, compliance management, and eDiscovery |
| [Microsoft Defender portal](https://security.microsoft.com) | Security posture, incidents, alerts, and investigation workflows |
| [Teams admin center](https://admin.teams.microsoft.com) | Meetings, calling, messaging, and Teams app governance |

For scale and automation, use Microsoft Graph APIs and Microsoft Graph [PowerShell](https://learn.microsoft.com/en-us/microsoft-365/powershell/why-you-need-to-use-microsoft-365-powershell?view=o365-worldwide).

## Related content

- [Microsoft 365 foundations](https://learn.microsoft.com/en-us/microsoft-365/foundations/?view=o365-worldwide)
- [About admin roles](https://learn.microsoft.com/en-us/microsoft-365/admin-center/about-admin-roles?view=o365-worldwide)
