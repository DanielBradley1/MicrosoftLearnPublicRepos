<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialconfiguration?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-17 -->

# servicePrincipalCredentialConfiguration resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains the credential-addition restrictions configured in the **credentials** property of [appManagementServicePrincipalConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/appmanagementserviceprincipalconfiguration?view=graph-rest-beta) for the default tenant-wide app management policy, and in the **credentials** property of [customAppManagementServicePrincipalConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/customappmanagementserviceprincipalconfiguration?view=graph-rest-beta) for custom app management policies.

For each restriction, an assigned, enabled custom app management policy takes precedence over the tenant default policy. If the custom policy doesn't define that restriction, the tenant default setting applies when the tenant default policy is enabled. An explicitly `disabled` restriction in the custom policy overrides an `enabled` setting for the same restriction in the tenant default policy. For more information, see [App management policy for applications and service principals](https://learn.microsoft.com/en-us/graph/api/resources/applicationauthenticationmethodpolicy?view=graph-rest-beta#app-management-policy-for-applications-and-service-principals).

After resolving these policy settings, a credential addition is blocked if any applicable enabled restriction blocks it. Exemptions apply independently to each restriction. For example, setting **excludePasswordCredentials** to `true` on **credentialAddition** doesn't exempt password additions from **foreignServicePrincipalCredentialAddition**.

Set a restriction's **state** to `audit` to evaluate it and record the result without enforcing it. Use this dry-run mode to identify credential additions that would be blocked before changing the state to `enabled`. Other applicable enabled restrictions can still block the operation.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| credentialAddition | [servicePrincipalCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialadditionrestriction?view=graph-rest-beta) | Restriction that blocks all credential additions to service principals in scope, regardless of where their backing application is registered. |
| foreignServicePrincipalCredentialAddition | [foreignServicePrincipalCredentialAdditionRestriction](https://learn.microsoft.com/en-us/graph/api/resources/foreignserviceprincipalcredentialadditionrestriction?view=graph-rest-beta) | Restriction that blocks adding credentials only to service principals whose backing application is registered in a different tenant. Home-tenant service principals are unaffected. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.servicePrincipalCredentialConfiguration",
  "credentialAddition": {
    "@odata.type": "microsoft.graph.servicePrincipalCredentialAdditionRestriction"
  },
  "foreignServicePrincipalCredentialAddition": {
    "@odata.type": "microsoft.graph.foreignServicePrincipalCredentialAdditionRestriction"
  }
}
```
