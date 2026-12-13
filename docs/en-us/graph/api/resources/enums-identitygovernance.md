<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/enums-identitygovernance?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# Identity governance enum values

Namespace: microsoft.graph.identityGovernance

### activationTaskScopeType values

| Member |
| :--- |
| allTasks |
| failedTasks |
| unknownFutureValue |

### activationUserScopeType values

| Member |
| :--- |
| allUsers |
| failedUsers |
| unknownFutureValue |

### customTaskExtensionOperationStatus values

| Member |
| :--- |
| completed |
| failed |
| unknownFutureValue |

### customTaskExtensionReplyMode values

| Member |
| :--- |
| none |
| callback |
| response |
| unknownFutureValue |

### lifecycleTaskCategory values

| Member |
| :--- |
| joiner |
| leaver |
| unknownFutureValue |
| mover |
| extensibility |

### lifecycleWorkflowCategory values

| Member |
| :--- |
| joiner |
| leaver |
| unknownFutureValue |
| mover |
| extensibility |

### valueType values

| Member |
| :--- |
| enum |
| string |
| int |
| bool |
| unknownFutureValue |

### subjectType values

The **subjectType** enumeration is an evolvable enumeration marked with the `IsFlags` attribute. Use the `Prefer: include-unknown-enum-members` request header to get the following value in this [evolvable enum](https://learn.microsoft.com/en-us/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations): `provisioningObject`.

| Member |
| :--- |
| user |
| agentIdentity |
| unknownFutureValue |
| provisioningObject |

### workflowExecutionType values

| Member |
| :--- |
| scheduled |
| onDemand |
| unknownFutureValue |
| activatedWithScope |
| preview |
| extensibilityOnDemand |

### workflowTriggerTimeBasedAttribute values

| Member |
| :--- |
| employeeHireDate |
| employeeLeaveDateTime |
| unknownFutureValue |

### membershipChangeType values

| Member |
| :--- |
| add |
| remove |
| unknownFutureValue |

### matchMode values

| Member |
| :--- |
| any |
| all |
| unknownFutureValue |

### quarantineType values

| Member |
| :--- |
| notQuarantined |
| countBasedThresholdExceeded |
| percentageBasedThresholdExceeded |
| multipleConditionsExceeded |
| unknownFutureValue |

### workflowTriggerOperatorEventTiming values

| Member |
| :--- |
| before |
| after |
| on |
| unknownFutureValue |

### lifecyclePolicyRelationship values

| Member |
| :--- |
| effective |
| inScopeButIneffective |
| pending |
| unknownFutureValue |

### lifecyclePolicyComplianceStatus values

| Member |
| :--- |
| notEvaluated |
| compliant |
| nonCompliant |
| unknownFutureValue |
| warning |

### lifecyclePolicyEnforcementStatus values

| Member |
| :--- |
| notRequired |
| notStarted |
| processing |
| waiting |
| actionDue |
| complete |
| unknown |
| unknownFutureValue |

### lifecyclePolicyScopeProcessingStatus values

| Member |
| :--- |
| idle |
| notStarted |
| evaluating |
| processing |
| unknownFutureValue |

### lifecyclePolicyScopeProcessingAttemptStatus values

| Member |
| :--- |
| notStarted |
| evaluating |
| processing |
| completed |
| failed |
| timedOut |
| invalidScope |
| unknownFutureValue |

### lifecyclePolicyEnforcementActionState values

| Member |
| :--- |
| none |
| warningStateEnabled |
| nonComplianceNotificationSent |
| firstNotificationSent |
| secondNotificationSent |
| finalNotificationSent |
| disabled |
| deleted |
| complianceRestored |
| unknownFutureValue |

### lifecyclePolicyNextEnforcementAction values

| Member |
| :--- |
| nonComplianceNotification |
| firstNotification |
| secondNotification |
| finalNotification |
| disable |
| disableNotification |
| delete |
| unknownFutureValue |

### lifecyclePolicySource values

| Member |
| :--- |
| userCreated |
| systemDefault |
| unknownFutureValue |

### agentBuilderPlatforms values

| Member |
| :--- |
| microsoftCopilotStudio |
| foundry |
| unknownFutureValue |

### complianceState values

| Member |
| :--- |
| compliant |
| warning |
| warningNotify |
| nonCompliant |
| unknownFutureValue |
