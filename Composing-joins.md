The DSL allows for automatic "merging" of complex joins, doing all the hard work of passing on the columns for you.
This is especially useful, because Clickhouse does not pass on the columns of the right hand table in a join trough the `*` or `all()` operator, and therefore they have to be explicitly added to the wrapping SELECT statement.

While Clickhouse has no issues handling multiple joins (we use up to 5 joins in production on HUGE tables) those queries can become quite huge.

The merge operator expects that you provide a `on` operator following it up, for wich you provide a column wich is present in both queries (same name and type) that the results should be joined with.

## Example 

```scala
val today = new DateTime()
val qry1 = select(order_id,order_customer_id as "customer_id",date).from(ordersTable).where(date => today)
val qry2 = select(customer_id,customer_name,date).from(customer).where(date => today)

val merge = qry1 merge qry2 on(cust_id, date)
```
Result would be something like:
```sql
SELECT *, customer_name FROM (
  SELECT order_id, order_customer_id as customer_id, date FROM orders WHERE date >= 154984763000;
) ALL LEFT JOIN (
  SELECT customer_id, customer_name, date FROM customers WHERE date >= 154984763000;
) 
USING (customer_id, date)
```
