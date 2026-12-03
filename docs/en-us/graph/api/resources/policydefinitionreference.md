<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/policydefinitionreference?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# policyDefinitionReference resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Identifies the resource policy definition and version in the **assignedPolicy** property of [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta).

Inherits from [assignedPolicyReference](https://learn.microsoft.com/en-us/graph/api/resources/assignedpolicyreference?view=graph-rest-beta). Set `@odata.type` to `#microsoft.graph.policyDefinitionReference`.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| policyUniqueName | String | The unique name of the referenced policy definition. |
| version | String | The semantic version of the policy definition to assign. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| policyDefinition | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) | The referenced policy definition. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.policyDefinitionReference",
  "policyUniqueName": "String",
  "version": "String"
}
```
