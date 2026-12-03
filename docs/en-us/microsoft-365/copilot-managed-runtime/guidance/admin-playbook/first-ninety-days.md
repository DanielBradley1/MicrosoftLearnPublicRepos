<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/first-ninety-days?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-11-25 -->

# Your first 90 days of Copilot Managed Runtime governance

This article in the Copilot Managed Runtime playbook for Microsoft 365 admins gives you a checklist for your first sitting, a phased plan for the first 90 days, and a recurring review rhythm. Use it to plan the work. It summarizes each task and where to do it, and it doesn't replace the detailed articles for each setting.

## Day-1 checklist

Work through the checklist in your first sitting. It takes roughly two hours. You need a Global Administrator, or a Power Platform Administrator working with a Billing Administrator.

| Task | Where |
| --- | --- |
| Confirm which admin roles you and your team hold. Move anyone who only needs visibility to a read-only role. | Microsoft Entra admin center or Microsoft 365 admin center, **Roles**. See [Roles and responsibilities](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/roles-responsibilities?view=o365-worldwide). |
| Review the governance model, core terms, and admin responsibilities. | [Playbook overview](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/overview?view=o365-worldwide), [day-0 defaults](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/day-zero?view=o365-worldwide), and [before you start](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/before-start?view=o365-worldwide) |
| If you already use Power Platform routing, review it first. Decide whether to scope routing to security groups or include all users. | Power Platform admin center, **Tenant settings** > **Environment routing**. See [Environment routing for Copilot Managed Runtime](https://learn.microsoft.com/en-us/power-platform/admin/default-environment-routing-copilot-managed-runtime). |
| Open the default environment group and review its four rules. | Microsoft 365 admin center, **Apps** > **Settings** > **Environment groups**. See [Review the default settings](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance?view=o365-worldwide#review-the-default-settings). |
| Decide who can build. Create a pilot Microsoft Entra security group and limit Copilot Studio app creation to it. | Microsoft 365 admin center, **Apps** > **Overview** > **Set up app creation spaces**. See [Scope access to Copilot Studio app creation with security groups](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/?view=o365-worldwide#scope-access-to-copilot-studio-app-creation-with-security-groups). |
| Confirm the CLI creation path is off \(the default\) unless you have a developer group ready. | Power Platform admin center, **Copilot** > **Settings** > **Managed apps**. See [Control whether apps can be created using the CLI](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance?view=o365-worldwide#control-whether-apps-can-be-created-using-the-cli). |
| Check the sharing controls. Decide your starting position on organization-wide and guest sharing. | Microsoft 365 admin center, **Apps** > **Settings** > **Environment groups** > **Sharing**. See [Configure sharing settings](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance?view=o365-worldwide#sharing-1). |
| Set up runtime cost guardrails. Turn on usage-based billing and create one spending policy for managed applications that covers all users. | Microsoft 365 admin center, **Copilot** > **Cost management**. See [Enable users to run apps](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/licensing-credits?view=o365-worldwide#enable-users-to-run-apps). |
| Run the audit test. Create, launch, and delete a test app, then find the events in Microsoft Purview audit search. | Microsoft Purview portal. See [Search and export app events](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/security-compliance?view=o365-worldwide#search-and-export-app-events). |
| Agree who owns what between Microsoft 365 admins, Power Platform admins, security, and finance. | Your team \(see [Before you start on Copilot Managed Runtime governance](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/before-start?view=o365-worldwide)\) |

Note

For background on the decisions in this checklist, see [Review and adjust the defaults for Copilot Managed Runtime governance](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/review-defaults?view=o365-worldwide).

## 30/60/90-day plan

The plan has three phases. Each phase has a goal, actions, and exit criteria that tell you when you're ready to move on. The recommendations suit a gradual rollout. Adjust them to your organization's size, risk tolerance, and existing policies.

### Days 0 to 30: Learn and pilot

The goal is to understand the defaults and run a small, safe pilot.

Actions:

- Complete the day-1 checklist.
- Pilot with 5 to 20 builders in one security group.
- Keep the default connector, content security policy, and sharing policies.
- [Create a health alert](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/alerts?view=o365-worldwide). Review **All apps** and alerts weekly.

Exit criteria:

- Pilot apps are running.
- The audit test passed.
- A spending policy is in place.

### Days 31 to 60: Harden exceptions and oversight

The goal is to create repeatable processes for exceptions.

Actions:

- Create an intake form for connector and content security policy exceptions.
- Test content security policy changes in report-only mode.
- Decide your guest and organization-wide sharing stance.
- Start the monthly exception review.

Exit criteria:

- The exception process is used at least once.
- Your sharing stance is documented.

### Days 61 to 90: Scale deliberately

The goal is to widen access.

Actions:

- Expand the creation security group in stages.
- Plan environment groups for team and organization apps if needed.
- Write the owner-change and offboarding process. Use [Manage the lifecycle of personal environments](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/personal-environments-lifecycle-copilot-managed-runtime?view=o365-worldwide) for handover steps.
- Report health, usage, and spend to leadership.
- Re-read the preview watch list in [Reference for Copilot Managed Runtime governance](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/reference?view=o365-worldwide).

Exit criteria:

- A wider audience is live.
- The operating rhythm is running.
- Leadership is briefed.

## Ongoing rhythm

After the first 90 days, review on the following schedule.

| How often | Task | Where |
| --- | --- | --- |
| Weekly | Review **All apps** for new apps, unexpected locations or groups, and unknown owners. Check triggered alerts. | Microsoft 365 admin center, **Apps** > **All apps** and **Monitor**. See [App inventory](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/inventory?view=o365-worldwide#app-inventory) and [Monitor the health of apps](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/visibility-monitoring?view=o365-worldwide). |
| Weekly | Review credit consumption against limits, and handle credit requests. | Microsoft 365 admin center, **Copilot** > **Cost management**. See [Monitor and adjust](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/licensing-credits?view=o365-worldwide#monitor-and-adjust). |
| Monthly | Review connector and content security policy exceptions, apps owned by people who left, and unused apps. Spot-check audit records. | Environment group rules, **All apps**, Microsoft Purview |
| Quarterly | Re-assess defaults, roles, spending limits, and the watch list. Check Microsoft Learn for changes. | This playbook and Microsoft Learn |

## Next step

[Reference help for common tasks](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/reference?view=o365-worldwide)
