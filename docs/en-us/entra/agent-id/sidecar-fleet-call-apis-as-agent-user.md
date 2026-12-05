<!-- Source: https://learn.microsoft.com/en-us/entra/agent-id/sidecar-fleet-call-apis-as-agent-user -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Call APIs as an agent's user account in a fleet with the Auth SDK sidecar

Some agents in a fleet need a user object for Microsoft 365 workloads, such as a mailbox or Teams membership. For those agents, look up both the agent identity and its agent's user account in the agent directory, and pass them in the `AgentIdentity` and `AgentUserId` parameters.

To decide whether an agent needs an agent's user account, see [Use an agent's user account with Microsoft 365](https://learn.microsoft.com/en-us/entra/agent-id/agent-user-oauth-flow#determine-whether-the-agent-needs-a-user-object).

## Prerequisites

- Complete [Call APIs as an agent in a fleet with the Auth SDK sidecar](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-fleet-call-apis-as-agent).
- An agent's user account [provisioned for the agent](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-fleet-provision-agent-identities#provision-an-agent).
- Delegated permissions for the target API, such as `Mail.ReadWrite`, [granted to the agent identity](https://learn.microsoft.com/en-us/entra/agent-id/grant-agent-access-microsoft-365) or [inherited from the blueprint](https://learn.microsoft.com/en-us/entra/agent-id/set-up-blueprint-agent-fleet#optionally-configure-inheritable-permissions).
- The Microsoft 365 licenses and resource access that the agent's user account needs. For details, see [Configure the account](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-call-microsoft-365-as-agent-user#configure-the-account).

## Configure the sidecar

Add a delegated Microsoft Graph profile to the runtime sidecar:

```json
{
  "DownstreamApis": {
    "MsGraph": {
      "BaseUrl": "https://graph.microsoft.com/v1.0/",
      "Scopes": [
        "Mail.ReadWrite"
      ]
    }
  }
}
```

Replace `Mail.ReadWrite` with the delegated permissions the agents need. The `GetAuthorizationHeaderUnauthenticated` override from the previous article also covers the `AgentUserId` parameter.

## Get a token for an agent's user account

- [Python](#tabpanel_1_python)
- [JavaScript](#tabpanel_1_javascript)

```python
def authorization_header_for_agent_user(agent_id: str, api_name: str) -> str:
    registration = directory.find(agent_id)
    if registration is None or not registration["agent_user_id"]:
        raise LookupError(f"Agent '{agent_id}' doesn't have an agent's user account.")

    response = requests.get(
        f"{SIDECAR_URL}/AuthorizationHeaderUnauthenticated/{api_name}",
        params={
            "AgentIdentity": registration["agent_identity_id"],
            "AgentUserId": registration["agent_user_id"],
        },
        timeout=5,
    )
    response.raise_for_status()
    return response.json()["authorizationHeader"]


graph_response = requests.get(
    "https://graph.microsoft.com/v1.0/me/messages",
    headers={"Authorization": authorization_header_for_agent_user(agent_id, "MsGraph")},
    timeout=10,
)
graph_response.raise_for_status()
```

```javascript
async function authorizationHeaderForAgentUser(agentId, apiName) {
    const registration = await directory.find(agentId);
    if (!registration?.agentUserId) {
        throw new Error(`Agent '${agentId}' doesn't have an agent's user account.`);
    }

    const params = new URLSearchParams({
        AgentIdentity: registration.agentIdentityId,
        AgentUserId: registration.agentUserId,
    });
    const response = await fetch(
        `${SIDECAR_URL}/AuthorizationHeaderUnauthenticated/${apiName}?${params}`
    );
    if (!response.ok) {
        throw new Error(`Sidecar request failed with status ${response.status}.`);
    }
    const { authorizationHeader } = await response.json();
    return authorizationHeader;
}

const graphResponse = await fetch("https://graph.microsoft.com/v1.0/me/messages", {
    headers: { Authorization: await authorizationHeaderForAgentUser(agentId, "MsGraph") },
});
```

The token represents the agent's user account, so `/me` returns that account's data. Each agent can reach only the mailbox, files, and teams that its own account was given.

## Next step

[Authenticate users and route requests to agents in a fleet with the Auth SDK sidecar](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-fleet-authenticate-users)

## Related content

- [Access Microsoft 365 as an agent's user account with the Auth SDK sidecar](https://learn.microsoft.com/en-us/entra/agent-id/sidecar-call-microsoft-365-as-agent-user)
- [Agent's user accounts](https://learn.microsoft.com/en-us/entra/agent-id/agent-users)
- [Plan an agent fleet on a shared runtime](https://learn.microsoft.com/en-us/entra/agent-id/plan-agent-fleet)
