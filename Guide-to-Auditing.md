# Guide to Auditing for Application Developers

## Overview of auditing

Annotating an entity type with `@Audited` makes the platform recognise it as such, which enables automatic auditing.
Every save operation on an instance of an audited entity type creates an audit record, which is represented by an instance of a corresponding audit-entity type and one or more instances of an audit-prop type.

This procedure is comprised of the following steps:
1. `E`, instance of an audited entity type, is saved.
2. `AE`, instance of an audit-entity, is created, filled with the contents of `E`, and saved.
3. For each modified (dirty) property of `E`, an instance of an audit-prop type is created, its many-to-one relationship to `AE` is captured, and it is saved.

Audit types need not be created by hand. Instead, their source code should be generated as described in this document.

For each audited entity type, there must exist the following audit types:
* **Persistent audit-entity type** (_the audit-entity type_), which reflects the structure of its corresponding audited entity type at the time of its generation.
  
  Its structure is comprised of common service properties and *audit-properties* that correspond to persistent properties of a respective audited entity type.

  The naming scheme for such types is `{Entity}_a3t_{n}`, where `{Entity}` is the audited entity type's name and `{n}` is the *type version* (more on this later).

* **Persistent audit-prop type**, which is the "many" side of the one-to-many relationship with a corresponding audit-entity type.

  This entity type is used to model changes to values of audited properties.

  The naming scheme for such types is `{Entity}_a3t_{n}_Prop`.

* **Synthetic audit-entity type**, which combines all versions of audit-entity types for a particular audited entity type.

  This entity type is used to aggregate all audit data.
  Web UI configuration can be dynamically generated for such types.

  The naming scheme for such types is `Re{Entity}_a3t`.

* **Synthetic audit-prop type**, which combines all versions of audit-prop types for a particular audited entity type.

  This type is the "many" side of the one-to-many relationship with a corresponding synthetic audit-entity type.

  The naming scheme for such types is `Re{Entity}_a3t_Prop`.

Audit-entity types should not be referenced directly, as generated code is prone to change.
Instead, abstract base types should be used:
* `AbstractAuditEntity` -- audit-entity type;
* `AbstractAuditProp` -- audit-prop type;
* `AbstractSynAuditEntity` -- synthetic audit-entity type;
* `AbstractSynAuditProp` -- synthetic audit-prop type.

Audit types can be found using `IAuditTypeFinder`.

`IAuditEntityDao` is an interface for audit-entity companions that provides various operations on audit-entities.

### Structure of audit-entity types

Effective and correct evolution of audit types requires an understanding of their structure.
A general overview of audit types is outlined above in this document.
In this section, the structure of persistent audit-entity types is described in more detail.

Persistent audit-entity types form a hierarchy, where the latest audit-entity type is at the bottom.
Formally, for an audited entity type `E` with `n` audit-type versions, its persistent audit-entity types satisfy `AE_1 > ... > AE_n`, where `a > b` means "a is a superclass of b".

To support removal of properties, an audit-entity type declares the removed property as non-persistent, effectively hiding the inherited persisted one.

This hierarchical model has the following properties:
1. Uniqueness of an audit-property is determined by its name and type. All audit-properties must be unique.

### Evolution of audit-entity types (type versions)

Audit-entity types should evolve along their audited entity types.
The responsibility for this lies with application developers.

For a TG application to be in a correct state, each audit-entity type's structure should accurately reflect the structure of its corresponding audited entity type.
Therefore, when an audited entity type's structure is changed, the structure of its audit-entity type should be synchronised.
At the same time, destructive changes that could lead to a loss of audit data should be avoided.

For example, if `Vehicle` is audited and its property `checkupDate` is removed as part of
application evolution, then removing a corresponding property from its audit-entity type would lead
to the loss of audit data for that property.

This challenge is addressed by having multiple versions of an audit-entity type exist simultaneously.
This model also introduces the concept of a *current audit-entity type*, which is an audit-entity type with the greatest (current) version.

