The two endpoints of the portal. Both are `GET`, so this API only reads data. See [US1](https://github.com/hossain8078/COMP268Final/wiki/US1-Find-Orders) and [US2](https://github.com/hossain8078/COMP268Final/wiki/US2-Delivery-Status) for the requirements.

## Method index

- [`public OrdersController(IOrderService service, ILogger<OrdersController> logger)`](#1-orderscontroller)
- [`public async Task<ActionResult<PagedResultDTO<OrderSummaryDTO>>> GetOrders( [FromQuery] int customerId, [FromQuery] string? search, [FromQuery] DateOnly? fromDate, [FromQuery] DateOnly? toDate, [FromQuery] int page = 1)`](#2-getorders)
- [`public async Task<ActionResult<OrderDetailsDTO>> GetOrderDetails(int orderId, [FromQuery] int customerId)`](#3-getorderdetails)

## OrdersController

`class : ControllerBase` · [source](https://github.com/hossain8078/COMP268Final/blob/main/Controllers/OrdersController.cs)

**What it is:** Receives the HTTP requests for `/api/orders`.

**Its job:** Checks the input, calls the service and returns the right status code. It has no business rules and no database code.

**Who uses it:** Swagger, the `.http` file, or any client that calls the API.

| Field | Meaning |
| --- | --- |
| `_orderService` | The service, as the interface `IOrderService`. |
| `_logger` | Logger for this controller. |

`[Route("api/[controller]")]` takes the class name without "Controller", so the address is `/api/orders`. `[ApiController]` adds automatic checks, for example a `400` when a date is not a valid date.

### 1. OrdersController()

Constructor `public OrdersController(IOrderService service, ILogger<OrdersController> logger)`

**What it does:** Receives the service and the logger.

```csharp
public OrdersController(IOrderService service, ILogger<OrdersController> logger)
{
    _orderService = service;
    _logger = logger;
}
```

**How it works, step by step**

1. ASP.NET Core creates both and passes them in.
2. Save them in the private fields.

**Why it matters:** This is dependency injection. The setup is in [Program.cs](https://github.com/hossain8078/COMP268Final/wiki/Program-And-Startup).

### 2. GetOrders()

GET /api/orders `public async Task<ActionResult<PagedResultDTO<OrderSummaryDTO>>> GetOrders( [FromQuery] int customerId, [FromQuery] string? search, [FromQuery] DateOnly? fromDate, [FromQuery] DateOnly? toDate, [FromQuery] int page = 1)`

**What it does:** US1. Returns one page of a customer's orders.

```csharp
public async Task<ActionResult<PagedResultDTO<OrderSummaryDTO>>> GetOrders(
    [FromQuery] int customerId,
    [FromQuery] string? search,
    [FromQuery] DateOnly? fromDate,
    [FromQuery] DateOnly? toDate,
    [FromQuery] int page = 1)
{
    if (customerId <= 0)
    {
        return BadRequest("A valid customerId is required.");
    }

    // US1, AC4
    if (fromDate.HasValue && toDate.HasValue && fromDate.Value > toDate.Value)
    {
        return BadRequest("Start date must be before end date");
    }

    PagedResultDTO<OrderSummaryDTO> result =
        await _orderService.GetCustomerOrdersAsync(customerId, search, fromDate, toDate, page);
    return Ok(result);
}
```

**How it works, step by step**

1. `[FromQuery]` means the value comes from the address, after the `?`.
2. A `?` after the type, like `string?`, means the value is optional.
3. If `customerId` is missing it becomes 0, so return `400`.
4. If both dates are given and the start is after the end, return `400` (AC4).
5. Call the service and return `200` with the page.

### 3. GetOrderDetails()

GET /api/orders/{orderId} `public async Task<ActionResult<OrderDetailsDTO>> GetOrderDetails(int orderId, [FromQuery] int customerId)`

**What it does:** US2. Returns one order with its delivery status.

```csharp
public async Task<ActionResult<OrderDetailsDTO>> GetOrderDetails(int orderId, [FromQuery] int customerId)
{
    if (customerId <= 0)
    {
        return BadRequest("A valid customerId is required.");
    }

    OrderDetailsDTO? details = await _orderService.GetCustomerOrderDetailsAsync(orderId, customerId);
    if (details == null)
    {
        return NotFound("Order not found");
    }

    return Ok(details);
}
```

**How it works, step by step**

1. `{orderId:int}` in the route means only a number is accepted.
2. Check `customerId`.
3. Call the service.
4. If it returns `null`, answer `404`. If not, answer `200` with the details.

**Why it matters:** The 404 is the same for an order that does not exist and an order of another customer. This way nobody can find out which order numbers are real (AC8).

## The other controllers

`Customers`, `Inventory`, `Invoices`, `StockItems` and `Suppliers` came with the starter code. They have a constructor but no endpoints yet.
