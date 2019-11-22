This page describes some possible types of actions that can be perform and how to achieve them.
Here you will learn how to create, add and customize action in different places such as on the standalone or embedded centre, or as tile on main menu. Learn how to created different types of actions: primary, secondary and property action. 

1. [Actions Overview](#actions-overview)
2. [Front Actions](#front-actions)
3. [Top Actions](#top-actions)
4. [Primary Actions](#primary-actions)
5. [Secondary Actions](#secondary-actions)
6. [Property Actions](#property-actions)
7. [Tile Actions](#tile-actions)

# Actions Overview
In TG-based application actions can be located in different places. Actions can be standard or custom.

**Standard functions** include: creation of new instance of entity, editing of existing instance, deletion of existing instance, export of selected entities.
More complex functionality requires creation of the **Custom functions**.
For example, CopyWorkActivityAction - will create copy of work activity and also will link same documents and attachments if user chooses this options; JobPackAction - functional entity that will create for selected work activities a JobPack jasper reports, combine them into one PDF file and will open it for the user to review and print if necessary. 


### Entity New Action
The different approach should be used when adding new action depending on the place it is called from: standalone or embedded centre and what entity master would be evoked: simple or compound. `StandardActions` should be used if action is placed on the standalone centre and utility class `Compound` for embedded centre.

1. To add new entity (that has simple master used for data population) from standalone centre `StandardActions.NEW_ACTION.mkAction(EntityTypeName.class);` should be used. 

This is the most basic new action example. `mkAction` method can be specified with computation or dimensions for master (or both). For new action by default circled plus icon is used. For icon customization it is recommended to use `mkActionWithIcon` method. Also specific pre-action - `mkActionWithPreAction` could be provided.

2. To add new entity (that has simple master used for data population) from  embedded centre `StandardActions.NEW_WITH_MASTER_ACTION.mkAction(EntityTypeName.class);` should be used.
It also can be customized by using `mkActionWithIcon` and `mkActionWithPreAction` methods.

3. To add new entity (that has compound master used for data population) from standalone centre 
 `Compound.openNew(OpenEntityTypeMasterAction.class, "icon-name", "Short desc", "Long desc", MASTER_DIM);` should be used. 

4. To add new entity (that has compound master used for data population) from embedded centre `Compound.openNewWithMaster(OpenEntityTypeMasterAction.class, "icon-name","Short desc", "Long desc", MASTER_DIM);` should be used.

### Entity Edit Action
Similar approach should be used when adding edit action.
1. `StandardActions.EDIT_ACTION.mkAction(EntityTypeName.class);` should be used for entities with simple master.
2. `Compound.openEdit(OpenEntityTypeNameMasterAction.class, "Short desc", "Long desc", MASTER_DIM);` should be used for entities with compound master.
3. For sequential editing of few entities with simple master `StandardActions.SEQUENTIAL_EDIT_ACTION.mkAction(EntityTypeName.class);` should be used. Default icon for editing is represented as pencil icon, but this can be customized.

### Entity Delete Action
The most common delete action is using `StandardActions.DELETE_ACTION.mkAction(EntityTypeName.class);` However, `mkAction` method can be specified with computation. There are also `mkActionWithIcon` and `mkActionWithPreAction` methods that provide more flexibility. Circled minus icon is used as default for delete action.


### Entity Export Action
1. To provide export functionality for selected entities from standalone centre `StandardActions.EXPORT_ACTION.mkAction(EntityTypeName.class);` should be used.
2. To provide export functionality for selected entities from embedded centre `StandardActions.EXPORT_EMBEDDED_CENTRE_ACTION.mkAction(EntityTypeName.class);` should be used.
In both cases additional customization is possible (i.e. computation, pre-action, icon).

### Custom Action
For creation an action with different from described before functionality it is needed to have Functional Entity. Once it was created and required functionality implemented, `EntityActionBuilder` would be useful for creation an action.

For example:
 
```java
final EntityActionConfig action = EntityActionBuilder.action(FunctionalEntityType.class)
                .withContext(context().withSelectedEntities().build())
                .icon("icons:icon")
                .withStyle("color:#0288D4")
                .shortDesc("Action Description")
                .longDesc("More Specific Action Description")
                .build();
```
The action above can be created with less or more parameters specified, i. e. we can omit `.withStyle` and `.longDesc` and simply write something like this:

```java
final EntityActionConfig action = EntityActionBuilder.action(FunctionalEntityType.class)
                .withContext(context().withSelectedEntities().build())
                .icon("icons:icon")
                .shortDesc("Action Description")
                .build();
```

Or, for example, if we need a post action (in this case to clear selected items in centre after successful action execution).
```java
final EntityActionConfig action = EntityActionBuilder.action(FunctionalEntityType.class)
                .withContext(context().withSelectedEntities().build())
                .postActionSuccess(() -> new JsCode("self.$.egi.clearPageSelection(); \n"))
                .icon("icons:icon")
                .shortDesc("Action Description")
                .build();
```
But, in the other hand, some parts, as like `.withContext` can not be skipped.
In the example above, context contains selected entities, but, depends on action purpose, it can be different.
For example:
* `.withSelectedEntities()` — for top actions which require selected entities;
* `.withCurrentEntity()` — for primary or secondary actions, or if top action requires exactly one selected entity;
* `.withMasterEntity()` — for actions located in embedded centre/master;
* `.withSelectionCrit()` — can be used for different actions to provide access to a centre selection criteria.

If action requires computation it should be added through context as well, i.e.:
```java
final EntityActionConfig action = EntityActionBuilder.action(FunctionalEntityType.class)
                .withContext(context().withSelectedEntities().withComputation((entity, context) -> CENTRE_COMPUTATION).build())
                .icon("icons:icon")
                .shortDesc("Action Description")
                .build();
```
# Front Actions
[[actions_wiki_images/front.png]]

Front actions are located on the left top corner of centre selection criteria, as it is shown on the image before. During centre creation they should be specified firs. Here is an example:
```java
final EntityActionConfig standardNewAction = StandardActions.NEW_ACTION.mkAction(EntityTypeName.class);

final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                .addFrontAction(standardNewAction)
               
                ...
             
```
# Top Actions
[[actions_wiki_images/top.png]]

Top actions are located in the left top corner of the centre view. They can be specified exactly after front actions or first.
```java
final EntityActionConfig standardNewAction = StandardActions.NEW_ACTION.mkAction(EntityTypeName.class);

final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                .addFrontAction(standardNewAction)
                .addTopAction(standardNewAction)
                ...
             
```
Or, in case if front actions were skipped
```java
final EntityActionConfig standardNewAction = StandardActions.NEW_ACTION.mkAction(EntityTypeName.class);

final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                .addTopAction(standardNewAction)
                ...
             
```
# Primary Actions
[[actions_wiki_images/primary.png]]

These actions are located in the beginning of an entity instance line in a centre view, after a checkbox. They should be specified almost in the end of centre creation, after adding criteria and properties. Primary actions can be skipped if not required. And here is an example:

```java
final EntityActionConfig standardEditAction = StandardActions.EDIT_ACTION.mkAction(EntityTypeName.class);

final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                .addCrit("this").asMulti().autocompleter(EntityTypeName.class).also()
                .addCrit("status").asMulti().autocompleter(EntityStatus.class).also()
                ...
                .addProp("this").order(1).desc().width(92)
                    .withSummary("total_count_", "COUNT(SELF)", "Count:The total number of matching ETs").also()
                .addProp("status").minWidth(110).also()
                ...
                .addPrimaryAction(standardEditAction)
                .build();

        return new EntityCentre<>(MiEntityTypeName.class, EntityTypeName.class.getSimpleName(), ecc, injector, null);
```
# Secondary Actions
[[actions_wiki_images/secondary.png]]

Secondary actions take their place, similarly to primary actions, on an entity instance line in a centre view but at the end of. They can be added after primary (required in this case) or skipped, for example:

```java
final EntityActionConfig standardEditAction = StandardActions.EDIT_ACTION.mkAction(EntityTypeName.class);
final EntityActionConfig customAction = EntityActionBuilder.action(FunctionalEntityType.class)
                .withContext(context().withCurrentEntity().build())
                .icon("icons:icon")
                .shortDesc("Action Description")
                .build();

final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                ...
                .addPrimaryAction(standardEditAction).also()
                .addSecondaryAction(customAction)
                .build();

return new EntityCentre<>(MiEntityTypeName.class, EntityTypeName.class.getSimpleName(), ecc, injector, null);
```
# Property Actions
There are two different types of property actions, depends on their lactation: in master, near some editor (first image below) or on-click action in centre column (second image below).
[[actions_wiki_images/property1.png]]

First one should be specified during adding some property editor to a master, for example:
```java
final EntityActionConfig customAction = EntityActionBuilder.action(FunctionalEntityType.class)
                .withContext(context().withCurrentEntity().build())
                .icon("icons:icon")
                .shortDesc("Action Description")
                .build();

final IMaster<EntityTypeName> masterConfig = new SimpleMasterBuilder<EntityTypeName>().forEntity(EntityTypeName.class)
                .addProp("key").asSinglelineText().withAction(customAction).also()
                ...
                .done();

return new EntityMaster<>(EntityTypeName.class, masterConfig, injector);
```

[[actions_wiki_images/property2.png]]

Property action in a centre should be specified during adding a new column, just like that:
```java
final EntityActionConfig standardEditAction = StandardActions.EDIT_ACTION.mkAction(EntityTypeName.class);

final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                .addProp("this").order(1).desc().width(92)
                    .withSummary("total_count_", "COUNT(SELF)", "Count:The total number of matching ETs")
                    .withAction(standardEditAction).also()
                .addProp("status").minWidth(110).also()
                ...
                .build();

        return new EntityCentre<>(MiEntityTypeName.class, EntityTypeName.class.getSimpleName(), ecc, injector, null);
```

Or like an action supplier. It is an action to open entity master for specific entity instance (the one in the column which was clicked on). No need to create edit action in this case, but this master has to be registered before to be able to use it, for example:

```java
final EntityCentreConfig<EntityTypeName> ecc = EntityCentreBuilder.centreFor(EntityTypeName.class)
                .addProp("this").order(1).desc().width(92)
                    .withSummary("total_count_", "COUNT(SELF)", "Count:The total number of matching ETs").also()
                .addProp("status").minWidth(110) .withActionSupplier(builder.getOpenMasterAction(StatusEntity.class)).also()
                ...
                .build();

        return new EntityCentre<>(MiEntityTypeName.class, EntityTypeName.class.getSimpleName(), ecc, injector, null);
```

# Tile Actions
[[actions_wiki_images/tile.png]]

Tile actions are located on the main menu directly. They should be added during app-specific `IWebApp` implementation to some module tile (left top corner, as on the image before), for example:
```java
  @Override
    public void initConfiguration() {
        super.initConfiguration();
        ...
        final EntityTypeWebUiConfig entityTypeWebUiConfig = EntityTypeWebUiConfig.register(injector(), builder);
        configMobileMainMenu()
            .addModule(Modules.TILE1.title)
                .description(Modules.TILE1.desc)
                .withAction(entityTypeWebUiConfig.newAction)
                .icon("menu:tile1")
                ...
             .done()
             ...
``` 