This page describes all actions what can be used in application: how to create, add and customize.

1. [Actions Overview](#actions-overview)
2. [Front Actions](#front-actions)
3. [Top Actions](#top-actions)
4. [Primary Actions](#primary-actions)
5. [Secondary Actions](#secondary-actions)
6. [Property Actions](#property-actions)
7. [Tile Actions](#tile-actions)

# Actions Overview
In TG-based application actions can have different locations and functions. Depends on what some action should do, there are two ways for it creation: using `StandardActions` or implement custom entity action.

`StandardActions` can be used for different entities creation, editing, deletion or exporting. But they are relevant only for entities with simple master. For compound master entities exists utility class `Compound`. 

### Entity New Action
There are a few cases of new entity creation.

1. `StandardActions.NEW_ACTION.mkAction(EntityTypeName.class);` 

    This is the most simpler new action example. If needed, `mkAction` method here can be specified with 
    computation or dimensions for master (or both). For new action by default is used circled plus icon. For 
    icon customization it is recommended to use `mkActionWithIcon` method and for using specific preaction -- 
    `mkActionWithPreAction`.

2. `StandardActions.NEW_WITH_MASTER_ACTION.mkAction(EntityTypeName.class);`
    
    For creation new entities from embedded centre it is required to use new with master action. It can be 
    customized similar to new action and there are also `mkActionWithIcon` and `mkActionWithPreAction` methods.

3. `Compound.openNew(OpenEntityTypeMasterAction.class, "icon-name", "Short desc", "Long desc", MASTER_DIM);`

    This is an example for creation new entity with compound master.

4. `Compound.openNewWithMaster(OpenEntityTypeMasterAction.class, "icon-name","Short desc", "Long desc", MASTER_DIM);` 

    And new entity with compound master from embedded centre.

### Entity Edit Action

Entity Edit Action is similar to New Action. And there are also few cases.
1. `StandardActions.EDIT_ACTION.mkAction(EntityTypeName.class);`

    For entities with simple master.
2. `Compound.openEdit(OpenEntityTypeNameMasterAction.class, "Short desc", "Long desc", MASTER_DIM);`

     For entities with compound master.
3. `StandardActions.SEQUENTIAL_EDIT_ACTION.mkAction(EntityTypeName.class);`

     For editing few entities with simple master.
     For edit action by default is used pencil icon, but it can be customized similarly to new activation. 
# Front Actions

# Top Actions

# Primary Actions

# Secondary Actions

# Property Actions

# Tile Actions