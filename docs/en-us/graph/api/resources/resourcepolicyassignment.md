<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# resourcePolicyAssignment resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the assignment of a resource policy definition version to a scope, including parameter values and enforcement settings.

An assignment targets a specific definition version through **assignedPolicy**. To move the assignment to another version, update **assignedPolicy.version** on its **policyDefinitionReference** value. The service validates **params** against the referenced definition's **paramsSchema**.

Assignments default to `doNotEnforce`. A policy can report `deny` without blocking a request when enforcement is disabled.

Assignment responses include an `@odata.etag` annotation. For an update, retrieve the current assignment and supply that value in the `If-Match` request header. A stale ETag causes `412 Precondition Failed`; retrieve the latest assignment before retrying. [Upsert](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-upsert?view=graph-rest-beta) uses `Prefer: create-if-missing` to create or update an assignment.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-list-assignments?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) collection | List the policy assignments. |
| [Create](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-create?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) | Assign a policy definition version. |
| [Get](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-get?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) | Read an active or deleted assignment. |
| [Update](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-update?view=graph-rest-beta) | None | Update an assignment. |
| [Upsert](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-upsert?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) | Create an assignment, or update it with no response body if it exists. |
| [Delete](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-delete?view=graph-rest-beta) | None | Delete an active assignment. |
| [Permanently delete](https://learn.microsoft.com/en-us/graph/api/resourcepolicydeletableroot-delete-assignments?view=graph-rest-beta) | None | Permanently delete an assignment. |
| [Restore](https://learn.microsoft.com/en-us/graph/api/resourcepolicyassignment-restore?view=graph-rest-beta) | [resourcePolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyassignment?view=graph-rest-beta) | Restore a deleted assignment. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| assignedPolicy | [assignedPolicyReference](https://learn.microsoft.com/en-us/graph/api/resources/assignedpolicyreference?view=graph-rest-beta) | The reference to the policy definition and version to assign. Supply a [policyDefinitionReference](https://learn.microsoft.com/en-us/graph/api/resources/policydefinitionreference?view=graph-rest-beta) and its `@odata.type` discriminator. |
| createdDateTime | DateTimeOffset | The date and time the object was created, in ISO 8601 format and UTC. Read-only. Supports `$filter` \(`le`, `gt`\). |
| deletedDateTime | DateTimeOffset | The date and time the object was deleted, in ISO 8601 format and UTC. Null for an active object. Read-only. |
| enforcementMode | [enforcementMode](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#enforcementmode-values) | Controls whether the assignment's effect is applied. `doNotEnforce`, the default, evaluates and records the result without applying the effect. `enforce` applies the effect. The possible values are: `doNotEnforce`, `enforce`, `unknownFutureValue`. |
| isEnabled | Boolean | Indicates whether the assignment is evaluated. The default is `true`. Supports `$filter` \(`eq`\). |
| lastModifiedDateTime | DateTimeOffset | The date and time the object was last modified, in ISO 8601 format and UTC. Read-only. Supports `$filter` \(`le`, `gt`\). |
| params | [Json](https://learn.microsoft.com/en-us/graph/api/resources/json?view=graph-rest-beta) | The JSON parameter values for the assignment. Values are validated against the referenced definition's **paramsSchema**; declared defaults are applied. |
| scope | String | The scope of the assignment. Currently, only tenant-wide scope \(`/`\) is supported. The default is `/`. |
| uniqueName | String | The user-supplied, immutable unique name and primary key. Required on creation. Must start with an ASCII letter, contain only ASCII letters, digits, or underscores, and have at most 128 characters. The prefixes `microsoft` and `ms` \(including `msft`\) are reserved, regardless of case. This is the assignment's name, not the referenced definition's name. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.resourcePolicyAssignment",
  "uniqueName": "String (identifier)",
  "isEnabled": "Boolean",
  "scope": "String",
  "enforcementMode": "String",
  "createdDateTime": "String (timestamp)",
  "lastModifiedDateTime": "String (timestamp)",
  "deletedDateTime": "String (timestamp)",
  "assignedPolicy": {
    "@odata.type": "microsoft.graph.assignedPolicyReference"
  },
  "params": {
    "@odata.type": "microsoft.graph.Json"
  }
}
```
