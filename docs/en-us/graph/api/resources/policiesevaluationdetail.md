<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/policiesevaluationdetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# policiesEvaluationDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains a per-policy result in the **details** property of [policiesEvaluationResult](https://learn.microsoft.com/en-us/graph/api/resources/policiesevaluationresult?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| appliedPolicyEffects | [policyEffects](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#policyeffects-values) | The effect returned for this policy. Enforcement mode determines whether the effect is applied, not the reported effect. Read-only. This flagged enumeration allows multiple members to be selected simultaneously. The possible values are: `compliant`, `deny`, `unknownFutureValue`. |
| assignedPolicyDisplayName | String | The display name of the evaluated policy definition. Read-only. |
| assignmentUniqueName | String | The unique name of the evaluated assignment. Read-only. |
| enforcementMode | [enforcementMode](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#enforcementmode-values) | The enforcement mode of the evaluated assignment. Null for inline policy evaluations. Read-only. The possible values are: `doNotEnforce`, `enforce`, `unknownFutureValue`. |
| errorDetails | [policyEvaluationErrorDetail](https://learn.microsoft.com/en-us/graph/api/resources/policyevaluationerrordetail?view=graph-rest-beta) | The loading or evaluation errors for this policy, or null when there are no errors. Read-only. |
| reasons | String collection | The client-facing reasons supplied by a successfully evaluated noncompliant policy. Returned only when detailed results are requested and the policy supplies reasons. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.policiesEvaluationDetail",
  "assignmentUniqueName": "String",
  "assignedPolicyDisplayName": "String",
  "appliedPolicyEffects": "String",
  "enforcementMode": "String",
  "reasons": [
    "String"
  ],
  "errorDetails": {
    "@odata.type": "microsoft.graph.policyEvaluationErrorDetail"
  }
}
```
