Synthetic entities provide a way to implement the ["informative function"](https://books.google.com.au/books?id=61mT383WC78C&pg=PA4&lpg=PA4&dq=informative+function+information+systems&source=bl&ots=aYQ-4GM4HI&sig=sNCyyndcOWXsPsjzz1GHWRUYB14&hl=en&sa=X&ved=0ahUKEwjF3d-4-cjVAhVEULwKHYkJDdUQ6AEISjAE#v=snippet&q=1.1.2%20The%20informative%20function&f=false) of Information Systems and can aggregate data from other synthetic entities or persistent entities.

### Entity IDs

In the most general case, `synthetic entities` do not have an ID associated with them. This is only natural as aggregated data simply does not have a corresponding record in the database, which would have an ID. However, there is one case where ID can be derived and be used to provide additional functionality. Specifically, where a synthetic entity does not aggregate the data, but rather provides additional information on top of one or more `persistent entity` types.

For `persistent entities` property `id` is fetched by default every time they are read from a database. Due to the intrinsic nature of `synthetic entities` fetching `id` by default is not possible. So, the platform tries to be smart where it can to dynamically identify cases where automatic fetching of`id` is possible. In other cases, the developers need to do some manual transformation to ensure that `id` values are present. 

Before discussing these two cases, it is important to emphasise that `yielding` some property when constructing an underlying EQL model for some `synthetic entity`, does not mean that property will be fetched. The fetch model controls what is actually read from the database, while `yield` only defines what is available for fetching.

#### Automatic fetching of `id`
There are two situations where automatic fetching of `id` happens for `synthetic entities`:

1. Synthetic entity has a key type, which is a `persistent entity`.

2. Synthetic entity extends a `persistent entity`. `yieldAll()` could/should be used in the underlying EQL model in this case to avoid enumeration of all inherited properties for yielding manually.

In all other situations `id` is not fetched.

#### Manual transformations for fetching of `id`
A special interested in the case where the developers can 
 