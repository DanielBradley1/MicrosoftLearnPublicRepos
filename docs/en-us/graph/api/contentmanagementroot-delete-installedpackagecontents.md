<!-- Source: https://learn.microsoft.com/en-us/graph/api/contentmanagementroot-delete-installedpackagecontents?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# Delete installedContentItem

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Uninstall a single [installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) from an [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) in the calling tenant, leaving the rest of the package installed.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ❌ | ❌ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | ContentHub-Installed.ReadWrite.All | Not available. |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | ContentHub-Installed.ReadWrite.All | Not available. |

## HTTP request

```http
DELETE /security/contentManagement/installedPackages/{packageId}/contents/{contentId}
```

## Path parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| packageId | String | The stable identifier \(`id`\) of the parent [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta). |
| contentId | String | The customer-facing identifier \(`id`\) of the [installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) to uninstall. |

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `204 No Content` response code.

## Examples

### Request

The following example shows a request.

```http
DELETE https://graph.microsoft.com/beta/security/contentManagement/installedPackages/azuresentinel.azure-sentinel-solution-entraid/contents/EntraIDSuspiciousConsentGrant
```

### Response

The following example shows the response.

```http
HTTP/1.1 204 No Content
```
