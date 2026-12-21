<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusageagent -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# copilotUsageAgent resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version are subject to change. Use of these APIs in production applications is not supported.

Represents one reporting row in the **agents** collection of [copilotUserAgentUsageReport](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotuseragentusagereport). All properties are computed and read-only. Rows aren't independently addressable package resources.

Duplicate reporting identifiers and rows without a resolved catalog identifier are retained. The report doesn't promise uniqueness or stable ordering.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `agentId` | String | Resolved catalog package identifier, when available. Nullable. Null doesn't remove the row or cause another identifier to be substituted. |
| `agentName` | String | Source-reported agent name. Nullable. |
| `lastActivityText` | String | Unchanged source last-activity text. Nullable; format and time zone aren't guaranteed. An empty string isn't normalized to null. |
| `metrics` | [copilotUsageMetric](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusagemetric) collection | All six measurements, ordered as sessions over 7 and 30 days, invocations over 7 and 30 days, and exceptions over 7 and 30 days. Not nullable. Null counts and measured zero remain distinct. |
| `observabilityId` | String | Agent identifier in the usage report, whose kind is described by **observabilityIdType**. Not nullable. It isn't an automatic replacement for **agentId**. |
| `observabilityIdType` | String | Kind of reporting identifier. Nullable. Casing and unknown future values are preserved. |
| `platform` | String | Extensible source platform display label. Nullable. Casing and whitespace are preserved; values aren't a closed vocabulary. |

## Relationships

None.

## JSON representation

The following representation shows property types, not an example response.

```json
{
  "@odata.type": "#microsoft.graph.copilotUsageAgent",
  "agentId": "String",
  "observabilityId": "String",
  "observabilityIdType": "String",
  "agentName": "String",
  "platform": "String",
  "lastActivityText": "String",
  "metrics": [
    {
      "@odata.type": "microsoft.graph.copilotUsageMetric"
    }
  ]
}
```
