# Entities and integrity constraints

In TG, the concept of "entity" represents a pair of types – "entity type" and "entity companion type" – where "entity type" defines the structure and the validation rules of an entity, and "entity companion type" defines the CRUD operations for an entity. In day-to-day conversations we use the word "entity" to refer to a specific "entity type" and use the word "companion" to refer to a specific "entity companion type". For example, we may say "entity Person" to refer to type `Person` (a Java class extending `AbstractEntity`) and say "Person companion" to refer to type `PersonCo` (a Java interface extending `IEntityDao`) or its implementation `PersonDao`.

The main subject of this article is the "integrity constraints" for entities, which are achieved by employing the mechanism of entity validation. If you're coming from the database background, the notion of "integrity constraints" would be familiar to you (e.g. you may think of foreign key constraints). In the conceptual modelling of information systems, which underpin the modelling approach in TG, integrity constraints refer to any rules that define an entity instance as a "valid state" of an information system. Hence, the terms "validation" and "checking integrity constraints", and terms "validator" and "integrity constraints" are synonymous.

## Properties and validation

Entity structure is defined by entity properties (class fields, defined in a special way). Entity instances can be mutated by changing the values for their properties. For example, entity `Person` may have property `name: String` and a specific instance of this entity could have that property changed by calling a corresponding setter – `person.setName("John Doe")`.

The central responsibility for each entity is not to permit its mutation that could lead to an invalid state (i.e. violation of its integrity constraints). This is achieved by defining "before change event handlers" (BCE handlers) for properties, which are also known as "property validators". There are 2 kinds of property validators – implicit (cannot be determined by inspecting an entity definition) and explicit (can be determined by inspecting an entity definition). Property validators follow a specific rule to determine the order of their execution. If some validator fails, no other validators with lower priority get executed.

### Implicit validation
 At the time of writing, there are only 2 implicit integrity constraints – property requiredness, which ensures that a property must have a value (i.e. it cannot be null for an entity to be valid), and value existence. Property requiredness constraint can be applied dynamically during the program execution (i.e. implicitly) or it can be defined explicitly as part of a property definition (more on that further). The requiredness constraint has the highest precedence - if it fails, no other integrity constraint is checked.

**A remark.** _The intuition for precedence of integrity constraints is that more basic, usually simpler, constraints should have higher precedence. Following this intuition, it should be easy to see why requiredness has the highest precedence – it is the most basic, no other constraint makes sense if requiredness is not satisfied. The same intuition should be followed when identifying domain specific constraints for your entities._

Any value that is not of some entity type is considered to "exist" (e.g. values of types `String`, `Integer`, `Date`, `Money`). An entity-typed value "exists" only if it represent a persisted and unchanged entity instance. This integrity constraint is represented by validator `EntityExistsValidator`. This validator is associated with every property that is of an entity type implicitly. For example, entity `Person` may have property `station: Station` defined as:

```Java
    @IsProperty
    @Title(value = "Station", desc = "A station where the person works.")
    @MapTo
    private Station station;
```
Property type `Station` is an entity in its own right. In order to assign values to this property, which are instances of type `Station`, those values must be persisted and unchanged (i.e. not to have any non-persisted changes). Any attempt to set a non-persisted or mutated/changed instance of `Station` to property `Person.station` would not pass the implicit integrity constraint, implemented by `EntityExistsValidator`.

The "not passing" means that the attempted value will not be assigned to a property and the property's current value would remain unchanged. This notion is relevant for all validators – implicit and explicit. Property validators are the chief mechanism for defining integrity constraints for entities and for ensuring those integrity constraints are upheld.

The implicit `EntityExistValidator` can be controlled and even completely switched off by means of annotation `@SkipEntityExistsValidation`. There are valid and powerful uses for this, which would need to be addressed separately.

For entity-typed properties, `EntityExistValidator` has the priority above all integrity constraints, with the only exception being the requiredness integrity constraint, if it is present.

### Explicit validation
The simplest standard explicit integrity constraint for a property is the property requiredness. Unlike its implicit counterpart, this constraint needs to be expressed explicitly using annotation `@Required`. For example, we could redefine property `Person.station` as:
```Java
    @IsProperty
    @Title(value = "Station", desc = "A station where the person works.")
    @Required
    @MapTo
    private Station station;
```
Explicitly defined requiredness cannot be turned off. If dynamic requiredness, which would be determined as part of some business logic, is needed then implicit requiredness is more suitable. More on that will be discussed further as part of the discussion on meta-properties.

The requiredness integrity constraint always has the highest precedence over all other constraints.

All other integrity constraints, standard or domain specific, are expressed as BCE handlers, which needs to be specified as part of a property definition using annotation `@BeforeChange`. This annotation can accept one or more BCE handlers using annotation `@Handler`. For example, consider the following definition for property `Person.name`:

```Java
    @IsProperty(length = 32)
    @Title(value = "Initials", desc = "Person's initials, must represent the person uniquely.")
    @BeforeChange(@Handler(MaxLengthValidator.class))
    @MapTo
    private String name;
```
In this example, there is only one BCE handler `MaxLengthValidator`, which is one of the standard validators to ensure that the length of values assigned to `Person.name` is not longer than `32` characters defined in `@IsProperty(length = 32)`.