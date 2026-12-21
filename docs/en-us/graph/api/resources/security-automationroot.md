<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automationroot?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# automationRoot resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides access to a tenant's security automation resources at `/security/automation`.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List security automation rules](https://learn.microsoft.com/en-us/graph/api/security-automationroot-list-rules?view=graph-rest-beta) | [microsoft.graph.security.automation.rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) collection | Get the security automation rules defined for the tenant. |
| [Create rule](https://learn.microsoft.com/en-us/graph/api/security-automationroot-post-rules?view=graph-rest-beta) | [microsoft.graph.security.automation.rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) | Create a security automation rule. |

## Properties

None.

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| rules | [microsoft.graph.security.automation.rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) collection | The security automation rules defined for the tenant. Supports `$filter`, `$orderby`, `$count`, `$skip`, `$select`, and `$top`. Doesn't support `$expand`. See [List security automation rules](https://learn.microsoft.com/en-us/graph/api/security-automationroot-list-rules?view=graph-rest-beta) for limits. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automationRoot"
}
```
