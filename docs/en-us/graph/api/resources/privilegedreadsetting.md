<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/privilegedreadsetting?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-19 -->

# privilegedReadSetting resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Specifies the customer-owned application in the **privilegedReadSetting** property of [resourcePolicyConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/resourcepolicyconfiguration?view=graph-rest-beta) for privileged `fetchAsPolicy()` calls.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| appId | String | The customer-owned application's client ID used for `fetchAsPolicy()` calls. Setting this value activates privileged reads for the tenant. When absent or null, privileged reads are disabled and `fetchAsPolicy()` fails with HTTP 403. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.privilegedReadSetting",
  "appId": "String"
}
```
