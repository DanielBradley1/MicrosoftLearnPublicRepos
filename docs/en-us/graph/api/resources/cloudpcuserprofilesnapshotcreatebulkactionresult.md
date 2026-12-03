<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshotcreatebulkactionresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPcUserProfileSnapshotCreateBulkActionResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the result of the [Bulk create user profile snapshot](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-bulkcreateuserprofilesnapshot?view=graph-rest-beta) action. Failed items are cloud profile IDs from the **cloudProfileIds** request parameter. The inherited **totalCount** and **failedCount** properties count cloud profile IDs.

Inherits from [cloudPcUserProfileBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| failedCloudProfileIds | String collection | Indicates the cloud profile IDs that were rejected by the backend service due to input validation and did not launch. The collection is always present but is empty when no cloud profile IDs failed. Read-Only. |
| failedCount | Int32 | Indicates the number of input IDs that were rejected by the backend service during input validation and therefore didn't launch. Read-Only. Inherited from [cloudPcUserProfileBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-beta). |
| totalCount | Int32 | Indicates the total number of distinct input IDs the service attempted to act on. Read-Only. Inherited from [cloudPcUserProfileBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-beta). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPcUserProfileSnapshotCreateBulkActionResult",
  "totalCount": "Int32",
  "failedCount": "Int32",
  "failedCloudProfileIds": [
    "String"
  ]
}
```
