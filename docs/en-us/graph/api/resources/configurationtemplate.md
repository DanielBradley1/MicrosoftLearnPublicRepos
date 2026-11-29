<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplate?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# configurationTemplate resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a reusable, versioned configuration baseline for Tenant Configuration Management.

A template can contain up to three versions. Monitors reference a specific version; creating a new version doesn't automatically update existing monitors.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/configurationmanagement-list-configurationtemplates?view=graph-rest-beta) | [configurationTemplate](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplate?view=graph-rest-beta) collection | List configuration templates. |
| [Create](https://learn.microsoft.com/en-us/graph/api/configurationmanagement-post-configurationtemplates?view=graph-rest-beta) | [configurationTemplate](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplate?view=graph-rest-beta) | Create a template with an initial version. |
| [Get](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-get?view=graph-rest-beta) | [configurationTemplate](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplate?view=graph-rest-beta) | Get a template. |
| [Update](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-update?view=graph-rest-beta) | None | Update the display name of a template. |
| [Delete](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-delete?view=graph-rest-beta) | None | Delete a template. |
| [List versions](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-list-versions?view=graph-rest-beta) | [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) collection | List the versions of a template. |
| [Create version](https://learn.microsoft.com/en-us/graph/api/configurationtemplate-post-versions?view=graph-rest-beta) | [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) | Create a version with a new baseline. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| createdBy | [identitySet](https://learn.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-beta) | The identity that created the template. Read-only. |
| createdDateTime | DateTimeOffset | The date and time in ISO 8601 format and UTC. Read-only. Supports `$filter` and `$orderby`. |
| description | String | The description of the template. |
| displayName | String | The display name of the template. |
| id | String | The unique identifier of the template. Read-only. |
| lastModifiedBy | [identitySet](https://learn.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-beta) | The identity that last modified the template. Read-only. |
| lastModifiedDateTime | DateTimeOffset | The date and time in ISO 8601 format and UTC. Identifies when the template was last modified. Read-only. |
| tenantId | String | The identifier of the tenant that owns the template. Read-only. Supports `$filter`. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| versions | [configurationTemplateVersion](https://learn.microsoft.com/en-us/graph/api/resources/configurationtemplateversion?view=graph-rest-beta) collection | The versions of the template. Each version contains a baseline. Supports `$expand`, including nested expansion of **baseline**. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.configurationTemplate",
  "id": "String (identifier)",
  "displayName": "String",
  "description": "String",
  "tenantId": "String",
  "createdBy": {
    "@odata.type": "microsoft.graph.identitySet"
  },
  "createdDateTime": "String (timestamp)",
  "lastModifiedBy": {
    "@odata.type": "microsoft.graph.identitySet"
  },
  "lastModifiedDateTime": "String (timestamp)"
}
```
