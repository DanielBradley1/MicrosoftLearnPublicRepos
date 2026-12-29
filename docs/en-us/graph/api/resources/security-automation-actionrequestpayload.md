<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-actionrequestpayload?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# actionRequestPayload resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides the abstract base type for the **actionRequestPayload** property of a [ruleAction](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta). This type cannot be instantiated directly. The concrete `@odata.type` must match the selected **actionType**. Supported derived types are [runPlaybookActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-runplaybookactionpayload?view=graph-rest-beta), [updateAlertActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-updatealertactionpayload?view=graph-rest-beta), [updateCaseActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-updatecaseactionpayload?view=graph-rest-beta), [sendCaseEmailActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-sendcaseemailactionpayload?view=graph-rest-beta), and [createCaseTasksActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-createcasetasksactionpayload?view=graph-rest-beta).

## Methods

None.

## Properties

None.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.actionRequestPayload"
}
```
