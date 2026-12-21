<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequestactionresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-26 -->

# channelJoinRequestActionResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the result for one [channelJoinRequest](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) in a bulk operation on the **joinRequests** relationship of a [channel](https://learn.microsoft.com/en-us/graph/api/resources/channel?view=graph-rest-beta). The [approve](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-approve?view=graph-rest-beta) and [reject](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-reject?view=graph-rest-beta) actions return one **channelJoinRequestActionResult** for each join request ID in the request. The **error** property is `null` when the operation succeeded for that join request.

Inherits from [actionResultPart](https://learn.microsoft.com/en-us/graph/api/resources/actionresultpart?view=graph-rest-beta).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| error | [publicError](https://learn.microsoft.com/en-us/graph/api/resources/publicerror?view=graph-rest-beta) | The error that occurred for this join request, if any. `null` when the operation succeeded. Inherited from [actionResultPart](https://learn.microsoft.com/en-us/graph/api/resources/actionresultpart?view=graph-rest-beta). |
| joinRequestId | String | The ID of the [channelJoinRequest](https://learn.microsoft.com/en-us/graph/api/resources/channeljoinrequest?view=graph-rest-beta) associated with this result. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.channelJoinRequestActionResult",
  "error": {
    "@odata.type": "microsoft.graph.publicError"
  },
  "joinRequestId": "String"
}
```

## Related content

- [Approve join requests for a channel](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-approve?view=graph-rest-beta)
- [Reject join requests for a channel](https://learn.microsoft.com/en-us/graph/api/channeljoinrequest-reject?view=graph-rest-beta)
