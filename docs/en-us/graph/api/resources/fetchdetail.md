<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/fetchdetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-20 -->

# fetchDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a side-channel Microsoft Graph read performed during Entra Resource Policy \(ERP\) evaluation. The **fetchDetails** property of [policyEvaluationDetail](https://learn.microsoft.com/en-us/graph/api/resources/policyevaluationdetail?view=graph-rest-beta) contains these details.

The fetch details are currently emitted as an empty collection.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| durationMs | Int32 | The duration of the read, in milliseconds. |
| path | String | The Microsoft Graph path of the side-channel read. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.fetchDetail",
  "path": "String",
  "durationMs": "Integer"
}
```
