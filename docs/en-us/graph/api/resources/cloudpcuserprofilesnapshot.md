<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPcUserProfileSnapshot resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a point-in-time snapshot of a user settings persistence cloud profile. Snapshots are created either automatically by the background service based on the snapshot configuration, or triggered manually by an IT admin. Snapshots can be used for disaster recovery and restore scenarios.

Used by the **userProfileSnapshots** relationship of a [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta).

Inherits from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-list-userprofilesnapshots?view=graph-rest-beta) | [cloudPcUserProfileSnapshot](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta) collection | List all [snapshots](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta) for a [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) resource through the **userProfileSnapshots** navigation property. |
| [Restore](https://learn.microsoft.com/en-us/graph/api/cloudpcuserprofilesnapshot-restore?view=graph-rest-beta) | None | Restore a user settings persistence profile from the bound snapshot as a long-running operation. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| cloudProfileId | String | Indicates the unique identifier of the user settings persistence profile that this snapshot belongs to. Used to associate a snapshot with its parent profile. Read-only. Not nullable. |
| createdDateTime | DateTimeOffset | Indicates the date and time at which the snapshot was taken. The value can't be modified and is automatically populated when the snapshot is created. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 looks like this: `2014-01-01T00:00:00Z`. Read-only. Not nullable. |
| expirationDateTime | DateTimeOffset | Indicates the date and time when the snapshot expires and is no longer available for restore or export. The value is automatically calculated by the system. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 looks like this: `2014-01-01T00:00:00Z`. Read-only. Nullable. |
| id | String | Indicates the unique identifier of the user settings persistence profile snapshot. This identifier is assigned when the snapshot is created. Read-only. Not nullable. Inherited from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta). |
| lastRestoredDateTime | DateTimeOffset | Indicates the date and time when this snapshot was last used for a restore operation. The value is `null` if the snapshot was never restored. The timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 looks like this: `2014-01-01T00:00:00Z`. Read-only. Nullable. |
| snapshotSizeInGB | Int32 | Indicates the size of the snapshot in gigabytes \(GB\). Read-only. Nullable. |
| snapshotType | [cloudPcUserSettingsPersistenceSnapshotType](#cloudpcusersettingspersistencesnapshottype-values) | Indicates the type of snapshot and how it was created. Default value is `automatic`. Possible values are: `automatic`, `manual`, `unknownFutureValue`. Read-only. Not nullable. |
| userPrincipalName | String | Indicates the user principal name \(UPN\) of the user who owns the profile. Example: `json@contoso.com`. Read-only. Not nullable. |

### cloudPcUserSettingsPersistenceSnapshotType values

Describes the type of snapshot for a user settings persistence profile.

| Member | Description |
| :--- | :--- |
| automatic | Default. Indicates the snapshot was created automatically by the system based on the configured snapshot frequency defined in [cloudPcUserSettingsPersistenceSnapshotConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencesnapshotconfiguration?view=graph-rest-beta). |
| manual | Indicates the snapshot was created manually by an IT admin via the [Bulk create user profile snapshot](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-bulkcreateuserprofilesnapshot?view=graph-rest-beta) action. |
| unknownFutureValue | Evolvable enumeration sentinel value. Don't use. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPcUserProfileSnapshot",
  "id": "String (identifier)",
  "cloudProfileId": "String",
  "userPrincipalName": "String",
  "snapshotType": "String",
  "snapshotSizeInGB": "Integer",
  "createdDateTime": "String (timestamp)",
  "expirationDateTime": "String (timestamp)",
  "lastRestoredDateTime": "String (timestamp)"
}
```
