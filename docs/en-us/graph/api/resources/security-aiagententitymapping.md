<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-aiagententitymapping?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-16 -->

# aiAgentEntityMapping resource type

Namespace: microsoft.graph.security

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a mapping from columns in a [custom detection rule](https://learn.microsoft.com/en-us/graph/api/resources/security-detectionrule?view=graph-rest-beta) query result to an AI agent entity that is attached to the resulting alert.

Base type: [entityMapping](https://learn.microsoft.com/en-us/graph/api/resources/security-entitymapping?view=graph-rest-beta).

Configure this type in the **aiAgents** collection of an [entityMappingConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/security-entitymappingconfiguration?view=graph-rest-beta). Each property contains a query result column name, not a literal entity value. Populate **agentIdColumn** to identify the agent. All other properties are optional enrichment.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| agentIdColumn | String | Name of the detection query column that maps to the agent identifier. |
| agentIdTypeColumn | String | Name of the detection query column that maps to the agent identifier type. |
| agentNameColumn | String | Name of the detection query column that maps to the agent name. |
| hostingPlatformTypeColumn | String | Name of the detection query column that maps to the hosting platform type. |
| instructionsColumn | String | Name of the detection query column that maps to the agent instructions. |
| tenantIdColumn | String | Name of the detection query column that maps to the tenant identifier. |
| vendorColumn | String | Name of the detection query column that maps to the agent vendor. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.aiAgentEntityMapping",
  "agentIdColumn": "String",
  "agentIdTypeColumn": "String",
  "agentNameColumn": "String",
  "hostingPlatformTypeColumn": "String",
  "instructionsColumn": "String",
  "tenantIdColumn": "String",
  "vendorColumn": "String"
}
```
