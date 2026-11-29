<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/configurationdriftremediationresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-17 -->

# configurationDriftRemediationResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the outcome of an attempt to remediate a configuration drift.

Returned by the [remediate](https://learn.microsoft.com/en-us/graph/api/configurationdrift-remediate?view=graph-rest-beta) action on a [configurationDrift](https://learn.microsoft.com/en-us/graph/api/resources/configurationdrift?view=graph-rest-beta). Check **status** to determine whether remediation succeeded or failed. The current preview doesn't return partial results.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| baselineResourceDisplayName | String | The display name of the baseline resource associated with the drift. |
| configurationDriftId | String | The identifier of the configuration drift on which remediation was invoked. |
| remediatedProperties | [configurationDriftRemediatedProperty](https://learn.microsoft.com/en-us/graph/api/resources/configurationdriftremediatedproperty?view=graph-rest-beta) collection | The drifted properties that were successfully restored to their desired values. |
| remediationFailedProperties | [driftedProperty](https://learn.microsoft.com/en-us/graph/api/resources/driftedproperty?view=graph-rest-beta) collection | The drifted properties that couldn't be restored to their desired values. |
| resourceInstanceIdentifier | [openComplexDictionaryType](https://learn.microsoft.com/en-us/graph/api/resources/opencomplexdictionarytype?view=graph-rest-beta) | The identifier of the resource instance that was remediated. |
| resourceType | String | The type of resource that was remediated. |
| status | configurationDriftRemediationStatus | The overall outcome. The possible values are: `succeeded`, `partiallySucceeded`, `failed`, `unknownFutureValue`. The current preview returns `succeeded` or `failed`, not `partiallySucceeded`. |
| tenantId | String | Globally unique identifier \(GUID\) of the tenant for which the monitor runs. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.configurationDriftRemediationResult",
  "configurationDriftId": "String",
  "tenantId": "String",
  "status": "String",
  "resourceType": "String",
  "baselineResourceDisplayName": "String",
  "resourceInstanceIdentifier": {
    "@odata.type": "microsoft.graph.openComplexDictionaryType"
  },
  "remediatedProperties": [
    {
      "@odata.type": "microsoft.graph.configurationDriftRemediatedProperty"
    }
  ],
  "remediationFailedProperties": [
    {
      "@odata.type": "microsoft.graph.driftedProperty"
    }
  ]
}
```
