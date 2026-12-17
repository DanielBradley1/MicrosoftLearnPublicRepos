<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisviolation?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# riskAnalysisViolation resource type

Namespace: microsoft.graph

Represents a provider-reported separation-of-duties \(SoD\) finding in the **violations** property of a [riskAnalysisResult](https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisresult?view=graph-rest-1.0).

This complex type contains read-only, service-generated values returned as part of an [accessPackageAssignmentRequest](https://learn.microsoft.com/en-us/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0). It has no independent identifier, endpoint, or mutation operations.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| description | String | The human-readable description of the finding. Read-only. Nullable. |
| level | String | The provider-defined level of the finding, for example, `Medium` or `High`. This string isn't an enumeration or a normalized severity scale. Read-only. Nullable. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.riskAnalysisViolation",
  "description": "String",
  "level": "String"
}
```
