Activatable entities provide a way to model those domain aspects that have temporal or lifecycle-like nature (i.e going through various stages) that lead to activation (switch-on) and deactivation (switch-off) of entities.

For example, Work Order, PM Routine and Person are activatable entities.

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
