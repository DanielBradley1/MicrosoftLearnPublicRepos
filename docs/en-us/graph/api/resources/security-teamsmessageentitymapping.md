<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-teamsmessageentitymapping?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# teamsMessageEntityMapping resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a mapping from columns in a [custom detection rule](https://learn.microsoft.com/en-us/graph/api/resources/security-detectionrule?view=graph-rest-beta) query result to a Teams message entity that is attached to the resulting alert.

Base type: [entityMapping](https://learn.microsoft.com/en-us/graph/api/resources/security-entitymapping?view=graph-rest-beta).

Configure this type in the **teamsMessages** collection of an [entityMappingConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/security-entitymappingconfiguration?view=graph-rest-beta). Each property contains a query result column name, not a literal entity value.

Populate at least one of **teamsMessageSourceIdColumn**, **threadIdColumn**, **messageIdColumn**, or **subjectColumn**. Each is an alternative identifier; **teamsMessageSourceIdColumn** can be omitted when another identifier is supplied. Multiple identifiers on one mapping describe the same message. The **deliveryActionColumn**, **deliveryLocationColumn**, and **senderFromAddressColumn** properties are optional enrichment and don't identify a message on their own.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| deliveryActionColumn | String | Name of the detection query column that maps to the message delivery action. |
| deliveryLocationColumn | String | Name of the detection query column that maps to the message delivery location. |
| messageIdColumn | String | Name of the detection query column that maps to the message identifier. One of the supported alternative identifiers. |
| senderFromAddressColumn | String | Name of the detection query column that maps to the sender address. |
| subjectColumn | String | Name of the detection query column that maps to the message subject. One of the supported alternative identifiers. |
| teamsMessageSourceIdColumn | String | Name of the detection query column that maps to the Teams message source identifier. One of the supported alternative identifiers. |
| threadIdColumn | String | Name of the detection query column that maps to the chat thread identifier. One of the supported alternative identifiers. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.teamsMessageEntityMapping",
  "deliveryActionColumn": "String",
  "deliveryLocationColumn": "String",
  "messageIdColumn": "String",
  "senderFromAddressColumn": "String",
  "subjectColumn": "String",
  "teamsMessageSourceIdColumn": "String",
  "threadIdColumn": "String"
}
```
