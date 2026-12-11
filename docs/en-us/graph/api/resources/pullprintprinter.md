<!-- Source: https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0 -->
<!-- Sitemap-Last-Modified: 2026-11-20 -->

# pullPrintPrinter resource type

Namespace: microsoft.graph

Represents a virtual [printer](https://learn.microsoft.com/en-us/graph/api/resources/printer?view=graph-rest-1.0) to which users send print jobs for later release at any member printer.

Inherits from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0).

## Methods

| Method | Return type | Description |
| :--- | :--- | :--- |
| [List](https://learn.microsoft.com/en-us/graph/api/print-list-pullprintprinters?view=graph-rest-1.0) | [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) collection | Get a list of the [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) objects and their properties in the tenant. |
| [Create](https://learn.microsoft.com/en-us/graph/api/print-post-pullprintprinters?view=graph-rest-1.0) | None | Create a new [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) object asynchronously. |
| [Get](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-get?view=graph-rest-1.0) | [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) | Read the properties and relationships of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) object. |
| [Update](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-update?view=graph-rest-1.0) | [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) | Update the properties of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) object. |
| [Delete](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-delete?view=graph-rest-1.0) | None | Delete a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0). |
| [Add printer](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-post-printers?view=graph-rest-1.0) | None | Add an existing [printer](https://learn.microsoft.com/en-us/graph/api/resources/printer?view=graph-rest-1.0) to the **printers** relationship of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0). |
| [Remove printer](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-delete-printers?view=graph-rest-1.0) | None | Remove a [printer](https://learn.microsoft.com/en-us/graph/api/resources/printer?view=graph-rest-1.0) from the **printers** relationship of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0). This operation removes only the membership; it doesn't delete the **printer** or the **pullPrintPrinter**. |
| [Restore factory defaults](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-restorefactorydefaults?view=graph-rest-1.0) | None | Restore the default settings of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0) to the values specified by the manufacturer. |
| [Member suggestions](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-membersuggestions?view=graph-rest-1.0) | [printer](https://learn.microsoft.com/en-us/graph/api/resources/printer?view=graph-rest-1.0) collection | Get a list of [printer](https://learn.microsoft.com/en-us/graph/api/resources/printer?view=graph-rest-1.0) objects that are eligible candidates to become member printers of a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0). |
| [List jobs](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-list-jobs?view=graph-rest-1.0) | [printJob](https://learn.microsoft.com/en-us/graph/api/resources/printjob?view=graph-rest-1.0) collection | Get a list of the [print jobs](https://learn.microsoft.com/en-us/graph/api/resources/printjob?view=graph-rest-1.0) that are queued for a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0). |
| [Get job](https://learn.microsoft.com/en-us/graph/api/printjob-get?view=graph-rest-1.0) | [printJob](https://learn.microsoft.com/en-us/graph/api/resources/printjob?view=graph-rest-1.0) | Read the properties and relationships of a [print job](https://learn.microsoft.com/en-us/graph/api/resources/printjob?view=graph-rest-1.0) that's submitted to a [pullPrintPrinter](https://learn.microsoft.com/en-us/graph/api/resources/pullprintprinter?view=graph-rest-1.0). |

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| capabilities | [printerCapabilities](https://learn.microsoft.com/en-us/graph/api/resources/printercapabilities?view=graph-rest-1.0) | The capabilities of the pull print printer. Read-only. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| defaults | [printerDefaults](https://learn.microsoft.com/en-us/graph/api/resources/printerdefaults?view=graph-rest-1.0) | The default print settings of the pull print printer. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| displayName | String | The name of the pull print printer. Set when you create the pull print printer; read-only after creation. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| id | String | The identifier of the pull print printer. Read-only. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| includeAllPrinters | Boolean | Indicates whether every printer in the tenant is automatically a member of this pull print printer. When `true`, the **printers** collection doesn't need to be managed explicitly. |
| isAcceptingJobs | Boolean | Specifies whether the pull print printer currently acceptes new print jobs. Read-only. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| location | [printerLocation](https://learn.microsoft.com/en-us/graph/api/resources/printerlocation?view=graph-rest-1.0) | The organizational location of the pull print printer. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| manufacturer | String | The manufacturer of the pull print printer. Read-only. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| model | String | The model name of the pull print printer. Read-only. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| registeredDateTime | DateTimeOffset | The date and time when the pull print printer was registered. Read-only. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2024, is `2024-01-01T00:00:00Z`. |
| status | [printerStatus](https://learn.microsoft.com/en-us/graph/api/resources/printerstatus?view=graph-rest-1.0) | The processing status of the pull print printer, including any errors. Read-only. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |

## Relationships

| Relationship | Type | Description |
| :--- | :--- | :--- |
| jobs | [printJob](https://learn.microsoft.com/en-us/graph/api/resources/printjob?view=graph-rest-1.0) collection | The list of jobs that are queued in the pull print printer. Inherited from [printerBase](https://learn.microsoft.com/en-us/graph/api/resources/printerbase?view=graph-rest-1.0). |
| printers | [printer](https://learn.microsoft.com/en-us/graph/api/resources/printer?view=graph-rest-1.0) collection | The member printers at which print jobs sent to this pull print printer can be released. Use [Add printer](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-post-printers?view=graph-rest-1.0) and [Remove printer](https://learn.microsoft.com/en-us/graph/api/pullprintprinter-delete-printers?view=graph-rest-1.0) to manage explicit membership. |
| shares | [printerShare](https://learn.microsoft.com/en-us/graph/api/resources/printershare?view=graph-rest-1.0) collection | The printer shares that are associated with this pull print printer. |

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.pullPrintPrinter",
  "id": "String (identifier)",
  "displayName": "String",
  "manufacturer": "String",
  "model": "String",
  "isAcceptingJobs": "Boolean",
  "defaults": {
    "@odata.type": "microsoft.graph.printerDefaults"
  },
  "location": {
    "@odata.type": "microsoft.graph.printerLocation"
  },
  "capabilities": {
    "@odata.type": "microsoft.graph.printerCapabilities"
  },
  "status": {
    "@odata.type": "microsoft.graph.printerStatus"
  },
  "registeredDateTime": "String (timestamp)",
  "includeAllPrinters": "Boolean"
}
```
