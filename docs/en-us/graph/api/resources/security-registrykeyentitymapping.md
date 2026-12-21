<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-registrykeyentitymapping?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# registryKeyEntityMapping resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a mapping from columns in a [custom detection rule](https://learn.microsoft.com/en-us/graph/api/resources/security-detectionrule?view=graph-rest-beta) query result to a registry key entity that is attached to the resulting alert.

Base type: [entityMapping](https://learn.microsoft.com/en-us/graph/api/resources/security-entitymapping?view=graph-rest-beta).

Configure this type in the **registryKeys** collection of an [entityMappingConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/security-entitymappingconfiguration?view=graph-rest-beta). Each property contains a query result column name, not a literal entity value. Populate at least one of **hiveColumn** or **keyColumn**. Either property alone identifies the entity; both can be supplied on the same mapping.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| hiveColumn | String | Name of the detection query column that maps to the registry hive. |
| keyColumn | String | Name of the detection query column that maps to the registry key path. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.registryKeyEntityMapping",
  "hiveColumn": "String",
  "keyColumn": "String"
}
```
