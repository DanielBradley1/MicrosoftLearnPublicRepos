<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/resourceroleriskanalysisresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# resourceRoleRiskAnalysisResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents risk analysis results for a resource role in an access package assignment request.

The **resourceRoleRiskAnalysisResults** property of an [accessPackageAssignmentRequest](https://learn.microsoft.com/en-us/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-beta) contains objects of this type. The results are read-only and currently describe separation of duties \(SoD\) analysis provided by SAP Access Control.

Result inclusion depends on tenant feature enablement and the caller's relationship to the request and the read operation. An empty or unavailable collection alone doesn't establish that no conflicts exist. See [filterByCurrentUser](https://learn.microsoft.com/en-us/graph/api/accesspackageassignmentrequest-filterbycurrentuser?view=graph-rest-beta) for the supported caller-specific views.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| riskAnalysisResults | [riskAnalysisResult](https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisresult?view=graph-rest-beta) collection | Risk analysis results associated with the resource role. Read-only. Not nullable. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| resourceRole | [accessPackageResourceRole](https://learn.microsoft.com/en-us/graph/api/resources/accesspackageresourcerole?view=graph-rest-beta) | The resource role evaluated for this request. Read-only. Nullable. Use `$expand=resourceRoleRiskAnalysisResults/resourceRole` on an eligible assignment-request read to retrieve the role. Expansion doesn't bypass result-inclusion rules. |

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
