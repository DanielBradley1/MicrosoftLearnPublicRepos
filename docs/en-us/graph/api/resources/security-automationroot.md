<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automationroot?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# automationRoot resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides access to a tenant's [security automation](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-overview?view=graph-rest-beta) integrations, playbooks, and rules. Use `/security/automation` as the starting path for these collections.

## Methods

None.

To list or create resources, use the corresponding collection under [Relationships](#relationships).

## Properties

None.

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| integrations | [microsoft.graph.security.automation.integration](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-integration?view=graph-rest-beta) collection | Connections to external services. [List integrations](https://learn.microsoft.com/en-us/graph/api/security-automationroot-list-integrations?view=graph-rest-beta) or [create an integration](https://learn.microsoft.com/en-us/graph/api/security-automationroot-post-integrations?view=graph-rest-beta). |
| playbooks | [microsoft.graph.security.automation.playbook](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-playbook?view=graph-rest-beta) collection | Generated playbooks that run investigation scripts against alerts or cases. [List playbooks](https://learn.microsoft.com/en-us/graph/api/security-automationroot-list-playbooks?view=graph-rest-beta) or [create a playbook](https://learn.microsoft.com/en-us/graph/api/security-automationroot-post-playbooks?view=graph-rest-beta). |
| rules | [microsoft.graph.security.automation.rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) collection | Rules that automate responses to alerts and cases. [List rules](https://learn.microsoft.com/en-us/graph/api/security-automationroot-list-rules?view=graph-rest-beta) or [create a rule](https://learn.microsoft.com/en-us/graph/api/security-automationroot-post-rules?view=graph-rest-beta). The list operation supports `$filter`, `$orderby`, `$count`, `$skip`, `$select`, and `$top`, but not `$expand`. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automationRoot"
}
```
