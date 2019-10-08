# Context composition and decomposition

## Contents

1. [Context as execution environment](#context-as-execution-environment)
2. [Simple functional actions on centres](#simple-functional-actions-on-centres)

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
import static ua.com.fielden.platform.web.centre.api.actions.impl.EntityActionBuilder.action;
import static ua.com.fielden.platform.web.centre.api.context.impl.EntityCentreContextSelector.context;

...
final EntityActionConfig closeWaAction = action(CloseWorkActivityAction.class)
        .withContext(context().withSelectionCrit().withSelectedEntities().build())
        . ...
        .build();
```
Composing of context configuration is done using chaining of `.with...()` calls that adds **master entity**, **selected entities** / **current entity**, **selection criteria**, **chosen property** and / or **computation**. Note that we only add the necessary parts. All parts that are not applicable (e.g. **selection criteria** on master's actions) or just not required should not be added to context configuration. This is to reduce the data transmitted / marshalled during action execution. In the end context configuration should be concluded with `.build()` call.

`CloseWorkActivityAction` requires both **selected entities** and **selection criteria** of the centre. The action closes those work activities that are selected in EGI if any. Otherwise all work activities matching **selection criteria** will be closed by the action. However, we give user the choice of whether `Close selected?` or `Close all?`, but automatically suggest `Close selected?` if there are at least one selected entity. Let's start by differentiating both situations in functional action definition.

```java
/**
 * Action to close many work activities at once.
 *
 * @author Team
 */
@EntityTitle("Close Work Activities")
@KeyType(NoKey.class)
@CompanionObject(ICloseWorkActivityAction.class)
public class CloseWorkActivityAction extends AbstractFunctionalEntityWithCentreContext<NoKey> {

    @IsProperty
    @Title(value = "Close all?", desc = "Close all work activities that match the selection criteria and appear in the centre?")
    // warn user if too many work activities is about to be closing:
    @BeforeChange(@Handler(CloseWorkActivityActionCloseAllValidator.class))
    // uncheck 'closeSelected' after checking 'closeAll':
    @AfterChange(CloseWorkActivityActionCloseAllSelectedDefiner.class)
    private boolean closeAll = false;

    @IsProperty
    @Title(value = "Close selected?", desc = "Close only explicitly selected work activities?")
    // prohibit closing of selected WAs if there are no selected entities in EGI:
    @BeforeChange(@Handler(CloseWorkActivityActionCloseSelectedValidator.class))
    // uncheck 'closeAll' after checking 'closeSelected':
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
 *
 * @author TG Air Team
 *
 */
public class CloseWorkActivityActionProducer extends DefaultEntityProducerWithContext<CloseWorkActivityAction> {

    @Inject
    public CloseWorkActivityActionProducer(final EntityFactory factory, final ICompanionObjectFinder coFinder) {
        super(factory, CloseWorkActivityAction.class, coFinder);
    }

    @Override
    protected CloseWorkActivityAction provideDefaultValues(final CloseWorkActivityAction entity) {
        if (contextNotEmpty()) {            
            // we are sure about presense of selection criteria -- no need to query it -- just take it and retrieve context holder
entity.setCentreContextHolder(selectionCrit().centreContextHolder());
            // we are sure about presense of selectedEntities -- no need to query it?
            // store IDs of selected entities if there are any
            if (selectedEntitiesNotEmpty()) {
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