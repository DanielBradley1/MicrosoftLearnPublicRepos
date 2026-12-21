<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-groupcondition?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# groupCondition resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents nested [ruleCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rulecondition?view=graph-rest-beta) objects combined by a Boolean operator. This type can be used in the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) or in the **innerConditions** property of another groupCondition.

Inherits from [microsoft.graph.security.automation.ruleCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rulecondition?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| innerConditions | [microsoft.graph.security.automation.ruleCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rulecondition?view=graph-rest-beta) collection | The nested conditions combined by the group operator. At least one condition is required. |
| operator | microsoft.graph.security.automation.booleanConditionOperator | The Boolean operator for the group. Defaults to `and` when omitted during create. The possible values are: `and`, `or`, `unknownFutureValue` \(don't send this value in requests\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.groupCondition",
  "operator": "String",
  "innerConditions": [
    {
      "@odata.type": "microsoft.graph.security.automation.groupCondition"
    }
  ]
}
```
