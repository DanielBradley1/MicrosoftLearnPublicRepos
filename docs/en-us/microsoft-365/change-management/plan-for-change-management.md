<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/change-management/plan-for-change-management?view=o365-worldwide -->
<!-- Sitemap-Last-Modified: 2026-12-15 -->

# Modern change management for Microsoft 365 - Overview

Organizations now operate in an environment of continuous change. Managing continuous service change using traditional management models can be a challenge for IT admins trying to keep pace.

Microsoft is building modern change management solutions, so that IT admins can enable their organizations to proactively plan for change. By using AI enabled tools, admins can assess impact, prioritize work, and make informed decisions. Modern change management capabilities help IT admins manage risk, meet compliance requirements, and adopt Microsoft 365 features with confidence.

This model gives IT admins [configurable release options](#customize-your-organizations-release-experience-for-microsoft-365) to control rollout timing, an [enhanced Message center](#updated-message-center-interface) for clearer and more actionable communications, and two MCP \(Model Context Protocol\) Servers—[Microsoft Release Communications MCP Server](#microsoft-release-communications-mcp-server) and [Microsoft MCP Server for IT Admins](#microsoft-mcp-server-for-it-admins)—for AI-assisted change planning.

## Customize your organization's release experience for Microsoft 365

From the Microsoft 365 admin center, you can choose between various release options for Microsoft 365 updates, either during general availability or before general availability.

Important

Microsoft is retiring Targeted release for Microsoft 365 services in January 2027 for commercial clouds and February 2027 for government clouds.

As of November 2026, admins in commercial clouds can no longer add users to, remove users from, or otherwise modify Targeted release enrollment. This enrollment restriction takes effect in government clouds in January 2027. For more information, see [Plan for the retirement of Targeted release](https://learn.microsoft.com/en-us/microsoft-365/change-management/targeted-release-retirement?view=o365-worldwide).

Existing users Targeted release enrollments remain in effect until retirement. Microsoft 365 feature updates that currently use Targeted release will transition to Frontier, Standard release, and Deferred release. After retirement, users will receive feature updates according to their configured release preferences. Use Message center to stay informed about upcoming feature releases and changes. For more information, see [Configure Standard and Deferred release options for Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/change-management/configure-release-options?view=o365-worldwide).

### General availability

Microsoft thoroughly tests and validates all features and services before release.

**Standard release** delivers fully supported features to your organization at general availability \(GA\). Standard is the default release option, and Microsoft recommends it for most organizations. If you need to delay features for some users, you can choose Standard release for your organization and assign specific users to Deferred release.

**Deferred release** delays deferred-capable GA features for up to 30 days, giving admins additional preparation time. After 30 days, the features appear to your Deferred release users. If your organization has additional validation requirements, you can assign some or all users to Deferred release. You can identify deferred-capable features in the Message center. To test and validate changes before they reach your Deferred release users, add select users to Standard release so they receive deferred-capable feature updates earlier.

For more information about modern release options and how to configure them, see [Configure Standard and Deferred release options for Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/change-management/configure-release-options?view=o365-worldwide).

Important

For customers in GCC, GCC High, and DoD environments, Standard release and Deferred release are the supported release options following the retirement of Targeted release. Currently, Frontier isn't available in government cloud environments. Check this article for future updates regarding availability.

### Before general availability

As an IT admin, you can opt in to use features *before* general availability by assigning users to specific release audiences.

The **Microsoft Frontier program** gives organizations preview access to innovative and emerging features in Microsoft 365 before those features reach general availability. By opting in to Frontier program, IT administrators can evaluate new Copilot agents, test both non-AI and AI-powered experiences, determine readiness for broader deployment across their tenant, and provide feedback about Frontier feature capabilities to Microsoft.

The Frontier program supports early experimentation, but the features aren't fully supported, might change, and might not reach GA. They're intended for evaluation and readiness, not production use. Frontier features are preview and subject to change.

For more information on the Frontier program, see [Get started with the Microsoft Frontier program](https://learn.microsoft.com/en-us/microsoft-365/change-management/get-started-frontier?view=o365-worldwide).

## Updated Message center interface

The updated Message center experience helps you deliver timely, relevant, and actionable change communications. It provides:

- Launch-day announcements with brief summaries and links to supporting resources.
- A consistent post format that includes the change description, rollout timeline, affected users and platforms, recommended actions, and compliance considerations.

For more information, see [What's new in Message center](https://learn.microsoft.com/en-us/microsoft-365/change-management/message-center-updates?view=o365-worldwide) and [Message center in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/change-management/message-center?view=o365-worldwide).

## Microsoft Release Communications MCP Server

AI-enabled organizations use intelligent tooling to accelerate their internal processes. By integrating the Microsoft Release Communications \(MRC\) MCP Server with your AI tools, you can connect to the latest release information for updates on the [Microsoft Copilot Roadmap](https://www.microsoft.com/microsoft-365/roadmap), formerly known as the Microsoft 365 Roadmap and AI at Work Roadmap, and Azure Roadmap to create the infrastructure for AI-assisted reasoning over upcoming changes, priorities, and business impact.

For information on how to start using MRC MCP server, see [Get started with Release Communications MCP Server](https://learn.microsoft.com/en-us/microsoft-365/change-management/mrc-mcp?view=o365-worldwide).

## Microsoft MCP Server for IT Admins

Shift from passively reviewing service updates to actively reasoning over change data. With Microsoft MCP Server for IT Admins, you can give AI agents conversational, read-only access to your organization's Message center and Service Health Dashboard data. The server queries Microsoft Graph using your delegated permissions, so Microsoft Entra security, access controls, and compliance requirements stay in place.

Use Microsoft MCP Server for IT Admins to:

- Summarize tenant-relevant Message center posts through natural language
- Identify changes that affect your organization and determine actions to take
- Prioritize work by reasoning over change data without leaving your AI workflow

For more information, see [Overview of Microsoft MCP Server for IT Admins](https://learn.microsoft.com/en-us/graph/mcp-server/overview).

## Available workloads for modern change management

This is the first step in our modernization change management journey. Not all Microsoft 365 workloads are available in this new model. Existing and traditional change management tools and methodologies can still be used for these experiences.

| Modern change management | Traditional change management |
| --- | --- |
| - [Configure modern release options](https://learn.microsoft.com/en-us/microsoft-365/change-management/configure-release-options?view=o365-worldwide)  <br>- [Modern release options FAQ](https://learn.microsoft.com/en-us/microsoft-365/change-management/release-options-faq?view=o365-worldwide)  <br>- [Release Communications MCP server](https://learn.microsoft.com/en-us/microsoft-365/change-management/mrc-mcp?view=o365-worldwide)  <br>- [What's new in Message Center](https://learn.microsoft.com/en-us/microsoft-365/change-management/message-center-updates?view=o365-worldwide)  <br>- [Get started with Frontier](https://learn.microsoft.com/en-us/microsoft-365/change-management/get-started-frontier?view=o365-worldwide)  <br>- [Microsoft Copilot Roadmap](https://learn.microsoft.com/en-us/microsoft-365/change-management/roadmap?view=o365-worldwide) | - [Set up the Standard or Targeted release options](https://learn.microsoft.com/en-us/microsoft-365/change-management/release-options-in-office-365?view=o365-worldwide)  <br>- [Plan for the retirement of Targeted release](https://learn.microsoft.com/en-us/microsoft-365/change-management/targeted-release-retirement?view=o365-worldwide)  <br>- [Microsoft 365 change guide - Microsoft 365 Apps](https://learn.microsoft.com/en-us/microsoft-365-apps/best-practices/microsoft-365-change-guide)  <br>- [Stay on top of changes](https://learn.microsoft.com/en-us/microsoft-365/change-management/stay-on-top-of-updates?view=o365-worldwide) |

## Communication channels for Microsoft 365 updates

The following table shows various communication channels we have that you can use to help manage change:

| Communication channel | Description | Documentation |
| --- | --- | --- |
| Microsoft Copilot Roadmap | - Understand what features are coming, when they're expected to release, and which environments they apply to.  <br>- Provides early planning signals that complement Message center announcements and supports proactive change management across Microsoft 365. | [Microsoft Copilot Roadmap](https://www.microsoft.com/microsoft-365/roadmap) |
| Message center | - Learn about official service announcements and feature changes.  <br>- Read these messages in the Microsoft 365 admin center, the admin mobile app, or receive a weekly digest in email.  <br>- Share these messages with others in your organization when you see a message someone else should act on. | [Message center in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/change-management/message-center?view=o365-worldwide) |

## Related articles

[Get started with the Microsoft Release Communications MCP Server](https://learn.microsoft.com/en-us/microsoft-365/change-management/mrc-mcp?view=o365-worldwide)

[Overview of Microsoft MCP Server for IT Admins - Microsoft Graph](https://learn.microsoft.com/en-us/graph/mcp-server/overview)

[Configure modern release options for Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/change-management/configure-release-options?view=o365-worldwide)

[Release options FAQ](https://learn.microsoft.com/en-us/microsoft-365/change-management/release-options-faq?view=o365-worldwide)

[Get started with Microsoft Frontier program](https://learn.microsoft.com/en-us/microsoft-365/change-management/get-started-frontier?view=o365-worldwide)

[What's new in Message center](https://learn.microsoft.com/en-us/microsoft-365/change-management/message-center-updates?view=o365-worldwide)
