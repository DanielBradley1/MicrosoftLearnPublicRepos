<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencesnapshotconfiguration?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPcUserSettingsPersistenceSnapshotConfiguration resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the frequency settings for automatic snapshots of user settings persistence profiles. Automatic snapshots are enabled by default whenever user settings persistence is enabled. The `snapshotConfiguration` default remains `null` for backward compatibility and does not disable automatic snapshots. This type doesn't expose an independent enable or disable setting.

Used by the **snapshotConfiguration** property of a [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| autoSnapshotFrequencyInDays | Int32 | Indicates how often automatic snapshots are taken, in days. Allowed range is `7` to `30`. Default value is `30`. Nullable. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPcUserSettingsPersistenceSnapshotConfiguration",
  "autoSnapshotFrequencyInDays": "Int32"
}
```
