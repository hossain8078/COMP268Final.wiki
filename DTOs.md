DTO means Data Transfer Object. It is the shape of the data the API sends out. We do not return the database entities directly, because they have many columns the customer does not need.

## PagedResultDTO&lt;T&gt;

[source](https://github.com/hossain8078/COMP268Final/blob/main/Data/DTOs/PagedResultDTO.cs) · used by [US1](https://github.com/hossain8078/COMP268Final/wiki/US1-Find-Orders)

One page of any kind of result. `T` is the type of the items, here `OrderSummaryDTO`.

| Property | Meaning |
| --- | --- |
| `Items` | The orders on this page |
| `Page`, `PageSize` | Which page, and how many for each page (20) |
| `TotalCount` | All matches, not only this page |
| `TotalPages` | Calculated: total count ÷ page size, rounded up |
| `HasPrevious`, `HasNext` | Calculated, for the Previous and Next buttons |
| `Message` | Text for an empty result, `null` when there are results |

## OrderSummaryDTO

[source](https://github.com/hossain8078/COMP268Final/blob/main/Data/DTOs/OrderSummaryDTO.cs) · one row in the order list

| Property | From |
| --- | --- |
| `OrderId` | `Sales.Orders` |
| `OrderDate` | `Sales.Orders` |
| `CustomerPurchaseOrderNumber` | `Sales.Orders` |
| `ExpectedDeliveryDate` | `Sales.Orders` |

## OrderDetailsDTO

[source](https://github.com/hossain8078/COMP268Final/blob/main/Data/DTOs/OrderDetailsDTO.cs) · the full answer for [US2](https://github.com/hossain8078/COMP268Final/wiki/US2-Delivery-Status)

| Property | Meaning |
| --- | --- |
| `OrderId`, `OrderDate`, `ExpectedDeliveryDate`, `CustomerPurchaseOrderNumber` | Same as the summary |
| `Status` | `Received`, `Packed`, `Invoiced` or `Delivered` |
| `StatusMessage` | The text for the customer |
| `Steps` | The four tracker steps |
| `IsDelayed` | Not delivered and the expected date has passed |
| `PickingCompletedWhen` | When it was packed |
| `InvoiceDate` | Date of the invoice |
| `ConfirmedDeliveryTime`, `ConfirmedReceivedBy` | When it was delivered and who received it |
| `Lines` | The items |
| `OrderTotal` | Sum of the line totals, before tax |

## OrderStatusStepDTO

One tracker step: `Name` and `IsComplete`. It is in the same file as `OrderDetailsDTO`.

## OrderLineDTO

[source](https://github.com/hossain8078/COMP268Final/blob/main/Data/DTOs/OrderLineDTO.cs) · one item on the order

| Property | Meaning |
| --- | --- |
| `StockItemId`, `Description` | The item |
| `Quantity`, `UnitPrice` | From `Sales.OrderLines`. A missing price is shown as 0. |
| `LineTotal` | Calculated: quantity × unit price |

`CustomerDTO` is from the starter code and is empty.
