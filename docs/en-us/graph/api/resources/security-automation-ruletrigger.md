<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-ruletrigger?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# ruleTrigger resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Defines the resource and lifecycle event that cause a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta) to run. This type is used by the **trigger** property of the rule.

Use `created` for alert rules. Use `created` or `updated` for case rules.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| expirationDateTime | DateTimeOffset | The optional date and time after which the rule no longer runs. When provided, the value must be later than the current UTC time. |
| isEnabled | Boolean | Indicates whether the rule is active. |
| triggersOn | microsoft.graph.security.automation.resourceType | The resource type that causes the rule to run and determines the supported event and scopes. The possible values are: `alert`, `case`, `unknownFutureValue` \(don't send this value in requests\). |
| triggersWhen | microsoft.graph.security.automation.triggerEventType | The lifecycle event that causes the rule to run. The possible values are: `created`, `updated`, `unknownFutureValue` \(don't send this value in requests\). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.ruleTrigger",
  "isEnabled": "Boolean",
  "expirationDateTime": "String (timestamp)",
  "triggersOn": "String",
  "triggersWhen": "String"
}
```
