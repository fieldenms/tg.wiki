This document is a guide to using the **RichText data migration tool**.

The tool's purpose is to automate some parts of the data migration process specifically for RichText data.
Scenarios in which the tool is applicable:
* An entity property changes type from `String` to `RichText`.
* An entity property of type `String` is replaced by a property of type `RichText`.

The tool, given the description of a data migration, generates SQL that performs the migration.

The tool is designed for the blue/green deployment strategy, and generates SQL scripts that suppport each deployment stage.

The tool is represented by Java class `ua.com.fielden.platform.data.StringToRichTextMigration` located in the `platform-db-evolution` module.
The documentation of this class contains further details about its operation.

The intended usage of the tool is similar to the usage of the established `GenDdl` tool: an application-specific class should be created with a `main` method that instantiates the tool via an injector.

> [!IMPORTANT]  
> Make sure that the application Maven module used to launch the tool depends on `platform-db-evolution`, since this is where the tool itself is located.

The following example uses the tool to replace property `WorkActivity.desc : String` with `WorkActivity.note : RichText`.

```java
package fielden.dev_mod.util;

import fielden.work.WorkActivity;
import org.apache.logging.log4j.Logger;
import ua.com.fielden.platform.data.StringToRichTextMigration;

import java.io.FileInputStream;
import java.util.Properties;

import static org.apache.logging.log4j.LogManager.getLogger;

public class TgAirStringToRichTextMigration {

    private static final Logger LOGGER = getLogger();

    public static void main(String[] args)
            throws Exception
    {
        LOGGER.info("Initialising ...");
        final String configFileName = args.length == 1 ? args[0] : "src/main/resources/application.properties";
        final Properties props = new Properties();
        try (final FileInputStream in = new FileInputStream(configFileName)) {
            props.load(in);
        }

        final var config = new DataPopulationConfig(props);

        LOGGER.info("Running the RichText data migration tool.");
        final var tool = config.getInstance(StringToRichTextMigration.class);
        final var sql = tool.migrateToNewProperty(WorkActivity.class, "desc", "note")
                            .generateSql();
        System.out.println(sql);
    }

}
```

To futher understand the tool's operation and the kinds of input it accepts, please refer to its JavaDoc.
