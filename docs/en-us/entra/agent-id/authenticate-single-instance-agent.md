<!-- Source: https://learn.microsoft.com/en-us/entra/agent-id/authenticate-single-instance-agent -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Single-instance agent authentication overview \(preview\)

A single-instance Agent ID \(preview\) authenticates directly with the client ID it shares with its blueprint. It uses the same authentication-library APIs as a regular application. It doesn't acquire an intermediate blueprint impersonation token or send `fmi_path`.

The blueprint and Agent ID have different directory object IDs. Configure credentials on the blueprint, grant permissions to the Agent ID, and use their shared OAuth client ID for token requests. A single-instance blueprint has no blueprint principal.

## Choose an integration path

Important

Single-instance agent identities are in preview. This preview is provided without a service-level agreement and isn't recommended for production workloads. Some features might be unsupported or have constrained capabilities. For more information, see [Universal License Terms for Online Services](https://www.microsoft.com/licensing/terms/product/ForOnlineServices/all).

Choose a walkthrough based on where your agent runs. If you're building a platform that hosts separate agents for teams or customers, follow the fleet guidance.

| Environment | Walkthrough |
| --- | --- |
| Local public client | [Sign in users from a local agent](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent). |
| Cloud agent with ASP.NET Core | [Call a custom API as an agent](https://learn.microsoft.com/en-us/entra/agent-id/call-api-custom). |
| Cloud agent with the Auth SDK sidecar | [Configure the Auth SDK sidecar](https://learn.microsoft.com/en-us/entra/agent-id/microsoft-entra-sdk-for-agent-identities). |
| Shared runtime with many identities | [Plan an agent fleet](https://learn.microsoft.com/en-us/entra/agent-id/plan-agent-fleet). |

Authentication requires a provisioned single-instance Agent ID and a tenant enabled for authentication. Successful Microsoft Graph provisioning alone doesn't establish authentication enablement. For setup, see [Create a single-instance agent identity](https://learn.microsoft.com/en-us/entra/agent-id/create-single-instance-agent).

## Sign in a user

Local public clients use authorization code flow with PKCE and no client credential. Confidential clients use a credential on the blueprint. An authentication library handles state, PKCE, token caching, and refresh rather than requiring hand-built protocol requests.

For local sign-in and refresh behavior, follow [Sign in users from a local agent](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent). For a front end that calls a hosted agent API, follow [Authenticate users to an ASP.NET Core agent API](https://learn.microsoft.com/en-us/entra/agent-id/aspnet-core-authenticate-users) or [Authenticate users with the sidecar](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-authenticate-users).

## Grant application permissions

Declaring permissions on the blueprint doesn't grant them. An administrator grants application permissions to the agent identity. Browser-based admin consent requires a registered `web` redirect URI, even for an unattended agent.

For the consent request and assignment verification, see [Grant application permissions in the cloud-agent walkthrough](https://learn.microsoft.com/en-us/entra/agent-id/call-api-custom#grant-application-permissions). For Microsoft Graph, see [Grant application permissions to an agent identity](https://learn.microsoft.com/en-us/entra/agent-id/grant-application-permissions-agent-identity).

## Request an app-only token

The standard client credentials flow uses the shared client ID, the blueprint credential, and the resource's `/.default` scope. It doesn't use an Agent ID override.

Follow [Call a custom API with ASP.NET Core](https://learn.microsoft.com/en-us/entra/agent-id/call-api-custom#call-the-api) for `CreateAuthorizationHeaderForAppAsync`, or [Call a custom API with the sidecar](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-call-custom-api-as-agent) for the corresponding HTTP endpoint. For protocol parameters, see [OAuth 2.0 client credentials flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow).

## Call a downstream API on behalf of a user

OBO exchanges an incoming user access token for a downstream token. The incoming token must target the agent's shared client ID, not Microsoft Graph or another resource. The agent authenticates with its blueprint credential. The downstream API evaluates the user's delegated access.

Two separate grants are required: front-end access to the agent's exposed scope and the agent's delegated access to the downstream API. During preview, grant front-end access through Microsoft Graph as described in [Grant the upstream client access](https://learn.microsoft.com/en-us/entra/agent-id/aspnet-core-authenticate-users#grant-the-upstream-client-access).

Follow [Call a custom API as a user with ASP.NET Core](https://learn.microsoft.com/en-us/entra/agent-id/aspnet-core-call-custom-api-as-user) or [Call a custom API as a user with the sidecar](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-call-custom-api-as-user). These walkthroughs use standard OBO, without an intermediate blueprint exchange. For protocol parameters, see [OAuth 2.0 On-Behalf-Of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow).

## Verify access

A successful token response establishes token issuance, not authorization at the API. API authorization depends on a valid signature, issuer, audience, and lifetime, plus the required scope or role. Requests with insufficient permissions are rejected. Tokens, certificate assertions, and private keys aren't safe diagnostic output.

For API-side validation, see [Secure a web API with Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/agent-id/how-to-validate-agent-tokens-downstream-api).
