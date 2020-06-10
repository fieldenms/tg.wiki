There are several utilities in default producer to facilitate re-fetching / fetching of entity-typed values. They serve the following purposes:

* Abstract out the need to get specific reader.
* Abstract out the need to get property's fetch model.
* Automate handling of not-found entity instances (throw error result).
* Employ filtering.

All these aspects can be handled as part of end-application code. This however leads to greater code base and less intuitive / comprehensible code. Also, since https://github.com/fieldenms/tg/issues/1107 every entity with known ID can be opened in master using URI. This requires end-application developer to carefully add filtering inside producers.

It is recommended to use these utilities to abstract out these important aspects and thus simplify the code.