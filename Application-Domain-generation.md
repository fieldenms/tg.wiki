# Application Domain generation

## Abstract
This document describes the configuration and usage of annotation processing for the generation of Application Domain.

`ApplicationDomain` is an application-specific class used to register all domain entity types.
In the past the maintenance of this class was partly automated by the TG Eclipse plugin that extended it
with new domain types upon the creation of a new entity type. However, concurrent modification of this file by programmers on different feature branches causes conflicts. Also, creating entities manually (i.e., not with the help of the TG Eclipse plugin) would require manual changes to `ApplicationDomain`.

The `ApplicationDomainProcessor` assists programmers by fully automating creation of the `ApplicationDomain` class at compile time. Automated generation of `ApplicationDomain` also provided a way to enhance `VerifyingProcessor` (`EssentialPropertyVerifier` more specifically) for verifying entity-typed properties to make sure that only registered entity types can be used.

## Initial setup
The processor is packaged alongside other processors in `platform-annotation-processors` project, so
the initial setup steps are identical to those described in [MetaModels](MetaModels#initial-setup).
To enable the new processor make sure to include it in your `pom.xml`:
```xml
<plugins>
    <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
            <encoding>UTF-8</encoding>
            <!-- to enable output of annotation processors -->
            <showWarnings>true</showWarnings>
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
                <!-- YOUR OTHER PROCESSORS -->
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
    <scope>compile</scope>
</dependency>
```

To make the transition from a manual `ApplicationDomain` seemless, the generated one must reside in the same package.
By default `ApplicationDomain` is generated in `fielden.config`, but this behaviour can be customised by specifying the `appDomainPkg` option.

## Registration of 3rd-party entities
**NOTE**: it is unclear whether this mechanism is required as its usage may lead to unexpected consequences. Therefore, to avoid verification errors in rare cases when an unregistered entity type must be used as property type, use [`@SkipVerification`](https://github.com/fieldenms/tg/wiki/Model-verification#skipping-verification).

3rd-party (external) entities are those that come from dependencies. Since an annotation processor's primary inputs are Java sources defined in the project, register external entities to be registered need to be specified explicitly using a designated application-level class that must be annotated with `@ExtendApplicationDomain`. This annotation, in turn, can be used to specify a list of external entity types that should be registered.

```java
@ExtendApplicationDomain(entities = {
    @RegisterEntity(JobEventKind.class),
    @RegisterEntity(SomeOtherEntity.class)
    })
public class ApplicationDomainExtension {}
```

An important thing to note is that there can be **at most one** such extension point. This requirement is necessary to guarantee correct incremental registration/unregistration of external entities.

The name and location of such class is arbitrary, although it is preferable to establish a convention -- use the same package as for `ApplicationDomain`.

## Skipping entity registration
In some cases it might be desirable to forcibly prevent a domain entity type from being registered.
To accomplish this, annotation `@SkipEntityRegistration` should be used. An example follows:

```java
@KeyType(String.class)
@MapEntityTo
@SkipEntityRegistration
public class ExampleEntity extends AbstractEntity<String> { ... }
```

If `ExampleEntity` had been registered prior to being annotated with `@SkipEntityRegistration`, then it will be unregistered upon being processed next time.

## Renaming entity types
Renaming of java sources by means of the IDE's refactoring capabilites should automatically lead to the respective renaming in the generated `ApplicationDomain`.
If, for some reason, automatic renaming is lacking, then full (clean) build should be performed to regenerate `ApplicationDomain` from scratch. 
