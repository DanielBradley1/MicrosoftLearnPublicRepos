<!-- Source: https://learn.microsoft.com/en-us/graph/api/pullprintprinter-update?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# Update pullPrintPrinter

Namespace: microsoft.graph

Update the properties of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) object.

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ✅ | ✅ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permission | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | PullPrintPrinter.ReadWrite.All | PullPrintPrinter.FullControl.All |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | Not supported. | Not supported. |

Important

For delegated access using work or school accounts, the signed-in user must have a tenant-wide assignment to a supported [Microsoft Entra role](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference?toc=%2Fgraph%2Ftoc.json). *Printer Administrator* is the least privileged role supported for this operation.

## HTTP request

```http
PATCH /print/pullPrintPrinters/{pullPrintPrinterId}
```

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |
| Content-Type | application/json. Required. |

## Request body

In the request body, supply *only* the values for properties to update. Existing properties that aren't included in the request body maintain their previous values or are recalculated based on changes to other property values.

The following table specifies the properties that can be updated.

Only **defaults**, **includeAllPrinters**, and **location** can be updated.

| Property | Type | Description |
| :--- | :--- | :--- |
| defaults | [printerDefaults](https://learn.microsoft.com/en-us/graph/api/resources/printerdefaults?view=graph-rest-1.0) | The default print settings of the pull print printer. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). Optional. |
| includeAllPrinters | Boolean | Indicates whether every printer in the tenant is automatically a member of this pull print printer. When `true`, the **printers** collection doesn't need to be managed explicitly. Optional. |
| location | [printerLocation](https://learn.microsoft.com/en-us/graph/api/resources/printerlocation?view=graph-rest-1.0) | The organizational location of the pull print printer. You can update only a subset of the **printerLocation** properties: **building**, **city**, **countryOrRegion**, **floor**, **floorDescription**, **organization**, **roomDescription**, **roomName**, **site**, **stateOrProvince**, and **subdivision**. The other **printerLocation** properties can't be updated with this method. Optional. |

## Response

If successful, this method returns a `200 OK` response code and an updated [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) object in the response body.

## Examples

### Request

The following example shows a request.

```http
PATCH https://graph.microsoft.com/v1.0/print/pullPrintPrinters/15037699-acf2-2dbb-b20c-897053051345
Content-Type: application/json

{
  "includeAllPrinters": true
}
```

### Response

The following example shows the response.

> **Note:** The response object shown here might be shortened for readability.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.pullPrintPrinter",
  "id": "15037699-acf2-2dbb-b20c-897053051345",
  "displayName": "Contoso Pull Print - Building 5",
  "registeredDateTime": "2026-08-03T18:00:05Z",
  "includeAllPrinters": true
}
```
