<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschematablecolumn?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-09 -->

# huntingSchemaTableColumn resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a column in an advanced hunting table. Appears in the **columns** property of [huntingSchemaTable](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschematable?view=graph-rest-beta), returned by the [getHuntingSchema](https://learn.microsoft.com/en-us/graph/api/security-security-gethuntingschema?view=graph-rest-beta) and [getHuntingSchemaTables](https://learn.microsoft.com/en-us/graph/api/security-security-gethuntingschematables?view=graph-rest-beta) functions. Also describes output columns in the **outputColumns** property of [huntingSchemaBuiltInFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemabuiltinfunction?view=graph-rest-beta) and [huntingSchemaSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingschemasavedfunction?view=graph-rest-beta).

Also used by the **outputColumns** property of [huntingSavedFunction](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta) to describe columns computed from a saved function's KQL body.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| dataType | String | Data type of the column \(for example, `DateTime`, `String`\). Required. |
| description | String | Description of the column. |
| name | String | Name of the column. Required. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "dataType": "String",
  "description": "String",
  "name": "String"
}
```
