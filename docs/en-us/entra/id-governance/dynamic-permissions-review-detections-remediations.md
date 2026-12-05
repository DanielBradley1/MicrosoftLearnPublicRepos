<!-- Source: https://learn.microsoft.com/en-us/entra/id-governance/dynamic-permissions-review-detections-remediations -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# View detections and remediations \(Preview\)

As an Identity Governance Administrator, you can see results of dynamic permission detection of non-human identities across resources in a catalog in Microsoft Entra ID Governance. You can then select an identity to view more detection details, including the planned remediation action and remediation status.

This feature focuses on overpermissioned non-human identities. For viewing the discovered users and groups in applications, see [Discover identities in target applications with account discovery](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-to-account-discovery).

## Prerequisites

### Licensing

Dynamic permissions is in preview and capabilities are subject to change. Licensing requirements for dynamic permissions have not yet been announced. During preview, dynamic permissions for agent identities requires one of the following license plans:

- **Microsoft 365 E7**, which includes Agent 365 and Microsoft Entra Suite.

### Resource setup

Before viewing detections, you will need to

- Have one or more resource in the catalog already set up for permission remediation.
- Optionally, configured [separation of duties rules for non-human identities](https://learn.microsoft.com/en-us/entra/id-governance/dynamic-permissions-manage-separation-duties).

If you're getting started, see [Tutorial: Mitigate permission risk of agents in Snowflake with Microsoft Entra dynamic permissions](https://learn.microsoft.com/en-us/entra/id-governance/tutorial-dynamic-permissions-prevent-excessive-permissions).

## View detections and remediations

To see detections and remediation details for the resources in a catalog, follow these steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [Identity Governance Administrator](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#identity-governance-administrator).
2. Browse to **ID Governance** > **Dynamic permissions \(preview\)**.
3. Select **Detections**.
4. Select a catalog which has the desired resources:

   - If you're visiting **Detections** for the first time, select a catalog when prompted.
   - If you've already selected a catalog and want to see the detections from another catalog, select **Change catalog**, and then select the other catalog.

5. The detections are shown for each identity in a resource impacted by a rule. Select an identity to view the detection details, including the planned remediation action and remediation status, if configured.

   [![Screenshot of the Detections page showing an identity's risk categories, resource, and remediation status.](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-review-detections-remediations/view-detections.png)](https://learn.microsoft.com/en-us/entra/id-governance/media/dynamic-permissions-review-detections-remediations/view-detections-expanded.png#lightbox)
