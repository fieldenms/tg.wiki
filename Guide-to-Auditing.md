# Guide to Auditing for Application Developers

## Overview of auditing

Annotating an entity type with `@Audited` makes the platform recognise it as such, which enables automatic auditing.
Every save operation on an instance of an audited entity type creates an audit record, which is represented by an instance of a corresponding audit-entity type and one or more instances of an audit-prop type.

This procedure is comprised of the following steps:
1. `E`, instance of an audited entity type, is saved.
2. `AE`, instance of an audit-entity, is created, filled with the contents of `E`, and saved.
3. For each modified (dirty) property of `E`, an instance of an audit-prop entit type is created, its many-to-one relationship to `AE` is captured, and it is saved.

Audit types need not be created by hand. Instead, their source code should be generated as described in this document.

For each audited entity type, there must exist the following audit types:
* **Persistent audit-entity type** (_the audit-entity type_), which reflects the structure of its corresponding audited entity type.
  
  Its structure is comprised of common service properties and *audit properties* that correspond to peristent properties of a respective audited entity type.

  The naming scheme for such types is `{Entity}_a3t_{n}`, where `{Entity}` is the audited entity type's name and `{n}` is the *type version* (more on this later).

* **Persistent audit-prop type**, which is the "many" side of the one-to-many relationship to a corresponding audit-entity type.

  This entity type is used to model changes to values of audited properties.

  The naming scheme for such types is `{Entity}_a3t_{n}_Prop`.

* **Synthetic audit-entity type**, which combines all versions of audit-entity types for a particular audited entity type.

  This entity type is used to aggregate all audit data.
  Web UI configuration can be dynamically generated for such types.

  The naming scheme for such types is `Re{Entity}_a3t`.

Audit-entity types should not be referenced directly, as generated code is prone to change.
Instead, abstract base types should be used:
* `AbstractAuditEntity` -- audit-entity type;
* `AbstractAuditProp` -- audit-prop type;
* `AbstractSynAuditEntity` -- synthetic audit-entity type.

Audit types can be retrieved using `IAuditTypeFinder`.

`IAuditEntityDao` is an interface for audit-entity companions that provides various operations on audit-entities.

### Evolution of audit-entity types (type versions)

Audit-entity types should evolve along their audited entity types.
The responsibility for this lies with application developers.

For a TG application to be in a correct state, each audit-entity type's structure should accurately reflect the structure of its corresponding audited entity type.
Therefore, when an audited entity type's structure is changed, the structure of its audit-entity type should be synchronised.
At the same time, destructive changes that could lead to a loss of audit data should be avoided.

For example, if `Vehicle` is audited and its property `checkupDate` is removed as part of
application evolution, then removing a corresponding property from its audit-entity type would lead
to a loss of audit data for that property.

This challenge is addressed by having multiple versions of an audit-entity type exist simultaneously.
This model also introduces the concept of a *current audit-entity type*, which is an audit-entity type with the greatest (current) version.

For each audited entity type, its current audit-entity type must accurately reflects its structure.

Automatic auditing during save operations always uses the current audit-entity type.

In practice this means that application developers should generate a new audit-entity type whenever the structure of a corresponding audited entity type changes.
However, the generator supports alternative strategies.

Let's come back to the example with `Vehicle` where property `checkupDate` is removed.
Assume that prior to this change `Vehicle` already had an audit-entity type -- `Vehicle_a3t_1` (and its audit-prop type).
After this change it makes sense to generate a new audit-entity type.
As a result, the application will contain 2 audit-entity and audit-prop types for `Vehicle`:
* `Vehicle_a3t_1` & `Vehicle_a3t_1_Prop`
* `Vehicle_a3t_2` & `Vehicle_a3t_2_Prop`
The synthetic audit-entity type for `Vehicle` is not versioned, but needs to be regenerated -- its source will be updated so that it combines both audit-entity type versions. 

To sum up:
* A structural change to an audited entity type will often require generating a new audit-entity type, incrementing the total number of its type versions.
* After a new audit-entity type is generated, a corresponding synthetic audit-entity type must be regenerated.

## Application configuration

