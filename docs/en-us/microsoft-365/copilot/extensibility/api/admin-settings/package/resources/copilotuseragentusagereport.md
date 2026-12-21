<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotuseragentusagereport -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# copilotUserAgentUsageReport resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version are subject to change. Use of these APIs in production applications is not supported.

Represents agent activity returned by the [collection-bound agentUsage function](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/copilotpackagedetail-agentusage) at `/beta/copilot/admin/catalog/packages/agentUsage?userid={reportingUserId}`.

Inherits from [copilotUsageReport](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusagereport). This closed complex value has no independent ID, key, or item route. All properties are computed and read-only.

The report is unpaged and has no cursor property. It retains duplicate reporting identifiers and rows with unresolved package identifiers. It isn't a directory relationship, tenant-wide aggregate, assignment list, or installed-package inventory.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `agents` | [copilotUsageAgent](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusageagent) collection | Source agent activity rows for the reporting user selected by the required custom `userid` query option. Not nullable. |
| `reportType` | [copilotUsageReportType](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusagereport#copilotusagereporttype-enumeration) | Inherited from **copilotUsageReport**. Not nullable; `userAgents` for this known report type. |

Reuse a reporting **userId** from [copilotUsageUser](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusageuser). GUID syntax doesn't prove directory existence. A missing `userid` is invalid, not an all-tenant fallback. Source order is retained without a uniqueness or stable-order guarantee.

## Relationships

None.

## JSON representation

The following representation shows property types, not an example response.

```json
{
  "@odata.type": "#microsoft.graph.copilotUserAgentUsageReport",
  "reportType": "String",
  "agents": [
    {
      "@odata.type": "microsoft.graph.copilotUsageAgent"
    }
  ]
}
```
