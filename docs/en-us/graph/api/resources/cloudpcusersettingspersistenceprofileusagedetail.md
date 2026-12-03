<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceprofileusagedetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPCUserSettingsPersistenceProfileUsageDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Describes the usage detail of the cloud profile for specific Cloud PC user settings persistence, including the current used size and the last sync time.

Used by the **usageDetail** property of a [cloudPCUserSettingsPersistenceProfile](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceprofile?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| lastUsedSizeSyncDateTime | DateTimeOffset | The last time the user settings persistence profile size was synchronized. For example, midnight UTC on Jan 1, 2025 looks like this: `2025-01-01T00:00:00Z`. Read-Only. |
| profileUsedSizeInGB | Double | Indicates the size in gigabytes of the cloud profile for a specific user. For example, 10 GB used size returns `10` as a response. Read-Only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPCUserSettingsPersistenceProfileUsageDetail",
  "profileUsedSizeInGB": "Double",
  "lastUsedSizeSyncDateTime": "String (timestamp)"
}
```
