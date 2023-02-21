# Property definitions

In TG, properties are fundamental atoms that form entities.
Similar to attributes in conceptual modeling, properties describe
characteristics of entity types and their relationships to other entity types.
And similar to columns in a database schema, properties can be decorated with
meta-data that describes their integrity constraints.

In Java terms -- a property is any field declared by an entity type and
annotated with `@IsProperty`. Similarly, the integrity constraints are also
described using annotations.

## Property types
The following property types are supported by the platform:
1. Ordinary (aka primitive) types: `Long`, `Integer`, `BigDecimal`, `Date`, `String`, `boolean`.
2. Custom platform types: `Money`, `Colour`, `Hyperlink`.
3. Entity types: any registered domain entity (at the time of writing, this
   means an entity, registered in an application specific class `ApplicationDomain`).
4. Collectional types: any type assignable to `java.util.Collection`, but
   parameterised with any of the permitted types in items 1-3 (with `Boolean` instead of `boolean`)
    1. Special case: any type assignable to `Map`.
5. Binary: `byte[]`.

### Collectional properties
Apart from the set of supported collection element types, the following rules apply
to definitions of collectional properties:
1. The field must be declared using the `final` modifier.


## Accessors (getters) and setters
Entity definition must include a pair of accessor and setter methods for every
declared property.

### Accessors
Accessor is synonymous with getter and serves the same purpose.
The naming convention permits 2 kinds of prefixes immediately followed by the capitalised
name of the property:
1. `is` -- intended to be used with `boolean` properties
1. `get` -- intended to be used with all other types of properties

In most cases an accessor method should simply return the property's value as-is.
However, for collectional properties an unmodifiable view should be returned to
facilitate immutability. The standard `Collections` class provides a rich variety of methods
for this purpose.

### Setters
Setter (also called *mutator*) is a method of a single argument that updates the
respective property's value. The only naming convention uses prefix `set` followed
by the capitalised name of the property. 

A setter method must be declared with `public` or `protected` visibility.

It is recommended to match the return type of a setter with the type of its declaring entity type,
in order to benefit from method chaining. This can be achieved by ending a setter's body with `return this`.

All setter methods must be annotated with `@Observable` in order to enable interception.

In most cases a setter method should update its property's value in a straight-forward
manner -- by means of assignment. However, for collectional properties (which are `final`)
it is required to first clear the collection and then add all elements of the argument.

```java
@Observable
public Vehicle setParts(final List<Part> parts) {
    this.parts.clear();
    this.parts.addAll(parts);
    return this;
}
```
