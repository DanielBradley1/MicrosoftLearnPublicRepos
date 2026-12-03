<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagesource?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# contentPackageSource resource type

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains publisher source information in the **source** property of a [contentPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta) or [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) resource.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| displayName | String | Source display name. Read-only. |
| kind | String | Publisher-defined source kind, such as `marketplace` or `community`. Read-only. |
| sourceId | String | Identifier assigned by the source. Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.contentManagement.contentPackageSource",
  "kind": "String",
  "displayName": "String",
  "sourceId": "String"
}
```
