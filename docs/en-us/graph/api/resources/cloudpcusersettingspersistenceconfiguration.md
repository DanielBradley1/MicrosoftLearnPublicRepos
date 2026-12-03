<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceconfiguration?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# cloudPcUserSettingsPersistenceConfiguration resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Indicates the user settings persistence configuration when you create Cloud PCs for this [provisioning policy](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcprovisioningpolicy?view=graph-rest-beta).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| userSettingsPersistenceEnabled | Boolean | Indicates whether user application settings are persisted between Cloud PC sessions. The default value is `false`. When `true`, user settings persistence is enabled, and Windows 365 automatically saves any user-specific application data in a central cloud storage location. Anytime the user connects to a Cloud PC within this provisioning policy, Windows 365 reconnects the user to that persisted storage. When `false`, this feature isn't used. The persistent storage can only be accessed by Cloud PC; IT admins can't access it. |
| userSettingsPersistenceStorageSizeCategory \(deprecated\) | [cloudPcUserSettingsPersistenceStorageSizeCategory](#cloudpcusersettingspersistencestoragesizecategory-values) | Indicates the storage size for persisting user application settings. The possible values are: `fourGB`, `eightGB`, `sixteenGB`, `thirtyTwoGB`, `sixtyFourGB`, `unknownFutureValue`. The default value is `fourGB`. This property is deprecated. After December 11, 2026, don't set the storage size through the **userSettingsPersistenceConfiguration** property of [cloudPcProvisioningPolicy](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcprovisioningpolicy?view=graph-rest-beta). Instead, update the **userSettingsPersistenceDetail** relationship of [cloudPcProvisioningPolicyAssignment](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcprovisioningpolicyassignment?view=graph-rest-beta), and set the **allocatedStorageSizeCategory** property of [cloudPcStorageConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-beta). |

### cloudPcUserSettingsPersistenceStorageSizeCategory values

Describes the storage size for user settings persistence.

| Member | Description |
| :--- | :--- |
| fourGB | Default. Indicates that the storage size for persisting user application settings is 4GB. |
| eightGB | Indicates that the storage size for persisting user application settings is 8GB. |
| sixteenGB | Indicates that the storage size for persisting user application settings is 16GB. |
| thirtyTwoGB | Indicates that the storage size for persisting user application settings is 32GB. |
| sixtyFourGB | Indicates that the storage size for persisting user application settings is 64GB. |
| unknownFutureValue | Evolvable enumeration sentinel value. Don't use. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.cloudPcUserSettingsPersistenceConfiguration",
  "userSettingsPersistenceEnabled": "Boolean",
  "userSettingsPersistenceStorageSizeCategory": "String"
}
```
