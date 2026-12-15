[`Program.cs`](https://github.com/hossain8078/COMP268Final/blob/main/Program.cs) runs when the API starts. It registers the classes, sets up Swagger and opens the endpoints.

## What happens at startup

1. Register Swagger, which makes the test page.
2. Register `WideWorldContext` with the `WWIConString` connection string from `appsettings.json`.
3. Register every repository and service with `AddScoped`.
4. Build the app, then turn on Swagger, HTTPS redirect and the controllers.
5. Add the `/dbtest` endpoint.

## Dependency injection

```csharp
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IOrderService, OrderService>();
```

This means: when a class asks for `IOrderService`, give it an `OrderService`. **Scoped** means one new object for each HTTP request.

```mermaid
flowchart LR
    R["HTTP request"] --> C["OrdersController"]
    C -->|"asks for IOrderService"| S["OrderService"]
    S -->|"asks for IOrderRepository"| O["OrderRepository"]
    O -->|"asks for"| D["WideWorldContext"]
```

Each class depends on an interface and not on the real class, so one can be replaced without changing the others, for example with a fake one for testing.

## /dbtest

A small check that runs `SELECT 1;` on the database. It returns `Connected`, or the error message if the connection fails. Run this first when something does not work.

## What we fixed in the starter code

| Problem | Fix |
| --- | --- |
| The text `"WWIConString"` was passed as the connection string itself | Read the real value with `GetConnectionString("WWIConString")` |
| The invoice repository and service were not registered | Added both |
| `SuppliersController` and `StockItemService` had the wrong logger type | Changed it to match the class |
| `_stockItemRepo` in `OrderService` was never set | Injected it through the constructor |
| `DeliveryService` was not used anywhere | Removed it with its interface |
