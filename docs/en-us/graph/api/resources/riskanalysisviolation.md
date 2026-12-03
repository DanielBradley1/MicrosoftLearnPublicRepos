<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisviolation?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# riskAnalysisViolation resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a violation reported by a risk analysis provider.

The **violations** property of a [riskAnalysisResult](https://learn.microsoft.com/en-us/graph/api/resources/riskanalysisresult?view=graph-rest-beta) contains objects of this type. These read-only findings currently describe separation of duties \(SoD\) conflicts reported by SAP Access Control.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| description | String | The provider's description of the violation. Read-only. Nullable. |
| level | String | The severity reported by the provider, for example, `Medium` or `High`. This property is a provider-defined string, not an enumeration with a fixed set of values. Read-only. Nullable. |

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
