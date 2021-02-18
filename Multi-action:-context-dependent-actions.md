There are situations where different actions need to be invoked in the same context depending on some conditions.
A "multi-action" would be appropriate in such situations.
This wiki describes how to implement such multi-action and handle the conditions for its invocation.

1. [Multi-Action Overview](#multi-action-overview)
2. [Action Selector](#action-selector)
3. [Multi-Action Configuration](#multi-action-configuration)

# Multi-Action Overview
A multi-action would be appropriate for handling returns of expendable inventory parts issued to a `WorkActivity`. `WorkActivityExpendable` is an aggregating entity that summarises issues and returns of a certain expendable `InventoryPart` against a `WorkActivity`.

In a generic case, when a user needs to return a certain `InventoryPart`, the complete list of issues and returns of that specific part against that specific Work Order should be displayed, allowing the user to choose, which specific issue should be returned - i.e. `ReturnWorkActivityExpendableAction`.

However, in a narrow case when only one `InventoryIssue` has been performed, the usability can be improved and the process can be short-circuted to proceed directly to `ReturnInventoryIssueAction`.

The following instructions assume that individual actions `ReturnInventoryIssueAction` and `ReturnWorkActivityExpendableAction` have already been implemented, and focuses on tying them together in a multi-action.

Although this wiki describes an example of a multi-action with 2 possible actions, there is no set limit on the number of possible actions - i.e. multi-actions with 3, 4 and more actions are supported.

### Action Selector
The first step in the implementation of a multi-action is the creation of an "action selector" - i.e. a class that implements `IEntityMultiActionSelector` contract. There is only one method to implement:

```Java
int getActionFor(final AbstractEntity<?> entity);
```
It should return the index of the action from the list of available multiple actions, starting with 0.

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

The next step is the creation of multi-action configuration, using the selector created above, in some  `*WebUiConfig` class:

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

Multi-actions are constrained to Primary and Secondary Actions on Entity Centre, e.g.

```Java

    private EntityCentre<WorkActivityExpendable> createCentre(final Injector injector, final IWebUiBuilder builder) {
       ...
        final EntityMultiActionConfig returnAction = makeReturnWorkActivityExpendableActionConfig();

        final EntityCentreConfig<WorkActivityExpendable> ecc = EntityCentreBuilder.centreFor(WorkActivityExpendable.class)
       ...
                .addPrimaryAction(standardEditAction).also()
                .addSecondaryAction(returnAction)
                .build();

        return new EntityCentre<>(MiWorkActivityExpendable.class, "MiWorkActivityExpendable", ecc, injector, null);
    }

```

Multi-actions are not yet supported as property actions on Entity Centre or Entity Master.  