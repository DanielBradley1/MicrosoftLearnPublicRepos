<!-- Source: https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-support-matrix -->
<!-- Sitemap-Last-Modified: 2026-12-23 -->

# Microsoft Defender for Endpoint AI agent support matrix

The Microsoft Defender for Endpoint AI agent support matrix identifies the local AI agents and related scenarios that Defender supports for discovery and runtime protection. Discovery support and runtime protection support are listed separately because they have different operating system and integration requirements.

Only supported combinations appear in the matrix. If a combination isn't listed, it isn't currently documented as supported.

## AI agent discovery support

Local AI agent discovery is generally available on supported Windows and macOS devices, except for the preview scenarios identified in this section. Discovery on Linux and Windows Subsystem for Linux \(WSL\) is available in preview.

For minimum Defender versions and other requirements, see [Discover local AI agents](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents#prerequisites).

AI agent discovery identifies local AI agents and their configured Model Context Protocol \(MCP\) servers on onboarded devices. The `Name` values in these tables correspond to the `Name` column in the [`AgentsInfo`](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-agentsinfo-table) advanced hunting table. The `Vendor` values correspond to `RawAgentInfo.localAgentMetadata.vendor`.

Discovery depends on the agent type. Defender can identify a running agent process or use installed VS Code extension data that the client periodically collects on Windows and macOS. A running process doesn't imply that the user submitted prompts or successfully accessed an AI service. Extension inventory discovery doesn't require the extension to run. Installing an agent doesn't by itself guarantee an inventory entry. For details, see the [discovery prerequisites](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents#prerequisites).

A checkmark in the **Discovers MCP** column indicates that Defender reports remote MCP server data in `McpServers` and local MCP server data in `RawAgentInfo.localAgentMetadata.localMcps`. A dash indicates that MCP server configuration discovery isn't documented for that combination.

A checkmark in the **Discovers agent** column indicates that Defender supports discovery of that local AI agent.

Use the values in the `Name` and `Vendor` columns in your advanced hunting queries. For examples, see [Get an inventory of local AI agents](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents#get-an-inventory-of-local-ai-agents) and [Review the MCP servers and tools that local AI agents use](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents#review-the-mcp-servers-and-tools-that-local-ai-agents-use).

Note

For runtime protection support, see [AI agent runtime protection support](#ai-agent-runtime-protection-support).

### Windows

| `Name` | `Vendor` | Discovers agent | Discovers MCP |
| --- | --- | :---: | :---: |
| Amp CLI | Amp | ✓ | - |
| Antigravity CLI | Google | ✓ | ✓ |
| Antigravity Desktop | Google | ✓ | ✓ |
| Antigravity IDE | Google | ✓ | ✓ |
| Buzz | Block | ✓ | - |
| ChatGPT Classic | OpenAI | ✓ | - |
| ChatGPT Desktop | OpenAI | ✓ | ✓ |
| Claude Code | Anthropic | ✓ | ✓ |
| Claude Desktop | Anthropic | ✓ | ✓ |
| Clawpilot | Microsoft | ✓ | - |
| Cline CLI | Cline | ✓ | ✓ |
| CoCo CLI | Snowflake | ✓ | ✓ |
| CoCo Desktop | Snowflake | ✓ | ✓ |
| Codex CLI | OpenAI | ✓ | ✓ |
| Codex Desktop | OpenAI | ✓ | ✓ |
| Cursor | Anysphere | ✓ | ✓ |
| DeepSeek Harness | DeepSeek | ✓ | - |
| Devin CLI | Cognition | ✓ | - |
| Devin Desktop | Cognition | ✓ | ✓ |
| Droid CLI | Factory | ✓ | - |
| Factory App | Factory | ✓ | - |
| Foundry Local | Microsoft | ✓ | - |
| Gemini CLI | Google | ✓ | ✓ |
| GitHub Copilot App | GitHub | ✓ | ✓ |
| GitHub Copilot CLI | GitHub | ✓ | ✓ |
| Goose CLI | Agentic AI Foundation | ✓ | - |
| Goose Desktop | Agentic AI Foundation | ✓ | - |
| Grok Bot | SpaceXAI | ✓ | - |
| Grok Build | SpaceXAI | ✓ | ✓ |
| Hermes Agent | Nous Research | ✓ | ✓ |
| Junie CLI | JetBrains | ✓ | ✓ |
| Kilo CLI | Kilo Code | ✓ | ✓ |
| Kimi Code CLI | Moonshot AI | ✓ | ✓ |
| Kimi Work | Moonshot AI | ✓ | - |
| Kiro CLI | Amazon | ✓ | ✓ |
| Kiro IDE | Amazon | ✓ | ✓ |
| LM Studio | Element Labs | ✓ | ✓ |
| LM Studio Bionic | Element Labs | ✓ | ✓ |
| Microsoft Scout | Microsoft | ✓ | - |
| Nanobot | Claw | ✓ | - |
| Oh My Pi | Stencil | ✓ | - |
| Ollama Desktop | Ollama | ✓ | - |
| OpenClaw | OpenClaw Foundation | ✓ | ✓ |
| OpenCode | Anomaly | ✓ | ✓ |
| Osaurus | Osaurus | ✓ | - |
| Perplexity Desktop | Perplexity | ✓ | - |
| Pi Coder | Earendil Works | ✓ | - |
| Poe Desktop | Quora | ✓ | - |
| QClaw | Tencent | ✓ | - |
| Qwen Code | Alibaba Cloud | ✓ | ✓ |
| Qwen Code Desktop | Alibaba Cloud | ✓ | ✓ |
| Qwen Studio | Alibaba Cloud | ✓ | - |
| Replit Agent | Replit | ✓ | - |
| Trae IDE | ByteDance | ✓ | ✓ |
| Unsloth Desktop | Unsloth AI | ✓ | - |
| VS Code AI Foundry Extension | Microsoft | ✓<sup>1,2</sup> | - |
| VS Code Windows AI Studio Extension | Microsoft | ✓<sup>1,2</sup> | ✓ |
| VSCode Claude Code Extension | Anthropic | ✓<sup>1,2</sup> | ✓ |
| VSCode Cline Extension | Cline | ✓<sup>1,2</sup> | ✓ |
| VSCode Codex Extension | OpenAI | ✓<sup>1,2</sup> | ✓ |
| VSCode Gemini Code Assist Extension | Google | ✓<sup>1,2</sup> | ✓ |
| VSCode GitHub Copilot Extension | GitHub | ✓<sup>1,2</sup> | ✓ |
| VSCode Kimi Code Extension | Moonshot AI | ✓<sup>1,2</sup> | ✓ |
| VSCode Roo Code Extension | Roo Code | ✓<sup>1,2</sup> | ✓ |
| Warp | Warp | ✓ | ✓ |
| Windsurf | Cognition | ✓ | ✓ |
| ZCode | Z.ai | ✓ | - |
| ZeroClaw | Claw | ✓ | ✓ |

<sup>1</sup> The marked VS Code extensions on **Windows and macOS** use the onboarded Defender for Endpoint client for **agent inventory discovery**. The client must be running and reporting. It periodically collects installed extension data; the extension doesn't need to run, and antivirus active mode isn't required for this inventory collection. **MCP server configuration discovery** still requires antivirus active mode and real-time protection. This footnote doesn't indicate runtime protection support or change the preview status shown in the tables.

<sup>2</sup> Microsoft Entra Agent ID tagging isn't supported for VS Code extensions or agents running in WSL. Agent discovery is still supported as shown in the tables. For details, see [Integration with Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

### Windows Subsystem for Linux \(WSL\) \(preview\)

Microsoft Defender for Endpoint supports discovery of the following local AI agents running in supported Windows Subsystem for Linux \(WSL\) environments. MCP server discovery isn't currently supported on WSL.

| Name | Discovers Agent | Discovers MCP |
| --- | --- | --- |
| Amp CLI | ✓<sup>2</sup> | - |
| Antigravity CLI | ✓<sup>2</sup> | - |
| Antigravity Desktop | ✓<sup>2</sup> | - |
| Antigravity IDE | ✓<sup>2</sup> | - |
| Buzz | ✓<sup>2</sup> | - |
| ChatGPT Desktop | ✓<sup>2</sup> | - |
| Claude Code | ✓<sup>2</sup> | - |
| Claude Desktop | ✓<sup>2</sup> | - |
| Cline CLI | ✓<sup>2</sup> | - |
| CoCo CLI | ✓<sup>2</sup> | - |
| Codex CLI | ✓<sup>2</sup> | - |
| Cursor | ✓<sup>2</sup> | - |
| DeepSeek Harness | ✓<sup>2</sup> | - |
| Devin CLI | ✓<sup>2</sup> | - |
| Devin Desktop | ✓<sup>2</sup> | - |
| Gemini CLI | ✓<sup>2</sup> | - |
| GitHub Copilot App | ✓<sup>2</sup> | - |
| GitHub Copilot CLI | ✓<sup>2</sup> | - |
| Goose CLI | ✓<sup>2</sup> | - |
| Goose Desktop | ✓<sup>2</sup> | - |
| Grok Bot | ✓<sup>2</sup> | - |
| Grok Build | ✓<sup>2</sup> | - |
| Hermes Agent | ✓<sup>2</sup> | - |
| Junie CLI | ✓<sup>2</sup> | - |
| Kilo CLI | ✓<sup>2</sup> | - |
| Kimi Code CLI | ✓<sup>2</sup> | - |
| Kiro CLI | ✓<sup>2</sup> | - |
| Kiro IDE | ✓<sup>2</sup> | - |
| LM Studio | ✓<sup>2</sup> | - |
| Nanobot | ✓<sup>2</sup> | - |
| Oh My Pi | ✓<sup>2</sup> | - |
| Ollama Desktop | ✓<sup>2</sup> | - |
| OpenClaw | ✓<sup>2</sup> | - |
| OpenCode | ✓<sup>2</sup> | - |
| Pi Coder | ✓<sup>2</sup> | - |
| Qwen Code | ✓<sup>2</sup> | - |
| Qwen Code Desktop | ✓<sup>2</sup> | - |
| Trae IDE | ✓<sup>2</sup> | - |
| VSCode GitHub Copilot Extension | ✓<sup>2</sup> | - |
| Warp | ✓<sup>2</sup> | - |
| Windsurf | ✓<sup>2</sup> | - |
| ZCode | ✓<sup>2</sup> | - |
| ZeroClaw | ✓<sup>2</sup> | - |

<sup>2</sup> Microsoft Entra Agent ID tagging isn't supported for VS Code extensions or agents running in WSL. Agent discovery is still supported as shown in the tables. For details, see [Integration with Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

### macOS

A checkmark in **Preview** means discovery of that agent is in preview.

| `Name` | `Vendor` | Discovers agent | Discovers MCP | Preview |
| --- | --- | :---: | :---: | :---: |
| Amp CLI | Amp | ✓ | - | - |
| Antigravity CLI | Google | ✓ | ✓ | - |
| Antigravity Desktop | Google | ✓ | ✓ | - |
| Antigravity IDE | Google | ✓ | ✓ | - |
| Buzz | Block | ✓ | - | - |
| ChatGPT Classic | OpenAI | ✓ | - | - |
| ChatGPT Desktop | OpenAI | ✓ | ✓ | - |
| Claude Code | Anthropic | ✓ | ✓ | - |
| Claude Desktop | Anthropic | ✓ | ✓ | - |
| Clawpilot | Microsoft | ✓ | - | - |
| Cline CLI | Cline | ✓ | - | - |
| CoCo CLI | Snowflake | ✓ | - | - |
| CoCo Desktop | Snowflake | ✓ | - | - |
| Codex CLI | OpenAI | ✓ | ✓ | - |
| Codex Desktop | OpenAI | ✓ | ✓ | - |
| Cursor | Anysphere | ✓ | ✓ | - |
| DeepSeek Harness | DeepSeek | ✓ | - | - |
| Devin CLI | Cognition | ✓ | ✓ | - |
| Devin Desktop | Cognition | ✓ | ✓ | - |
| Foundry Local | Microsoft | ✓ | - | - |
| Gemini CLI | Google | ✓ | ✓ | - |
| GitHub Copilot App | GitHub | ✓ | ✓ | - |
| GitHub Copilot CLI | GitHub | ✓ | ✓ | - |
| Goose CLI | Agentic AI Foundation | ✓ | - | - |
| Goose Desktop | Agentic AI Foundation | ✓ | - | - |
| Grok Bot | SpaceXAI | ✓ | - | - |
| Grok Build | SpaceXAI | ✓ | - | - |
| Hermes Agent | Nous Research | ✓ | ✓ | - |
| Junie CLI | JetBrains | ✓ | ✓ | - |
| Kilo CLI | Kilo Code | ✓ | - | - |
| Kimi Code CLI | Moonshot AI | ✓ | - | - |
| Kiro CLI | Amazon | ✓ | ✓ | - |
| Kiro IDE | Amazon | ✓ | ✓ | - |
| LM Studio | Element Labs | ✓ | ✓ | - |
| LM Studio Bionic | Element Labs | ✓ | - | - |
| Microsoft Scout | Microsoft | ✓ | ✓ | - |
| Nanobot | Claw | ✓ | - | - |
| Oh My Pi | Stencil | ✓ | - | - |
| Ollama Desktop | Ollama | ✓ | ✓ | - |
| OpenClaw | OpenClaw Foundation | ✓ | ✓ | - |
| OpenCode | Anomaly | ✓ | ✓ | - |
| Perplexity Desktop | Perplexity | ✓ | - | - |
| Pi Coder | Earendil Works | ✓ | ✓ | - |
| Poe Desktop | Quora | ✓ | - | - |
| QClaw | Tencent | ✓ | - | - |
| Qwen Code | Alibaba Cloud | ✓ | - | - |
| Qwen Studio | Alibaba Cloud | ✓ | - | - |
| Trae IDE | ByteDance | ✓ | - | - |
| VSCode Claude Code Extension | Anthropic | ✓<sup>1,2</sup> | ✓ | ✓ |
| VSCode Cline Extension | Cline | ✓<sup>1,2</sup> | ✓ | ✓ |
| VSCode Codex Extension | OpenAI | ✓<sup>1,2</sup> | ✓ | ✓ |
| VSCode Gemini Code Assist Extension | Google | ✓<sup>1,2</sup> | ✓ | ✓ |
| VSCode GitHub Copilot Extension | GitHub | ✓<sup>1,2</sup> | ✓ | ✓ |
| VSCode Kimi Code Extension | Moonshot AI | ✓<sup>1,2</sup> | - | ✓ |
| VSCode Roo Code Extension | Roo Code | ✓<sup>1,2</sup> | ✓ | ✓ |
| Warp | Warp | ✓ | ✓ | - |
| Windsurf | Cognition | ✓ | ✓ | - |
| ZCode | Z.ai | ✓ | - | - |
| ZeroClaw | Claw | ✓ | - | - |

<sup>1</sup> The marked VS Code extensions on **Windows and macOS** use the onboarded Defender for Endpoint client for **agent inventory discovery**. The client must be running and reporting. It periodically collects installed extension data; the extension doesn't need to run, and antivirus active mode isn't required for this inventory collection. **MCP server configuration discovery** still requires antivirus active mode and real-time protection. This footnote doesn't indicate runtime protection support or change the preview status shown in the tables.

<sup>2</sup> Microsoft Entra Agent ID tagging isn't supported for VS Code extensions or agents running in WSL. Agent discovery is still supported as shown in the tables. For details, see [Integration with Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

### Linux \(preview\)

Microsoft Defender for Endpoint supports discovery of the local AI agents listed in the following table on supported Linux devices.

MCP server configuration discovery is supported for a subset of these agents, as indicated in the Discovers MCP column.

Note

MCP server configuration discovery on Linux requires devices to be in the Insiders-Slow update channel. Discovery is limited to supported MCP server configuration paths within user home directories. Custom MCP configuration paths aren't currently supported.

| Name | Discovers Agent | Discovers MCP |
| --- | --- | --- |
| Amp CLI | ✓ | - |
| Antigravity CLI | ✓ | - |
| Antigravity Desktop | ✓ | - |
| Antigravity IDE | ✓ | - |
| Buzz | ✓ | - |
| ChatGPT Desktop | ✓ | - |
| Claude Code | ✓ | ✓ |
| Claude Desktop | ✓ | ✓ |
| Cline CLI | ✓ | - |
| CoCo CLI | ✓ | - |
| Codex CLI | ✓ | ✓ |
| Cursor | ✓ | ✓ |
| DeepSeek Harness | ✓ | - |
| Devin CLI | ✓ | ✓ |
| Devin Desktop | ✓ | ✓ |
| Gemini CLI | ✓ | ✓ |
| GitHub Copilot App | ✓ | ✓ |
| GitHub Copilot CLI | ✓ | ✓ |
| Goose CLI | ✓ | - |
| Goose Desktop | ✓ | - |
| Grok Bot | ✓ | - |
| Grok Build | ✓ | - |
| Hermes Agent | ✓ | - |
| Junie CLI | ✓ | - |
| Kilo CLI | ✓ | - |
| Kimi Code CLI | ✓ | - |
| Kiro CLI | ✓ | - |
| Kiro IDE | ✓ | - |
| LM Studio | ✓ | - |
| Nanobot | ✓ | - |
| Oh My Pi | ✓ | ✓ |
| Ollama Desktop | ✓ | - |
| OpenClaw | ✓ | ✓ |
| OpenCode | ✓ | ✓ |
| Pi Coder | ✓ | ✓ |
| Qwen Code | ✓ | - |
| Qwen Code Desktop | ✓ | - |
| Trae IDE | ✓ | - |
| VSCode GitHub Copilot Extension | ✓ | ✓ |
| Warp | ✓ | - |
| Windsurf | ✓ | ✓ |
| ZCode | ✓ | - |
| ZeroClaw | ✓ | - |

## AI agent runtime protection support

Support is organized by the method Defender uses to inspect agent activity.

Runtime protection support doesn't indicate that protection is enabled on a device. To configure audit or block mode, see [Set up AI agent runtime protection with Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/configure-ai-agent-runtime-protection).

A dash indicates that a mode or minimum version doesn't apply or isn't specified.

### Windows \(preview\)

The following tables list agent and inspection method combinations on Windows.

#### Agent-native event inspection

Agent-native event inspection uses vendor-supported event interfaces. The hooks documentation links describe the applicable vendor interface.

| AI agent or application | Mode | Minimum versions | Hooks documentation |
| --- | :---: | :---: | --- |
| Claude Code | - | - | [Claude Code hooks](https://code.claude.com/docs/en/hooks) |
| GitHub Copilot CLI | - | - | [GitHub Copilot CLI hooks](https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/use-hooks) |
| GitHub Copilot app | - | - | [GitHub Copilot hooks reference](https://docs.github.com/copilot/reference/hooks-reference) |
| Claude Desktop | Code | - | [Claude Code hooks](https://code.claude.com/docs/en/hooks) |
| VS Code GitHub Copilot extension | - | - | [GitHub Copilot hooks reference](https://docs.github.com/copilot/reference/hooks-reference) |
| VS Code Claude Code extension | - | - | [Claude Code hooks](https://code.claude.com/docs/en/hooks) |

#### Network inspection

Network inspection covers agents that communicate with LLMs through well-known inference services. It doesn't cover agents that use certificate pinning or HTTP/3.

| AI agent or application | Mode | Minimum versions |
| --- | :---: | :---: |
| OpenClaw | - | - |
| Ollama Desktop | - | - |
| ChatGPT Classic | - | - |
| ChatGPT Desktop | Chat | ChatGPT Desktop 26.810.52044 \(minimum tested\) |

## Related content

- [Local AI agent discovery with Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/local-agent-discovery-overview)
- [AI agent runtime protection with Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-runtime-protection-overview)
- [Discover local AI agents with Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents)
