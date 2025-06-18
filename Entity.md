
Technically speaking, any class that extends `AbstractEntity` is an entity type.

However, there are different intentions of creating entity types, which lead to further categorisation.

### Domain Entities

Domain Entities represent a domain concept such as a vehicle, person, etc.

Such entities can be persistent or synthetic and their instances can exist in their own right. Action entities are also domain entities, but they cannot be property types.

Persistent and synthetic entities are [product types](https://en.wikipedia.org/wiki/Product_type), and represent a domain concept or an association between domain concepts.
      
### Value Entities

Value Entities exist strictly to be used as property types for properties of a domain entity.
  
The two main representatives are: *Union Entities* and `PropertyDescriptor`.

#### `PropertyDescriptor`
   
`PropertyDescriptor` is an abstraction that reifies an entity property in a way that application users can benefit from.

For example, it is possible to model a configuration entity that could be used by users to designate properties of certain entity as required, or to assign some default values upon instantiation of those entities. 
Such configuration entity would have a property of type `PropertyDescriptor`, which can be represented as an autocompleter in the UI, and users would be able to search and select properties with a drop-down list. 

#### Union Entities

Union Entities model [sum types or tagged union](https://en.wikipedia.org/wiki/Tagged_union). Their purpose is to hold a value that could take on several different, but fixed, persistent entity types. 
Only one of the entity types can be in use at any one time, and an _active_ property explicitly indicates, which entity type is in use. All union entities must extend `AbstractUnionEntity`.

For example, domain entity `Rotable` can be in several "kinds" of locations – `Workshop` or `Vehicle`. This can be modelled as union entity `Location` with two properties: `workshop: Workshop` and `vehicle: Vehicle`, and the platform would guarantee that only one of those properties could have a value at the same time, and other kinds of support, such as EQL support, UI support, etc.
