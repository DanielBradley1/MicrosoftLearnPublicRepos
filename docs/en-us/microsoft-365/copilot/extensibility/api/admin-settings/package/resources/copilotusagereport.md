<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotusagereport -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# copilotUsageReport resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version are subject to change. Use of these APIs in production applications is not supported.

Represents the abstract base of the computed reports returned by the [agentUsage functions](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/copilotpackagedetail-agentusage) on Copilot packages. This is a closed complex type; it can't be instantiated directly.

The package-bound function returns [copilotAgentUserUsageReport](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotagentuserusagereport). The collection-bound function with `userid` returns [copilotUserAgentUsageReport](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/admin-settings/package/resources/copilotuseragentusagereport). A known **reportType** agrees with the derived `@odata.type`.

Reports are read-only values, not independently addressable resources. They have no key, entity set, mutable lifecycle, ETag, delta, or snapshot identity.

## Methods

None. Invoke the functions bound to packages, not methods on an independently stored report.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `reportType` | [copilotUsageReportType](#copilotusagereporttype-enumeration) | Computed report kind. Not nullable. The known value matches the concrete report returned by the selected function. |

### copilotUsageReportType enumeration

| Value | Description |
| :--- | :--- |
| `agentUsers` | User activity for one package, returned as **copilotAgentUserUsageReport**. |
| `userAgents` | Agent activity for one reporting user, returned as **copilotUserAgentUsageReport**. |
| `unknownFutureValue` | Evolvable enumeration sentinel. Don't use it as a request selector. |

**reportType** is a response discriminator, not a public query selector. An explicit null report kind isn't a supported report or an automatic sentinel substitution.

## Relationships

None.

## JSON representation

The following representation shows the abstract type's properties, not an instantiable response.

```json
{
  "@odata.type": "#microsoft.graph.copilotUsageReport",
  "reportType": "String"
}
```
