<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/externaltenantmonitors?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# externalTenantMonitors resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents monitors from an external tenant that reference a configuration template version.

This resource is contained in the **referencedExternalMonitors** relationship of a [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta). It isn't a top-level collection at `/externalTenantMonitors`. Retrieve monitor identifiers by expanding the relationship on the template version; this doesn't retrieve full monitor objects from another tenant.

## Methods

None. Retrieve this resource by expanding **referencedExternalMonitors** on [Get configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/configurationtemplateversion-get?view=graph-rest-beta).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| tenantId | String | The identifier of the tenant that owns the referenced monitors. The key of this resource. Read-only. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| monitors | [configurationMonitor](https://learn.microsoft.com/en-us/graph/api/resources/configurationmonitor?view=graph-rest-beta) collection | The monitors in the external tenant that reference the template version. Read-only. When expanded through **referencedExternalMonitors**, only `$select=id` is supported. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.externalTenantMonitors",
  "tenantId": "String (identifier)"
}
```
