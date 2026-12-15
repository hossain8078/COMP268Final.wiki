The business rules for both user stories: page size, messages, delivery status and totals.

## Method index

- [`public async Task<PagedResultDTO<OrderSummaryDTO>> GetCustomerOrdersAsync( int customerId, string? search, DateOnly? fromDate, DateOnly? toDate, int page)`](#1-getcustomerordersasync)
- [`public async Task<OrderDetailsDTO?> GetCustomerOrderDetailsAsync(int orderId, int customerId)`](#2-getcustomerorderdetailsasync)
- [`private static OrderSummaryDTO MapToSummary(Order order)`](#3-maptosummary)
- [`private static OrderDetailsDTO MapToDetails(Order order, DateOnly today)`](#4-maptodetails)

## OrderService

`class : IOrderService` · [source](https://github.com/hossain8078/COMP268Final/blob/main/Services/OrderService.cs)

**What it is:** The layer between the controller and the repository.

**Its job:** Turns database entities into DTOs and works out everything that is not stored in the database.

**Who uses it:** `OrdersController`, through `IOrderService`.

| Field | Meaning |
| --- | --- |
| `PageSize` | 20 orders per page (US1, AC6). |
| `_orderRepo` | Gets the orders. |
| `_stockItemRepo` | Injected from the starter code. The two stories do not need it. |
| `_logger` | Writes a warning when an order is not found. |

### 1. GetCustomerOrdersAsync()

Public `public async Task<PagedResultDTO<OrderSummaryDTO>> GetCustomerOrdersAsync( int customerId, string? search, DateOnly? fromDate, DateOnly? toDate, int page)`

**What it does:** Returns one page of orders with the paging information.

```csharp
public async Task<PagedResultDTO<OrderSummaryDTO>> GetCustomerOrdersAsync(
    int customerId, string? search, DateOnly? fromDate, DateOnly? toDate, int page)
{
    if (page < 1)
    {
        page = 1;
    }

    var (orders, totalCount) = await _orderRepo.SearchCustomerOrdersAsync(
        customerId, search, fromDate, toDate, page, PageSize);

    var result = new PagedResultDTO<OrderSummaryDTO>
    {
        Items = orders.Select(MapToSummary).ToList(),
        Page = page,
        PageSize = PageSize,
        TotalCount = totalCount
    };

    if (totalCount == 0)
    {
        // AC7 when the customer has never ordered, otherwise AC5
        bool hasOrders = await _orderRepo.CustomerHasOrdersAsync(customerId);
        result.Message = hasOrders ? "No matching orders found" : "You have no orders yet";
    }

    return result;
}
```

**How it works, step by step**

1. If the page is less than 1, use 1.
2. The repository returns two values together, the orders and the total count. This is a tuple.
3. Map each `Order` to an `OrderSummaryDTO`.
4. If there are no results, ask if the customer has any orders at all.
5. Choose the message: "No matching orders found" (AC5) or "You have no orders yet" (AC7).

**Why it matters:** The second query runs only when the result is empty, so a normal search does not pay for it.

### 2. GetCustomerOrderDetailsAsync()

Public `public async Task<OrderDetailsDTO?> GetCustomerOrderDetailsAsync(int orderId, int customerId)`

**What it does:** Returns the details of one order, or `null`.

```csharp
public async Task<OrderDetailsDTO?> GetCustomerOrderDetailsAsync(int orderId, int customerId)
{
    Order? order = await _orderRepo.GetCustomerOrderWithDetailsAsync(orderId, customerId);
    if (order == null)
    {
        _logger.LogWarning("Order {OrderId} not found for customer {CustomerId}", orderId, customerId);
        return null;
    }

    return MapToDetails(order, DateOnly.FromDateTime(DateTime.Today));
}
```

**How it works, step by step**

1. Ask the repository for the order of this customer.
2. If nothing comes back, log a warning and return `null`.
3. Map the order, and pass in today's date.

### 3. MapToSummary()

Private static `private static OrderSummaryDTO MapToSummary(Order order)`

**What it does:** Copies the four list values (AC2).

```csharp
private static OrderSummaryDTO MapToSummary(Order order)
{
    return new OrderSummaryDTO
    {
        OrderId = order.OrderId,
        OrderDate = order.OrderDate,
        CustomerPurchaseOrderNumber = order.CustomerPurchaseOrderNumber,
        ExpectedDeliveryDate = order.ExpectedDeliveryDate
    };
}
```

**How it works, step by step**

1. Create the DTO and copy the order number, order date, PO number and expected delivery date.

### 4. MapToDetails()

Private static `private static OrderDetailsDTO MapToDetails(Order order, DateOnly today)`

**What it does:** Works out the delivery status and builds the full answer.

```csharp
private static OrderDetailsDTO MapToDetails(Order order, DateOnly today)
{
    // Credit notes reverse an invoice, so only a real invoice counts as dispatch
    Invoice? invoice = order.Invoices
        .Where(i => !i.IsCreditNote)
        .OrderBy(i => i.InvoiceDate)
        .FirstOrDefault();

    bool isPacked = order.PickingCompletedWhen.HasValue;
    bool isInvoiced = invoice != null;
    bool isDelivered = invoice?.ConfirmedDeliveryTime != null;

    string status;
    string statusMessage;
    if (isDelivered)
    {
        status = "Delivered";
        statusMessage = "Delivered";
    }
    else if (isInvoiced)
    {
        status = "Invoiced";
        statusMessage = "Invoiced, awaiting delivery confirmation";
    }
    else if (isPacked)
    {
        status = "Packed";
        statusMessage = "Packed and ready for dispatch";
    }
    else
    {
        status = "Received";
        statusMessage = "Order received";
    }

    List<OrderLineDTO> lines = order.OrderLines
        .OrderBy(l => l.OrderLineId)
        .Select(l => new OrderLineDTO
        {
            StockItemId = l.StockItemId,
            Description = l.Description,
            Quantity = l.Quantity,
            UnitPrice = l.UnitPrice ?? 0m,
            LineTotal = l.Quantity * (l.UnitPrice ?? 0m)
        })
        .ToList();

    return new OrderDetailsDTO
    {
        OrderId = order.OrderId,
        OrderDate = order.OrderDate,
        ExpectedDeliveryDate = order.ExpectedDeliveryDate,
        CustomerPurchaseOrderNumber = order.CustomerPurchaseOrderNumber,
        Status = status,
        StatusMessage = statusMessage,
        Steps = new List<OrderStatusStepDTO>
        {
            new OrderStatusStepDTO { Name = "Received", IsComplete = true },
            new OrderStatusStepDTO { Name = "Packed", IsComplete = isPacked || isInvoiced },
            new OrderStatusStepDTO { Name = "Invoiced", IsComplete = isInvoiced },
            new OrderStatusStepDTO { Name = "Delivered", IsComplete = isDelivered }
        },
        IsDelayed = !isDelivered && order.ExpectedDeliveryDate < today, // AC7
        PickingCompletedWhen = order.PickingCompletedWhen,
        InvoiceDate = invoice?.InvoiceDate,
        ConfirmedDeliveryTime = invoice?.ConfirmedDeliveryTime,
        ConfirmedReceivedBy = invoice?.ConfirmedReceivedBy,
        Lines = lines,
        OrderTotal = lines.Sum(l => l.LineTotal)
    };
}
```

**How it works, step by step**

1. Find the first real invoice. Credit notes are ignored, because they reverse an invoice.
2. Set three true/false values: packed, invoiced and delivered.
3. Check them from the last step to the first. The first one that is true decides the status.
4. Map each order line. The line total is quantity × unit price.
5. Build the four tracker steps. If there is an invoice, "Packed" is also complete.
6. `IsDelayed` is true when the order is not delivered and the expected date has passed.
7. Add the line totals for the order total.

**Why it matters:** The database has no status column. The status always comes from the recorded dates, so it can not be out of date.

## The other services

`CustomerService`, `InventoryService`, `InvoiceService`, `StockItemService` and `SupplierService` are from the starter code. They are registered and can be injected, but have no methods yet.
