<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyroot?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# resourcePolicyRoot resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides access to resource policy definitions, assignments, tenant-wide configuration, deleted items, and policy evaluation under `/admin/resourcePolicy`.

Resource policies use policy-as-code to evaluate Microsoft Graph resource changes. Define rules in Rego, assign a definition version at tenant scope, and evaluate requests before enabling enforcement. Evaluation and enforcement are distinct: `doNotEnforce` records outcomes without applying the effect; `enforce` applies the effect.

Access this container through the **resourcePolicy** relationship of [admin](https://learn.microsoft.com/en-us/graph/api/resources/admin?view=graph-rest-beta).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List definitions](https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-list-definitions?view=graph-rest-beta) | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) collection | List customer-authored definitions. |
| [List built-in definitions](https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-list-builtindefinitions?view=graph-rest-beta) | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) collection | List read-only Microsoft-authored definitions. |
| [List assignments](https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-list-assignments?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) collection | List assignments. |
| [Evaluate assigned policies](https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-evaluateassignedpolicies?view=graph-rest-beta) | [policiesEvaluationResult](https://learn.microsoft.com/en-us/graph/api/resources/policiesevaluationresult?view=graph-rest-beta) | Evaluate the applicable assignments for an API request. |
| [Evaluate policy](https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-evaluatepolicy?view=graph-rest-beta) | [policiesEvaluationResult](https://learn.microsoft.com/en-us/graph/api/resources/policiesevaluationresult?view=graph-rest-beta) | Evaluate an inline Rego policy for an API request. |

## Properties

None.

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| assignments | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) collection | The policy assignments in the tenant. |
| builtInDefinitions | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) collection | The read-only Microsoft-authored policy definitions available to the tenant. Built-in definitions and their previous versions can't be created, updated, or deleted by callers. |
| configuration | [resourcePolicyConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyconfiguration?view=graph-rest-beta) | The tenant-wide resource policy configuration singleton. |
| definitions | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) collection | The customer-authored policy definitions. |
| deletedItems | [resourcePolicyDeletableRoot](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydeletableroot?view=graph-rest-beta) | The container for deleted definitions and assignments. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.resourcePolicyRoot"
}
```
