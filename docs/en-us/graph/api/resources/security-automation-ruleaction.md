<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# ruleAction resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use the **action** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) to configure what the rule does when conditions match. Each rule configures one action type. That action can update multiple fields or add multiple tasks.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| actionProviderType | microsoft.graph.security.automation.actionProviderType | The provider that supplies the action. The possible values are: `microsoft`, `unknownFutureValue` \(don't send this value in requests\). |
| actionRequestPayload | [microsoft.graph.security.automation.actionRequestPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-actionrequestpayload?view=graph-rest-beta) | The action-specific payload. The concrete `@odata.type` must correspond to the value of **actionType**. |
| actionType | microsoft.graph.security.automation.actionType | The action to run. The possible values are: `unknown`, `runPlaybook`, `updateAlert`, `sendCaseEmail`, `updateCase`, `createCaseTasks`, `unknownFutureValue` \(don't send this value in requests\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.ruleAction",
  "actionProviderType": "String",
  "actionType": "String",
  "actionRequestPayload": {
    "@odata.type": "microsoft.graph.security.automation.actionRequestPayload"
  }
}
```
