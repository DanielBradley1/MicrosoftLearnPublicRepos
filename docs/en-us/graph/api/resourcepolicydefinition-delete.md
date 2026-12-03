<!-- Source: https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinition-delete?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-21 -->

# Delete resourcePolicyDefinition

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Delete an active [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) object.

Deleting an active object moves it to **deletedItems**, where it is retained for 30 days and can be restored. To permanently delete a deleted definition item, see [Permanently delete resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resourcepolicydeletableroot-delete-definitions?view=graph-rest-beta).

Deleting a definition also deletes its previous versions. Delete all active \(non-deleted\) assignments that reference the definition before deleting the definition.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ❌ | ❌ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | ResourcePolicyDefinition.ReadWrite.All | Not available. |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | ResourcePolicyDefinition.ReadWrite.All | Not available. |

Important

For delegated access using work or school accounts, the signed-in user must be assigned a supported [Microsoft Entra role](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference?toc=%2Fgraph%2Ftoc.json) or a custom role that grants the permissions required for this operation. *Resource Policy Administrator* is the least privileged role supported for this operation.

## HTTP request

```http
DELETE /admin/resourcePolicy/definitions/{resourcePolicyDefinition-uniqueName}
```

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |

## Request body

Don't supply a request body.

## Response

If successful, this method returns `204 No Content` with no response body.

## Examples

### Request

```http
DELETE https://graph.microsoft.com/beta/admin/resourcePolicy/definitions/require_application_name
```

### Response

```http
HTTP/1.1 204 No Content
```
