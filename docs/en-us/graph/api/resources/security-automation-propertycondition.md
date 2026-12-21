<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertycondition?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# propertyCondition resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this condition to check the current value of a field, such as whether an alert has high severity. Use this type in the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta).

Inherits from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| operator | microsoft.graph.security.automation.conditionOperator | The comparison operator for the selected property. Defaults to `is` when omitted during create. Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| property | microsoft.graph.security.automation.propertyConditionSupportedProperty | The property to evaluate. See the [supported properties and operators](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta). Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| propertyValues | String collection | The nonblank literal values to compare with the selected property. At least one value is required. `isBefore` and `isAfter` require exactly one parseable timestamp. For specific inputs, see [Values by property](#values-by-property). |

### Values by property

The strings to send in **propertyValues** depend on **property**. For example, set **property** to `alertSeverity`, **operator** to `is`, and **propertyValues** to `["high"]` to match high-severity alerts.

| Property | Values to send |
| :--- | :--- |
| alertSeverity | `informational`, `low`, `medium`, `high`. The comparison is case-insensitive. |
| alertStatus | `New`, `InProgress`, `Resolved`, `Dismissed`. These are condition values, not the values for the [updateAlert action](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-updatealertactionpayload?view=graph-rest-beta). |
| caseIncidentSeverity | `Informational`, `Low`, `Medium`, `High`. Applies to Incident cases. |
| casePriority | `veryLow`, `low`, `medium`, `high`, `critical`. Applies to `Default` cases. |
| caseStatus | The ID of a status configured for the selected case type, not its display name. To find the ID, use [List case statuses](https://learn.microsoft.com/en-us/graph/api/security-casemanagement-casetypeconfiguration-list-statuses?view=graph-rest-beta). |
| caseType | `Default` for generic cases or `Incident` for incident cases. To match both, send each value once and use only properties and actions supported by both case types. |

For `alertProductName`, send the product name as a string, for example `Microsoft Defender for Endpoint`.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ]
}
```
