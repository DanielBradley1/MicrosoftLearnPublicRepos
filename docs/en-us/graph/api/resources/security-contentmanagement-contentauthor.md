<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentauthor?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# contentAuthor resource type

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains author information in the **author** property of a [contentPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta) or [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) resource.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| displayName | String | Author display name. Read-only. Supports `$filter` \(`eq`, `ne`\). |
| email | String | Author email address. Read-only. |
| link | String | Link to author information. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.contentManagement.contentAuthor",
  "displayName": "String",
  "email": "String",
  "link": "String"
}
```
