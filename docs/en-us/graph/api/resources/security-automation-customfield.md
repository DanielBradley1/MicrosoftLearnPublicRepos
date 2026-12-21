<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfield?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# customField resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides the abstract base type for entries in the **customFields** property of an [updateCaseActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-updatecaseactionpayload?view=graph-rest-beta). This type cannot be instantiated directly. Use [customFieldString](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfieldstring?view=graph-rest-beta), [customFieldOptions](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfieldoptions?view=graph-rest-beta), [customFieldNumber](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfieldnumber?view=graph-rest-beta), or [customFieldDateTime](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-customfielddatetime?view=graph-rest-beta), and specify the concrete type with `@odata.type`.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| fieldId | Guid | The identifier of the case custom field definition. Get valid identifiers by using [List case custom fields](https://learn.microsoft.com/en-us/graph/api/security-casemanagement-casetypeconfiguration-list-customfields?view=graph-rest-beta). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.customField",
  "fieldId": "Guid"
}
```
