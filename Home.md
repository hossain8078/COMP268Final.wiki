# WWI-API: Customer Order Portal

WWI-API is an ASP.NET Core Web API (.NET 9) for Wide World Importers. Customers can find their orders and check the delivery status without phoning or emailing the company. This wiki explains how each part works.

## How a request moves

```mermaid
flowchart LR
    U["Swagger or<br/>.http file"] --> C["OrdersController<br/>checks the input"]
    C --> S["OrderService<br/>business rules"]
    S --> R["OrderRepository<br/>LINQ queries"]
    R --> D[("SQL Server<br/>WideWorldImporters")]
```

## User stories

| Page | Endpoint |
| --- | --- |
| [US1: Find and search for my orders](https://github.com/hossain8078/COMP268Final/wiki/US1-Find-Orders) | `GET /api/orders` |
| [US2: See the delivery status of an order](https://github.com/hossain8078/COMP268Final/wiki/US2-Delivery-Status) | `GET /api/orders/{orderId}` |

## Code

| Page | Responsibility |
| --- | --- |
| [OrdersController](https://github.com/hossain8078/COMP268Final/wiki/OrdersController) | Receives requests and returns status codes |
| [OrderService](https://github.com/hossain8078/COMP268Final/wiki/OrderService) | Paging, messages, delivery status and totals |
| [OrderRepository](https://github.com/hossain8078/COMP268Final/wiki/OrderRepository) | Reads orders with EF Core |
| [DTOs](https://github.com/hossain8078/COMP268Final/wiki/DTOs) | The shape of the data we return |
| [Program and startup](https://github.com/hossain8078/COMP268Final/wiki/Program-And-Startup) | Dependency injection, Swagger and `/dbtest` |

## Project

- [How to run and test](https://github.com/hossain8078/COMP268Final/wiki/How-To-Run-And-Test)
- [CI pipeline](https://github.com/hossain8078/COMP268Final/wiki/CI-Pipeline)
- [Team and branching](https://github.com/hossain8078/COMP268Final/wiki/Team-And-Branching)
- [Known limits](https://github.com/hossain8078/COMP268Final/wiki/Known-Limits)
