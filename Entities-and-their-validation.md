# Entity and their validation

In TG, the concept of "entity" represents a pair of types – "entity type" and "entity companion type" – where "entity type" defines the structure and the validation rules of an entity, and "entity companion type" defines the CRUD operations for an entity. In day-to-day conversations we use the word "entity" to refer to a specific "entity type" and use the word "companion" to refer to a specific "entity companion type". For example, we may say "entity Person" to refer to type `Person` (a Java class extending `AbstractEntity`) and say "Person companion" to refer to type `PersonCo` (a Java interface extending `IEntityDao`) or its implementation `PersonDao`.

The main subject of this article is the "integrity constraints" for entities, which are achieved by employing the mechanism of entity validation. If you're coming from the database background, the notion of "integrity constraints" would be familiar to you (e.g. you may think of foreign key constraints). In the conceptual modelling of information systems, which underpin the modelling approach in TG, integrity constraints refer to any rules that define an entity instance as a "valid state" of an information system.

## Properties and validation

Entity structure is defined by entity properties (class fields, defined in a special way). Entity instances can be mutated by changing the values for their properties. For example, entity `Person` may have property `name: String` and a specific instance of this entity could have that property changed by calling a corresponding setter -- `person.setName("John Doe")`.

The central responsibility for each entity is not to permit its mutation that could lead to an invalid state (i.e. violation of its integrity constraints). This is achieved by defining "before change event handlers" (BCE handlers) for properties, which are also known as "property validators".

There are 2 kinds of property validators – implicit and explicit. At the time of writing, there is only 1 implicit validator, which is `EntityExistsValidator`. This validator is associated with every property that is of an entity type. For example, entity `Person` may have property `station: Station` defined as:

```Java
    @IsProperty
    @Title(value = "Station", desc = "A station where the person works.")
    @MapTo
    private Station station;
```
Property type `Station` is an entity in its own right. In order to assign values to this property, which are instances of type `Station`, those values must be persisted and unchanged (i.e. not to have any unpersisted changes). Any attempt to set a non-persisted or mutated instance of `Station` to property `Person.station` would not pass the integrity constraint expressed as `EntityExistsValidator`.

The "not passing" means that the attempted value will not be assigned to a property and the property's current value would remain unchanged. This notion is relevant for all validators -- implicit and explicit. Property validators are the chief mechanism for defining integrity constraints for entities and for ensuring those integrity constraints are upheld.