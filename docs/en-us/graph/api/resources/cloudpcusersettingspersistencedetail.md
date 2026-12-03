<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPCUserSettingsPersistenceDetail resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the configuration that indicates whether Cloud PC user settings persistence is enabled. When enabled, Windows 365 saves user-specific application data in a central cloud storage location and reconnects the user to that storage upon each connection.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [Get](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-get?view=graph-rest-beta) | [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) | Get a specific [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) under the selected policy assignment. |
| [Update](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-update?view=graph-rest-beta) | None | Update the specific [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) object for the selected policy assignment. |
| [List user profile snapshots](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-list-userprofilesnapshots?view=graph-rest-beta) | [cloudPcUserProfileSnapshot](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta) collection | List all [snapshots](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta) for a [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) resource through the **userProfileSnapshots** navigation property. |
| [Bulk create user profile snapshot](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-bulkcreateuserprofilesnapshot?view=graph-rest-beta) | [cloudPcUserProfileBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-beta) | Trigger a manual snapshot for selected user settings persistence profiles as a long-running operation. |
| [Bulk export user profile snapshot](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-bulkexportuserprofilesnapshot?view=graph-rest-beta) | [cloudPcUserProfileBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-beta) | Export selected snapshots to a customer-managed Azure storage account as a long-running operation. |
| [Batch delete user settings persistence profile](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-batchcleanupusersettingspersistenceprofile?view=graph-rest-beta) | None | Delete a list of selected [user settings persistence](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) profiles that aren't attached to a specific user's Cloud PC in the Cloud PC policy assignment. |
| [Retrieve user settings persistence profiles](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-retrieveusersettingspersistenceprofiles?view=graph-rest-beta) | [cloudPCUserSettingsPersistenceProfile](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceprofile?view=graph-rest-beta) collection | Retrieve the user storage list for Cloud PC [user settings persistence](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) under the selected Cloud PC policy assignment. |
| [Retrieve user settings persistence usage](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-retrieveusersettingspersistenceprofileusage?view=graph-rest-beta) | [cloudPCUserSettingsPersistenceUsageResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceusageresult?view=graph-rest-beta) | Retrieve the usage of Cloud PC [user settings persistence](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) in the selected Cloud PC policy assignment. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| autoCleanupDetail | [cloudPCUserSettingsPersistenceAutoCleanupDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceautocleanupdetail?view=graph-rest-beta) | The specific settings which enables auto cleanup inactive detached profiles for user settings persistence. The default value is `null` |
| gracePeriodEndDateTime | DateTimeOffset | Indicates the grace period end time when user settings persistence exceeds the available quota. If usage exceeds the available quota when the grace period expires, the system automatically deletes the profile with the oldest last attached timestamp. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is `2014-01-01T00:00:00Z`. Read-only. |
| id | String | Indicates the unique identifier for the Cloud PC user settings persistence configuration for a single policy collection. Required. Read-only. |
| snapshotConfiguration | [cloudPcUserSettingsPersistenceSnapshotConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencesnapshotconfiguration?view=graph-rest-beta) | The specific settings for automatic snapshots of user settings persistence profiles. The default value is `null`. |
| storageConfiguration | [cloudPcStorageConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-beta) | Configures the storage behavior for persisted user settings. When `storageSizingType` is `fixed`, `allocatedStorageSizeCategory` determines the hard storage cap. When `dynamic`, `allocatedStorageSizeCategory` represents the maximum the profile can grow to based on usage. Only applicable for `sharedByEntraGroup` provisioning policies. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| userProfileSnapshots | [cloudPcUserProfileSnapshot](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta) collection | The collection of point-in-time snapshots of user settings persistence cloud profiles for this assignment. Snapshots are created either automatically by the background service based on `snapshotConfiguration`, or manually triggered by an IT admin via the `bulkCreateUserProfileSnapshot` action. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPCUserSettingsPersistenceDetail",
  "id": "String (identifier)",
  "gracePeriodEndDateTime": "String (timestamp)",
  "storageConfiguration": {
    "@odata.type": "microsoft.graph.cloudPcStorageConfiguration"
  },
  "autoCleanupDetail": {
    "@odata.type": "microsoft.graph.cloudPCUserSettingsPersistenceAutoCleanupDetail"
  },
  "snapshotConfiguration": {
    "@odata.type": "microsoft.graph.cloudPcUserSettingsPersistenceSnapshotConfiguration"
  }
}
```
