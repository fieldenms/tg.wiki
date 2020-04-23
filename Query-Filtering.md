Query Filtering works for entity centre. Every query created by entity centre sets filtering flag for query using `setFilterable` method defined in Query API.

Query Filtering also can be enabled for entity master by overriding `isFilterable` method in companion object.