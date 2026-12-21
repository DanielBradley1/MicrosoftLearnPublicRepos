<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-casetask?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# caseTask resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Defines a task in the **tasks** property of a [createCaseTasksActionPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-createcasetasksactionpayload?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| assignedTo | String | The user to assign the task to. The maximum length is 150 characters. |
| closingNotes | String | The notes to record when completing the task. The maximum length is 5,000 characters. |
| description | String | The description of the task. The maximum length is 5,000 characters. |
| displayName | String | The nonblank display name of the task. The maximum length is 150 characters. |
| dueDateTime | DateTimeOffset | The due date and time of the task, in UTC. |
| priority | microsoft.graph.security.automation.caseTaskPriority | The priority of the task. The possible values are: `low`, `medium`, `high`, `unknownFutureValue` \(don't send this value in requests\). |
| status | microsoft.graph.security.automation.caseTaskStatus | The status of the task. The possible values are: `new`, `inProgress`, `failed`, `partiallyCompleted`, `skipped`, `completed`, `unknownFutureValue` \(don't send this value in requests\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.caseTask",
  "displayName": "String",
  "description": "String",
  "assignedTo": "String",
  "priority": "String",
  "status": "String",
  "dueDateTime": "String (timestamp)",
  "closingNotes": "String"
}
```
