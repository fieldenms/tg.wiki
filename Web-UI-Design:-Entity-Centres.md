## General outlook

The sketches below represent a general outlook of the Web UI based Entity Centres. The main difference to the Swing UI based counterpart is in placing selection criteria and result on different tabs.

[[web_api/entity-centre-selection-crit.png]]

[[web_api/entity-centre-result.png]]

## Selection criteria and their meta-values

There are two types of selection criteria -- single or range. Singe selection criteria are used for specifying search constraints for properties of `String` and `Entity` types. They may accept one or more constraint values (e.g. autocompleter may accept more then one value).

In addition to the values that can be entered into a corresponding editor, single criteria provide support for expressing negation and missing values. These are called "meta-values", because they cannot be entered into the criteria editors as values. In order to enter them, users can use a configuration dialog as depicted in the figure below. 

[[web_api/single-selection-criterion.png]]

Range selection criteria are related to numeric properties, which includes date properties. These criteria consist of left and right bounds that are also ofter referred to as "from" and "to" bounds. Similar as for single criteria, they may have meta-values that allow providing additional constraint information for the search.


[[web_api/range-selection-criterion.png]]