<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/pullprintprintercreateoperation?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-11-20 -->

# pullPrintPrinterCreateOperation resource type

Namespace: microsoft.graph

Represents the status of a long-running request to create a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0).

The creation of a pull print printer is an asynchronous operation. The [create request](https://learn.microsoft.com/en-us/graph/api/print-post-pullprintprinters?view=graph-rest-1.0) returns a `202 Accepted` response code with no response body and the operation URL in the `Location` header. [Get](https://learn.microsoft.com/en-us/graph/api/pullprintprintercreateoperation-get?view=graph-rest-1.0) this operation at that URL to retrieve its status. Observe the `Retry-After` interval between polling attempts until **status.state** is `succeeded` or `failed`. If creation succeeds, the **pullPrintPrinter** relationship identifies the created pull print printer.

Inherits from [printOperation](https://learn.microsoft.com/en-us/graph/api/resources/printoperation?view=graph-rest-1.0).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [Get](https://learn.microsoft.com/en-us/graph/api/pullprintprintercreateoperation-get?view=graph-rest-1.0) | [pullPrintPrinterCreateOperation](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprintercreateoperation?view=graph-rest-1.0) | Get a [pullPrintPrinterCreateOperation](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprintercreateoperation?view=graph-rest-1.0) object to monitor the status of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) creation operation. |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| createdDateTime | DateTimeOffset | The date and time when the operation was created. Read-only. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2024, is `2024-01-01T00:00:00Z`. Inherited from [printOperation](https://learn.microsoft.com/en-us/graph/api/resources/printoperation?view=graph-rest-1.0). |
| id | String | The identifier. Inherited from [printOperation](https://learn.microsoft.com/en-us/graph/api/resources/printoperation?view=graph-rest-1.0). |
| status | [printOperationStatus](https://learn.microsoft.com/en-us/graph/api/resources/printoperationstatus?view=graph-rest-1.0) | The status of the operation. Read-only. Inherited from [printOperation](https://learn.microsoft.com/en-us/graph/api/resources/printoperation?view=graph-rest-1.0). |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| pullPrintPrinter | [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) | The pull print printer that this operation creates. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.pullPrintPrinterCreateOperation",
  "id": "String (identifier)",
  "status": {
    "@odata.type": "microsoft.graph.printOperationStatus"
  },
  "createdDateTime": "String (timestamp)"
}
```
