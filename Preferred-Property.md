# Description

`AbstractEntity` has a hint `preferred property`, which can be set by calling `setPreferredProperty(propertyName)` (refs [#985](https://github.com/fieldenms/tg/issues/985)). This hint is used to focus and select contents of "preferred" property editor based on some bussiness logic.

# How it can be defined?

## New instances

To define preferred property based on initial values there are several possibilities. The first possibility, that comes to mind, is to use companion's `new_` method and context-dependent producer's logic. The other one is to use definer on concrete property. The first possibility needs to be considered if values can be empty - definers execution will be skipped there.

All changes from Web UI to produced instance should trigger either resetting of preferred property (`setPreferredProperty(null)`) or updating it. This should be done in definers of concrete properties.

Note that even if the property's value has been returned to original value from Web UI, the definer still will be invoked (it is considered "touched"). In that case it is necessary to have the same logic of choosing preferred property there as it is defined in companion's `new_` / producer / definer for initial values handling.

## Retrieved instances
We set preferred properties here in definers (`isInitialising` case).

The other possible place is `provideDefaultValuesForStandardEdit` method (if used in standard Edit action; or other producer methods if it is in a context of compound master). This place can be considered if values can be empty - definers execution will be skipped here.