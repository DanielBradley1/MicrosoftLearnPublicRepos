<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# Supported properties and operators for security automation rule conditions

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Use this reference to choose a property and a compatible operator for your rule. For help choosing a condition type, see [Choose a condition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rules-overview?view=graph-rest-beta#choose-a-condition).

## Alert properties

Alert rules run on alert creation. Use [propertyCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertycondition?view=graph-rest-beta) for all alert properties.

| Property | Operators |
| :--- | :--- |
| `alertAnalyticRuleId`, `alertCustomDetectionName`, `alertProductName`, `alertSeverity`, `alertStatus` | `is`, `isNot` |
| `alertTitle` | `contains`, `doesNotContain` |

Use the product name as the comparison value, for example `Microsoft Defender for Endpoint`. To match high severity, use `High`.

## Case properties

Case rules run on case creation or update. Every case rule must have one `caseType` condition that uses `is` and selects `Incident`, `Default`, or both without duplicates. Put it at the root of the condition tree or directly in a root `and` group. If you select both types, use only properties and actions that apply to both.

| Property | Case type | Compare the current value | Check a reported change on update |
| :--- | :--- | :--- | :--- |
| `caseType` | Either | `propertyCondition`: `is` | Not supported |
| `caseAssignedTo`, `caseStatus` | Either | `propertyCondition`: `is`, `isNot` | `propertyChangedCondition` |
| `caseDescription`, `caseDisplayName` | Either | `propertyCondition`: `contains`, `doesNotContain` | `propertyChangedCondition` |
| `caseDueDate` | Either | `propertyCondition`: `is`, `isBefore`, `isAfter` | Not supported |
| `caseClosingNotes` | `Default` | `propertyCondition`: `contains`, `doesNotContain` | `propertyChangedCondition` |
| `casePriority` | `Default` | `propertyCondition`: `is`, `isNot` | `propertyChangedCondition` |
| `caseIncidentSeverity` | `Incident` | `propertyCondition`: `is`, `isNot` | `propertyChangedCondition` |
| `caseAlertProductName`, `caseAlertTitle`, `caseIncidentCategories`, `caseIncidentCustomDetectionRuleIds`, `caseIncidentRelatedAnalyticRuleIds` | `Incident` | `propertyArrayCondition`: `isAnyOf`, `isNoneOf` | Not supported |
| `caseIncidentTags` | `Incident` | `propertyArrayCondition`: `isAnyOf`, `isNoneOf` | `propertyArrayChangedCondition`: `added` checks for any new value. |
| `caseCustomField` | Select one type | `propertyDynamicCondition`: operators depend on the field type. | `propertyDynamicChangedCondition` |
| `caseSlaPolicyDictionary` | Select one type | Not supported | `propertyDynamicChangedCondition`: `changedFrom` or `changedTo` only. |

For change conditions, use `is` as the **operator** and use **changeType** to choose what change to check. For `changedFrom` and `changedTo`, supply at least one nonblank comparison value. For `changed`, use an empty **propertyValues** collection.

For `casePriority`, use [priority names](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertycondition?view=graph-rest-beta#values-by-property) such as `high`, not numeric strings, for both current-value and change comparisons.

For `caseStatus`, use a status ID valid for every selected case type. See [List case statuses](https://learn.microsoft.com/en-us/graph/api/security-casemanagement-casetypeconfiguration-list-statuses?view=graph-rest-beta). For tag comparisons, use an existing tenant tag.

For custom fields, use `<fieldId>.value` as **propertyPath**. See [List case custom fields](https://learn.microsoft.com/en-us/graph/api/security-casemanagement-casetypeconfiguration-list-customfields?view=graph-rest-beta) to find a field for your selected case type. The current-value operators depend on the field type:

| Custom field type | Operators |
| :--- | :--- |
| Text | `contains`, `doesNotContain` |
| Number | `is`, `isNot` |
| Date and time | `is`, `isBefore`, `isAfter` |
| Options | `is`, `isAnyOf` |

For a service-level agreement \(SLA\) policy status change, use `<policyId>.status` and include at most one SLA policy condition per rule.

The property enum also includes `caseIncidentLastModifiedBy` and `caseIncidentClassification`. Don't use these values unless the service supports them. Where supported, `caseIncidentClassification` applies only to case updates with `propertyCondition` or `propertyChangedCondition`.

## Evidence properties

Evidence properties are available only for `Incident` cases. Use [propertyArrayCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyarraycondition?view=graph-rest-beta) with `isAnyOf` or `isNoneOf`. These comparisons check a flat list of values: two checks don't have to match the same evidence item, and an empty or missing list doesn't match either operator.

| Evidence | Properties |
| :--- | :--- |
| Analyzed message | `caseEvidenceAnalyzedMessageDeliveryAction`, `caseEvidenceAnalyzedMessageDeliveryLocation`, `caseEvidenceAnalyzedMessageP1Sender`, `caseEvidenceAnalyzedMessageP2Sender`, `caseEvidenceAnalyzedMessageRecipientEmailAddress`, `caseEvidenceAnalyzedMessageSenderIp`, `caseEvidenceAnalyzedMessageSubject` |
| Azure resource | `caseEvidenceAzureResourceResourceId`, `caseEvidenceAzureResourceSubscriptionId` |
| Cloud application | `caseEvidenceCloudApplicationAppId`, `caseEvidenceCloudApplicationDisplayName` |
| Device | `caseEvidenceDeviceAzureAdDeviceId`, `caseEvidenceDeviceHostName`, `caseEvidenceDeviceNTDomain`, `caseEvidenceDeviceVersion` |
| DNS | `caseEvidenceDnsDomainName` |
| File | `caseEvidenceFileFileName`, `caseEvidenceFileFilePath`, `caseEvidenceFileHashValue` |
| IoT device | `caseEvidenceIoTDeviceDeviceId`, `caseEvidenceIoTDeviceDeviceName`, `caseEvidenceIoTDeviceDeviceType`, `caseEvidenceIoTDeviceManufacturer`, `caseEvidenceIoTDeviceModel`, `caseEvidenceIoTDeviceOperatingSystem` |
| IP address | `caseEvidenceIpIpAddress` |
| Mailbox | `caseEvidenceMailboxDisplayName`, `caseEvidenceMailboxPrimaryAddress`, `caseEvidenceMailboxUpn` |
| Malware | `caseEvidenceMalwareCategory`, `caseEvidenceMalwareName` |
| Process | `caseEvidenceProcessProcessCommandLine`, `caseEvidenceProcessProcessId` |
| Registry | `caseEvidenceRegistryKeyRegistryKey`, `caseEvidenceRegistryValueRegistryValue` |
| URL | `caseEvidenceUrlUrl` |
| User | `caseEvidenceUserAadTenantId`, `caseEvidenceUserAccountName`, `caseEvidenceUserActiveDirectoryObjectGuid`, `caseEvidenceUserAzureAdUserId`, `caseEvidenceUserDomainName`, `caseEvidenceUserUserPrincipalName`, `caseEvidenceUserUserPuid`, `caseEvidenceUserUserSid` |
