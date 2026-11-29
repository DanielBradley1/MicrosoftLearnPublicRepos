<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/configurationdriftremediatedproperty?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# configurationDriftRemediatedProperty resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a drifted property that was successfully restored to its desired value.

Appears in the **remediatedProperties** collection of a [configurationDriftRemediationResult](https://learn.microsoft.com/en-us/graph/api/resources/configurationdriftremediationresult?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| currentValue | Json | The value of the property after remediation. |
| desiredValue | Json | The desired value of the property in the baseline. |
| previousValue | Json | The value of the property before remediation. |
| propertyName | String | The name of the remediated property. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.configurationDriftRemediatedProperty",
  "propertyName": "String",
  "previousValue": {
    "@odata.type": "microsoft.graph.Json"
  },
  "currentValue": {
    "@odata.type": "microsoft.graph.Json"
  },
  "desiredValue": {
    "@odata.type": "microsoft.graph.Json"
  }
}
```
