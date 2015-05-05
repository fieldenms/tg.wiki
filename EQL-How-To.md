Q1. How to translate SQL like this 

SELECT * FROM ROTMAST
WHERE ROTABLE_NO IN (SELECT ROTABLE_NO FROM STI_ROTABLE_STAT)

into EQL?

A1: First convert the SQL to use the EXISTS clause:

SELECT * FROM ROTMAST R
WHERE EXISTS (SELECT * FROM STI_ROTABLE_STAT S WHERE S.ROTABLE_NO = R.ROTABLE_NO)

Then create EQL sub-query

final EntityResultQueryModel<RotableEo> subQuery = select(RotableEo.class).where().prop("rotable").eq().extProp("id").model();

Then create main query

final EntityResultQueryModel<Rotable> rotableQuery = select(Rotable.class).where().exists(subQuery).model();