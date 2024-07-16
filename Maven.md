# Maven

This documents outlines guidelines for using Maven.

1. [Dependencies](#dependencies)
2. [TG Releases and Versions Plugin](#tg-releases-and-versions-plugin)

## Dependencies

### Test scope is not transitive!

**TLDR**: If module `X` contains test classes that depend on another module `Y` and you want to use module
`X` in tests of module `Z`, create a separate module `X-test`.

Consider the following example:
* Module `A` contains test classes that use dependency `D`.
* Module `B` contains tests that use test classes of `A`.

For `B` to work, `D` must also be on its classpath at runtime.

If you want to limit `B`'s access to test classes of `A` so that only tests of `B` can access it, you use:
* `test` scope to ensure that the dependency is only available for the test compilation and execution phases
* `test-jar` type to indicate that you only need the "tests" part of the dependency

```xml
<!-- B -->
<dependency>
  <groupId>example</groupId>
  <artifactId>A</artifactId>
  <scope>test</scope>
  <type>test-jar</type>
</dependency>
```

`A` problem will arise if `A` also uses `test` scope for `D`, which will make it unavailable for `B` at runtime.

There are a few ways to make `D` accessible to `B` at runtime:
1. Declare dependency on `D` directly in `B`'s POM.
2. Broaden the scope of `D` in `A`'s POM.

Approach 2 has the benefit of being simpler to maintain: `B` doesn't have to know about `A`'s dependencies.
With this approach, `A`'s POM contains the following:

```xml
<!-- A -->
<dependency>
  <groupId>example</groupId>
  <artifactId>D</artifactId>
</dependency>
```

The default scope is `compile`, which is transitive.
This effectively establishes a relationship between `B` and `D` to be `B -> A (test) -> D (compile)`,
which is equivalent to `B -> D (test)`. Refer to the [dependency scope matrix](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#dependency-scope) for details.

Had A declared `test` scope for D, it would not be visible to B, and `ClassNotFoundException` would
occur at runtime.

The only disadvantage of this approach is the reduced encapsulation: `D` becomes accessible to main
sources of `A`.

In general, it is better to extract reusable test classes into a separate module.
In the example above, we would extract reusable test classes of `A` into main sources of a new
module `A-test` and declare a dependency on `D` with scope `compile`. Then, `B` would depend on `A-test`
with scope `test`.

```xml
<!-- A-test -->
<dependency>
  <groupId>example</groupId>
  <artifactId>D</artifactId>
</dependency>

<!-- B -->
<dependency>
  <groupId>example</groupId>
  <artifactId>A-test</artifactId>
  <scope>test</scope>
</dependency>
```

References:
* [POM Reference: Dependencies](https://maven.apache.org/pom.html#dependencies)
* [Dependency scopes](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#dependency-scope) - see the matrix of scopes.

## TG Releases and Versions Plugin

Releasing of TG following a gitflow workflow with minor deviation from the naming conventions for branches. However, instead of utilising the git's [`gitflow`](https://github.com/nvie/gitflow) extension library and Maven's `release` plugin, there is bash script `tg-release.sh`. This script uses Maven's [`versions`](https://www.mojohaus.org/versions/versions-maven-plugin/index.html) plugin for updating module versions and implements the release steps according to the gitflow workflow.

The script requires 4 parameters:
1. A release version. For example, `1.4.6`. The version number should be determined based on the scope and impact of changes implemented since the last release and should follow the recommendations for [SemVer](https://semver.org/).
2. The next development version. For example, `1.4.7-SNAPSHOT`. The suggested approach is to increase the PATCH part by 1 and add `-SNAPSHOT`. 
3. A value for parameter `databaseUri.prefix`. For example, `//localhost:5432/ci_`.
4. A value for parameter `fork.count`. For example, `4`.

Here is an example of how release `1.4.6` was performed.

```bash
./tg-release.sh '1.4.6' '1.4.7-SNAPSHOT' '//localhost:5432/ci_' 4
```

**Note:** In order to perform TG releases, the user should have the `git push` rights for branches `develop` and `master`.