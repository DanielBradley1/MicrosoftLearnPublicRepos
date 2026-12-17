<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/policyevaluationdetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-20 -->

# policyEvaluationDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the result of evaluating an individual Entra Resource Policy \(ERP\) for a Microsoft Graph request. The **policyDetails** property of [resourcePolicyEvaluationEvent](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyevaluationevent?view=graph-rest-beta) contains these results and is returned only when requested with `$select`.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| applicabilityEvaluationError | String | The applicability check error, if any, truncated to 256 characters. |
| appliedPolicyEffects | [policyEffect](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#policyeffect-values) | The single effect applied by the policy. The possible values are: `compliant`, `deny`, `unknownFutureValue`. |
| assignedPolicyDisplayName | String | The display name of the assigned policy. |
| assignmentUniqueName | String | The unique name of the policy assignment. |
| evaluationError | String | The effect evaluation error, if any, truncated to 256 characters. |
| fetchDetails | [fetchDetail](https://learn.microsoft.com/en-us/graph/api/resources/fetchdetail?view=graph-rest-beta) collection | The details of side-channel Microsoft Graph reads performed during evaluation. Currently emitted as an empty collection. |
| isApplicable | Boolean | When `true`, the policy applies to the request. Not nullable. |
| isCompliant | Boolean | When `true`, the request complies with the policy. Not nullable. |
| isEnforced | Boolean | When `true`, the policy assignment uses the `Enforce` enforcement mode. This value doesn't indicate whether the request was denied. Not nullable. |
| policyLoadingError | String | The policy loading error, if any, truncated to 256 characters. |
| policyMessage | String | The policy message, such as a deny reason, truncated to 256 characters.  <br>  <br>**Note**: Don't include sensitive data in deny reasons because deny reasons appear in the policy evaluation logs. |
| policyVersion | String | The version of the policy, in `major.minor.patch` format. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.policyEvaluationDetail",
  "assignmentUniqueName": "String",
  "assignedPolicyDisplayName": "String",
  "appliedPolicyEffects": "String",
  "isEnforced": "Boolean",
  "isCompliant": "Boolean",
  "isApplicable": "Boolean",
  "policyMessage": "String",
  "evaluationError": "String",
  "applicabilityEvaluationError": "String",
  "policyLoadingError": "String",
  "policyVersion": "String",
  "fetchDetails": [
    {
      "@odata.type": "microsoft.graph.fetchDetail",
      "path": "String",
      "durationMs": "Integer"
    }
  ]
}
```