For each audited entity type, its current audit-entity type must accurately reflects its structure.

Automatic auditing during save operations always uses the current audit-entity type.

In practice this means that application developers should generate a new audit-entity type when the structure of a corresponding audited entity type is changed.
However, in some cases the change may be insignificant, and it may be desirable to modify generated audit types by hand.

Evolution of audit types may occur in several forms:

1. A new audit type version.

   The application developer uses the generator, which results in:
   * persistent audit-entity type with version `n + 1` is generated;
   * persistent audit-prop type with version `n + 1` is generated;
   * synthetic audit-entity type is regenerated;
   * synthetic audit-prop type is regenerated.

2. Refactoring of existing audit types.

   An application developer modifies existing audit types to synchronise their structure with that of the audited entity type.
   Given the hierarchical model of audit-entity types, modification of a property in the audit-entity type that declares it propagates to all subsequent type versions (its subclasses).
   However, one should also be aware of edge cases, some of which are described in the evolutionary scenarios section of this document.

> [!IMPORTANT]
> After modifying a property in an audit-entity type, it is necessary to perform corresponding modifications in the synthetic audit-entity type.

#### Evolutionary scenarios

Below, several common evolutionary scenarios are presented with a recommended plan of action for each.
Scenarios are mutually independent, unless stated otherwise.
Each scenario begins in some evolutionary stage of audited entity `Vehicle`.
Assume that `Vehicle` already exists, declares no properties, has a single audit type version (`Vehicle_a3t_1`).

1. A new property is added.

   Evolution of `Vehicle`:
   1. Add `license : String`. (`Vehicle_a3t_2`)

   Action: generate a new audit-entity type.

   Outcome: `Vehicle_a3t_2` is generated, declaring audit-property for `license`.

2. A property is removed.

   Evolution of `Vehicle`:
   1. Add `license : String`. (`Vehicle_a3t_2`)
   2. Remove `license : String`.
  
   Action: generate a new audit-entity type.

   Outcome: `Vehicle_a3t_3` is generated, hiding audit-property for `license`.

3. Property name is changed.

   Evolution of `Vehicle`:
   1. Add `license : String`. (`Vehicle_a3t_2`)
   2. Rename `license` to `permit`.

   In this scenario, there are 2 actions:
   * Action A: generate a new audit-entity type. 

     Outcome: `Vehicle_a3t_3` is generated, hiding audit-property for `license` and declaring audit-property for `permit`.

     This scenario can be viewed as removing property `license` and adding property `permit`.

   * Action B: refactor existing audit types.

     Outcome: `Vehicle_a3t_2` and `ReVehicle_a3t` are modified by renaming the corresponding properties.

4. Property type is changed.

   Evolution of `Vehicle`:
   1. Add `license : String`. (`Vehicle_a3t_2`)
   2. Change type of `license` to `License`.

   * Action: refactor existing audit types.

     Outcome: `Vehicle_a3t_2` and `ReVehicle_a3t` are modified by changing the type of the corresponding properties.

     Note that it would be incorrect to generate a new audit-entity type due to **property 1** of audit-entity structure.

5. Property title is changed.

   This scenario is similar to changing property name, and it is recommended to refactor existing audit types.

##### Edge case

When refactoring audit-entity types, be aware of hidden audit-properties.
Specifically, when modifying an audit-property `p` in audit-entity type version `n`, be aware of properties that hide `p` in versions `> n`.

For example, consider the following evolution of audited entity `Vehicle`:
1. Add `license : String`.
2. Remove `license`.
3. Add `license : String`.

In the resulting audit-entity types, there are 3 separate properties named `license`:
1. `Vehicle_a3t_1.license`.
2. `Vehicle_a3t_2.license` hides the previous one.
3. `Vehicle_a3t_3.license`.

Therefore, any modification to `license` (e.g., renaming) must be performed in all 3 audit types.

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

## Web UI configuration for audit types

### Standalone centres for audit types

Entity centres for audit types are registered as usual.

Such centres are generated at runtime via `AuditWebUiConfigFactory`.

