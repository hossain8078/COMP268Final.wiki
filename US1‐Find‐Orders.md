> As a customer, I want to view and search for my orders, so I can quickly find the order I need to check.

**Developer:** Arijit Chakma · **Endpoint:** `GET /api/orders`

## Parameters

| Name | Needed? | Meaning |
| --- | --- | --- |
| `customerId` | Yes | The customer. It stands in for sign-in. |
| `search` | No | Exact order number or PO number |
| `fromDate`, `toDate` | No | Order date range, `yyyy-MM-dd`, both days included |
| `page` | No | Page number, 1 if it is not given |

## How a request moves through the code

```mermaid
sequenceDiagram
    participant U as Client
    participant C as OrdersController
    participant S as OrderService
    participant R as OrderRepository
    participant D as SQL Server
    U->>C: GET /api/orders?customerId=832
    C->>C: check customerId and dates
    C->>S: GetCustomerOrdersAsync
    S->>R: SearchCustomerOrdersAsync
    R->>D: count, then one page of 20
    D-->>R: rows
    R-->>S: orders and total count
    S-->>C: PagedResultDTO
    C-->>U: 200 OK with JSON
```

## Acceptance criteria and where they are in the code

| AC | Rule | Where |
| --- | --- | --- |
| AC1 | Only the customer's own orders | `Where(o => o.CustomerId == customerId)` in [OrderRepository](https://github.com/hossain8078/COMP268Final/wiki/OrderRepository) |
| AC2 | Order number, date, PO number, expected delivery, newest first | `MapToSummary` in [OrderService](https://github.com/hossain8078/COMP268Final/wiki/OrderService), `OrderByDescending` in the repository |
| AC3 | Search by exact order number or PO number | `SearchCustomerOrdersAsync` |
| AC4 | Filter by date, and `400` for a reversed range | [OrdersController](https://github.com/hossain8078/COMP268Final/wiki/OrdersController) checks it, the repository filters |
| AC5 | "No matching orders found" | `GetCustomerOrdersAsync` in the service |
| AC6 | 20 for each page with the total count | `PageSize` in the service, `Skip` and `Take` in the repository |
| AC7 | "You have no orders yet" | `CustomerHasOrdersAsync` |

## Shape of the answer

```json
{
  "items": [
    {
      "orderId": 0,
      "orderDate": "yyyy-MM-dd",
      "customerPurchaseOrderNumber": "text",
      "expectedDeliveryDate": "yyyy-MM-dd"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 0,
  "totalPages": 0,
  "hasPrevious": false,
  "hasNext": false,
  "message": null
}
```

## Answers

| Code | When |
| --- | --- |
| `200` | The search worked, even with no results |
| `400` | `customerId` is missing or not positive, or the dates are reversed or not valid |
