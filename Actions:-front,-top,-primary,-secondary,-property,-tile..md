This page describes some possible types of actions that can be perform. Here you will learn how to create, add and customize action in different places such as on the simple, embedded centre or tile on main menu. Learn how to created different types of actions: primary, secondary and property action. 

1. [Actions Overview](#actions-overview)
2. [Front Actions](#front-actions)
3. [Top Actions](#top-actions)
4. [Primary Actions](#primary-actions)
5. [Secondary Actions](#secondary-actions)
6. [Property Actions](#property-actions)
7. [Tile Actions](#tile-actions)

# Actions Overview
In TG-based application actions can be located in different locations. They can have standard or custom functions.

**Standard functions** include: create new instance of entity, edit existing instance, delete existing instance, export.
More complex functionality requires creation of the **custom functions**.
For example, CopyWorkActivityAction - will create copy of work activity and also will link same documents and attachments is user chooses this options; JobPackAction - functional entity that will create for selected work activities a JobPack jasper reports,combine them into one PDF file and will open it for the user to review and print if necessary. 
  
Depends on what some action should do, there are two ways for their creation: using `StandardActions` or implement custom entity action.

`StandardActions` can be used for different entities creation, editing, deletion or exporting. But they are relevant only for entities with simple master. For compound master entities exists utility class `Compound`.

### Entity New Action
1. `StandardActions.NEW_ACTION.mkAction(EntityTypeName.class);` This is the most simpler new action example. If needed, `mkAction` method here can be specified with computation or dimensions for master (or both). For new action by default circled plus icon is used. For icon customization it is recommended to use `mkActionWithIcon` method and for using specific pre-action -- `mkActionWithPreAction`.

2. `StandardActions.NEW_WITH_MASTER_ACTION.mkAction(EntityTypeName.class);` For creation new entities from embedded centre it is required to use new with master action. It can be customized similar to new action and there are also `mkActionWithIcon` and `mkActionWithPreAction` methods.

3. `Compound.openNew(OpenEntityTypeMasterAction.class, "icon-name", "Short desc", "Long desc", MASTER_DIM);` This is an example for creation new entity with compound master.

4. `Compound.openNewWithMaster(OpenEntityTypeMasterAction.class, "icon-name","Short desc", "Long desc", MASTER_DIM);` And new entity with compound master from embedded centre.

### Entity Edit Action

1. `StandardActions.EDIT_ACTION.mkAction(EntityTypeName.class);`For entities with simple master.
2. `Compound.openEdit(OpenEntityTypeNameMasterAction.class, "Short desc", "Long desc", MASTER_DIM);` For entities with compound master.
3. `StandardActions.SEQUENTIAL_EDIT_ACTION.mkAction(EntityTypeName.class);` For editing few entities with simple master. For edit action by default is used pencil icon, but it can be customized similarly to new action.

### Entity Delete Action
1. `StandardActions.DELETE_ACTION.mkAction(EntityTypeName.class);` This is the way to create the most common delete action, but `mkAction` method here can be specified with computation. There are also `mkActionWithIcon` and `mkActionWithPreAction` methods. For delete action by default is used circled minus icon.


### Entity Export Action
1. `StandardActions.EXPORT_ACTION.mkAction(EntityTypeName.class);` This action is for exporting entities from stand alone centres.
2. `StandardActions.EXPORT_EMBEDDED_CENTRE_ACTION.mkAction(EntityTypeName.class);` This action is for exporting entities from embedded into compound master centres.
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