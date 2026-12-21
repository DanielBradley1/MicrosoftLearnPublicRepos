<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfieldoptions?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# customFieldOptions resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents selected option values in the **customFields** property of an [updateCaseActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-updatecaseactionpayload?view=graph-rest-beta).

Inherits from [microsoft.graph.security.automation.customField](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfield?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| fieldId | Guid | The identifier of the case custom field definition. Inherited from [microsoft.graph.security.automation.customField](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfield?view=graph-rest-beta). |
| values | String collection | The required, nonempty option values to set. Each value has a maximum length of 500 characters. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.customFieldOptions",
  "fieldId": "Guid",
  "values": [
    "String"
  ]
}
```
