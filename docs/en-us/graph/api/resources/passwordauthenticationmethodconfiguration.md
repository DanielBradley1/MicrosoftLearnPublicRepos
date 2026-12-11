<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/passwordauthenticationmethodconfiguration?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-09 -->

# passwordAuthenticationMethodConfiguration resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents tenant-wide settings for password authentication in the [authentication methods policy](https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethodspolicy?view=graph-rest-beta).

Inherits from [authenticationMethodConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethodconfiguration?view=graph-rest-beta).

Use the **allowPasswordChangeAfterSecureSignIn** property to allow users who are registered only for passwordless authentication methods to change their password through the **My Sign-ins** portal. This setting applies tenant-wide, without group-level or password-profile-level targeting.

Support for properties on this resource varies by tenant type.

| Property | Workforce tenant | External tenant |
| :--- | :--- | :--- |
| **allowPasswordChangeAfterSecureSignIn** | Supported | Not supported |

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [Get](https://learn.microsoft.com/en-us/graph/api/passwordauthenticationmethodconfiguration-get?view=graph-rest-beta) | [passwordAuthenticationMethodConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/passwordauthenticationmethodconfiguration?view=graph-rest-beta) | Read the properties of the password authentication method configuration. |
| [Update](https://learn.microsoft.com/en-us/graph/api/passwordauthenticationmethodconfiguration-update?view=graph-rest-beta) | None | Update the password authentication method configuration. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| allowPasswordChangeAfterSecureSignIn | Boolean | Whether users who are registered only for passwordless authentication methods can change their password through the My Sign-ins portal. The default value is `false`. Not nullable. Applies tenant-wide, without group-level or password-profile-level targeting. Supported in workforce tenants only. |
| excludeTargets | [excludeTarget](https://learn.microsoft.com/en-us/graph/api/resources/excludetarget?view=graph-rest-beta) collection | Groups of users that are excluded from a policy. Inherited from [authenticationMethodConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethodconfiguration?view=graph-rest-beta). Doesn't provide targeting for **allowPasswordChangeAfterSecureSignIn**. |
| id | String | The policy name. The value for this configuration is `Password`. Inherited from [authenticationMethodConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethodconfiguration?view=graph-rest-beta). Read-only. |
| state | authenticationMethodState | The state of the policy. The possible values are: `enabled`, `disabled`. Inherited from [authenticationMethodConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethodconfiguration?view=graph-rest-beta). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.passwordAuthenticationMethodConfiguration",
  "id": "String (identifier)",
  "state": "String",
  "excludeTargets": [
    {
      "@odata.type": "microsoft.graph.excludeTarget"
    }
  ],
  "allowPasswordChangeAfterSecureSignIn": "Boolean"
}
```
