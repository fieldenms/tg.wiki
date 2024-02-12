**EQL** - Entity Query Language.

Think of EQL as an internal DSL[1], i.e., a language inside another, *host* language. An internal
language is written using the constructs of its host language, rather than text. Consequently, the
act of writing "code" in an internal language is equivalent to building an AST for that code.
Therefore, there is no need for parsing, unlike in *standalone* languages which are written in text.

EQL is an expression-based language -- everything is an expression.

EQL's host language is Java. EQL expressions are written using a fluent interface defined in Java.

An EQL expression is represented by a *query model*, which is just a sequence of tokens that
correspond to method calls on a fluent interface. A query model is the equivalent of the output of a
*tokenizer* in a text-based language.

Transformation happens in stages where the input is a query model and the result is composed of: 
* an SQL expression corresponding to the input EQL expression;
* information required to transform the raw results of executing the SQL into meaningful results (entity instances).

---

[1] [Martin Fowler](https://martinfowler.com/dsl.html): "Internal DSLs are particular ways of using a host language to give the host language the feel of a particular language".

## Grammar

A variant of Backus-Naur Form is employed with the following extensions:
* `{ s1, ..., sn }` - grouping of symbols
* `{ ... }?` - optional (none or one)
* `{ ... }*` - repetition (none or more)
* `{ ... }+` - one or more
* `s(<Type1>, ..., <Typen>)` - parameterisation of a symbol; the corresponding Java method will declare `n` parameters with respective types
* `s(..., <Typen>*)` - parameterisation of a symbol with variable arity in the last parameter

```
Query                    = Select;
Select                   = select(<Class>) { Where }? Model;
Where                    = where Condition;
Condition                = begin Condition end | OrCondition;
OrCondition              = AndCondition { or AndCondition }*;
AndCondition             = Predicate { and AndCondition }*;
Predicate                = Operand PredicateTail;
PredicateTail            = UnaryComparisonOperator | BinaryComparisonOperator Operand;
UnaryComparisonOperator  = isNull | isNotNull;
BinaryComparisonOperator = eq | gt | lt | ge | le | like | iLike | notLike | notILike;
Operand                  = SingleOperandOrExpr | MultiOperand;
SingleOperandOrExpr      = SingleOperand | beginExpr ExprBody endExpr;
ExprBody                 = SingleOperandOrExpr { ArithmeticalOperator SingleOperandOrExpr }*;
ArithmeticalOperator     = add | sub | div | mult | mod;
SingleOperand            = AnyProp | Val | Param | now | expr(<ExpressionModel>);
AnyProp                  = Prop | ExtProp;
Prop                     = prop(<String>) | prop(<IConvertableToPath>) | prop(<Enum>);
ExtProp                  = extProp(<String>) | extProp(<IConvertableToPath>) | extProp(<Enum>);
Val                      = val(<Object>) | iVal(<Object>);
Param                    = param(<String>) | param(<Enum>) | iParam(<String>) | iParam(<Enum>);
MultiOperand             = anyOfProps(<String>*) | anyOfProps(<IConvertableToPath>*) 
                           | allOfProps(<String>*) | allOfProps(<IConvertableToPath>*)                            
                           | anyOfValues(<Object>*) | allOfValues(<Object>*)                                      
                           | anyOfParams(<String>*) | anyOfIParams(<String>*)                                     
                           | allOfParams(<String>*) | allOfIParams(<String>*)                                     
                           | anyOfModels(<PrimitiveResultQueryModel>*) | allOfModels(<PrimitiveResultQueryModel>*)
                           | anyOfExpressions(<ExpressionModel>*) | allOfExpressions(<ExpressionModel>*);         
Model                    = model(<Class>);
```

## Glossary of terms

* _Subchaining_ -- a style of fluent API design that passes a chain to a method call in another chain as its argument. E.g., `select(X).where(prop("x").gt(5))`
* _Non-subchaining_ -- style of fluent API design that is the opposite _subchaining_ -- all methods must be called sequentially. E.g., `select(X).where().prop("x").gt(5)`
