<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# installedContentItem resource type

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a security content item installed in the calling tenant. Its inherited **id** is the same customer-facing Content Hub `ContentId` used by the catalog [contentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentitem?view=graph-rest-beta) resource and is globally unique across packages. Managed under its parent [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) through caller-keyed `PATCH` upsert and `DELETE`.

Inherits from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List contents](https://learn.microsoft.com/en-us/graph/api/security-contentmanagement-installedpackage-list-contents?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) collection | List the content items installed under an installedPackage. |
| [List installedPackageContents](https://learn.microsoft.com/en-us/graph/api/contentmanagementroot-list-installedpackagecontents?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) collection | List installed content items across all installed packages. |
| [Get installedContentItem](https://learn.microsoft.com/en-us/graph/api/security-contentmanagement-installedcontentitem-get?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) | Read the properties of an installedContentItem object under an installed package. |
| [Update installedContentItem](https://learn.microsoft.com/en-us/graph/api/security-contentmanagement-installedcontentitem-update?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) | Install a content item or update an installed content item under an installed package \(caller-keyed upsert\). |
| [Delete installedContentItem](https://learn.microsoft.com/en-us/graph/api/contentmanagementroot-delete-installedpackagecontents?view=graph-rest-beta) | None | Uninstall a single installedContentItem from an installed package. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| contentProductId | String | ARM-facing product identifier of the installed content item. Read-only. Supports `$filter` \(`eq`, `ne`\). |
| id | String | Customer-facing Content Hub identifier of the content item, matching the catalog [contentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentitem?view=graph-rest-beta) **id** and globally unique across packages. Inherited from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta). Read-only. Supports `$filter` \(`eq`, `ne`\). |
| installedDateTime | DateTimeOffset | Date and time when the tenant first installed this content item, in UTC. Preserved across content and package version upgrades; null when unknown. Read-only. Supports `$filter` \(`eq`, `ne`, `gt`, `ge`, `lt`, `le`\) and `$orderby`. |
| kind | String | Content kind, such as `AnalyticsRule`, `Workbook`, or `HuntingQuery`. Open string defined by the publisher. Read-only. Supports `$filter` \(`eq`, `ne`\). |
| lastModifiedDateTime | DateTimeOffset | Date and time when this content installation last changed, in UTC. Null when unknown. Read-only. Supports `$filter` \(`eq`, `ne`, `gt`, `ge`, `lt`, `le`\) and `$orderby`. |
| packageId | String | Owning package reference recorded on the installed content item payload \(for example, the owning package's **contentProductId**\). Note that the canonical `{packageId}` route key on `/security/contentManagement/installedPackages/{packageId}` is the parent [installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) resource's **id**. Read-only. Supports `$filter` \(`eq`, `ne`\). |
| packageVersion | String | Version of the owning package under which this content item is installed. Supports `$filter` \(`eq`, `ne`\). |
| version | String | Installed version of the content item. Supports `$filter` \(`eq`, `ne`\) and `$orderby`. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.contentManagement.installedContentItem",
  "id": "String (identifier)",
  "contentProductId": "String",
  "kind": "String",
  "version": "String",
  "packageId": "String",
  "packageVersion": "String",
  "installedDateTime": "String (timestamp)",
  "lastModifiedDateTime": "String (timestamp)"
}
```
