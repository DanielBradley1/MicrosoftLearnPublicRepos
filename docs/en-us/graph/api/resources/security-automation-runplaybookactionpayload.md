<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-runplaybookactionpayload?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# runPlaybookActionPayload resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this payload to start a security orchestration, automation, and response \(SOAR\) playbook for a matching resource. Unlike an update-alert action, this action starts a workflow rather than directly changing the alert.

Set the [rule action's](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta) **actionType** to `runPlaybook` and use this type in **actionRequestPayload**. Choose a playbook from your tenant with `input` set to `alert` for an alert rule or `incidentCase` for an incident case rule.

If the Playbooks API is available in your tenant, call `GET /beta/security/automation/playbooks` to find a generated security playbook. This endpoint doesn't list Azure Logic Apps playbooks. Check the playbook's `input` and copy its `id` into `playbookId`. See [Start a triage playbook for a high-severity alert](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rules-overview?view=graph-rest-beta#start-a-triage-playbook-for-a-high-severity-alert).

Inherits from [microsoft.graph.security.automation.actionRequestPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-actionrequestpayload?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| playbookId | String | The nonblank globally unique identifier \(GUID\) of the playbook to run. The maximum length is 200 characters. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.runPlaybookActionPayload",
  "playbookId": "String"
}
```
