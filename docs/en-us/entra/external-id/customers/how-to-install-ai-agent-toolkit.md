<!-- Source: https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-install-ai-agent-toolkit -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Install the Microsoft Entra External ID agent toolkit

Install the Microsoft Entra External ID agent toolkit for your AI coding agent so you can choose a skill for your app's task. Installation is shared across the toolkit; follow the guide for your chosen skill after setup.

**Applies to**: ![Green circle with a white check mark symbol that indicates the following content applies to external tenants.](https://learn.microsoft.com/en-us/entra/external-id/media/common/applies-to-yes.png) External tenants \([learn more](https://learn.microsoft.com/en-us/entra/external-id/tenant-configurations)\)

## Prerequisites

- [Node.js](https://nodejs.org/en/download) 22.20 or later, only if you use the Skills CLI installation option.
- An AI coding agent, such as GitHub Copilot CLI, Claude Code, Codex, GitHub Copilot in Visual Studio Code, or Cursor.

## Install the toolkit

Choose the tab for your coding agent. The plugin installation options use the identifier `eeid-toolkit`. The Skills CLI option installs the toolkit's skills for agents such as GitHub Copilot in Visual Studio Code and Cursor.

- [GitHub Copilot CLI](#tabpanel_1_github-copilot)
- [Claude Code](#tabpanel_1_claude-code)
- [Codex](#tabpanel_1_codex)
- [Other agents](#tabpanel_1_other-agents)

- Run these commands in your terminal:

  ```bash
  copilot plugin marketplace add AzureAD/ms-eeid-agent-toolkit
  copilot plugin install eeid-toolkit@ms-eeid-agent-toolkit
  ```

- Run these commands in a Claude Code session:

  ```text
  /plugin marketplace add AzureAD/ms-eeid-agent-toolkit
  /plugin install eeid-toolkit@ms-eeid-agent-toolkit
  ```

1. Run this command in your terminal:

   ```bash
   codex plugin marketplace add AzureAD/ms-eeid-agent-toolkit
   ```

2. Start Codex, enter `/plugins`, and install `eeid-toolkit` from the plugin list.

Use the [Skills CLI](https://github.com/vercel-labs/skills) to install all the toolkit's skills for Cursor, GitHub Copilot in Visual Studio Code, and other agents.

- Run this command in your terminal:

  ```bash
  npx skills add AzureAD/ms-eeid-agent-toolkit --all
  ```

To install all the skills for a specific agent instead, use `--agent` with the agent's name. For example, use this optional form for Cursor:

```bash
npx skills add AzureAD/ms-eeid-agent-toolkit --skill '*' --agent cursor
```

## Choose your next skill

Select the guide for the task you want to complete. The guides describe skill-specific prerequisites and procedures without requiring you to repeat toolkit installation.

1. Review the [skills catalog](https://learn.microsoft.com/en-us/entra/external-id/customers/ai-agent-toolkit-overview#skills-catalog) and choose the skill for your task.
2. Follow the corresponding guide:

   - Use [`eeid-onboarding`](https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-ai-agent-toolkit-onboard) to onboard an app to Microsoft Entra External ID.
   - Use [`eeid-native-auth-migrate-v2`](https://learn.microsoft.com/en-us/entra/external-id/customers/how-to-ai-agent-toolkit-migrate-native-auth-v2) to migrate an existing app from native authentication V1 to V2.

## Related content

- Explore the [Microsoft Entra External ID agent toolkit overview](https://learn.microsoft.com/en-us/entra/external-id/customers/ai-agent-toolkit-overview).
- Learn about [native authentication](https://learn.microsoft.com/en-us/entra/identity-platform/concept-native-authentication).
