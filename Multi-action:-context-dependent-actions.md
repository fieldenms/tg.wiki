There are situations where different actions need to be invoked in the same context depending on some conditions.
Support for multi-action was developed specifically for this purpose (issues [#1607](https://github.com/fieldenms/tg/issues/1607) and [#1964](https://github.com/fieldenms/tg/issues/1964)).
This wiki describes how to use the multi-action support.

1. [Multi-Action Overview](#multi-action-overview)
2. [Action Selector](#action-selector)
3. [Multi-Action Configuration](#multi-action-configuration)

# Multi-Action Overview

Multi-action is a mechanism to represent several actions, designed as primary / secondary / property action for Entity Centres (or property action for Entity Masters), as a single action. Each action would have its own configuration as per usual, including its functional entity type, its description, icon, etc. 

A key concept for multi-actions is the `action selector`. Action selectors are responsible for selecting an appropriate action, based on a custom logic that decides what action should be invoked for a corresponding `entity`. In a given Entity Centre with a primary, secondary or property multi-action, the actual actions could be different for different rows depending on the instances represented by those rows and the logic of a corresponding action selector. Having different icons for different action configurations (primary and secondary only) would provide the necessary visual cues to differentiate the actions "selected" for different rows. For property actions the difference may be observerved in a tooltip.

_It is very important to understand, that an action selector preforms selection based on the sate of the data at the time of an Entity Centre's run or refresh. This means that the current action, selected for some instance (i.e., row) may not be the one that should really be invoked, because the underlying data had already been changed. In other words, if the Entity Centre was refreshed, the action selector would present a different action. Realising this, it is important to ensure that each action used in a multi-action, works correctly even if the current entity passed to it is not suitable for that action._

The same applies to Entity Master property multi-action: the actual actions could be different for different entities for the same Entity Master and icon / tooltip can provide visual distinction. It is important to note, that Entity Master `entity` can even have unsaved changes and they may influence the selection of multi-action. Whether this is needed is developer responsibility to implement selector properly. If this is not needed, the `entity` may be re-fetched and only "saved" properties used for action selection.

As a working example, let's consider returns of expendable inventory parts issued to a `WorkActivity`. `WorkActivityExpendable` is an aggregating entity that summarises issues and returns of a certain expendable `InventoryPart` against a `WorkActivity`.

In a generic case, where a user needs to return a certain `InventoryPart`, a complete list of issues and returns of that specific part against that specific Work Order should be displayed, allowing the user to choose a specific issue that should be returned. Action `ReturnWorkActivityExpendableAction` is responsible for this.

However, in a simpler case where only one `InventoryIssue` was performed, the usability can be improved and the process can be streamlined by processing that single issue directly without presenting users with a dialog to choose 1 issue out of 1 available. Action `ReturnInventoryIssueAction` could be responsible for that.

So, there are 2 separate and completely independent actions – one is appropriate for returns for the case of multiple issues and one for the case on one issue. For the purpose of this wiki, let's assume that individual actions `ReturnInventoryIssueAction` and `ReturnWorkActivityExpendableAction` have already been implemented, and only the instructions of how to put these 2 actions into a single multi-action are provided.

Although this wiki describes an example of a multi-action with 2 possible actions, there is no set limit on the number of possible actions. In other words, multi-actions may contain as many action as needed.

### Action Selector
The first step in the implementation of a multi-action is the creation of an action selector, which is a class that implements the `IEntityMultiActionSelector` contract. There is only one method to implement:

```Java
int getActionFor(final AbstractEntity<?> entity);
```
It should return the index of the action from a list of available multiple actions, starting with 0.

In the example being illustrated, action selector looks like this:

```Java
public class ReturnWorkActivityExpendableActionSelector implements IEntityMultiActionSelector {
    private final IWorkActivityExpendable waExpReader;
    private final IInventoryIssue inventoryIssueReader;

    @Inject
    public ReturnWorkActivityExpendableActionSelector(final ICompanionObjectFinder coFinder) {
        waExpReader = coFinder.findAsReader(WorkActivityExpendable.class, true);
        inventoryIssueReader = coFinder.findAsReader(InventoryIssue.class, true);
    }

    @Override
    public int getActionFor(final AbstractEntity<?> entity) {
        return inventoryIssueReader.returnActionTypeFor(entity.getId(), waExpReader) == ReturnWorkActivityExpendableAction.class
            ? 0 /* ReturnWorkActivityExpendableAction */
            : 1 /* ReturnInventoryIssueAction */;
    }
}
```


### Multi-Action Configuration

The next step is the creation of multi-action configuration, using the selector created above, in some  `*WebUiConfig` class (use static factory method `EntityMultiActionConfigBuilder.multiAction`):

```Java
    public static EntityMultiActionConfig makeReturnWorkActivityExpendableActionConfig() {
        return multiAction(ReturnWorkActivityExpendableActionSelector.class)
            .addAction(
                action(ReturnWorkActivityExpendableAction.class)
                .withContext(context().withCurrentEntity().build())
                .icon("icons:undo")
                .withStyle(SECONDARY_ACTION_COLOUR)
                .shortDesc("Return Work Activity Expendable")
                .longDesc("Return current Work Activity Expendable.")
                .prefDimForView(mkDim(80, 80, Unit.PRC))
                .build()
            )
            .addAction(
                action(ReturnInventoryIssueAction.class)
                .withContext(context().withCurrentEntity().build())
                .icon("icons:undo")
                .withStyle(SECONDARY_ACTION_COLOUR)
                .shortDesc("Return Work Activity Expendable")
                .longDesc("Return current Work Activity Expendable.")
                .build()
            )
            .build();
    }
```

Naturally, the order of actions in the multi-action configuration must correspond to the order of indexes returned by the selector.

Please note that in this example the same icon `icons:undo` is used to represent both actions, because from the user perspective both actions represent a "return action". In other cases, it would be explicitly beneficial to have different icons to identify different actions making a multi-action.

Multi-actions can be added as Primary / Secondary / Property Actions on Entity Centre, e.g.

```Java

    private EntityCentre<WorkActivityExpendable> createCentre(final Injector injector, final IWebUiBuilder builder) {
       ...
        final EntityMultiActionConfig returnAction = makeReturnWorkActivityExpendableActionConfig();

        final EntityCentreConfig<WorkActivityExpendable> ecc = EntityCentreBuilder.centreFor(WorkActivityExpendable.class)
       ...
                .addProp("inventoryPart.unitOfMeasure").width(96).withMultiAction(multiAction(PropertyActionSelector.class)
                    .addAction(EDIT_ACTION.mkAction(UnitOfMeasure.class))
                    .addAction(action(ChangeUnitOfMeasure.class).longDesc("Change unit of measure").withNoParentCentreRefresh().build())
                    .build()
                ).also()
       ...
                .addPrimaryAction(multiAction(PrimaryActionSelector.class)
                    .addAction(EDIT_ACTION.mkActionWithIcon(WorkActivityExpendable.class, "editor:mode-edit", of("color:green")))
                    .addAction(EDIT_ACTION.mkActionWithIcon(WorkActivityExpendable.class, "editor:mode-edit", of("color:orange")))
                    .build()
                ).also()
                .addSecondaryAction(returnAction).also()
                .addSecondaryAction(multiAction(SecondSecondaryActionSelector.class)
                    .addAction(EDIT_ACTION.mkActionWithIcon(WorkActivityExpendable.class, "editor:mode-edit", of("color:green")))
                    .addAction(EDIT_ACTION.mkActionWithIcon(WorkActivityExpendable.class, "editor:mode-edit", of("color:orange")))
                    .build()
                ).
                .build();

        return new EntityCentre<>(MiWorkActivityExpendable.class, ecc, injector);
    }

```

Multi-actions are supported as property actions on Entity Masters as well:
```Java
        ...
        final IMaster<Vehicle> masterConfig = new SimpleMasterBuilder<Vehicle>().forEntity(Vehicle.class)
            .addProp(Vehicle_.number()).asSinglelineText().withMultiAction(multiAction(InstallationChecklistActionSelector.class)
                .addAction(installationChecklistCheckAction)
                .addAction(installationChecklistAddAction)
                .build()
            ).also()
            .addProp(Vehicle_.regNo()).asAutocompleter().also()
            .addProp(Vehicle_.increaseToFleet()).asAutocompleter().also()
        ...
```