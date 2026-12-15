> As a customer, I want to see the delivery status of my order, so that I can plan for its arrival and know when it has been delivered.

**Developer:** Md Moksudul Haque · **Endpoint:** `GET /api/orders/{orderId}?customerId={id}`

## How the status is decided

The database has no status column, so `MapToDetails` in [OrderService](https://github.com/hossain8078/COMP268Final/wiki/OrderService) checks the recorded dates. It starts from the last step.

```mermaid
flowchart TD
    A["Order found for this customer"] --> B{"Invoice has a<br/>ConfirmedDeliveryTime?"}
    B -->|yes| D["Delivered"]
    B -->|no| C{"Is there an invoice?<br/>credit notes ignored"}
    C -->|yes| E["Invoiced, awaiting<br/>delivery confirmation"]
    C -->|no| F{"PickingCompletedWhen<br/>is set?"}
    F -->|yes| G["Packed and ready<br/>for dispatch"]
    F -->|no| H["Order received"]
```

## The tracker

| Status | Received | Packed | Invoiced | Delivered |
| --- | :-: | :-: | :-: | :-: |
| Received | ✔ | | | |
| Packed | ✔ | ✔ | | |
| Invoiced | ✔ | ✔ | ✔ | |
| Delivered | ✔ | ✔ | ✔ | ✔ |

## Acceptance criteria and where they are in the code

| AC | Rule | Where |
| --- | --- | --- |
| AC1 | Items with quantity, price, line total and order total | `Lines` and `OrderTotal` in `MapToDetails` |
| AC2 to AC5 | The four statuses | The `if / else if` in `MapToDetails` |
| AC6 | Four-step tracker | `Steps` |
| AC7 | Delayed when not delivered and the expected date has passed | `IsDelayed` |
| AC8 | `404` for an order of another customer | The query in [OrderRepository](https://github.com/hossain8078/COMP268Final/wiki/OrderRepository) and the `null` check in [OrdersController](https://github.com/hossain8078/COMP268Final/wiki/OrdersController) |

## Answers

| Code | When |
| --- | --- |
| `200` | The order belongs to the customer |
| `400` | `customerId` is missing or not positive |
| `404` | The order does not exist, or it belongs to another customer |

All the returned values are listed on the [DTOs](https://github.com/hossain8078/COMP268Final/wiki/DTOs) page.
