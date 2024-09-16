### Source Subqueries

A source subquery is a query that is used as a source of another query.

Example:
```java
select(
  // source subquery 1
  select(InventoryItem.class).yield().prop("price").as("cost").modelAsEntity(ReTransaction.class),
  // source subquery 2
  select(ReturnReceipt.class).yield().prop("refund").as("cost").modelAsEntity(ReTransaction.class)
)
.where().prop("cost").ge().val(100)
.modelAsEntity(ReTransaction.class)
```

If two or more source subqueries are used as a source, they form an implicit union.

A query that contains source subqueries is subject to the following constraints:
* If two or more source subqueries are used as a source, then they must have the same number of
  yields and use the same set of yield aliases.

  The following examples demonstrate invalid queries:

  1. Different numbers of yields.
     ```java
     select(
       // 2 yields
       select(InventoryItem.class)
         .yield().prop("price").as("cost")
         .yield().prop("id").as("id")
         .modelAsEntity(ReTransaction.class),
       // 1 yield
       select(ReturnReceipt.class)
         .yield().prop("refund").as("cost")
         .modelAsEntity(ReTransaction.class)
     )
     ```

  2. Different sets of yield aliases.
     ```java
     select(
       // { "cost", "id" }
       select(InventoryItem.class)
         .yield().prop("price").as("cost")
         .yield().prop("id").as("id")
         .modelAsEntity(ReTransaction.class),
       // { "expense", "id" }
       select(ReturnReceipt.class)
         .yield().prop("price").as("expense")
         .yield().prop("id").as("id")
         .modelAsEntity(ReTransaction.class)
     )
     ```
