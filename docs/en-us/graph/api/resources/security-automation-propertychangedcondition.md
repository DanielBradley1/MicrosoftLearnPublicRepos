<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertychangedcondition?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# propertyChangedCondition resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this condition to check whether a case field changed, rather than whether it currently has a particular value. In the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta), use this type only with a case update trigger.

Inherits from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| changeType | microsoft.graph.security.automation.propertyChangedConditionChangeType | The type of property change to evaluate. The possible values are: `changed`, `changedFrom`, `changedTo`, `unknownFutureValue` \(don't send this value in requests\). |
| operator | microsoft.graph.security.automation.conditionOperator | Use `is`. **changeType** specifies the change to check. Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| property | microsoft.graph.security.automation.propertyConditionSupportedProperty | The property to evaluate. See the [supported properties and operators](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta). Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| propertyValues | String collection | The case-insensitive exact values to compare when **changeType** is `changedFrom` or `changedTo`. Supply at least one nonblank value for those modes. The collection must be empty for `changed`. |

For `changedFrom` and `changedTo`, see [Values by property](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertycondition?view=graph-rest-beta#values-by-property). For `casePriority` on a `Default` case, use priority names, not numeric strings. For example, to match a change to high priority, set **changeType** to `changedTo` and **propertyValues** to `["high"]`.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyChangedCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ],
  "changeType": "String"
}
```
