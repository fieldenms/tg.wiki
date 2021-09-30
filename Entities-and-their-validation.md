# Entity and their validation

In TG, the concept of "entity" represents a pair of types – "entity type" and "entity companion type" – where "entity type" defines the structure and the validation rules of an entity, and "entity companion type" defines the CRUD operations for an entity. In day-to-day conversations we use the word "entity" to refer to a specific "entity type" and use the word "companion" to refer to a specific "entity companion type". For example, we may say "entity Person" to refer to type `Person` (a Java class extending `AbstractEntity`) and say "Person companion" to refer to type `PersonCo` (a Java interface extending `IEntityDao`) or its implementation `PersonDao`.

The main subject of this article is the validation of entities. How validators are defined, their order of execution, etc.

## Properties and validation

Entity structure is defined by entity properties (class fields, defined in a special way). Entity instances can be mutated by changing the values for their properties. For example, entity `Person` may have property `name: String` and a specific instance of this entity could have that property changed by calling a corresponding setter -- `person.setName("John Doe")`.

The central responsibility for each entity is not to permit its mutation that could lead to an invalid state. This is achieved by defining "before change event handlers" for properties, which are also known as "property validators".