The following example shows one way of registering an entity centre for `Vehicle` audit.

```java
class WebUiConfig {
  public void initConfiguration() {
    ...
    var builder = configApp();
    ...
    var auditConfigFactory = injector().getInstance(AuditWebUiConfigFactory.class);
    var vehicle_a3t_config = auditConfigFactory.create(Vehicle.class, builder);
    ...
    configDesktopMainMenu()
      .addModule(FLEET.title)
          .description(FLEET.desc)
          .icon(FLEET.icon)
          .detailIcon(FLEET.icon)
          .bgColor(FLEET.bgColour)
          .captionBgColor(FLEET.captionBgColour).menu()
                // Vehicle
               .addMenuItem(makeMenuItemTitle(Vehicle.class)).description(makeMenuItemDesc(Vehicle.class)).centre(vehicleWebUiConfig.centre).done()
                // Vehicle audit
               .addMenuItem(makeMenuItemTitle(vehicle_a3t_config.auditType())).description(makeMenuItemDesc(vehicle_a3t_config.auditType())).centre(vehicle_a3t_config.centre()).done()
    ...
  }
}
```

### Embedded centres for audit types

1. Following the established procedure of creating a compound master/centre, via the TG plugin,
   create one for the audited entity `Vehicle`, choosing the corresponding synthetic audit-entity
   type `ReVehicle_a3t` as a detail entity with a centre.

2. Adjust the generated code.

   * `OpenVehicleMasterActionDao`: refactor.

     Adjust the usage of the synthetic audit-entity's meta-model by specifying property `auditedEntity`.

   * `ReVehicle_a3t_Producer`: remove.

     Producers for synthetic audit-entities are of no use, as audit records cannot be created by
     users, and therefore there are no entity masters for audit types.

   * `MiVehicleMaster_ReVehicle_a3t`: remove.

     All necessary Mi-types for audit types are generated at runtime.

   * Replace the generated definition of an embedded centre by a call to `injector.getInstance(AuditWebUiConfigFactory.class).createEmbeddedCentre(Vehicle.class)`.

     The platform takes care of embedded centres for audit types by generating them at runtime.

The resulting Web UI configuration should look as follows (snippet includes only essential parts):

```java
public class VehicleWebUiConfig {

    private final Injector injector;
    ...
    public final EntityMaster<OpenVehicleMasterAction> compoundMaster;

    private VehicleWebUiConfig(final Injector injector, final IWebUiBuilder builder) {
        ...
        
        compoundMaster = CompoundMasterBuilder.<Vehicle, OpenVehicleMasterAction>create(injector, builder)
                // Main master
                .forEntity(OpenVehicleMasterAction.class)
                .withProducer(OpenVehicleMasterActionProducer.class)
                .addMenuItem(VehicleMaster_OpenMain_MenuItem.class)
                    .icon("icons:picture-in-picture")
                    .shortDesc(OpenVehicleMasterAction.MAIN)
                    .longDesc(Vehicle.ENTITY_TITLE + " main")
                    .withView(createVehicleMaster())
                .also()
                // Audit centre
                .addMenuItem(VehicleMaster_OpenReVehicle_a3t_MenuItem.class)
                    .icon("icons:view-module")
                    .shortDesc(OpenVehicleMasterAction.REVEHICLE_A3TS)
                    .longDesc(Vehicle.ENTITY_TITLE + " " + OpenVehicleMasterAction.REVEHICLE_A3TS)
                    .withView(injector.getInstance(AuditWebUiConfigFactory.class)
                                      .createEmbeddedCentre(Vehicle.class))
                .done();
        builder.register(compoundMaster);
    }

    ...
}
```

## Customisation

### Security Tokens

Security tokens for audit types are generated at runtime.
They are generated only for synthetic audit-entity types.

Application developers can customise the token generation process by implementing a custom
`ISecurityTokenProvider` which should extend `SecurityTokenProvider`. The latter provides methods
that can be overriden for the purpose of customisation.

