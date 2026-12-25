<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinitionversion?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# resourcePolicyDefinitionVersion resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a previous version of the Rego policy and parameter schema available through the **previousVersions** relationship of [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta#relationships).

Updating a definition with changed Rego source creates a new current version and moves its previous current version into **previousVersions**. For example, updating version `1.0.0` to `1.1.0` makes version `1.0.0` available through this collection. Callers can read and delete previous versions of customer-authored definitions. The service manages version creation. Resubmitting identical Rego source doesn't create a new version. Previous versions of built-in definitions are read-only.

The **version** is extracted from this version's Rego package name. For example, `package graph.require_application_name["1.0.0"]` identifies version `1.0.0`. [Get a previous version](https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinitionversion-get?view=graph-rest-beta) with `Accept: text/plain` to retrieve its unescaped Rego policy.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinition-list-previousversions?view=graph-rest-beta) | [resourcePolicyDefinitionVersion](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinitionversion?view=graph-rest-beta) collection | List previous versions. |
| [Get](https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinitionversion-get?view=graph-rest-beta) | [resourcePolicyDefinitionVersion](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinitionversion?view=graph-rest-beta) | Read a previous version. |
| [Delete](https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinitionversion-delete?view=graph-rest-beta) | None | Delete a previous version of a customer-authored definition. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| lastModifiedDateTime | DateTimeOffset | The date and time the object was last modified, in ISO 8601 format and UTC. Read-only. |
| paramsSchema | [Json](https://learn.microsoft.com/en-us/graph/api/resources/json?view=graph-rest-beta) | The JSON parameter schema extracted from this version's Rego `__metadata__`, or null if none was declared. Read-only. |
| policy | String | The Rego policy for this version, represented as a JSON-escaped string in JSON responses. Read-only. |
| version | String | The three-part semantic version extracted from this version's Rego package name and its primary key. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.resourcePolicyDefinitionVersion",
  "version": "String (identifier)",
  "lastModifiedDateTime": "String (timestamp)",
  "policy": "String",
  "paramsSchema": {
    "@odata.type": "microsoft.graph.Json"
  }
}
```
