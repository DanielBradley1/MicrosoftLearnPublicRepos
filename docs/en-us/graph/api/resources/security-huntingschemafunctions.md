<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemafunctions?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-09 -->

# huntingSchemaFunctions resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains the two categories of advanced hunting functions accessible to the caller: built-in functions and saved functions. Represents the **functions** property of [huntingSchemaResult](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemaresult?view=graph-rest-beta), returned by the [getHuntingSchema](https://learn.microsoft.com/en-us/graph/api/security-security-gethuntingschema?view=graph-rest-beta) function.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| builtInFunctions | [microsoft.graph.security.huntingSchemaBuiltInFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemabuiltinfunction?view=graph-rest-beta) collection | Prebuilt functions included with Microsoft Defender XDR advanced hunting. |
| savedFunctions | [microsoft.graph.security.huntingSchemaSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemasavedfunction?view=graph-rest-beta) collection | Custom functions available to the caller. Delegated access includes tenant-shared functions and the signed-in user's personal functions. Application-only access includes tenant-shared functions, not private user functions. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "builtInFunctions": [{"@odata.type": "microsoft.graph.security.huntingSchemaBuiltInFunction"}],
  "savedFunctions": [{"@odata.type": "microsoft.graph.security.huntingSchemaSavedFunction"}]
}
```
