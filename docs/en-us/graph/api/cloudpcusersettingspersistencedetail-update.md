<!-- Source: https://learn.microsoft.com/en-us/graph/api/cloudpcusersettingspersistencedetail-update?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-21 -->

# Update cloudPCUserSettingsPersistenceDetail

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Update the specific [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta) object for the selected policy assignment.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ✅ | ✅ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | CloudPC.ReadWrite.All | Not available. |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | CloudPC.ReadWrite.All | Not available. |

## HTTP request

```http
PATCH /deviceManagement/virtualEndpoint/provisioningPolicies/{cloudPcProvisioningPolicy-id}/assignments/{cloudPcProvisioningPolicyAssignment-id}/userSettingsPersistenceDetail
```

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |
| Content-Type | application/json. Required. |

## Request body

In the request body, supply *only* the values for properties to update. Existing properties that aren't included in the request body maintain their previous values or are recalculated based on changes to other property values.

The following table specifies the properties that can be updated.

| Property | Type | Description |
| :--- | :--- | :--- |
| autoCleanupDetail | [cloudPCUserSettingsPersistenceAutoCleanupDetail](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistenceautocleanupdetail?view=graph-rest-beta) | The specific settings which enables auto cleanup inactive detached profiles for user settings persistence. The default value is `null`. |
| snapshotConfiguration | [cloudPcUserSettingsPersistenceSnapshotConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcusersettingspersistencesnapshotconfiguration?view=graph-rest-beta) | The specific settings for automatic snapshots of user settings persistence profiles. The default value is `null`. |
| storageConfiguration | [cloudPcStorageConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-beta) | Configures the storage behavior for persisted user settings. When **storageSizingType** is `fixed`, **allocatedStorageSizeCategory** determines the hard storage cap. When `dynamic`, **allocatedStorageSizeCategory** represents the maximum the profile can grow to based on usage. Only applicable for `sharedByEntraGroup` provisioning policies. |

## Response

If successful, this method returns a `204 No Content` response code. It doesn't return anything in the response body.

## Examples

### Request

The following example configures fixed storage, disables automatic cleanup, and sets the automatic snapshot interval to 14 days.

```http
PATCH https://graph.microsoft.com/beta/deviceManagement/virtualEndpoint/provisioningPolicies/b0c2d35f-3385-46c8-a6f5-6c3dfad7708b/assignments/64ff06de-9c00-4a5a-98b5-7f5abe26bfd9/userSettingsPersistenceDetail
Content-Type: application/json

{
  "storageConfiguration": {
    "storageSizingType": "fixed",
    "allocatedStorageSizeCategory": "sixteenGB"
  },
  "autoCleanupDetail": {
    "autoCleanupMode": "none",
    "inactiveProfileRetentionDays": null
  },
  "snapshotConfiguration": {
    "autoSnapshotFrequencyInDays": 14
  }
}
```

### Response

The following example shows the response.

```http
HTTP/1.1 204 No Content
```
