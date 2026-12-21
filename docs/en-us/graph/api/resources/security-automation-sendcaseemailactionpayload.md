<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-sendcaseemailactionpayload?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# sendCaseEmailActionPayload resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this payload to notify the response team about the case that triggered the rule.

Set the [rule action's](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta) **actionType** to `sendCaseEmail` and use this type in **actionRequestPayload**. List the addresses to notify in **recipients**; the action doesn't change the case.

Inherits from [microsoft.graph.security.automation.actionRequestPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-actionrequestpayload?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| recipients | String collection | The valid, nonblank email addresses to notify about the case. Provide between 1 and 50 recipients. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.sendCaseEmailActionPayload",
  "recipients": [
    "String"
  ]
}
```
