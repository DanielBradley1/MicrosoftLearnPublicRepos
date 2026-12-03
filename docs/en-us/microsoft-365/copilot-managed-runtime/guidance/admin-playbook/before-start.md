<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/before-start?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-11-25 -->

# Before you start on Copilot Managed Runtime governance

Copilot Managed Runtime uses your existing Microsoft 365 and Power Platform admin roles. Before you change any settings, confirm who holds which role, agree who owns each governance decision, and know which admin center to use for each task. This article is for Microsoft 365 admins who are new to Power Platform.

## Admin roles and access

Governance roles for Copilot Managed Runtime have one of two kinds of access:

- **Manage**: View apps and change settings, including governance and security policies, alerts, and how apps are shared.
- **Read only**: View apps, their components, and their health, but not change anything.

Cost management uses a [separate set of roles](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/roles-responsibilities?view=o365-worldwide#roles-for-licensing-and-copilot-credits), listed in the same table. The following table shows each role and where it applies.

| Role | Access | Where it applies | Notes |
| --- | --- | --- | --- |
| Power Platform Administrator | Manage | Microsoft 365 admin center \(**Apps** only\) and Power Platform admin center | Full view, block, and delete. Microsoft 365 admin staff should request this role be added to their profile so they can govern Copilot Managed Runtime effectively. |
| Global Administrator | Manage | Microsoft 365 admin center and Power Platform admin center | Same management access as Power Platform Administrator. If you already use this role to run Microsoft 365, you don't need another role. |
| Billing Administrator | Cost | Microsoft 365 admin center | Turns on usage-based billing and creates spending policies. Global Administrator can also do this. |
| AI Administrator | Read only | Microsoft 365 admin center | Read-only access to Copilot Managed Runtime apps and settings. Can edit existing spending policies but can't create new ones. |
| AI Reader, Global Reader | Read only | Microsoft 365 admin center | View apps, components, health, and consumption. |

For the current list of roles, see [Roles and responsibilities](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/roles-responsibilities?view=o365-worldwide).

## Recommended least-privilege approach

Follow least privilege: start people with read-only access, and grant Manage access only when their job requires it.

- Give Power Platform Administrator or Global Administrator to the small group of people who configure and govern apps.
- Give AI Reader or Global Reader to compliance reviewers and others who need visibility only.

Tip

Ensure at least one person holds the Power Platform Administrator or Global Administrator role. Those roles are the Manage roles for Copilot Managed Runtime.

## Who owns what

Agree on who owns each governance decision before you change settings. The following *RACI* table is a suggested starting point. In smaller organizations, one person or team often covers several columns.

The letters mean: R = Responsible \(does the work\), A = Accountable \(makes the final decision\), C = Consulted, I = Informed.

| Activity | Power Platform Administrator | Billing Administrator | AI Administrator | Security Administrator | AI Reader / Global Reader |
| --- | --- | --- | --- | --- | --- |
| Decide who can build | A/R | R | C | C | I |
| Routing and environment groups | A/R | I | I | C | I |
| Connector and content security exceptions | R | I | I | A | I |
| Sharing and guest policy | A/R | I | I | C | I |
| Audit review | C | I | I | A/R | I |
| Spending policy and credits | I | A/R | R | I | I |
| Inventory and Monitor | A/R | I | I | C | I |
| Code and release boundary | A/R | I | I | R | I |

Note

Global Administrator can do everything in this table, so treat it as a fallback and assign the narrowest role that does the job.

## Where to manage Copilot Managed Runtime

You manage Copilot Managed Runtime from two admin centers. Most tasks start in the Microsoft 365 admin center. The Power Platform admin center shows the same apps and environment groups alongside your other Power Platform resources, and it has a few controls that aren't yet available in the Microsoft 365 admin center.

Changes to environment groups appear in both admin centers. For example, the **Environment groups** page in the Microsoft 365 admin center shows the same information as the **Environment routing** panel in the Power Platform admin center.

| Task | Microsoft 365 admin center | Power Platform admin center |
| --- | --- | --- |
| [View all Copilot Managed Runtime apps](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/inventory?view=o365-worldwide) | **Apps** > **All apps** | **Manage** > **Inventory**. Filter **Item type** to Copilot Managed Runtime. The app's environment details are available only here. |
| [Review or edit the default environment group and its rules](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance?view=o365-worldwide) \(routing, connectors and MCP servers, sharing, content security policy\) | **Apps** > **Settings** > **Environment groups** | **Manage** > **Environment groups** > **Rules** |
| [Runtime spending policies and credits](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/licensing-credits?view=o365-worldwide) | **Copilot** > **Cost management** | Not available |
| Allow [CLI creation](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance?view=o365-worldwide#control-whether-apps-can-be-created-using-the-cli) or [external artifact deployment](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance?view=o365-worldwide#configure-external-artifact-deployment) | Not available | **Copilot** > **Settings** > **Managed apps**, or an environment group rule |
| [Advanced connector policy details and configuration](https://learn.microsoft.com/en-us/power-platform/admin/advanced-connector-policies#environment-group-configuration) | Partly visible | Fully available under **Manage** > **Environment groups** |

## Next step

[Review and adjust the governance defaults](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/review-defaults?view=o365-worldwide)
