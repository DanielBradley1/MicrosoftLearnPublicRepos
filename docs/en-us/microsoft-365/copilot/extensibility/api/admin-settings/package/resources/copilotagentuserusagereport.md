<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotagentuserusagereport -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# copilotAgentUserUsageReport resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version are subject to change. Use of these APIs in production applications is not supported.

Represents one page of user activity returned by the [package-bound agentUsage function](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/copilotpackagedetail-agentusage) at `/beta/copilot/admin/catalog/packages/{id}/agentUsage`.

Inherits from [copilotUsageReport](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusagereport). This closed complex value has no independent ID, key, or item route. All properties are computed and read-only.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `nextPageToken` | String | Compatibility cursor bound to the report type, package, name option, and exact effective page size. Nullable; null marks completion. Token-only callers send it unchanged as the URL-encoded `pageToken` with the same options. |
| `reportType` | [copilotUsageReportType](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusagereport#copilotusagereporttype-enumeration) | Inherited from **copilotUsageReport**. Not nullable; `agentUsers` for this known report type. |
| `users` | [copilotUsageUser](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusageuser) collection | Current page of reporting rows. Not nullable. An empty collection alone doesn't mean completion. |

### Continuation annotation

Use `users@odata.nextLink` on the containing report to retrieve the next page. It isn't an additional structural property. Partial pages, including empty partial pages, carry an absolute URL to the next package `agentUsage` request on the same Microsoft Graph endpoint. The link preserves the API version, package identifier, query options, and page size. Final pages omit it.

Follow the returned URL unchanged. Where the link and **nextPageToken** are both present, they describe the same next request. Don't interpret or reuse a cursor in another context.

For more information on paging, see [Continue a package report](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/copilotpackagedetail-agentusage#continue-a-package-report).

## Relationships

None.

## JSON representation

The following representation shows structural property types. Conditional instance annotations aren't structural properties.

```json
{
  "@odata.type": "#microsoft.graph.copilotAgentUserUsageReport",
  "reportType": "String",
  "users": [
    {
      "@odata.type": "microsoft.graph.copilotUsageUser"
    }
  ],
  "nextPageToken": "String"
}
```
