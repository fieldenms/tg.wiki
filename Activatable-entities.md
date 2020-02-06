Activatable entities provide a way to model those domain aspects that have temporal or lifecycle-like nature (i.e going through various stages) that lead to activation (switch-on) and deactivation (switch-off) of entities.

For example, Work Activity, PM Routine and Person are activatable entities.

Activatable entities could not be deleted, they become inactive instead.

There are following rules related to such entities:

**1. Activatable entitiy should extend ActivatableAbstractEntity.**

``public class PmRoutine extends ActivatableAbstractEntity<String>
``

or in case of composite key

``
public class PmTimeXref extends ActivatableAbstractEntity<DynamicEntityKey>
``
Also good idea is to overrider its parent's method setActive() in the followin maner:

 `` @Override
    @Observable
    public PmRoutine setActive(final boolean active) {
        super.setActive(active);
        return this;
    }
``
Sometimes user is in control and decides when entity becomes active/inactive (in case of PmRoutine and Person), but sometimes it is totally controlled by system and entity changes its state automatically (in case of Work Activity).
For example, existing PmRoutine is replaced be newer version, as result it may become inactive at some point of time and system's manager is in charge of making this decision.
When in case Work Activity it becomes inactive when its status progresses to the status F (finished) or C (Closed), and deactivation is happening automatically in the `WorkActivityStatusDefiner`
``
public class WorkActivityStatusDefiner extends AbstractAfterChangeEventHandler<WorkActivityStatus> {

    @Override
    public void handle(final MetaProperty<WorkActivityStatus> property, final WorkActivityStatus newStatus) {
        final WorkActivity workActivity = (WorkActivity) property.getEntity();

        if (!workActivity.isInitialising()) {
            // We should only manipulate other properties when not initialising
            // A user or some business logic has changed the status - set "active" flag accordingly.
            workActivity.setActive(newStatus.isActiveStatus());
        }
``
Therefore if activation/deactivation should be automatically controlled the bussiness rule have to be provided.
