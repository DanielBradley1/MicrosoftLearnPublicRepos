<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# configurationTemplateVersion resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a version of a reusable configuration template and its desired-state baseline.

Versions can't be updated. Create a new version to change the baseline. A template supports at most three versions. Use `latest` as the version key when retrieving the highest-numbered version. A monitor created with `"version": "latest"` is pinned to the version resolved at creation; it does not follow later versions.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-list-versions?view=graph-rest-beta) | [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) collection | List the versions of a template. |
| [Create](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-post-versions?view=graph-rest-beta) | [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) | Create a version with a baseline. |
| [Get](https://learn.microsoft.com/en-us/graph/api/configurationtemplateversion-get?view=graph-rest-beta) | [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) | Get a version, optionally expanding its baseline and monitor references. |
| [Delete](https://learn.microsoft.com/en-us/graph/api/configurationtemplateversion-delete?view=graph-rest-beta) | None | Delete a version that isn't referenced by a monitor. |
| [Get baseline](https://learn.microsoft.com/en-us/graph/api/configurationbaseline-get?view=graph-rest-beta) | [configurationBaseline](https://learn.microsoft.com/en-us/graph/api/resources/configurationbaseline?view=graph-rest-beta) | Get the baseline of a template version. |
| [List referenced internal monitors](https://learn.microsoft.com/en-us/graph/api/configurationtemplateversion-list-referencedinternalmonitors?view=graph-rest-beta) | [configurationMonitor](https://learn.microsoft.com/en-us/graph/api/resources/configurationmonitor?view=graph-rest-beta) collection | List monitors in the same tenant that reference the version. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| createdBy | [identitySet](https://learn.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-beta) | The identity that created the version. Read-only. |
| createdDateTime | DateTimeOffset | The date and time in ISO 8601 format and UTC. Identifies when the version was created. Read-only. Supports `$filter` and `$orderby`. |
| templateId | String | The identifier of the parent configuration template. Read-only. |
| version | String | The version identifier and key of this resource. The service assigns sequential string values, such as `"1"` and `"2"`. Read-only. Supports `$filter` and `$orderby`. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| baseline | [configurationBaseline](https://learn.microsoft.com/en-us/graph/api/resources/configurationbaseline?view=graph-rest-beta) | The desired-state baseline for this version. Set when the version is created and read-only afterward. Supports `$expand`. |
| referencedExternalMonitors | [externalTenantMonitors](https://learn.microsoft.com/en-us/graph/api/resources/externaltenantmonitors?view=graph-rest-beta) collection | Read-only references to monitors in other tenants, grouped by tenant. Supports `$expand`. To include monitor identifiers, use `$expand=referencedExternalMonitors($expand=monitors($select=id))`. Only the monitor **id** is available in this nested expansion. |
| referencedInternalMonitors | [configurationMonitor](https://learn.microsoft.com/en-us/graph/api/resources/configurationmonitor?view=graph-rest-beta) collection | The monitors in the template's tenant that reference this version. Read-only; end users can't add or remove references directly. Supports `$expand`. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.configurationTemplateVersion",
  "version": "String (identifier)",
  "templateId": "String",
  "createdBy": {
    "@odata.type": "microsoft.graph.identitySet"
  },
  "createdDateTime": "String (timestamp)"
}
```
