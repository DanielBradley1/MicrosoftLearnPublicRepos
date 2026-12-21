<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-createcasetasksactionpayload?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# createCaseTasksActionPayload resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this payload to add investigation tasks to the case that triggered the rule.

Set the [rule action's](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta) **actionType** to `createCaseTasks` and use this type in **actionRequestPayload**. To add **Review related alerts** and **Record initial findings**, include both in the same **tasks** collection. See [Add two investigation tasks when an incident case opens](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rules-overview?view=graph-rest-beta#add-two-investigation-tasks-when-an-incident-case-opens).

Inherits from [microsoft.graph.security.automation.actionRequestPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-actionrequestpayload?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| tasks | [microsoft.graph.security.automation.caseTask](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-casetask?view=graph-rest-beta) collection | The non-null tasks to create on the case. Provide between 1 and 10 tasks. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.createCaseTasksActionPayload",
  "tasks": [
    {
      "@odata.type": "microsoft.graph.security.automation.caseTask"
    }
  ]
}
```
