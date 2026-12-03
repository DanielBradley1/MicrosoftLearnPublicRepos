<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentsupport?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# contentSupport resource type

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains support contact and tier information in the **support** property of a [contentPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta) or [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) resource. Supports `$filter` \(`eq`, `ne`\) on **displayName** and **tier** for catalog packages.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| displayName | String | Supporting organization or contact display name. Read-only. Supports `$filter` \(`eq`, `ne`\). |
| email | String | Support email address. Read-only. |
| link | String | Link to support information. Read-only. |
| tier | String | Publisher-defined support tier, such as `microsoft`, `partner`, or `community`. Read-only. Supports `$filter` \(`eq`, `ne`\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.contentManagement.contentSupport",
  "displayName": "String",
  "email": "String",
  "tier": "String",
  "link": "String"
}
```
