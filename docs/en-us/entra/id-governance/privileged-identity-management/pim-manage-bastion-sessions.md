<!-- Source: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-manage-bastion-sessions -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Monitor and disconnect Azure Bastion sessions in PIM \(Preview\)

Use Microsoft Entra Privileged Identity Management \(PIM\) to find active Azure Bastion sessions in an Azure subscription or resource group and disconnect a selected session.

Session Management in PIM is in preview and supports RDP and SSH sessions.

## Prerequisites

- Microsoft Entra ID Governance licensing is required for Session Management. See [Microsoft Entra ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals).
- A deployed Azure Bastion host and an active session in the scope you want to manage. For deployment, see [Deploy Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/quickstart-host-portal).
- The **Network Contributor** role on the resource group containing the Azure Bastion host, for viewing and disconnecting sessions.

## Find and disconnect a session

Find the session before you disconnect it so that you act on the intended user and Azure Virtual Machine.

1. Sign in to the [Azure portal](https://portal.azure.com).
2. Open **Privileged Identity Management**, select **Azure resources**, and select the Azure subscription or resource group you want to manage.
3. Under **Activity**, select **Session Management \(Preview\)**.
4. Search for the user, Azure Virtual Machine, Bastion host, protocol, or IP address.

   [![Screenshot of Session Management with an active SSH session selected and the Disconnect action available.](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/media/pim-manage-bastion-sessions/session-management-active-session.png)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/media/pim-manage-bastion-sessions/session-management-active-session.png#lightbox)
5. Select the session, and then select **Disconnect**.

   In the confirmation dialog, select **Disconnect** to confirm, or **Cancel** to keep the session connected.

   After a successful disconnection, the session automatically disappears from the list.
6. Optional: Select **Refresh** to reload the session list. Use **Load more** to scan additional hosts.

Selecting **Disconnect** ends the selected Azure Bastion connection without deactivating the user’s role assignments. The user can reconnect if they still meet the connection requirements. For more information, see [Azure Bastion session monitoring and management](https://learn.microsoft.com/en-us/azure/bastion/session-monitoring).

## Related content

- [Connect to an Azure Virtual Machine from My Access](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-connect-virtual-machine-my-access).
- [View activity and audit history for Azure resource roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/azure-pim-resource-rbac).
