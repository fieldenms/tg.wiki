# Full Text Search

Relational databases are very good at what they're designed to do, but poor at many other things related to data that do not fit the relational model. Amongst such problematic areas is a *full text search*. Relational database systems provide only rudimental support for text search with wildcard and primitive normalisation (e.g. ignore upper and lower cases during search), which for mosts RDBMS systems results is full table scan -- simply unacceptable for producing search result in responsive manner.

Therefore, a more adequate solutions are needed. One of the requirements for such a solution in addition to perform full text search quickly, is its ability to integrated with an existing relational database.

## Basic notations/nomenclature and approaches

A full text search mechanism preforms [**relevancy ranking**](http://en.wikipedia.org/wiki/Ranking_(information_retrieval)) for text based on the specified search criteria. The search result is usually stored in [**inverted index**](http://en.wikipedia.org/wiki/Inverted_index) for fast retrieval. 