<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/authenticationfeaturetogglepolicy?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-01 -->

# authenticationFeatureTogglePolicy resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the tenant-wide policy for authentication feature settings.

This server-owned singleton is accessed through `/policies/authenticationFeatureTogglePolicy`. It currently exposes only the **kerberosChannelBinding** setting, which controls Kerberos channel-binding enforcement for Desktop SSO. This setting doesn't create channel-binding tokens or enable channel-binding evaluation.

The policy supports GET and PATCH only. You can't create or delete the policy, address it by ID, or access settings through child routes. To reset a setting to the Microsoft Entra service baseline, update its value to `notConfigured`.

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [Get](https://learn.microsoft.com/en-us/graph/api/authenticationfeaturetogglepolicy-get?view=graph-rest-beta) | [authenticationFeatureTogglePolicy](https://learn.microsoft.com/en-us/graph/api/resources/authenticationfeaturetogglepolicy?view=graph-rest-beta) | Read the tenant's authentication feature settings. |
| [Update](https://learn.microsoft.com/en-us/graph/api/authenticationfeaturetogglepolicy-update?view=graph-rest-beta) | None. | Update the tenant's authentication feature settings. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| id | String | The server-owned policy identifier, fixed to `034bbe5e-0fd2-4d4a-bff2-583ccc349251`. Not nullable. Read-only. |
| kerberosChannelBinding | [featureToggleState](#featuretogglestate-values) | The tenant-wide Kerberos channel-binding enforcement state. Returned by default. When no tenant override exists, the value is `notConfigured`. Setting this property to `notConfigured` resets the override to the Microsoft Entra service baseline. Not nullable. |

### featureToggleState values

The following table lists the members of an [evolvable enumeration](https://learn.microsoft.com/en-us/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations).

| Member | Description |
| :--- | :--- |
| enabled | The tenant has enabled enforcement. When enforcement is effective, Desktop SSO requires channel binding. |
| disabled | Enforcement is off, even if the Microsoft Entra service baseline would enforce it. |
| reportOnly | Authentication continues without enforcement, and the would-be enforcement result is recorded in sign-in logs. |
| notConfigured | No tenant override. The Microsoft Entra service-managed baseline applies. Use this value to reset the setting. |
| unknownFutureValue | Evolvable enumeration sentinel value. Do not use. This value is response-only and isn't accepted in PATCH requests. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.authenticationFeatureTogglePolicy",
  "id": "String (identifier)",
  "kerberosChannelBinding": "String"
}
```
