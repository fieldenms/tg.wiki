> THIS IS A DRAFT

##User Authorisation

An application user -- a entity that could represent a human or some other information system, which has been identified an authentic, and all associated with such user requests are considered to be authenticated. All requests to the systems (with rare exception) are required to be authenticated. Most authenticated requests require to be authorised.

Due to the fact that any authenticated request is always associated with a user, any request authorisation boils down to ensuring that the associated with that request user is authorised to perform the requested function of the system.

###General Principles
In explaining the general principles for TG authorisation model, a T32 security model (Security Matrix) should be used for comparison. In T32 there is a notion of `security string` -- a specific string value, which is associated with some UI control such as button, tab or potentially some event handler such as mouse double click. Since all UI controls are layered in a hierarchical structure (a button is on a panel, panel is on a tab, tab is no a form etc.) T32 builds a hierarchical representation of security strings called "Security Matrix".

There are several disadvantages with the approach used in T32, most significant of which are outlined below:
 * Glued to UI -- a change in a UI design requires modification security related changes; for example, a button was removed then security matrix needs to be adjusted by removing a relevant security string.
 * Glued to UI -- invocation of the same functionality from different places requires different security strings to be associated with different UI controls to be correctly represented in the security matrix, which could be confusing to the user setting up access permissions (and even error prone, by forgetting to restrict access to the same function in all places it gets invoked from).
 * Glued to UI -- business functionality, which is usually represented as methods/functions is not covered by T32 security model; the same business logic may be invoked directly by interacting with an UI control (this way it is under security) or as part of some other logic in which case it is not covered by the security check (authorisation process).
 * Glued to UI -- having a rich UI leads to a complex security matrix, with duplicate functionality under different UI controls and thus security strings potentially complicating the set up of user permissions.
 * Security string -- security string is just a string, which can have a typo and since it is glued to UI there is no easy way to automatically (unit test) ensure that it is used correctly in the application.
 * Complex to use -- the current T32 model is imperative, the developer should manually program a check for security string using a special library function and an if statement (e.g. if not(Allowed('Timesheet Review') in ['R','W']) then ...); a declarative approach is preferred.

The developed in TG authorisation model revolves around the idea of an authorisation applied to methods of classes implementing entities and their companion objects, instead of UI controls. The developed model is declarative rather than imperative, and full customisation of the application specific authorisation mechanism (e.g. some customers may require LDAP driven user permission logic and some would be fine with the default DB driven approach).

TG security model consists of the  following elements and principles:
 * Security token -- this is analogous to a security string, but instead of a string, TG utilises types (classes) implementing interface `ISecurityToken`; this way there can be no mistake of using an non-existing "security string" -- the compiler would complain in case the specified token does not exist.
 * Authorisation model -- a model providing the logic for checking user's permission to invoke methods that are in scope of a certain security tokens; this model is instantiated at the application start up time via IoC and may vary depending of specific requirements; for example, there can be a model supporting database driven authorisation such as in T32 where all permissions are stored in the database, or it could be some LDAP-based mechanism.
 * Declarative security -- the developer declares a need for a method call to be authorised by annotating that method with annotation `Authorise`, which takes a security token class as its default parameter; the system automatically takes care of performing the actual authorisation upon method invocation based on the specified security token and the application specific authorisation model; the same security token can be used for annotating multiple methods effectively putting them into the same security zone.
 * Authorisation result caching -- if user authorisation of any particular security token was evaluated at least once, the authorisation result can be cached for making all subsequent authorisations of the same token a very fast process; such caching should have an eviction strategy in order not to prevent dynamic modification of permissions (e.g. a time based eviction strategy could be a good default option). 

###Security Token
Unlike security strings, ''security tokens'' are fully fledged classes. The obvious advantage of this is that compiler ensures existence of security tokens used in an application as well as ability to provide security tokens with additional useful information (more on that will be discussed late in this section). A less obvious advantage relates to the fact that security tokens provide a ''rigid security framework''. Specifically, all security tokens used in the application should first be defined, and once defined application has the information about all security tokens and their relationships at all times (i.e. it is not just a set of strings laying in database table, which can be arbitrarily modified with an SQL statement).

It is envisaged that security tokens can form parent/child relationships. This way it is possible to define a hierarchical structure of security tokens if required. It is important to restate that security tokens are not UI dependent, and thus a set of security tokens defined for an application can reflect the logical business or domain driven structure.

Interface ISecurityToken defines a contract for implementing authorisation tokens. There can only be one instance of a specific security token per user role and thus per application instance effectively making it a singleton. Existence of two instances of the same security token simply does not have any sense.

All security token information related to its relation to the parent token is static in the way that it should be defined at the token class level rather than instance. Thus, token's class hierarchy represents it's hierarchical relation to a parent token.

Since no token instance should exist with out a user role, in order to be able to provide an administrative facility for managing user permissions, it is essential to be able to deduce all information about security tokens established for an application by operating reflectively just on token classes.

The following simple rules should be followed when implementing a new security token class:
 * All token classes should either implement ISecurityToken interface or be derived from a class implementing this interface. This information is used for establishing grouping (parent/child) relationships between security tokens. Naturally, tokens directly implementing ISecurityToken are considered to be the top of a corresponding group of security tokens derived from them.
 * Annotation KeyTitle should be used to annotate each token class to provide some description information about it such as short and long description.