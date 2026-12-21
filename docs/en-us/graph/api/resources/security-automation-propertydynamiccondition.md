<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertydynamiccondition?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# propertyDynamicCondition resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this condition to check the current value of a configured custom field. In the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta), select one case type and use **propertyPath** to identify the field. To check whether the value changed instead, use [propertyDynamicChangedCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertydynamicchangedcondition?view=graph-rest-beta).

Inherits from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| operator | microsoft.graph.security.automation.conditionOperator | The comparison operator for the configured field type. Defaults to `is` when omitted during create. Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| property | microsoft.graph.security.automation.propertyConditionSupportedProperty | The property to evaluate. See the [supported properties and operators](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta). Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| propertyPath | String | The path in `<fieldId>.value` format. Get the field ID for the selected case type by using [List case custom fields](https://learn.microsoft.com/en-us/graph/api/security-casemanagement-casetypeconfiguration-list-customfields?view=graph-rest-beta). |
| propertyValues | String collection | The nonblank literal values to compare with the resolved property. For an options field, use the values configured for that field. At least one value is required. `isBefore` and `isAfter` require exactly one parseable timestamp. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyDynamicCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ],
  "propertyPath": "String"
}
```
