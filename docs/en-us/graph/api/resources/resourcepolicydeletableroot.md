<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydeletableroot?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# resourcePolicyDeletableRoot resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides access to deleted resource policy definitions and assignments through the **deletedItems** relationship of [resourcePolicyRoot](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyroot?view=graph-rest-beta#relationships).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List deleted definitions](https://learn.microsoft.com/en-us/graph/api/resourcepolicydeletableroot-list-definitions?view=graph-rest-beta) | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) collection | List deleted definitions. |
| [List deleted assignments](https://learn.microsoft.com/en-us/graph/api/resourcepolicydeletableroot-list-assignments?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) collection | List deleted assignments. |
| [Restore definition](https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinition-restore?view=graph-rest-beta) | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) | Restore a deleted definition. |
| [Restore assignment](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-restore?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) | Restore a deleted assignment. |
| [Permanently delete definition](https://learn.microsoft.com/en-us/graph/api/resourcepolicydeletableroot-delete-definitions?view=graph-rest-beta) | None | Permanently delete a deleted definition. |
| [Permanently delete assignment](https://learn.microsoft.com/en-us/graph/api/resourcepolicydeletableroot-delete-assignments?view=graph-rest-beta) | None | Permanently delete a deleted assignment. |

## Properties

None.

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| assignments | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) collection | The deleted assignments retained for 30 days, during which they can be restored. |
| definitions | [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) collection | The deleted definitions retained for 30 days, during which they can be restored. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.resourcePolicyDeletableRoot"
}
```
