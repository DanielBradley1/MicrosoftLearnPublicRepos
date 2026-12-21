<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/appmanagementcredentialadditionrestriction?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-17 -->

# appManagementCredentialAdditionRestriction resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the common shape of credential-addition restrictions configured through the **credentialAddition** and **foreignServicePrincipalCredentialAddition** properties of [servicePrincipalCredentialConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialconfiguration?view=graph-rest-beta).

This abstract complex type can't be instantiated directly. Use one of the following derived types, distinguished by `@odata.type`:

- [servicePrincipalCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialadditionrestriction?view=graph-rest-beta)
- [foreignServicePrincipalCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/foreignserviceprincipalcredentialadditionrestriction?view=graph-rest-beta)

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| excludeActors | [appManagementPolicyActorExemptions](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementpolicyactorexemptions?view=graph-rest-beta) | Custom security attribute conditions that exempt calling users or service principals from this restriction when they add credentials to a target service principal. Exemptions apply only to the restriction instance that declares them. |
| isStateSetByMicrosoft | Boolean | `true` if Microsoft set the **state** value as a secure-by-default managed setting; otherwise, `false`. Read-only. |
| restrictForServicePrincipalsCreatedAfterDateTime | DateTimeOffset | If set, applies the restriction only to service principals created after this timestamp in the tenant that contains them. A `null` value applies the restriction to all otherwise-in-scope service principals, regardless of creation time. |
| state | [appManagementRestrictionState](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#appmanagementrestrictionstate-values) | Indicates whether the restriction is evaluated and enforced. The possible values are: `enabled`, `disabled`, `unknownFutureValue`, `audit`. Use the `Prefer: include-unknown-enum-members` request header to get the following value in this [evolvable enumeration](https://learn.microsoft.com/en-us/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations): `audit`. If `enabled`, the restriction is evaluated and enforced. If `disabled`, it isn't evaluated or enforced. If `audit`, the restriction is evaluated and the result is recorded, but the restriction isn't enforced. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.appManagementCredentialAdditionRestriction",
  "excludeActors": {
    "@odata.type": "microsoft.graph.appManagementPolicyActorExemptions"
  },
  "isStateSetByMicrosoft": "Boolean",
  "restrictForServicePrincipalsCreatedAfterDateTime": "String (timestamp)",
  "state": "String"
}
```
