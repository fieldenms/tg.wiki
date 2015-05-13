**Q:** How to translate into EQL the following SQL:

 `SELECT * FROM ROTMAST WHERE ROTABLE_NO IN (SELECT ROTABLE_NO FROM STI_ROTABLE_STAT)`?

**A1:** First convert the SQL to use the EXISTS clause:

`SELECT * FROM ROTMAST R WHERE EXISTS (SELECT * FROM STI_ROTABLE_STAT S WHERE S.ROTABLE_NO = R.ROTABLE_NO)`

Then create EQL sub-query: 

`final EntityResultQueryModel<RotableEo> subQuery = select(RotableEo.class).where().prop("rotable").eq().extProp("id").model();`

Then create main query: 

`final EntityResultQueryModel<Rotable> rotableQuery = select(Rotable.class).where().exists(subQuery).model();`

**A2:** 

`final EntityResultQueryModel<Rotable> subQuery = select(RotableEo.class).yield().prop("rotable").modelAsEntity(Rotable.class);`

`final EntityResultQueryModel<Rotable> mainQuery = select(Rotable.class).where().prop("id").in(subQuery);`

But of course rewritten sql in **A1** should be more performant!


***
***

**Q:**

**A:**
