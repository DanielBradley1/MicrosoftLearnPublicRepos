<!-- Source: https://learn.microsoft.com/en-us/microsoft-365/extensibility/schema/root-agent-connectors-tool-source-open-api-connector-authorization?view=m365-app-prev -->
<!-- Sitemap-Last-Modified: 2026-11-24 -->

# root.agentConnectors.toolSource.openApiConnector.authorization object

Authorization configuration for connecting to the connector backend.

Properties that reference this object type:

- [root.agentConnectors.toolSource.openApiConnector.authorization](https://learn.microsoft.com/en-us/microsoft-365/extensibility/schema/root-agent-connectors-tool-source-open-api-connector?view=m365-app-prev#authorization-property)

## Syntax

- [Syntax](#tabpanel_1_syntax)
- [Schema](#tabpanel_1_schema)

```json
{
  "type": "ConnectionVault",
  "referenceId": "{string}"
}
```

```json
{
  "type": "object",
  "description": "Authorization configuration for connecting to the connector backend.",
  "additionalProperties": false,
  "properties": {
    "type": {
      "type": "string",
      "enum": [
        "ConnectionVault"
      ],
      "description": "The type of authorization required to invoke the connector. Supported value: \u0027ConnectionVault\u0027 (connector-managed connection referenced by referenceId)."
    },
    "referenceId": {
      "type": "string",
      "maxLength": 128,
      "description": "A reference identifier. For a Power Platform connector this is the connector logical name, which identifies the connector whose OpenAPI description is resolved at runtime. The referenceId value is acquired independently when providing the necessary authorization configuration values. This mechanism exists to prevent the need for storing secret values in the manifest."
    }
  },
  "required": [
    "type",
    "referenceId"
  ]
}
```

## Properties

#### type

The type of authorization required to invoke the connector. Supported value: 'ConnectionVault' \(connector-managed connection referenced by referenceId\).

**Type**  
string

**Required**  
✅

**Constraints**  


**Supported values**  
Allowed values: `ConnectionVault`.

#### referenceId

A reference identifier. For a Power Platform connector this is the connector logical name, which identifies the connector whose OpenAPI description is resolved at runtime. The referenceId value is acquired independently when providing the necessary authorization configuration values. This mechanism exists to prevent the need for storing secret values in the manifest.

**Type**  
string

**Required**  
✅

**Constraints**  
Maximum string length: 128.

**Supported values**
