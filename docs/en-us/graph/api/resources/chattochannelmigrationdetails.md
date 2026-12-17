<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/chattochannelmigrationdetails?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# chatToChannelMigrationDetails resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents details about the migration of a chat to a channel, including the destination, migration time, and initiator. This type is returned in the **channelMigrationDetails** property of the source [chat](https://learn.microsoft.com/en-us/graph/api/resources/chat?view=graph-rest-beta) after the migration.

Use the **targetChannel** property to identify the destination channel and the team that contains it, **migratedAtDateTime** to determine when the migration occurred, and **initiator** to identify the user who initiated it. These details are read-only.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| initiator | [identitySet](https://learn.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-beta) | Identity of the user who initiated the migration. Read-only. |
| migratedAtDateTime | DateTimeOffset | Date and time when the chat was migrated, in UTC. The timestamp uses ISO 8601 format. Read-only. |
| targetChannel | [channelIdentity](https://learn.microsoft.com/en-us/graph/api/resources/channelidentity?view=graph-rest-beta) | Identity of the channel that the chat was migrated to, and the team that contains it. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.chatToChannelMigrationDetails",
  "targetChannel": {
    "@odata.type": "microsoft.graph.channelIdentity"
  },
  "migratedAtDateTime": "String (timestamp)",
  "initiator": {
    "@odata.type": "microsoft.graph.identitySet"
  }
}
```
