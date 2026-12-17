<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/resourceroleriskanalysisresult?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# resourceRoleRiskAnalysisResult resource type

Namespace: microsoft.graph

Represents separation-of-duties \(SoD\) risk analysis results for a resource role in the **resourceRoleRiskAnalysisResults** property of an [accessPackageAssignmentRequest](https://learn.microsoft.com/en-us/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-1.0).

This complex type contains read-only, service-generated values. It has no independent identifier or endpoint and can't be created, updated, or deleted separately from the request. Result visibility depends on the caller and the read path used to retrieve the request.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| riskAnalysisResults | [riskAnalysisResult](https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisresult?view=graph-rest-1.0) collection | The stored analysis results for the resource role. Read-only. Non-nullable. An empty collection doesn't establish that access is free of SoD conflicts. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| resourceRole | [accessPackageResourceRole](https://learn.microsoft.com/en-us/graph/api/resources/accesspackageresourcerole?view=graph-rest-1.0) | The existing resource role associated with the analysis results. Read-only. Nullable. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.resourceRoleRiskAnalysisResult",
  "riskAnalysisResults": [
    {
      "@odata.type": "microsoft.graph.riskAnalysisResult"
    }
  ]
}
```
