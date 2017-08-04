Entity companion objects, which due to historical reasons are still associated with the notion of DAO (Data Access Object), provide a family of methods for reading persisted entities from a datastore (some relational database at this stage). One of the most recent addition to this family are the two steaming methods.

These streaming method offer two major benefits:
* The ability to process large amounts of data without blowing up the heap.
* The ability to use Java Streaming API as if processing an ordinary stream, but with a database backend.

In order to illustrate both of the points above, let's consider a situation where a large number of timesheets needs to be processed. This assumes that such processing is only possible to be implemented in the application logic using Java. Always remember to EQL's ability to get what you need from a database if possible -- this is a lot more performant!

The snippet below uses now deprecated method `getAllEntities(qem)` to sequentially process the matching timesheets.

```Java
for (final Timesheet ts: getAllEntities(from(query).with(fetch).lightweight().model())) {
   // do things to a timesheet instance
}
```
This implementation would blow the heap if the number of entities matched by the specified query is too large. And an unwitting developer who happily covered this functionality with a unit test against a small set of data, would be very much surprised when her code blows in production!

However, one still needs to be able to process all matching timesheets. How can this be done? The answer is -- stream the data! The snippet below demonstrates how this can be done using the companion streaming methods.

```Java
try(final Stream<Timesheet> timesheets = stream(from(query).with(fetch).lightweight().model())) {
    timesheets.forEach(ts -> /* do things to a timesheet instance */);
}
```

Deep underneath the streaming implementation uses an instance of the JDBC `ResultSet`, which reads the data from the database in batches of the specified size and gets closed as the same time as the associated stream. There are two points of notice here:

1. It is critical to close the stream once it is no longer needed. The best way to achieve this is by using the `try-with-resource` construct as in the example above.

2. The batch size for reading the data can be controlled. Some times it make sense to increase the default batch size (currently `25`), which might result in performance improvement -- usually loading less larger chunks of data is faster than loading more smaller chunks of data. Method `stream` has two versions -- one takes only an instance of `QueryExecutionModel`, another -- takes a batch size in addition.

The snippet below demonstrates streaming with a custom batch size of `100`.

```Java
try(final Stream<Timesheet> timesheets = stream(from(query).with(fetch).lightweight().model(), 100)) {
    timesheets.forEach(ts -> /* do things to a timesheet instance */);
}
```
The general recommendation is to start with the default batch size and only increase it if there are practical benefits when running against the production size data. At the same time, one should NEVER EVER set the batch size as `count(query)`. This is an anti-pattern to "read all data into memory".
