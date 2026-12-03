<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/assignedpolicyreference?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# assignedPolicyReference resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides the abstract base for the **assignedPolicy** property of [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta).

This type is abstract and can't be instantiated directly. Use the derived [policyDefinitionReference](https://learn.microsoft.com/en-us/graph/api/resources/policydefinitionreference?view=graph-rest-beta) type, identified by `@odata.type`. No policy-set reference type is exposed by this schema.

## Methods

None.

## Properties

None.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.assignedPolicyReference"
}
```
