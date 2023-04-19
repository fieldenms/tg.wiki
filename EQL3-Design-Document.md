## Abstract
The purpose of this document is to outline the main objectives of EQL3. This should cover both the improvements to existing EQL2 features and completely new capabilities that are not currently available.

One of the internal core changes for the EQL3 engine is the development of an algebrizer, which would in turn enable fancy optimisation of the resultant queries.

## AST

http://astexplorer.net/

## Semantic differences between `EQL3` and `EQL2`
* different `joins` approach -- `EQL3` utilises `bushy join trees` to better reflect property requiredness within `entity` tree
* `NULL` literal instead of passing `null` values as `JDBC` parameters (caused `CASTING` errors in `EQL2`)
* literals for `boolean` (`Y`/`N`) and `Integer` values to reduce number of `JDBC` parameters (`Long` values are parameterised to gain performance with `PreparedStatement` in case of `findById(..)` method.)
* auto-yield in `EQL2` always yielded all calculated properties (regardless of the actual need); auto-yield in `EQL3` doesn't yield calculated properties, but maintains their expressions as part of query source metadata
* auto-yield in `EQL2` yielded all properties of all implicitly joined tables (as part of `where` properties resolution) and adjusted `group by` statement if present; auto-yield in `EQL3` no longer does this
* auto-yield in `EQL3` implements fetch queries request minimisation by yielding 2-level sub-props together with 1-level props (present in fetch model)