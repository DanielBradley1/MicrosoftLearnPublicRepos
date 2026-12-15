<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-singlepropertyschema?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-12-10 -->

# singlePropertySchema resource type

Namespace: microsoft.graph.security

The schema of one property in the results of running an [advanced hunting query](https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery?view=graph-rest-1.0).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| name | String | The column name that appears as a property in a [result row](https://learn.microsoft.com/en-us/graph/api/resources/security-huntingrowresult?view=graph-rest-1.0). |
| type | String | The data type of the result column. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
    "name": "Timestamp",
    "type": "DateTime"
}
```
