All the database queries for orders. They are written in LINQ, and EF Core turns them into SQL.

## Method index

- [`public async Task<(List<Order> Orders, int TotalCount)> SearchCustomerOrdersAsync( int customerId, string? search, DateOnly? fromDate, DateOnly? toDate, int page, int pageSize)`](#1-searchcustomerordersasync)
- [`public async Task<bool> CustomerHasOrdersAsync(int customerId)`](#2-customerhasordersasync)
- [`public async Task<Order?> GetCustomerOrderWithDetailsAsync(int orderId, int customerId)`](#3-getcustomerorderwithdetailsasync)

## OrderRepository

`class : IOrderRepository` · [source](https://github.com/hossain8078/COMP268Final/blob/main/Repositories/OrderRepository.cs)

**What it is:** The only class that reads orders from the database.

**Its job:** Returns entities. It does not know about DTOs, messages or HTTP.

**Who uses it:** `OrderService`, through `IOrderRepository`.

| Field | Meaning |
| --- | --- |
| `_context` | The EF Core `WideWorldContext`, the connection to the WWI database. |
| `_logger` | Logs how many orders were returned. |

### 1. SearchCustomerOrdersAsync()

Public `public async Task<(List<Order> Orders, int TotalCount)> SearchCustomerOrdersAsync( int customerId, string? search, DateOnly? fromDate, DateOnly? toDate, int page, int pageSize)`

**What it does:** Returns one page of orders and the total number of matches.

```csharp
public async Task<(List<Order> Orders, int TotalCount)> SearchCustomerOrdersAsync(
    int customerId, string? search, DateOnly? fromDate, DateOnly? toDate, int page, int pageSize)
{
    // AC1: only this customer's orders
    IQueryable<Order> query = _context.Orders
        .AsNoTracking()
        .Where(o => o.CustomerId == customerId);

    if (!string.IsNullOrWhiteSpace(search))
    {
        string term = search.Trim();
        if (int.TryParse(term, out int orderNumber))
        {
            query = query.Where(o => o.OrderId == orderNumber || o.CustomerPurchaseOrderNumber == term);
        }
        else
        {
            query = query.Where(o => o.CustomerPurchaseOrderNumber == term);
        }
    }

    if (fromDate.HasValue)
    {
        query = query.Where(o => o.OrderDate >= fromDate.Value);
    }

    if (toDate.HasValue)
    {
        query = query.Where(o => o.OrderDate <= toDate.Value);
    }

    int totalCount = await query.CountAsync();

    // AC2: newest first; OrderId breaks ties so paging is stable
    List<Order> orders = await query
        .OrderByDescending(o => o.OrderDate)
        .ThenByDescending(o => o.OrderId)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();

    _logger.LogInformation("Customer {CustomerId}: {Count} of {Total} orders returned for page {Page}",
        customerId, orders.Count, totalCount, page);

    return (orders, totalCount);
}
```

**How it works, step by step**

1. Start with only this customer's orders (AC1).
2. If there is a search text, remove the spaces. If it is a number, match the order number or the PO number. If not, match the PO number only (AC3).
3. Add the date filters that were given. Both ends are included (AC4).
4. `CountAsync` counts all matches before paging.
5. Sort newest first, skip the earlier pages and take one page.
6. `ToListAsync` runs the query.

**Why it matters:** `IQueryable` only builds the query. Nothing goes to the database until `CountAsync` or `ToListAsync`, so SQL Server does the filtering and only 20 rows come back.

### 2. CustomerHasOrdersAsync()

Public `public async Task<bool> CustomerHasOrdersAsync(int customerId)`

**What it does:** Returns true if the customer has at least one order.

```csharp
public async Task<bool> CustomerHasOrdersAsync(int customerId)
{
    return await _context.Orders.AnyAsync(o => o.CustomerId == customerId);
}
```

**How it works, step by step**

1. `AnyAsync` stops at the first match, so it is faster than counting.

### 3. GetCustomerOrderWithDetailsAsync()

Public `public async Task<Order?> GetCustomerOrderWithDetailsAsync(int orderId, int customerId)`

**What it does:** Returns one order with its lines and invoices.

```csharp
public async Task<Order?> GetCustomerOrderWithDetailsAsync(int orderId, int customerId)
{
    return await _context.Orders
        .AsNoTracking()
        .Include(o => o.OrderLines)
        .Include(o => o.Invoices)
        .FirstOrDefaultAsync(o => o.OrderId == orderId && o.CustomerId == customerId);
}
```

**How it works, step by step**

1. `Include` loads the related rows together with the order.
2. The condition checks the order number **and** the customer.
3. Return the order, or `null` if there is no match.

**Why it matters:** The customer check is inside the query, so the data of another customer never leaves the database (AC8).

`AsNoTracking()` tells EF Core not to watch the objects for changes. We only read, so it saves memory and time.
