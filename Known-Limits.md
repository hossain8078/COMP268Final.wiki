What this sprint does not do yet, and what we would do next.

| Limit | Why | Next step |
| --- | --- | --- |
| No sign-in | It was out of scope. `customerId` in the address stands in for the customer, so anyone could type another ID. | Add authentication and take the customer from the token |
| Search is exact match | That is what AC3 asks for | Add partial search |
| Almost every order that is not delivered shows as delayed | The sample data ends in 2016 and `IsDelayed` compares with today's date | Nothing to fix for real data |
| A page number that is too high gives an empty list with no message | The messages are only for zero matches | Return a message or the last page |
| The order total has no tax | It is quantity × unit price | Add the tax rate from the order lines |
| No automatic tests for the endpoints | The pipeline has no database | Add unit tests for the status rules with a fake repository |
| The API is not deployed | The pipeline stops at the published artifact | Add a deploy step |

**Backlog:** US3, reorder items from a previous order.
