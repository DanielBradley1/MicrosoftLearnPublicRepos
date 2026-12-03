<!-- Source: https://learn.microsoft.com/en-us/graph/api/resourcepolicyroot-list-builtindefinitions?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-21 -->

# List built-in resourcePolicyDefinition objects

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Get the read-only, Microsoft-authored built-in [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) objects available to the tenant.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ❌ | ❌ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | ResourcePolicyDefinition.Read.All | ResourcePolicyDefinition.ReadWrite.All |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | ResourcePolicyDefinition.Read.All | ResourcePolicyDefinition.ReadWrite.All |

Important

For delegated access using work or school accounts, the signed-in user must be assigned a supported [Microsoft Entra role](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference?toc=%2Fgraph%2Ftoc.json) or a custom role that grants the permissions required for this operation. *Resource Policy Reader* is the least privileged role supported for this operation.

## HTTP request

```http
GET /admin/resourcePolicy/builtInDefinitions
```

## Request headers

| Name | Description |
| :--- | :--- |
| Accept | `application/json`. Optional. This collection doesn't support `text/plain`; [get an individual built-in definition](https://learn.microsoft.com/en-us/graph/api/resourcepolicydefinition-get?view=graph-rest-beta) to retrieve its Rego text. |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |

## Request body

Don't supply a request body.

## Response

If successful, this method returns `200 OK` and a collection of [resourcePolicyDefinition](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicydefinition?view=graph-rest-beta) objects in the response body.

## Examples

### Request

```http
GET https://graph.microsoft.com/beta/admin/resourcePolicy/builtInDefinitions
```

### Response

The response is shortened for readability.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "uniqueName": "microsoft_block_implicit_grant_flow_enablement",
      "displayName": "Block implicit grant flow enablement",
      "category": "zeroTrust",
      "version": "1.0.0"
    }
  ]
}
```
