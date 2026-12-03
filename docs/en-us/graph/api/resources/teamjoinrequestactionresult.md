<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/teamjoinrequestactionresult?view=graph-rest-beta -->
<!-- Sitemap-Last-Modified: 2026-11-26 -->

# teamJoinRequestActionResult resource type

Namespace: microsoft.graph

Important

APIs under the `/beta` version in Microsoft Graph are subject to change. Use of these APIs in production applications is not supported. To determine whether an API is available in v1.0, use the **Version** selector.

Represents the result for one [teamJoinRequest](https://learn.microsoft.com/en-us/graph/api/resources/teamjoinrequest?view=graph-rest-beta) in a bulk operation on the **joinRequests** relationship of a [team](https://learn.microsoft.com/en-us/graph/api/resources/team?view=graph-rest-beta). The [approve](https://learn.microsoft.com/en-us/graph/api/teamjoinrequest-approve?view=graph-rest-beta) and [reject](https://learn.microsoft.com/en-us/graph/api/teamjoinrequest-reject?view=graph-rest-beta) actions return one **teamJoinRequestActionResult** for each join request ID in the request. The **error** property is `null` when the operation succeeded for that join request.

Inherits from [actionResultPart](https://learn.microsoft.com/en-us/graph/api/resources/actionresultpart?view=graph-rest-beta).

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| error | [publicError](https://learn.microsoft.com/en-us/graph/api/resources/publicerror?view=graph-rest-beta) | The error that occurred for this join request, if any. `null` when the operation succeeded. Inherited from [actionResultPart](https://learn.microsoft.com/en-us/graph/api/resources/actionresultpart?view=graph-rest-beta). |
| joinRequestId | String | The ID of the [teamJoinRequest](https://learn.microsoft.com/en-us/graph/api/resources/teamjoinrequest?view=graph-rest-beta) associated with this result. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.teamJoinRequestActionResult",
  "error": {
    "@odata.type": "microsoft.graph.publicError"
  },
  "joinRequestId": "String"
}
```

## Related content

- [Approve join requests for a team](https://learn.microsoft.com/en-us/graph/api/teamjoinrequest-approve?view=graph-rest-beta)
- [Reject join requests for a team](https://learn.microsoft.com/en-us/graph/api/teamjoinrequest-reject?view=graph-rest-beta)
