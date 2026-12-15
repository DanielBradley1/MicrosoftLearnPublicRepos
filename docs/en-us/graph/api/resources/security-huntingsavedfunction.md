<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-11 -->

# huntingSavedFunction resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a saved advanced hunting function in Microsoft Defender XDR. A saved function contains reusable Kusto Query Language \(KQL\) logic and can be private to its creator or shared with the organization.

Applications can use a caller-provided, immutable **id** to manage functions through repeatable deployments. [Update](https://learn.microsoft.com/en-us/graph/api/security-huntingsavedfunction-update?view=graph-rest-beta) supports upsert: it creates a function if the specified ID doesn't exist.

Delegated callers can access functions permitted by their existing Defender hunting access. Application-only callers can access only shared organizational functions. These APIs don't require a separate Microsoft Entra admin role in addition to the applicable Graph permission and Defender access.

Updates and deletions use last-write-wins semantics. The service doesn't expose an ETag or enforce `If-Match` preconditions. Concurrent updates can overwrite one another, and a deletion can remove a function modified since it was last read. Don't rely on `lastModifiedDateTime` or a `412 Precondition Failed` response to prevent stale writes.

Inherits from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/security-list-huntingsavedfunctions?view=graph-rest-beta) | [microsoft.graph.security.huntingSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta) collection | Get saved-function metadata without the KQL body. |
| [Create](https://learn.microsoft.com/en-us/graph/api/security-post-huntingsavedfunctions?view=graph-rest-beta) | [microsoft.graph.security.huntingSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta) | Create a saved function with a caller-provided ID. |
| [Get](https://learn.microsoft.com/en-us/graph/api/security-huntingsavedfunction-get?view=graph-rest-beta) | [microsoft.graph.security.huntingSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta) | Get a saved function, including its KQL body. |
| [Update](https://learn.microsoft.com/en-us/graph/api/security-huntingsavedfunction-update?view=graph-rest-beta) | [microsoft.graph.security.huntingSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta) | Update a saved function, or create it if the ID doesn't exist. |
| [Delete](https://learn.microsoft.com/en-us/graph/api/security-delete-huntingsavedfunctions?view=graph-rest-beta) | None | Delete a saved function. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| body | String | KQL definition of the function. Omitted from collection responses; use [Get](https://learn.microsoft.com/en-us/graph/api/security-huntingsavedfunction-get?view=graph-rest-beta) to retrieve it. |
| createdBy | String | Identity of the function's creator. Read-only. |
| description | String | Description of the function. |
| functionType | microsoft.graph.security.huntingFunctionType | Classification of the function. Read-only. The possible values are: `defenderBuiltinFunction`, `logAnalyticsBuiltinFunction`, `defenderSavedFunction`, `logAnalyticsSavedFunction`, `unknownFutureValue`. These enum values don't imply that this API supports managing built-in or Log Analytics functions. |
| id | String | Immutable, caller-provided identifier. Must start with a letter, contain only letters, numbers, dashes, or underscores, and be no longer than 100 characters. Inherited from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta). |
| inputParameters | [microsoft.graph.security.huntingSchemaFunctionParameter](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemafunctionparameter?view=graph-rest-beta) collection | Input parameter definitions owned by the function. Updated as a collection with the parent function; parameters aren't independently addressable resources. |
| isReadOnly | Boolean | Indicates whether the function is read-only for the caller. Read-only. |
| isShared | Boolean | Indicates whether the function is shared with the organization. Set on creation and can't be changed. Application-only callers must set this property to `true` when creating a function. |
| lastModifiedBy | String | Identity of the last caller to modify the function. Read-only. |
| lastModifiedDateTime | DateTimeOffset | Date and time the function was last modified, in ISO 8601 format and UTC. Informational only; not a concurrency token. Read-only. |
| name | String | Name of the function. |
| outputColumns | [microsoft.graph.security.huntingSchemaTableColumn](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschematablecolumn?view=graph-rest-beta) collection | Output column definitions computed from the KQL body. Columns aren't independently addressable resources. Read-only. |
| path | String | Folder path used to organize the function. |
| resourceId | String | Service-generated resource identifier. This value is distinct from the caller-provided **id**. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.huntingSavedFunction",
  "id": "String (identifier)",
  "functionType": "String",
  "resourceId": "String",
  "name": "String",
  "path": "String",
  "description": "String",
  "body": "String",
  "isShared": "Boolean",
  "isReadOnly": "Boolean",
  "createdBy": "String",
  "lastModifiedBy": "String",
  "lastModifiedDateTime": "String (timestamp)",
  "inputParameters": [
    {
      "@odata.type": "microsoft.graph.security.huntingSchemaFunctionParameter"
    }
  ],
  "outputColumns": [
    {
      "@odata.type": "microsoft.graph.security.huntingSchemaTableColumn"
    }
  ]
}
```
