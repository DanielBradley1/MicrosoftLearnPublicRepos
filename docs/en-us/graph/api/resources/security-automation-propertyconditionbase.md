<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# propertyConditionBase resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides the abstract base type for conditions that compare a supported property. This type can be used in the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta), but it cannot be instantiated directly. Use a concrete derived condition type and specify it with `@odata.type`.

Inherits from [microsoft.graph.security.automation.ruleCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rulecondition?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| operator | microsoft.graph.security.automation.conditionOperator | The operator for the selected condition and property. Defaults to `is` when omitted during create. |
| property | microsoft.graph.security.automation.propertyConditionSupportedProperty | The property to evaluate. See the [supported properties and operators](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyConditionBase",
  "operator": "String",
  "property": "String"
}
```
