<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialadditionrestriction?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-17 -->

# servicePrincipalCredentialAdditionRestriction resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a restriction on all credential additions to service principals in scope, regardless of where the backing application is registered. This derived complex type is used in the **credentialAddition** property of [servicePrincipalCredentialConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialconfiguration?view=graph-rest-beta).

When enabled, this restriction blocks all credential additions unless an exemption applies. Set **excludePasswordCredentials**, **excludeKeyCredentials**, or **excludeSaml** to `true` to exempt additions of passwords, certificates, or SAML-specific certificates, respectively. All three properties default to `false`.

Inherits from [appManagementCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementcredentialadditionrestriction?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| excludeActors | [appManagementPolicyActorExemptions](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementpolicyactorexemptions?view=graph-rest-beta) | Custom security attribute conditions that exempt calling users or service principals from this restriction when they add credentials to a target service principal. Exemptions apply only to the restriction instance that declares them. Inherited from [appManagementCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementcredentialadditionrestriction?view=graph-rest-beta). |
| excludeKeyCredentials | Boolean | `true` if additions of key \(certificate\) credentials are exempt from this restriction; otherwise, `false`. Default is `false`. |
| excludePasswordCredentials | Boolean | `true` if additions of password \(secret\) credentials are exempt from this restriction; otherwise, `false`. Default is `false`. |
| excludeSaml | Boolean | `true` to allow addition of certificates required by the SAML protocol; otherwise, `false`. Default is `false`. |
| isStateSetByMicrosoft | Boolean | `true` if Microsoft set the **state** value as a secure-by-default managed setting; otherwise, `false`. Read-only. Inherited from [appManagementCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementcredentialadditionrestriction?view=graph-rest-beta). |
| restrictForServicePrincipalsCreatedAfterDateTime | DateTimeOffset | If set, applies the restriction only to service principals created after this timestamp in the tenant that contains them. A `null` value applies the restriction to all otherwise-in-scope service principals, regardless of creation time. Inherited from [appManagementCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementcredentialadditionrestriction?view=graph-rest-beta). |
| state | [appManagementRestrictionState](https://learn.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-beta#appmanagementrestrictionstate-values) | Indicates whether the restriction is evaluated and enforced. The possible values are: `enabled`, `disabled`, `unknownFutureValue`, `audit`. Use the `Prefer: include-unknown-enum-members` request header to get the following value in this [evolvable enumeration](https://learn.microsoft.com/en-us/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations): `audit`. If `enabled`, the restriction is evaluated and enforced. If `disabled`, it isn't evaluated or enforced. If `audit`, the restriction is evaluated and the result is recorded, but the restriction isn't enforced. Inherited from [appManagementCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementcredentialadditionrestriction?view=graph-rest-beta). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.servicePrincipalCredentialAdditionRestriction",
  "excludeActors": {
    "@odata.type": "microsoft.graph.appManagementPolicyActorExemptions"
  },
  "excludeKeyCredentials": "Boolean",
  "excludePasswordCredentials": "Boolean",
  "excludeSaml": "Boolean",
  "isStateSetByMicrosoft": "Boolean",
  "restrictForServicePrincipalsCreatedAfterDateTime": "String (timestamp)",
  "state": "String"
}
```
