<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/chattochannelmigrationeventmessagedetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-12 -->

# chatToChannelMigrationEventMessageDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents details of a chat-to-channel migration event. This type is returned on the system event message in the source [chat](https://learn.microsoft.com/en-us/graph/api/resources/chat?view=graph-rest-beta) that records the migration, and on the system event message in the destination [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta) that records its creation from the chat.

Inherits from [eventMessageDetail](https://learn.microsoft.com/en-us/graph/api/resources/eventmessagedetail?view=graph-rest-beta).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| initiator | [identitySet](https://learn.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-beta) | Identity of the user who initiated the migration. Read-only. |
| migratedAtDateTime | DateTimeOffset | Date and time when the chat was migrated, in UTC. The timestamp uses ISO 8601 format. Read-only. |
| sourceChatId | String | ID of the chat that was migrated. Read-only. |
| targetChannel | [channelIdentity](https://learn.microsoft.com/en-us/graph/api/resources/channelidentity?view=graph-rest-beta) | Identity of the channel that the chat was migrated to, and the team that contains it. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.chatToChannelMigrationEventMessageDetail",
  "sourceChatId": "String",
  "targetChannel": {
    "@odata.type": "microsoft.graph.channelIdentity"
  },
  "migratedAtDateTime": "String (timestamp)",
  "initiator": {
    "@odata.type": "microsoft.graph.identitySet"
  }
}
```

## Related content

- [Example response for an event message about a chat-to-channel migration](https://learn.microsoft.com/en-us/graph/system-messages/#chat-to-channel-migration)
- For more information about other types of events, see [System messages](https://learn.microsoft.com/en-us/graph/system-messages).
