# Context composition and decomposition

## Contents

1. [Context as execution environment](#context-as-execution-environment)
2. [Simple functional actions on centres](#simple-functional-actions-on-centres)
3. [Simple functional actions on masters](#simple-functional-actions-on-masters)
4. [Drill-down details (embedded centres with query enhancers)](#drill-down-details-embedded-centres-with-query-enhancers)

-----------------------------------------------------------------------------
## Context as execution environment

Context represents environment in which action executes. Let's take a look at some simplistic examples of where environment could be helpful and where it does not matter.

Consider an open master for entity `Work Activity` (number `280998`) with properties `Rotable` (`83200 00360`) and `Location / Subsystem` (`SK MLAT`). Let's define simple action on that master that shows all related work activities. We can relate work activities through `Work Activity`'s `Rotable`. That means that we show all work activities that has the same `Rotable` as the `Work Activity` on which the action has been performed (in our case `83200 00360`). In this case the context would be represented as a pair of `Work Activity` `280998` (**master entity**) itself and its `Rotable` `83200 00360` property (**chosen property**). Also we can relate work activities through `Work Activity`'s `Location / Subsystem` `SK MLAT` using the same action and the context will consist of `Work Activity` `280998` itself and its `Location / Subsystem` `SK MLAT` property in particular.

And what about the action that creates child work activity? This action just open a dialog to create new `Work Activity` and fills in `Parent Work Activity` property with the value `280998`. The context of such action will be represented as the `Work Activity` `280998` (**master entity**) from which child work activity should be created.

Creating work activity that do not depend on any other work activity (top action in `Work Activity` centre)? This action wouldn't have any context needed - it will be empty.

For the cases where actions are placed on top of `Work Activity` centre's EGI we might need selected EGI work activities to perform action against them. But, if none selected, we might need selection criteria parameters to be able to perform action against every instance matching selection criteria. The action to close work activities can be an example for this. Here both **selected entities** and **selection criteria** will be needed to compose the context of the action.

These trivial examples show that action execution depends on some environment around it and we name it *execution context*. It is very important to understand how it can be defined and used properly. Let's start from simplest centre actions requiring context.

-----------------------------------------------------------------------------
## Simple functional actions on centres

When creating new action's context configuration simply use `EntityCentreContextSelector.context` static method like this:

```java
...
import static ua.com.fielden.platform.web.centre.api.actions.impl.EntityActionBuilder.action;
import static ua.com.fielden.platform.web.centre.api.context.impl.EntityCentreContextSelector.context;

...
final EntityActionConfig closeWaAction = action(CloseWorkActivityAction.class)
        .withContext(context().withSelectionCrit().withSelectedEntities().build())
        . ...
        .build();

...
final EntityCentreConfig<WorkActivity> centreConfig = EntityCentreBuilder.centreFor(WorkActivity.class)
        ...
        .addTopAction(closeWaAction).also()
        ...
```
Composing of context configuration is done using chaining of `.with...()` calls that adds **master entity**, **selected entities** / **current entity**, **selection criteria**, **chosen property** and / or **computation**. Note that we only add the necessary parts. All parts that are not applicable (e.g. **selection criteria** on master's actions) or just not required should not be added to context configuration. This is to reduce the data transmitted / marshalled during action execution. In the end context configuration should be concluded with `.build()` call.

`CloseWorkActivityAction` requires both **selected entities** and **selection criteria** of the centre. The action closes those work activities that are selected in EGI if any. Otherwise all work activities matching **selection criteria** will be closed by the action. However, we give user the choice of whether `Close selected?` or `Close all?`, but automatically suggest `Close selected?` if there are at least one selected entity. Let's start by differentiating both situations in functional action definition.

```java
/**
 * Action to close many work activities at once.
 */
@EntityTitle("Close Work Activities")
@KeyType(NoKey.class)
@CompanionObject(ICloseWorkActivityAction.class)
public class CloseWorkActivityAction extends AbstractFunctionalEntityWithCentreContext<NoKey> {

    @IsProperty
    @Title(value = "Close all?", desc = "Close all work activities that match the selection criteria and appear in the centre?")
    // warn user if too many work activities is about to be closing:
    @BeforeChange(@Handler(CloseWorkActivityActionCloseAllValidator.class))
    // toggle 'closeSelected' after toggling 'closeAll':
    @AfterChange(CloseWorkActivityActionCloseAllSelectedDefiner.class)
    private boolean closeAll = false;

    @IsProperty
    @Title(value = "Close selected?", desc = "Close only explicitly selected work activities?")
    // prohibit closing of selected WAs if there are no selected entities in EGI:
    @BeforeChange(@Handler(CloseWorkActivityActionCloseSelectedValidator.class))
    // toggle 'closeAll' after toggling 'closeSelected':
    @AfterChange(CloseWorkActivityActionCloseAllSelectedDefiner.class)
    private boolean closeSelected = false;

    @IsProperty(Long.class)
    @Title(value = "Selected Entity IDs", desc = "IDs of selected in EGI entities")
    private final Set<Long> selectedEntityIds = new HashSet<>();

    @IsProperty
    @Title(value = "Context Holder", desc = "Object for selection criteria entity restoration to run centre query")
    private CentreContextHolder contextHolder;
    ...
```

Functional entity is produced with the access to execution context. This is the first stage in entity lifecycle and it concludes with entity master appearing to user. We shall present the master with two mutually exclusive checkboxes `Close selected?` and `Close all?`. How do we define which checkbox to be selected?

```java
/**
 * A producer for new instances of entity {@link CloseWorkActivityAction}.
 */
public class CloseWorkActivityActionProducer extends DefaultEntityProducerWithContext<CloseWorkActivityAction> {
    @Inject
    public CloseWorkActivityActionProducer(final EntityFactory factory, final ICompanionObjectFinder coFinder) {
        super(factory, CloseWorkActivityAction.class, coFinder);
    }

    @Override
    protected CloseWorkActivityAction provideDefaultValues(final CloseWorkActivityAction entity) {
        if (contextNotEmpty()) {            
            // take selectionCrit's context holder and initialise functional entity's corresponding property
            entity.setCentreContextHolder(selectionCrit().centreContextHolder());
            if (selectedEntitiesNotEmpty()) {
                // store IDs of selected entities if there are any
                entity.setSelectedEntityIds(selectedEntityIds());
                // check `Close selected?` checkbox by default
                entity.setCloseSelected(true);
            } else {
                // check `Close All?` checkbox by default
                entity.setCloseAll(true);
            }
        }
        // the context is not present only if Cancel button is being tapped on action master -- no properties should be initialised
        return entity;
    }
}
```

We provide initial values for functional entity properties inside producer. Please note that producer is used not only when entity master opens, but also when `Cancel` button is being tapped -- this usually leads to functional entity master closing. In this case the context will be empty and there is no need to initialise any properties.

We know that **selection criteria** and **selected entities** are included into context configuration. If **selected entities** are not empty, `Close selected?` checkbox gets selected and IDs get captured into functional entity. Otherwise `Close all?` checkbox gets selected. This choice however provides only a suggestion and can be changed by the user. For example, if there is at least one **selected entity** the user still can select `Close all?` checkbox to run centre query and close all matching work activities. That is why we set context holder (`entity.setCentreContextHolder(selectionCrit().centreContextHolder());`) to be able to restore selection criteria entity and run centre's query in companion's `save` method.

```java
/**
 * DAO implementation for companion object {@link ICloseWorkActivityAction}.
 */
@EntityType(CloseWorkActivityAction.class)
public class CloseWorkActivityActionDao extends CommonEntityDao<CloseWorkActivityAction> implements ICloseWorkActivityAction {
    private final ICriteriaEntityRestorer criteriaEntityRestorer;

    @Inject
    public CloseWorkActivityActionDao(final IFilter filter, final ICriteriaEntityRestorer criteriaEntityRestorer) {
        super(filter);
        this.criteriaEntityRestorer = criteriaEntityRestorer;
    }

    @Override
    @SessionRequired
    public CloseWorkActivityAction save(final CloseWorkActivityAction entity) {
        final EntityResultQueryModel<WorkActivity> query;
        if (entity.isCloseAll()) {
            query = select(WorkActivity.class).where().prop("id").in() // query based on selection crit
                    .model(
                        criteriaEntityRestorer.restoreCriteriaEntity(entity.getCentreContextHolder())
                        .createQuery().model()
                    ).model();
        } else {
            query = select(WorkActivity.class).where().prop("id").in() // query based on selected entities
                    .values(
                        entity.getSelectedEntityIds().toArray()
                    ).model();
        }

        final fetch<WorkActivity> waFetch = co$WorkActivity.getFetchProvider().fetchModel(); // fetch model 
        final WorkActivityStatus statusC = co(WorkActivityStatus.class).findByKey(FixedStatuses.C); // 'closed status'
        try (final Stream<WorkActivity> stream = co$WorkActivity.stream(from(query).with(waFetch).model())) {
            stream.forEach(wa -> { // stream work activities not to blow up heap for large numbers of entities
                wa.setStatus(statusC);
                if (wa.isValid().isSuccessful()) {
                    co$WorkActivity.save(wa);
                }
            });
        });
        return super.save(entity);
   }
```

The pattern is simple -- use producer to initialise values in functional entity from its execution context. Then use captured values inside companion object's `save` method.

-----------------------------------------------------------------------------
## Simple functional actions on masters

Consider another example of action that populates description of `Esc Entry` entity from its related `Work Activity` entity (or, to be more precise, from its `Work Activity Detail` associations). This is to automate ability to add WA-related description for `Esc Entry` in case if there is no specific description to be provided.

`Esc Entry` represents `Electrical Safety Certificate` entry form. Every certificate entry relates to some concrete `Work Actity` for which the electrical certificate is required. This is directly expressed in `EscEntry` entity having `Work Activity`-typed property as a composite key member:

```java
public class EscEntry extends AbstractPersistentEntity<DynamicEntityKey> implements IEscEntry {
    @IsProperty
    @Title("Work Activity")
    @MapTo
    @CompositeKeyMember(1)
    @Readonly
    @Final
    private WorkActivity workActivity;
    
    ...
    @IsProperty
    @MapTo
    @Title("Description of work")
    private String workDesc;
```

We define the action to be placed on `Esc Entry` master near property `Description of work` like this:

```java
...
final EntityActionConfig importWorkDescAction = action(ImportWorkDescAction.class)
        .withContext(context().withMasterEntity().build())
        .postActionSuccess(() -> new JsCode("self.setEditorValue4Property('workDesc', functionalEntity, 'workDesc');"))
        . ...
        .build();

...
final IMaster<EscEntry> masterConfig = new SimpleMasterBuilder<EscEntry>().forEntity(EscEntry.class)
        ...
        .addProp("workDesc").asMultilineText().withAction(importWorkDescAction).also()
        ...
```

Note **master entity** part of the context configuration. This represents the master entity on which the action is placed (and actions upon) and in our case it is represented by `Esc Entry` entity. The action is provided into `Esc Entry` master configuration by means of associating it to `Description of work` (`workDesc`) property.
If we have `Esc Entry` then we can use its `Work Activity` property to find appropriate `Work Activity Detail` associations.

It's worthwhile to explain the post-action: `self.setEditorValue4Property('workDesc', functionalEntity, 'workDesc');`. Basically it sets the value for `workDesc` property editor of `Esc Entry` master with the value from `workDesc` property of `ImportWorkDescAction` functional entity (without saving).

Let's define `Description of work` (`workDesc`) property in the functional entity to store collected description.

```java
/**
 * Action entity used to collect all related WorkActivityDetail descriptions and assign it to EscEntry.workDesc.
 */
@KeyType(NoKey.class)
@CompanionObject(IImportWorkDescAction.class)
public class ImportWorkDescAction extends AbstractFunctionalEntityWithCentreContext<NoKey> {

    @IsProperty
    @Title(value = "Work Desc", desc = "Collected Work Desc from related Work Activity details")
    private String workDesc;
    ...
```

Does the user need to change the description populated from work activity details during action execution? In other words, is there a need to open special action master and directly change `Description of work`? Fortunately, no -- we can design the action just to replace the contents of `EscEntry.workDesc` property by new one and to make it modified. After the action completes, `EscEntry.workDesc` property can be directly changed after action execution.

So, we can use is *No-UI Action* pattern. We build *No-UI Action* master in a following way:

```java
import static ua.com.fielden.platform.web.view.master.EntityMaster.noUiFunctionalMaster;
...

    /**
     * Creates no-UI master for {@link ImportWorkDescAction}.
     */
    private EntityMaster<ImportWorkDescAction> createMaster(final Injector injector) {
        return noUiFunctionalMaster(ImportWorkDescAction.class, ImportWorkDescActionProducer.class, injector);
    }
```

And then producer can contain all the necessary action logic ...

```java
public class ImportWorkDescActionProducer extends DefaultEntityProducerWithContext<ImportWorkDescAction> {
    ... /* standard constructor here */

    @Override
    protected ImportWorkDescAction provideDefaultValues(final ImportWorkDescAction entity) {
        if (contextNotEmpty()) {
            final EscEntry masterEntity = masterEntity(EscEntry.class); // we know exact type here
            final IWorkActivityDetail coWorkActivityDetail = co(WorkActivityDetail.class);
            entity.setWorkDesc(coWorkActivityDetail.collectComments(masterEntity.getWorkActivity().getId()));
        }
        return super.provideDefaultValues(entity);
    }
}
```

... and companion object can be empty:

```java
@EntityType(ImportWorkDescAction.class)
public class ImportWorkDescActionDao extends CommonEntityDao<ImportWorkDescAction> implements IImportWorkDescAction {
    @Inject
    public ImportWorkDescActionDao(final IFilter filter) {
        super(filter);
    }
}
```

We have used **master entity** part of the context for the action defined on entity master. This essential part can be combined with **chosen property** or **computation**. No other parts are applicable.

-----------------------------------------------------------------------------
## Drill-down details (embedded centres with query enhancers)

**Master entity** part of the context has been used in previous section to demonstrate how to build contextual dependent action on entity master. Let's now consider embedded centre with results that depend on some intrinsic conditions outside of selection criteria scope.

For example we can show `Work Activity Details` for some concrete `Work Activity` instance or its related `Work Activities` based on some property (e.g. `Rotable`). These situations are modelled through *embedded centre* pattern. Let's define simple action and associate it with four properties on `Work Activity` master.

```java
...
final EntityActionConfig displayRelatedOpenWa = action(OpenRelatedWorkActivitiesAction.class)
        .withContext(context().withMasterEntity().build())
        . ...
        .build();

...
final IMaster<WorkActivity> masterConfig = new SimpleMasterBuilder<WorkActivity>().forEntity(WorkActivity.class)
        ...
        .addProp("service").asAutocompleter()
                .withAction(displayRelatedOpenWa).also() 
        .addProp("locationSubsystem").asAutocompleter()
                .withAction(displayRelatedOpenWa).also()
        .addProp("rotablePart").asAutocompleter()
                .withAction(displayRelatedOpenWa).also()
        .addProp("rotable").asAutocompleter()
                .withAction(displayRelatedOpenWa).also()
        ...
```

The action will be empty as well as its companion. Please note that producer will be empty too, so there is no need create it at all.

```java
/**
 * Action entity used to show list of all related open Work Activities with the same Location/Subsystem, Service, Rotable Part or Rotable as current WA.
 */
@KeyType(NoKey.class)
@CompanionObject(IOpenRelatedWorkActivitiesAction.class)
public class OpenRelatedWorkActivitiesAction extends AbstractFunctionalEntityWithCentreContext<NoKey> {
}
```

```java
@EntityType(OpenRelatedWorkActivitiesAction.class)
public class OpenRelatedWorkActivitiesActionDao extends CommonEntityDao<OpenRelatedWorkActivitiesAction> implements IOpenRelatedWorkActivitiesAction {
    @Inject
    public OpenRelatedWorkActivitiesActionDao(final IFilter filter) {
        super(filter);
    }
}
```

So then we define *Action* master with *embedded centre* in a following way ...

```java
import ua.com.fielden.platform.web.view.master.api.with_centre.impl.MasterWithCentreBuilder;
...

    /**
     * Creates master with embedded centre for {@link OpenRelatedWorkActivitiesAction}.
     */
    private EntityMaster<OpenRelatedWorkActivitiesAction> createMaster(final Injector injector) {
        return new EntityMaster<OpenRelatedWorkActivitiesAction>(
            OpenRelatedWorkActivitiesAction.class,
            new MasterWithCentreBuilder<OpenRelatedWorkActivitiesAction>()
                .forEntityWithSaveOnActivate(OpenRelatedWorkActivitiesAction.class)
                .withCentre(createRelatedOpenWorkActivitiesCentre()).done(),
            injector
        );
    }
```

... where `createRelatedOpenWorkActivitiesCentre` is defined like this: 

```java
    private EntityCentre<WorkActivity> createRelatedOpenWorkActivitiesCentre() {
        ...
        final EntityCentreConfig<WorkActivity> centreConfig = EntityCentreBuilder.centreFor(WorkActivity.class)
            .runAutomatically() // is needed to make the centre properly autorunnable
            . ...
            .setQueryEnhancer(RelatedOpenWACentreQueryEnhancer.class, context().withMasterEntity().build())
            .build();
        return new EntityCentre<>(MiRelatedOpenWorkActivities.class, "MiRelatedOpenWorkActivities", centreConfig, injector, null);
    }
```

And now we have `query enhancer` to define how the centre relates to its context. Note that we include **master entity** part for query enhancer context. What entity would it be? That's right! It will be `OpenRelatedWorkActivitiesAction` containing embedded centre! And if you recall what was the context for `OpenRelatedWorkActivitiesAction` entity itself, it indeed has its own **master entity** of type `Work Activity`. So we have defined our first nested context!

Okay, but how can we get `Work Activity` from that nested context inside *query enhancer*? Let's have a look how we can do this:

```java
import static ua.com.fielden.platform.entity.IContextDecomposer.decompose;
...

    private static class RelatedOpenWACentreQueryEnhancer implements IQueryEnhancer<WorkActivity> {
        @Override
        public ICompleted<WorkActivity> enhanceQuery(final IWhere0<WorkActivity> where, final Optional<CentreContext<WorkActivity, ?>> context) {
            final WorkActivity workActivity = decompose(context).ofMasterEntity().masterEntity(WorkActivity.class);
            final String property = decompose(context).ofMasterEntity().chosenProperty();
            final IWhere0<WorkActivity> queryPart = where
                .prop("active").eq().val(true).and()
                .prop("status").in().model(IWorkActivityStatus.notCompletedOrCancelledStatuses).and();
            if ("locationSubsystem".equals(property)) {
                return queryPart.prop("locationSubsystem").eq().val(workActivity.getLocationSubsystem());
            } else if ("service".equals(property)) {
                return queryPart.prop("service").eq().val(workActivity.getService());
            } else if ("rotable".equals(property)) {
                return queryPart.prop("rotable").eq().val(workActivity.getRotable());
            } else if ("rotablePart".equals(property)) {
                return queryPart.prop("rotablePart").eq().val(workActivity.getRotablePart());
            } else {
                throw new WorkModuleException(format("Action to open related open work activities is not available [%s] property."));
            }
        }
    }
```

That was pretty straightforward. We started decomposing context with

`decompose(context). ...`
call and then have taken **master entity** of type `Work Activity`

`... .masterEntity(WorkActivity.class)`
from centre's **master entity**

`... .ofMasterEntity(). ...`.

Please also note how we get **chosen property**:

`final String property = decompose(context).ofMasterEntity().chosenProperty();`

We did not add **chosen property** into context configuration for `OpenRelatedWorkActivitiesAction` -- there is no such API. **Chosen property** data is so tiny that it is included in every context, but only where applicable: in *property actions* on masters and *property actions* on centres.