<!-- Source: https://learn.microsoft.com/en-us/graph/api/configurationtemplateversion-get?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Get configurationTemplateVersion

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Get the properties and relationships of a [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta).

Use `latest` as the version key to retrieve the highest-numbered version.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](https://learn.microsoft.com/en-us/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](https://learn.microsoft.com/en-us/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

| Permission type | Least privileged permissions | Higher privileged permissions |
| :--- | :--- | :--- |
| Delegated \(work or school account\) | ConfigurationMonitoring.Read.All | ConfigurationMonitoring.ReadWrite.All |
| Delegated \(personal Microsoft account\) | Not supported. | Not supported. |
| Application | ConfigurationMonitoring.Read.All | ConfigurationMonitoring.ReadWrite.All |

## HTTP request

```http
GET /admin/configurationManagement/configurationTemplates/{configurationTemplate-id}/versions/{version}
```

## Optional query parameters

This method supports `$select` and `$expand`. Expand **baseline**, **referencedInternalMonitors**, or **referencedExternalMonitors**. For external monitor identifiers, use `$expand=referencedExternalMonitors($expand=monitors($select=id))`; selecting other nested monitor properties isn't supported. For general information, see [OData query parameters](https://learn.microsoft.com/en-us/graph/query-parameters).

## Request headers

| Name | Description |
| :--- | :--- |
| Authorization | Bearer {token}. Required. Learn more about [authentication and authorization](https://learn.microsoft.com/en-us/graph/auth/auth-concepts). |

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) object in the response body.

## Examples

### Example 1: Get a version with its baseline

#### Request

The following example shows a request.

```http
GET https://graph.microsoft.com/beta/admin/configurationManagement/configurationTemplates/11111111-2222-3333-4444-555555555555/versions/1?$expand=baseline
```

#### Response

The following example shows the response.

```http
HTTP/1.1 200 OK
Content-Type: application/json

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
```

### Example 2: Expand external monitor references

Only the monitor identifier is available in this nested expansion. Use `$select=id`; full monitor objects aren't retrieved from the external tenant.

#### Request

The following example shows a request.

```http
GET https://graph.microsoft.com/beta/admin/configurationManagement/configurationTemplates/11111111-2222-3333-4444-555555555555/versions/1?$expand=referencedExternalMonitors($expand=monitors($select=id))
```

#### Response

The following example shows the response.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.configurationTemplateVersion",
  "version": "1",
  "templateId": "11111111-2222-3333-4444-555555555555",
  "createdDateTime": "2026-11-02T09:00:00Z",
  "referencedExternalMonitors": [
    {
      "tenantId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
      "monitors": [
        {
          "id": "22222222-3333-4444-5555-666666666666"
        }
      ]
    }
  ]
}
```