1. Create and configure a source root for generated audit sources.

   The standard location for generated audit sources is a standalone source root in the `pojo-bl` module of a TG application.
   A source root that is separate from `src/main/java` is used for convenience (logical separation of generated and handwritten sources) and to enable some optimisations (disable annotation processing for audit sources).

   In Maven, extra source roots can be configured with a plugin. This configuration should be picked up automatically by IntelliJ IDEA.

   The POM file in the `pojo-bl` of a TG application should include the following:

   ```xml
   <plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <id>audit-sources</id>
            <phase>generate-sources</phase>
            <goals>
                <goal>add-source</goal>
            </goals>
            <configuration>
                <sources>
                    <!-- Location of generated audit sources. -->
                    <source>src/audit/java/</source>
                </sources>
            </configuration>
        </execution>
    </executions>
   </plugin>
   ```

2. Set the *audit path* application property.

   Property `audit.path` defines the location of class files for audit types.
   Its value depends on the location of generated audit sources. The default is `app-pojo-bl/target/classes/`.
   It is used to discover audit types during application startup.

   This property is required and must be specified in all application configurations. For example:
   * `application.properties` file -- for the web server;
   * test configuration -- for test applications (specified in implementations of `ua.com.fielden.platform.test.IDomainDrivenTestCaseConfiguration`).

   As a rule of thumb, wherever `tokens.path` is specified, `audit.path` should be specified as well.

   For deployed applications, the value of this property should be set to a path to a corresponding JAR file, similarly to `tokens.path`.

## Generating audit sources

For generation of audit sources, a standalone utility class, akin to `GenDdl`, should be created in a TG application.

An example of such a class is presented below.

`AuditEntityGenerator` is the interface providing audit-entity source generation capabilities.
Please refer to its documentation for details.

When generating a synthetic audit-entity, corresponding persistent audit-entity types must already exist (the generator expects their classes to be present at runtime).
This means that **one cannot generate both persistent and synthetic audit-entity types at the same time**.
Instead, persistent audit-entity types must be generated first, followed by another execution of `GenAudit` that generates synthetic types.

The generator offers several strategies for choosing the version of generated audit-entity types, which are described in the documentation.

Application developers using this utility should ensure that the destination for generated sources (`../ttgams-pojo-bl/src/audit/java` in the example) matches the value of the `audit.path` application property.
In other words, sources of audit types should be generated in the same Maven module where their class files are expected to be found at runtime.

```java
package fielden.dev_mod.util;

import fielden.work.TestActivity;
import org.apache.logging.log4j.Logger;
import ua.com.fielden.platform.audit.AuditEntityGenerator;

import java.io.FileInputStream;
import java.nio.file.Path;
import java.util.Properties;
import java.util.Set;

import static java.lang.String.format;
import static java.util.stream.Collectors.joining;
import static org.apache.logging.log4j.LogManager.getLogger;
import static ua.com.fielden.platform.audit.AuditEntityGenerator.VersionStrategy.NEW;

/**
 * This is a helper class, which generates audit-entities.
 *
 * @author TG Team
 */
public class GenAudit {
    private static final Logger LOGGER = getLogger(GenAudit.class);

    public static void main(final String[] args) throws Exception {
        LOGGER.info("Initialising ...");
        final String configFileName = args.length == 1 ? args[0] : "src/main/resources/application.properties";
        final var props = new Properties();
        try (final FileInputStream in = new FileInputStream(configFileName)) {
            props.load(in);
        }

        final var config = new AuditGenerationConfig(props);
        LOGGER.info("Generating audit-entities ...");

        // Generate audit-entities
        {
            final var result = config.getInstance(AuditEntityGenerator.class)
                    // Specify audited entities
                    .generate(Set.of(TestActivity.class),
                              Path.of("../ttgams-pojo-bl/src/audit/java"),
                              NEW);
            LOGGER.info(format("Generated audit-entities:\n%s",
                               result.stream().map(p -> p.toAbsolutePath().normalize().toString()).collect(joining("\n"))));
        }

        // Generate synthetic audit-entities.
        // Persistent audit-entities must already exist.
        {
            final var result = config.getInstance(AuditEntityGenerator.class)
                    .generateSyn(TestActivity.class,
                                 Path.of("../ttgams-pojo-bl/src/audit/java"));
            LOGGER.info(format("Generated synthetic audit-entity:\n%s", result));
        }    
    }
}
```

