<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/policyappliesto?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# policyAppliesTo resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Describes the target resource or action and operations in the **appliesTo** property of [resourcePolicyRule](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyrule?view=graph-rest-beta).

The service computes these read-only properties from the Rego policy's `__metadata__.selector`. The selector must contain a supported **resourceName** and a nonempty **operations** array. Resource names and operation names are case-sensitive. Specify operation names as strings in the Rego array, such as `["create", "updateOrUpsert"]`; the JSON response represents the selected operations as a flagged enumeration.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| includeDerivedTypes | Boolean | Indicates whether applicability includes derived resource types. The default is `true` for resource targets. Action targets use exact matching; omit **includeDerivedTypes** from the metadata selector for action targets. Read-only. |
| operations | [policyApplicableOperations](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#policyapplicableoperations-values) | The operations extracted from `__metadata__.selector.operations`. Specify at least one of `create`, `updateOrUpsert`, `delete`, or `invokeAction` in the selector; use `invokeAction` for action targets. This flagged enumeration allows multiple members to be selected simultaneously. The possible values are: `create`, `updateOrUpsert`, `delete`, `invokeAction`, `unknownFutureValue`. Read-only. |
| resourceName | String | The entity type name or fully qualified action name extracted from `__metadata__.selector.resourceName`, such as `microsoft.graph.application` or `microsoft.graph.application/microsoft.graph.addPassword`. Supports `$filter` \(`eq`\) through **rule/appliesTo/resourceName** on policy definitions. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.policyAppliesTo",
  "operations": "String",
  "resourceName": "String",
  "includeDerivedTypes": "Boolean"
}
```
