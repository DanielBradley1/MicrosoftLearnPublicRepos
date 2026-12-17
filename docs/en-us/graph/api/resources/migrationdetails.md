<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/migrationdetails?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# migrationDetails resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents details of a migration that a [chatMessage](https://learn.microsoft.com/en-us/graph/api/resources/chatmessage?view=graph-rest-beta) took part in. For example, when a chat is converted to a channel, each message copied into the channel identifies the source chat in **migrationSource**.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| migratedAtDateTime | DateTimeOffset | Date and time of the migration, in UTC. The timestamp uses ISO 8601 format. Read-only. |
| migrationReason | chatMessageMigrationReason | The reason for the migration. The possible values are: `chatToChannelConversion`, `import`, `moveToChannel`, `unknownFutureValue`. Read-only. |
| migrationSource | [migrationSource](https://learn.microsoft.com/en-us/graph/api/resources/migrationsource?view=graph-rest-beta) | The source of the migration. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.migrationDetails",
  "migrationReason": "String",
  "migrationSource": {
    "@odata.type": "microsoft.graph.migrationSource"
  },
  "migratedAtDateTime": "String (timestamp)"
}
```
