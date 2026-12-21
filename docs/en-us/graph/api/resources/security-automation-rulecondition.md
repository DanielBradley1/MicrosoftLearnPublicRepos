<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rulecondition?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# ruleCondition resource type \(security automation\)

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Provides the abstract base type for the condition tree in the **conditions** property of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta). This type can't be instantiated directly. Use the `@odata.type` property to specify one of the following concrete types:

- [groupCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-groupcondition?view=graph-rest-beta)
- [propertyArrayChangedCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyarraychangedcondition?view=graph-rest-beta)
- [propertyArrayCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertyarraycondition?view=graph-rest-beta)
- [propertyChangedCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertychangedcondition?view=graph-rest-beta)
- [propertyCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertycondition?view=graph-rest-beta)
- [propertyDynamicChangedCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertydynamicchangedcondition?view=graph-rest-beta)
- [propertyDynamicCondition](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-propertydynamiccondition?view=graph-rest-beta)

The condition tree can contain at most 50 nodes with a maximum depth of 3.

For case rules, include one case-type check, even if you don't need other filters. See [Supported properties and operators for security automation rule conditions](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule-condition-reference?view=graph-rest-beta).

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
  "@odata.type": "#microsoft.graph.security.automation.ruleCondition"
}
```
