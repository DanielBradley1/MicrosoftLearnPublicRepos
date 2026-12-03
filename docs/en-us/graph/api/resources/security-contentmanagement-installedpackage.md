<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# installedPackage resource type

Namespace: microsoft.graph.security.contentManagement

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a security content package installed in the calling tenant. Keyed by the same stable package **id** as the catalog [contentPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta) resource, and managed through caller-keyed `PATCH` upsert and `DELETE`.

Inherits from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Catalog and installed packages share publisher metadata through this base type, but retain separate endpoints and lifecycle behavior.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List installedPackages](https://learn.microsoft.com/en-us/graph/api/contentmanagementroot-list-installedpackages?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) collection | List the content packages installed in the tenant. |
| [Get installedPackage](https://learn.microsoft.com/en-us/graph/api/security-contentmanagement-installedpackage-get?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) | Read the properties and relationships of an installedPackage object. |
| [Update installedPackage](https://learn.microsoft.com/en-us/graph/api/security-contentmanagement-installedpackage-update?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedpackage?view=graph-rest-beta) | Install a catalog package or update an installed package to a specified version \(caller-keyed upsert\). |
| [Delete installedPackage](https://learn.microsoft.com/en-us/graph/api/contentmanagementroot-delete-installedpackages?view=graph-rest-beta) | None | Uninstall an installedPackage and its installed content items from the tenant. |
| [List contents](https://learn.microsoft.com/en-us/graph/api/security-contentmanagement-installedpackage-list-contents?view=graph-rest-beta) | [microsoft.graph.security.contentManagement.installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) collection | List the content items installed under an installedPackage. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| author | [microsoft.graph.security.contentManagement.contentAuthor](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentauthor?view=graph-rest-beta) | Author information for the installed catalog version, when available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| categories | [microsoft.graph.security.contentManagement.contentCategories](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentcategories?view=graph-rest-beta) | Publisher taxonomy for the installed catalog version, when available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| contentProductId | String | ARM-facing product identifier of the installed package, distinct from its stable Graph **id**. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. Supports `$filter` \(`eq`, `ne`\). |
| dependencies | [Json](https://learn.microsoft.com/en-us/graph/api/resources/json?view=graph-rest-beta) | Publisher-defined prerequisites for the installed catalog version as JSON, when available. Read-only. |
| description | String | Plain-text description of the installed catalog version, when available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| descriptionHtml | String | Publisher-authored markup description of the installed catalog version, when available. Callers that render this field must sanitize it as untrusted markup. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| displayName | String | Display name of the installed catalog version. Null when catalog metadata for that version is no longer available. Read-only. |
| icon | String | Publisher-authored icon reference for the installed catalog version, when available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| id | String | Stable identifier of the package, matching the catalog [contentPackage](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta) **id**. Inherited from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta). Read-only. Supports `$filter` \(`eq`, `ne`\). |
| installedDateTime | DateTimeOffset | Date and time when the tenant first installed this package, in UTC. Preserved across package upgrades; null when unknown. Read-only. Supports `$filter` \(`eq`, `ne`, `gt`, `ge`, `lt`, `le`\) and `$orderby`. |
| lastModifiedDateTime | DateTimeOffset | Date and time when this installation last changed, in UTC. Null when unknown. Read-only. Supports `$filter` \(`eq`, `ne`, `gt`, `ge`, `lt`, `le`\) and `$orderby`. |
| mainTemplate | [Json](https://learn.microsoft.com/en-us/graph/api/resources/json?view=graph-rest-beta) | Publisher-defined deployment template for the installed package version as a direct JSON object. Returned on collection reads only when explicitly requested via `$select=mainTemplate` or `$select=*,mainTemplate`; unavailable on by-key reads even with `$select`. Read-only. |
| providers | String collection | Security providers associated with the installed catalog version, when available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| publisherDisplayName | String | Display name of the publishing organization, when catalog metadata is available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| source | [microsoft.graph.security.contentManagement.contentPackageSource](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagesource?view=graph-rest-beta) | Publisher source information for the installed catalog version, when available. Read-only. |
| support | [microsoft.graph.security.contentManagement.contentSupport](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentsupport?view=graph-rest-beta) | Support contact and tier information for the installed catalog version, when available. Inherited from [contentPackageBase](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-contentpackagebase?view=graph-rest-beta). Read-only. |
| version | String | Version of the package installed in the tenant. Supports `$filter` \(`eq`, `ne`\) and `$orderby`. |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| contents | [microsoft.graph.security.contentManagement.installedContentItem](https://learn.microsoft.com/en-us/graph/api/resources/security-contentmanagement-installedcontentitem?view=graph-rest-beta) collection | Content items installed in the tenant under this package. Supports `$expand` on collection reads. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.contentManagement.installedPackage",
  "id": "String (identifier)",
  "contentProductId": "String",
  "version": "String",
  "displayName": "String",
  "description": "String",
  "descriptionHtml": "String",
  "icon": "String",
  "publisherDisplayName": "String",
  "source": {
    "@odata.type": "microsoft.graph.security.contentManagement.contentPackageSource"
  },
  "author": {
    "@odata.type": "microsoft.graph.security.contentManagement.contentAuthor"
  },
  "support": {
    "@odata.type": "microsoft.graph.security.contentManagement.contentSupport"
  },
  "dependencies": {
    "@odata.type": "microsoft.graph.Json"
  },
  "providers": [
    "String"
  ],
  "categories": {
    "@odata.type": "microsoft.graph.security.contentManagement.contentCategories"
  },
  "installedDateTime": "String (timestamp)",
  "lastModifiedDateTime": "String (timestamp)",
  "mainTemplate": {
    "@odata.type": "microsoft.graph.Json"
  }
}
```
