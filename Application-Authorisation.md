> THIS IS A DRAFT -- the very original authorisation document is used as a basis, and requires major review and adjustment.

##Application Authorisation

This page describes an application security model, which is available as part of the TG core functionality. There are three principle view points on security:
 * What functionality is available to the user from the client application perspective (this is what we call ''application security'' such as Security Matrix in T32 terms).
 * What data is available to the user fore review and editing (user specific data filtering such as RMS 12/13 spec).
 * Transmission security (data and requests are traveling over the network should be secured, HTML standard security in combination with some custom solutions is employed)

This page is concerned strictly with the first item.

###General Principles
In explaining the general principles for TG application security a T32 security model (Security Matrix) should be used for comparison. In T32 there is a notion of ''security string'' -- a specific string value, which is associated with some UI control such as button, tab or potentially some event handler such as mouse double click. Since all UI controls are layered in a hierarchical structure (a button is on a panel, panel is on a tab, tab is no a form etc.) T32 builds a hierarchical representation of security strings called ''a security matrix''.

There are several disadvantages with an approach used in T32, most significant of which are outlined below:
 * Glued to UI -- a change in a UI design requires modification security related changes; for example, a button was removed then security matrix needs to be adjusted by removing a relevant security string.
 * Glued to UI -- invocation of the same functionality from different places requires different security strings to be associated with different UI controls to be correctly represented in the security matrix, which could be confusing to the end user setting up access permissions.
 * Glued to UI -- business functionality, which is usually represented as methods/functions is not covered by T32 security model; the same business logic may be invoked directly by interacting with an UI control (this way it is under security) or as part of some other logic in which case it is not covered by security check (authorization process).
 * Glued to UI -- having a rich UI leads to a complex security matrix, with duplicate functionality under different UI controls and thus security strings potentially complicating the set up of user permissions.
 * Security string -- security string is just a string, which can have a typo and since it is glued to UI there is no easy way to automatically (unit test) ensure that it is used correctly in the application.
 * Complex to use -- first of all from the development perspective, a developer should manually program a check for security string using a special library function and an if statement (e.g. if not(Allowed('Timesheet Review') in ['R','W']) then ...); a more preferable way would be to have a declarative security where developer would simple state an intention for a security check (authorization).

A proposed model revolves around the idea of an authorization applied to methods implementing business logic rather then UI controls/actions, declarative rather than imperative, and independent of the authorization mechanism (e.i. the way permissions are checked should be easily customizable -- DB, LDAP, file, web service other).

TG security model consists of the  following elements and principles:
 * Security token -- this is analogous to security string, but instead of string, TG utilises types (classes) implementing interface ISecurityToken; this way there can be no mistake as to what security token should be used -- compiler would complain if token does not exist.
 * Authorization model -- a model providing the logic for checking user's permission to invoke methods pertaining to certain security tokens; this model is instantiated at the application start up time via IoC and may vary depending of specific requirements; for example, there can be a model supporting database driven autherization such as in T32 where all permissions are stored in the database, or it could be some LDAP-based mechanism.
 * Declarative security -- the intention to have method call authorized, which a developer expresses in a declarative way by annotating a method with annotation Authorize accepting a security token as a parameter; the system automatically takes care of performing authorization upon method invocation based on the specified security token and the authorization model; the same security token can be used for annotating multiple methods effectively putting them into one security group.
 * Authorization result hashing -- if authorization of any particular security token was evaluated at least once, the authorization result is hashed making all subsequent authorization requests very fast (this may have an issue if permission changes dynamically).
 * Client and server side security synchronization -- during a method execution client may try to access resources at the server side; thus, a secured access should be ensured at the server; for this, during the authentication process (user log in), server provides client with an open key, which is then used for encrypting method call authorization result regardless of the security token; this encrypted result is then provided as part of the request to access some server resources; before actioning the request, the provided encrypted message is decrypted and validated at the server side (simply successful or failed); this mechanism prevents not authorized access to resources outside of the client application.
 
''Note: Another potentially two important concepts, which are being currently debated, are the support for multiple security tokens declared for the same method and  ''security execution context'', which is related to the former.''

###Security Token
Unlike security strings, ''security tokens'' are fully fledged classes. The obvious advantage of this is that compiler ensures existence of security tokens used in an application as well as ability to provide security tokens with additional useful information (more on that will be discussed late in this section). A less obvious advantage relates to the fact that security tokens provide a ''rigid security framework''. Specifically, all security tokens used in the application should first be defined, and once defined application has the information about all security tokens and their relationships at all times (i.e. it is not just a set of strings laying in database table, which can be arbitrarily modified with an SQL statement).

It is envisaged that security tokens can form parent/child relationships. This way it is possible to define a hierarchical structure of security tokens if required. It is important to restate that security tokens are not UI dependent, and thus a set of security tokens defined for an application can reflect the logical business or domain driven structure.

Interface ISecurityToken defines a contract for implementing authorisation tokens. There can only be one instance of a specific security token per user role and thus per application instance effectively making it a singleton. Existence of two instances of the same security token simply does not have any sense.

All security token information related to its relation to the parent token is static in the way that it should be defined at the token class level rather than instance. Thus, token's class hierarchy represents it's hierarchical relation to a parent token.

Since no token instance should exist with out a user role, in order to be able to provide an administrative facility for managing user permissions, it is essential to be able to deduce all information about security tokens established for an application by operating reflectively just on token classes.

The following simple rules should be followed when implementing a new security token class:
 * All token classes should either implement ISecurityToken interface or be derived from a class implementing this interface. This information is used for establishing grouping (parent/child) relationships between security tokens. Naturally, tokens directly implementing ISecurityToken are considered to be the top of a corresponding group of security tokens derived from them.
 * Annotation KeyTitle should be used to annotate each token class to provide some description information about it such as short and long description.