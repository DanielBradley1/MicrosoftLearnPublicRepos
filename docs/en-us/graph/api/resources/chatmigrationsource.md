<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/chatmigrationsource?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# chatMigrationSource resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a [chat](https://learn.microsoft.com/en-us/graph/api/resources/chat?view=graph-rest-beta) that is the source of a migration.

Inherits from [migrationSource](https://learn.microsoft.com/en-us/graph/api/resources/migrationsource?view=graph-rest-beta).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| chatId | String | ID of the source chat. Read-only. |
| tenantId | String | ID of the tenant that contains the source chat. Inherited from [migrationSource](https://learn.microsoft.com/en-us/graph/api/resources/migrationsource?view=graph-rest-beta). Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.chatMigrationSource",
  "tenantId": "String",
  "chatId": "String"
}
```
