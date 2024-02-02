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