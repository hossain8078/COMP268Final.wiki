## What you need

- .NET 9 SDK
- Visual Studio 2022, 17.12 or later
- SQL Server with the Wide World Importers sample database

## Run it

1. Restore the `.bak` file from [Microsoft's sample releases](https://github.com/Microsoft/sql-server-samples/releases/tag/wide-world-importers-v1.0).
2. Check `WWIConString` in `appsettings.json`. Change the server name if you do not use `localhost`.
3. Open `WWI.WebAPI.sln` and run it, or use the command line:

```bash
dotnet run --launch-profile https
```

4. Open `https://localhost:7108/swagger`.
5. Try `/dbtest` first. It should say `Connected`.

## Test it

[`WWI.WebAPI.http`](https://github.com/hossain8078/COMP268Final/blob/main/WWI.WebAPI.http) has saved requests. In Visual Studio, click **Send request** above each one.

| Request | Expected |
| --- | --- |
| `/dbtest` | `Connected` |
| `/api/orders?customerId=832&page=1` | `200`, newest first |
| `/api/orders?customerId=832&search=1` | `200`, exact match only |
| `/api/orders?customerId=832&fromDate=2013-01-01&toDate=2013-12-31` | `200`, only 2013 |
| `/api/orders?customerId=832&fromDate=2016-01-01&toDate=2013-01-01` | `400` "Start date must be before end date" |
| `/api/orders/1?customerId=832` | `200` with the status and items |
| `/api/orders/1?customerId=1` | `404` "Order not found" |

If your data is different, change `customerId` and `orderId` at the top of the file.

## Problems

| Problem | Check |
| --- | --- |
| `/dbtest` shows an error | SQL Server is running and the server name in `WWIConString` is right |
| "Login failed" | The connection uses Windows sign-in (`Trusted_Connection`), so your Windows user needs access |
| The page does not open | Use the port shown in the console. The defaults are 7108 (https) and 5160 (http). |
