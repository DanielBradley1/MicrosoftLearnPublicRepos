<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# riskAnalysisResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the findings and external report reference for a risk analysis.

The **riskAnalysisResults** property of a [resourceRoleRiskAnalysisResult](https://learn.microsoft.com/en-us/graph/api/resources/resourceroleriskanalysisresult?view=graph-rest-beta) contains objects of this type. These read-only results currently describe separation of duties \(SoD\) analysis provided by SAP Access Control for an access package assignment request.

Access to an external report requires authorization in the originating system. Microsoft Graph permissions don't grant access to that report.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| externalReferenceUrl | String | The URL of the risk analysis report in the originating system. Read-only. Nullable. |
| violations | [riskAnalysisViolation](https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisviolation?view=graph-rest-beta) collection | Violations reported by the risk analysis provider. An empty collection alone doesn't establish that an assignment is free of conflicts. Read-only. Not nullable. |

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
