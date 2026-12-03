<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPcStorageConfiguration resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Describes the storage configuration for Cloud PC user settings persistence, including the sizing type and the allocated storage size.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| allocatedStorageSizeCategory | [cloudPcUserSettingsPersistenceStorageSizeCategory](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceconfiguration?view=graph-rest-beta#cloudpcusersettingspersistencestoragesizecategory-values) | Specifies the allocated storage size category for user settings persistence. The possible values are: `fourGB`, `eightGB`, `sixteenGB`, `thirtyTwoGB`, `sixtyFourGB`, `unknownFutureValue`. The default value is `fourGB`. |
| storageSizingType | [cloudPcStorageSizingType](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-beta#cloudpcstoragesizingtype-values) | Indicates the storage sizing type for user settings persistence. Specifies how per-profile storage is assigned. The possible values are: `dynamic`, `fixed`, `unknownFutureValue`. The default value is `fixed`. |

### cloudPcStorageSizingType values

| Member | Description |
| :--- | :--- |
| dynamic | Indicates the profile storage size can grow dynamically based on usage. When the dynamic cap is reached and no additional storage is available, profile allocations can't grow further. The cap is determined by the **allocatedStorageSizeCategory**; policies such as **gracePeriodEndDateTime** and **autoCleanupDetail.inactiveProfileRetentionDays** may be applied to reclaim space. The service might also enforce cleanup policies when the cap is exceeded. |
| fixed | Indicates the profile size is fixed to the allocated size. Each profile is given storage matching the **allocatedStorageSizeCategory**; the value doesn't change unless the admin updates the allocation. |
| unknownFutureValue | Evolvable enumeration sentinel value. Don't use. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPcStorageConfiguration",
  "allocatedStorageSizeCategory": "String",
  "storageSizingType": "String"
}
```
