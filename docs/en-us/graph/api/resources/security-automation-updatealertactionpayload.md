<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-updatealertactionpayload?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# updateAlertActionPayload resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this payload to change the status of the matching alert. This action updates the alert itself rather than starting a playbook.

Set the [rule action's](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruleaction?view=graph-rest-beta) **actionType** to `updateAlert` and use this type in **actionRequestPayload**. Supply the status, classification, and a determination compatible with that classification. Don't treat alert severity alone as evidence that an alert is benign.

Inherits from [microsoft.graph.security.automation.actionRequestPayload](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-actionrequestpayload?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| assignedTo | String | The user to assign the alert to. The maximum length is 100 characters. |
| classification | microsoft.graph.security.automation.updateAlertClassification | The required classification to set on the alert. The possible values are: `falsePositive`, `truePositive`, `informationalExpectedActivity`, `unknownFutureValue` \(don't send this value in requests\). |
| determination | microsoft.graph.security.automation.updateAlertDetermination | The required determination to set on the alert. The possible values are: `malware`, `securityTesting`, `unwantedSoftware`, `other`, `multiStagedAttack`, `compromisedAccount`, `phishing`, `maliciousUserActivity`, `notMalicious`, `notEnoughDataToValidate`, `confirmedActivity`, `lineOfBusinessApplication`, `unknownFutureValue` \(don't send this value in requests\). |
| status | microsoft.graph.security.automation.updateAlertStatus | The required status to set on the alert. The possible values are: `new`, `inProgress`, `resolved`, `unknownFutureValue` \(don't send this value in requests\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.updateAlertActionPayload",
  "status": "String",
  "classification": "String",
  "determination": "String",
  "assignedTo": "String"
}
```
