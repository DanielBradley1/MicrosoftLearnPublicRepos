<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/customappmanagementserviceprincipalconfiguration?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-17 -->

# customAppManagementServicePrincipalConfiguration resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Contains the service principal credential-addition restrictions configured in the **servicePrincipalRestrictions** property of [customAppManagementConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/customappmanagementconfiguration?view=graph-rest-beta).

Use the nested **credentials** property to configure the shared restriction set that applies to service principals targeted by the custom app management policy.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| credentials | [servicePrincipalCredentialConfiguration](https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipalcredentialconfiguration?view=graph-rest-beta) | Container for the credential-addition restrictions that apply to service principals targeted by this custom app management policy. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.customAppManagementServicePrincipalConfiguration",
  "credentials": {
    "@odata.type": "microsoft.graph.servicePrincipalCredentialConfiguration"
  }
}
```
