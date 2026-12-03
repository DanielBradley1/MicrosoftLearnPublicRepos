<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/policyevaluationerrordetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# policyEvaluationErrorDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains policy loading and evaluation errors in the **errorDetails** property of [policiesEvaluationDetail](https://learn.microsoft.com/en-us/graph/api/resources/policiesevaluationdetail?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| applicabilityEvaluationError | String | The error from evaluating policy applicability, or null when no applicability error occurred. |
| effectEvaluationError | String | The error from evaluating the policy effect, or null when no effect evaluation error occurred. |
| policyLoadingError | String | The error from loading the policy, or null when no loading error occurred. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.policyEvaluationErrorDetail",
  "policyLoadingError": "String",
  "applicabilityEvaluationError": "String",
  "effectEvaluationError": "String"
}
```
