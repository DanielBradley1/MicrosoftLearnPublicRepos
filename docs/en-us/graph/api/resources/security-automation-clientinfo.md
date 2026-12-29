<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/security-automation-clientinfo?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-12-19 -->

# clientInfo resource type

Namespace: microsoft.graph.security.automation

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Identifies the actor recorded in the **createdBy** and **lastModifiedBy** properties of a [rule](https://learn.microsoft.com/en-us/graph/api/resources/security-automation-rule?view=graph-rest-beta).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| clientInfoType | microsoft.graph.security.automation.clientInfoType | The type of actor. The possible values are: `user`, `application`, `group`, `unknown`, `unknownFutureValue` \(don't send this value in requests\). |
| email | String | The email address of the actor. |
| name | String | The display name of the actor. |
| objectId | Guid | The Microsoft Entra object identifier of the actor. |
| userPrincipalName | String | The user principal name of the actor. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.security.automation.clientInfo",
  "objectId": "Guid",
  "email": "String",
  "name": "String",
  "userPrincipalName": "String",
  "clientInfoType": "String"
}
```
