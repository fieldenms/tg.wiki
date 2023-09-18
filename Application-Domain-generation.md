# Application Domain generation

## Abstract
This document describes the configuration and usage of annotation processing for the generation of Application Domain.

`ApplicationDomain` is an application-specific class used to register all domain entity types.
In the past the maintenance of this class was partly automated by a TG Eclipse plugin that extended it
with new domain types upon the creation of a new entity type. Modifications to existing entity types,
however, required manual intervention, which is tedious and error-prone.

The `ApplicationDomainProcessor` assists the developer by taking full responsibility for `ApplicationDomain`,
generating and maintaining it either incrementally or *from scratch*.

## Initial setup
The processor is packaged alongside other processors in `platform-annotation-processors` project, so
the inital setup steps are identical to those described in [MetaModels](MetaModels#initial-setup).
To enable the new processor make sure to include it in your `pom.xml`:
```xml
<plugins>
    <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
            <encoding>UTF-8</encoding>
            <generatedSourcesDirectory>${project.build.directory}/generated-sources/</generatedSourcesDirectory>
            <annotationProcessorPaths>
                <annotationProcessorPath>
                    <groupId>fielden</groupId>
                    <artifactId>platform-annotation-processors</artifactId>
                    <version>${platform.version}</version>
                </annotationProcessorPath>
            </annotationProcessorPaths>
            <annotationProcessors>
                <annotationProcessor>
                  ua.com.fielden.platform.processors.appdomain.ApplicationDomainProcessor
                </annotationProcessor>
                <!-- ---------- YOUR OTHER PROCESSORS ---------- -->
            </annotationProcessors>
        </configuration>
    </plugin>
</plugins>
```

To be able to use annotations that can control the processor (explained below), it is required to declare a dependency:
```xml
<dependency>
    <groupId>fielden</groupId>
    <artifactId>platform-annotation-processors</artifactId>
    <version>${platform.version}</version>
</dependency>
```

To make the transition from a manual `ApplicationDomain` seemless, the generated source must reside in the same package.
So it's required to tell the processor about the project's top level package (i.e., the one which was specified during project generation with a maven archetype)
by passing the `package` option to it. By default, value `fielden` is used, so the generated `ApplicationDomain` ends up in `fielden.config`.

[[Application-Domain-generation-images/00-package-option.png]]

## Registration of 3rd-party entities
3rd-party (external) entities are those that come from dependencies. Since an annotation processor sees only the source elements
defined in the project, external entities to be registered need to be specified explicitly in a designated application-level class
that must be annotated with `@ExtendApplicationDomain`. This annotation, in turn, can be used to specify a list of external entity types
that should be registered. An example follows.

```java
@ExtendApplicationDomain(entities = {
    @RegisterEntity(JobEventKind.class),
    @RegisterEntity(SomeOtherEntity.class)
    })
public class ApplicationDomainExtension { }
```

An important thing to note is that there can be **at most one** such extension point. This requirement is necessary to guarantee
correct incremental registration/unregistration of external entities.

The name and location of such class is arbitrary, although it is preferable to establish a convention -- use the same package as for the `ApplicationDomain`.

## Skipping entity registration
In some cases it might be desirable to forcibly prevent a domain entity type from being registered.
To accomplish this, annotation `@SkipEntityRegistration` should be used. An example follows:

```java
@KeyType(String.class)
@MapEntityTo
@SkipEntityRegistration
public class ExampleEntity extends AbstractEntity<String> { ... }
```

## Renaming entity types
Renaming of java sources by means of the IDE's refactoring capabilites should automatically lead to the respective renaming in the generated `ApplicationDomain`.
If, for some reason, automatic renaming is lacking, then full (clean) build should be performed to regenerate `ApplicationDomain` from scratch. 
