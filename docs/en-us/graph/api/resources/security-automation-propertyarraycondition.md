<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyarraycondition?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# propertyArrayCondition resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this condition to check whether a list contains a value, such as a tag on an incident case. Comparisons are case-insensitive and don't correlate fields within the same alert or evidence item. Use this type in the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta).

Inherits from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| operator | microsoft.graph.security.automation.conditionOperator | The comparison operator. Use `isAnyOf` or `isNoneOf`. Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| property | microsoft.graph.security.automation.propertyConditionSupportedProperty | The property to evaluate. See the [supported properties and operators](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta). Inherited from [microsoft.graph.security.automation.propertyConditionBase](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyconditionbase?view=graph-rest-beta). |
| propertyValues | String collection | The nonblank literal values to compare with the property's values. At least one value is required. An empty or missing actual-value list doesn't match, including for negative comparisons. |

### Values by property

For `caseIncidentCategories`, known values include `Reconnaissance`, `ResourceDevelopment`, `InitialAccess`, `Execution`, `Persistence`, `PrivilegeEscalation`, `DefenseEvasion`, `CredentialAccess`, `Discovery`, `LateralMovement`, `Collection`, `CommandAndControl`, `Exfiltration`, `Impact`, `Exploit`, `Evasion`, `ImpairProcessControl`, `InhibitResponseFunction`, `SuspiciousActivity`, and the legacy value `PreAttack`.

For tags and evidence, use values from your incident data. For `caseAlertProductName`, use the product name, for example `Microsoft Defender for Endpoint`.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyArrayCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ]
}
```
