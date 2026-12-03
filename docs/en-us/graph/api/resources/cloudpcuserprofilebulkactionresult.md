<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPcUserProfileBulkActionResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the abstract base result of a bulk action on user settings persistence cloud profile snapshots. Returned as the declared return type of the [Bulk create user profile snapshot](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-bulkcreateuserprofilesnapshot?view=graph-rest-beta) and [Bulk export user profile snapshot](https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-bulkexportuserprofilesnapshot?view=graph-rest-beta) actions. The response body is a concrete derived type identified by `@odata.type`: `cloudPcUserProfileSnapshotCreateBulkActionResult` for snapshot creation and `cloudPcUserProfileSnapshotExportBulkActionResult` for snapshot export.

Base type of [cloudPcUserProfileSnapshotCreateBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshotcreatebulkactionresult?view=graph-rest-beta) and [cloudPcUserProfileSnapshotExportBulkActionResult](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcuserprofilesnapshotexportbulkactionresult?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| failedCount | Int32 | Indicates the number of input IDs that the backend service rejected during input validation, which prevented the corresponding operations from starting. Read-only. |
| totalCount | Int32 | Indicates the total number of distinct input IDs the service attempted to act on. Read-Only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPcUserProfileBulkActionResult",
  "totalCount": "Int32",
  "failedCount": "Int32"
}
```
