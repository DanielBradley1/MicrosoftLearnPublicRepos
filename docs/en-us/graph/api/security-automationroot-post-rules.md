<!-- Source: https://learn.microsoft.com/en-us/graph/api/security-automationroot-post-rules?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# Create rule

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Create a [security automation rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) to respond to matching alert or case events. The service generates the rule identifier. See the [alert and case examples](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rules-overview?view=graph-rest-beta#alert-and-case-examples) to choose a starting point.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ❌ | ❌ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | AutomationRules.ReadWrite.All | Not available. |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | AutomationRules.ReadWrite.All | Not available. |

## HTTP request

```http
POST /security/automation/rules
```

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |
| Content-Type | application/json. Required. |
| Prefer | Optional. Use `return=representation` to request the persisted rule representation. |

## Request body

In the request body, supply a JSON representation of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) object. The following table lists the properties that you can specify.

| Property | Type | Description |
| :--- | :--- | :--- |
| action | [microsoft.graph.security.automation.ruleAction](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta) | The action to run. Required. |
| conditions | [microsoft.graph.security.automation.ruleCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rulecondition?view=graph-rest-beta) | The condition tree evaluated before the action runs. Required for case rules, which must select the case type. Optional for alert rules. For condition inputs, see [Values by property](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertycondition?view=graph-rest-beta#values-by-property). |
| displayName | String | The display name of the rule. Required. |
| scopes | String collection | The resource scope identifiers to which the rule applies. For an alert trigger, provide globally unique identifiers \(GUIDs\) for distinct workspaces, or an empty collection for tenant-wide scope when the caller has tenant-wide authorization. For a case trigger, provide an empty collection. Required. |
| trigger | [microsoft.graph.security.automation.ruleTrigger](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruletrigger?view=graph-rest-beta) | The resource and event that cause the rule to run. Required. |

## Response

If successful, this method returns a `201 Created` response code, `Location` and `ETag` response headers, and a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) object in the response body. If the **Prefer** header is honored, the response also includes `Preference-Applied`.

## Examples

### Request

Create a rule that starts a triage playbook when a high-severity alert is created in the selected workspace. Replace the sample workspace and playbook IDs with yours. The playbook must accept `Alert` input.

```http
POST https://graph.microsoft.com/beta/security/automation/rules
Content-Type: application/json

{
  "displayName": "Run triage playbook on high-severity alerts",
  "trigger": {
    "isEnabled": true,
    "triggersOn": "alert",
    "triggersWhen": "created"
  },
  "conditions": {
    "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
    "operator": "is",
    "property": "alertSeverity",
    "propertyValues": [
      "High"
    ]
  },
  "action": {
    "actionProviderType": "microsoft",
    "actionType": "runPlaybook",
    "actionRequestPayload": {
      "@odata.type": "#microsoft.graph.security.automation.runPlaybookActionPayload",
      "playbookId": "22222222-2222-2222-2222-222222222222"
    }
  },
  "scopes": [
    "11111111-1111-1111-1111-111111111111"
  ]
}
```

### Response

The response contains the saved rule's identifier. It doesn't indicate that a playbook ran; the rule waits for a matching alert.

> **Note:** The response object shown here is shortened for readability.

```http
HTTP/1.1 201 Created
Location: https://graph.microsoft.com/beta/security/automation/rules/a1b2c3d400054f009abc000000000005
Content-Type: application/json
ETag: "670269cb-0000-0200-0000-6ae349c60000"

{
  "id": "a1b2c3d400054f009abc000000000005",
  "displayName": "Run triage playbook on high-severity alerts",
  "eTag": "\"670269cb-0000-0200-0000-6ae349c60000\""
}
```
