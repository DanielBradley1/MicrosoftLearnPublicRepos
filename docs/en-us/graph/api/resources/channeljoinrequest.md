<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-26 -->

# channelJoinRequest resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents a pending request from a user to join a private or shared [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta) in Microsoft Teams. A channel owner can approve or reject the request. The request is removed from the **joinRequests** collection of the channel when it's approved, rejected, or canceled by the requester.

Join requests apply only to channels with a **membershipType** of `private` or `shared`. Standard channels inherit the members of the parent team and don't have join requests.

Each user can have at most one pending join request per channel. The **id** of a join request is the Microsoft Entra object ID of the requester.

Inherits from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/channel-list-joinrequests?view=graph-rest-beta) | [channelJoinRequest](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) collection | Get a list of the pending [join requests](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) for a private or shared [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta). |
| [Get](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-get?view=graph-rest-beta) | [channelJoinRequest](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) | Get a pending [join request](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) for a private or shared [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta). |
| [Approve](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-approve?view=graph-rest-beta) | [channelJoinRequestActionResult](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequestactionresult?view=graph-rest-beta) collection | Approve up to 20 pending [requests](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) to join a private or shared [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta). |
| [Reject](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-reject?view=graph-rest-beta) | [channelJoinRequestActionResult](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequestactionresult?view=graph-rest-beta) collection | Reject up to 20 pending [requests](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) to join a private or shared [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta). |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| id | String | The unique identifier of the join request. Equal to the Microsoft Entra object ID of the requester. Read-only. Inherited from [entity](https://learn.microsoft.com/en-us/graph/api/resources/entity?view=graph-rest-beta). |
| requester | [identitySet](https://learn.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-beta) | The identity that is added to the channel if the request is approved. Currently, the **user** property is always a [teamworkUserIdentity](https://learn.microsoft.com/en-us/graph/api/resources/teamworkuseridentity?view=graph-rest-beta). Read-only. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.channelJoinRequest",
  "id": "String (identifier)",
  "requester": {
    "@odata.type": "microsoft.graph.identitySet"
  }
}
```
