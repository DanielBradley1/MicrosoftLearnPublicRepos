<!-- Source: https://learn.microsoft.com/en-us/graph/api/configurationtemplate-get?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Get configurationTemplate

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Get the properties and relationships of a [configurationTemplate](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplate?view=graph-rest-beta).

## API availability

This API is available in the following [national cloud deployments](https://learn.microsoft.com/en-us/graph/deployments).

| Global service | US Government L4 | US Government L5 \(DOD\) | China operated by 21Vianet |
| --- | --- | --- | --- |
| ✅ | ❌ | ❌ | ❌ |

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | ConfigurationMonitoring.Read.All | ConfigurationMonitoring.ReadWrite.All |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | ConfigurationMonitoring.Read.All | ConfigurationMonitoring.ReadWrite.All |

## HTTP request

```http
GET /admin/configurationManagement/configurationTemplates/{configurationTemplate-id}
```

## Optional query parameters

This method supports `$select` and `$expand`. Use `$expand=versions($expand=baseline)` to include each version and its baseline. For general information, see [OData query parameters](https://learn.microsoft.com/en-us/graph/query-parameters).

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a [configurationTemplate](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplate?view=graph-rest-beta) object in the response body.

## Examples

### Request

The following example shows a request.

```http
GET https://graph.microsoft.com/beta/admin/configurationManagement/configurationTemplates/11111111-2222-3333-4444-555555555555?$expand=versions($expand=baseline)
```

### Response

The following example shows the response.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.configurationTemplate",
  "id": "11111111-2222-3333-4444-555555555555",
  "displayName": "Exchange organization template",
  "description": "Desired organization configuration for Contoso.",
  "tenantId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "createdDateTime": "2026-11-02T09:00:00Z",
  "lastModifiedDateTime": "2026-11-02T09:00:00Z",
  "versions": [
    {
      "@odata.type": "#microsoft.graph.configurationTemplateVersion",
      "version": "1",
      "templateId": "11111111-2222-3333-4444-555555555555",
      "createdDateTime": "2026-11-02T09:00:00Z",
      "baseline": {
        "displayName": "Exchange organization baseline",
        "resources": [
          {
            "displayName": "Organization configuration",
            "resourceType": "microsoft.exchange.organizationconfig",
            "properties": {
              "IsSingleInstance": "Yes",
              "SmtpActionableMessagesEnabled": true
            }
          }
        ]
      }
    }
  ]
}
```
