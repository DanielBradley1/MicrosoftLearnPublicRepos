<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisresult?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# riskAnalysisResult resource type

Namespace: microsoft.graph

Represents a provider's separation-of-duties \(SoD\) analysis result in the **riskAnalysisResults** property of a [resourceRoleRiskAnalysisResult](https://learn.microsoft.com/en-us/graph/api/resources/resourceroleriskanalysisresult?view=graph-rest-1.0).

This complex type contains read-only, service-generated values returned as part of an [accessPackageAssignmentRequest](https://learn.microsoft.com/en-us/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0). It has no independent identifier, endpoint, or mutation operations. Missing, empty, reduced, or withheld results don't establish that access is free of SoD conflicts.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| externalReferenceUrl | String | The URL of the originating system's analysis report, if available. The originating system independently controls access to the report. Read-only. Nullable. |
| violations | [riskAnalysisViolation](https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisviolation?view=graph-rest-1.0) collection | The stored findings for this analysis result. Read-only. Non-nullable. The returned collection might not represent all conflicts; don't use its size as a complete conflict count. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.riskAnalysisResult",
  "externalReferenceUrl": "String",
  "violations": [
    {
      "@odata.type": "microsoft.graph.riskAnalysisViolation"
    }
  ]
}
```
