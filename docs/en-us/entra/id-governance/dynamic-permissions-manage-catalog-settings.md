<!-- Source: https://learn.microsoft.com/en-us/entra/id-governance/dynamic-permissions-manage-catalog-settings -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Manage dynamic permissions settings for a catalog

As an Identity Governance Administrator, you can enable or disable dynamic permissions remediation for a catalog in Microsoft Entra ID Governance. This article describes how to change the **Permission remediation** setting in the Microsoft Entra admin center.

For more information about dynamic permissions and its permission remediation capabilities, see [What is dynamic permissions?](https://learn.microsoft.com/en-us/entra/id-governance/dynamic-permissions-overview).

Permission remediation is available for specific resources in a catalog. If you're getting started, see [Tutorial: Mitigate permission risk of agents in Snowflake with Microsoft Entra dynamic permissions](https://learn.microsoft.com/en-us/entra/id-governance/tutorial-dynamic-permissions-prevent-excessive-permissions).

## Prerequisites

Dynamic permissions is in preview and capabilities are subject to change. Licensing requirements for dynamic permissions have not yet been announced. During preview, dynamic permissions for agent identities requires one of the following license plans:

- **Microsoft 365 E7**, which includes Agent 365 and Microsoft Entra Suite.

## Enable dynamic permissions remediation for a catalog

Important

Each application has its own 90-day reporting period, starting when permission remediation is configured for the application in a catalog with permission remediation enabled. During this period, dynamic permissions reports detections and planned remediation actions without automatically applying them.

Microsoft is developing a capability to approve exceptions for individual detections, preventing remediation for those detections. Automatic transitions from reporting to remediation won't begin until this capability is available.

To enable permission remediation for a catalog, complete the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [Identity Governance Administrator](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#identity-governance-administrator).
2. Browse to **ID Governance** > **Dynamic permissions \(preview\)**.
3. Select **Resources**, and then select **Enable dynamic permissions**.

   [![Screenshot of the Dynamic permissions Resources page with the Enable dynamic permissions button highlighted.](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-manage-catalog-settings/enable-dynamic-permissions.png)](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-manage-catalog-settings/enable-dynamic-permissions.png#lightbox)
4. Select the catalog for which you want to enable permission remediation.
5. Confirm the catalog has the correct resources, and set **Permission remediation** to **Enabled**.
6. Select **Enable dynamic permissions**.

   [![Screenshot of permission remediation enabled for a catalog with the final Enable dynamic permissions button highlighted.](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-manage-catalog-settings/confirm-enable-dynamic-permissions.png)](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-manage-catalog-settings/confirm-enable-dynamic-permissions.png#lightbox)

## Disable dynamic permissions remediation for a catalog

To disable permission remediation for a catalog, complete the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [Identity Governance Administrator](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#identity-governance-administrator).
2. Browse to **ID Governance** > **Entitlement management**.
3. Select **Catalogs**.
4. Select the catalog for which you want to disable dynamic permissions capabilities.
5. Select **Edit**.
6. Change **Permission remediation** from **Enabled** to **Disabled**.

   [![Screenshot of catalog settings with the Permission remediation setting highlighted in the Disabled state.](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-manage-catalog-settings/disable-permission-remediation.png)](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-manage-catalog-settings/disable-permission-remediation.png#lightbox)
7. Select **Save**.
