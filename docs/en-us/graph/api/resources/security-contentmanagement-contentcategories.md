<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentcategories?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# contentCategories resource type

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains security domain and industry vertical taxonomy in the **categories** property of a [contentPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta) or [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) resource.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| domains | String collection | Security domains associated with the package. Read-only. Supports `$filter` \(`any`\). |
| verticals | String collection | Industry verticals associated with the package. Read-only. Supports `$filter` \(`any`\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.contentManagement.contentCategories",
  "domains": [
    "String"
  ],
  "verticals": [
    "String"
  ]
}
```
