<!-- Source: https://learn.microsoft.com/en-us/graph/api/print-list-pullprintprinters?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# List pullPrintPrinters

Namespace: microsoft.graph

Get a list of the [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) objects and their properties in the tenant.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ✅ | ✅ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permission | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | PullPrintPrinter.Read.All | PullPrintPrinter.ReadWrite.All, PullPrintPrinter.FullControl.All |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | PullPrintPrinter.Read.All | Not available. |

Important

For delegated access using work or school accounts, the signed-in user must have a tenant-wide assignment to a supported [Microsoft Entra role](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference?toc=%2Fgraph%2Ftoc.json). *Printer Administrator* is the least privileged role supported for this operation.

## HTTP request

```http
GET /print/pullPrintPrinters
```

## Optional query parameters

This method supports the `$count`, `$expand`, `$filter`, `$orderby`, `$select`, and `$top` [OData query parameters](https://learn.microsoft.com/en-us/graph/query-parameters) to help customize the response. For `$expand`, only the **shares** relationship is supported. If more results are available, the response includes a **@odata.nextLink** URL.

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a collection of [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) objects in the response body.

## Examples

### Request

The following example shows a request.

```http
GET https://graph.microsoft.com/v1.0/print/pullPrintPrinters
```

### Response

The following example shows the response.

> **Note:** The response object shown here might be shortened for readability.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "@odata.type": "#microsoft.graph.pullPrintPrinter",
      "id": "15037699-acf2-2dbb-b20c-897053051345",
      "displayName": "Contoso Pull Print - Building 5",
      "isAcceptingJobs": true,
      "registeredDateTime": "2026-08-03T18:00:05Z",
      "includeAllPrinters": false
    }
  ]
}
```
