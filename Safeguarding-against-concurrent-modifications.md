### Overview

This wiki does not apply to concurrent modifications of any single entity. This aspect is already well handled by the TG platform automatically through versioning and the conflict resolution mechanism.

This wiki covers one-2-many entity relationships, and specifically the concurrent modifications of the “many” side of the relationship which affect either the “one” side or each other.

### Potentially vulnerable entities

Entities, which contain neither a `Date` property nor an auto-generated number, GUID or something similar as one of their key members, are typically not vulnerable to concurrent modifications.

Examples of such entities:

  - `PmXref` or `PmTimeXref`

  - `InventorySupplier`

  - `WorkActivityExpendable`

In all these cases, concurrency issues are prevented by the model, specifically — by the business key.

The need for safeguarding against concurrent modifications, therefore, should be carefully considered for entities which include a `Date` property, a `User` property, or other automatically assigned value as one of their key members.

Examples of such entities:

  - `InventoryIssue` -- `transactionDate` is auto-assigned 

  - `<R extends AbstractReceipt<R, ?>>`

  - `PositionAllocation`

  - `LocationSubsystemTimeline`

### Safeguarding mechanism

Safeguarding against concurrent modifications consists of two elements:

1. A persistent _monitor_.

2. Guarding vulnerable operations with the monitor.

#### 1. A persistent monitor

The essence of a monitor is that its value cannot be changed concurrently.

A monitor must be persisted so that we can leverage TG's existing support for detecting concurrent modifications, and it must have **monotonically increasing** values.

A persistent property of the "one" side is frequently used as a monitor.

Common choices include:

* A persistent property that represents some kind of aggregation of the “many” side.

  To make such a property act as a monitor, it is necessary to turn automatic conflict resolution off by setting `autoConflictResolution = false` in `@MapTo`.

  If such a property exists, but is calculated, it may be converted into a persistent one, but will also need to be carefully recalculated upon saving and deletion.
  Care should be taken to recalculate the value both upon `save()` and `batchDelete()`. Care should be taken to make sure that **all overridden** `batchDelete*` methods are adjusted to perform recalculation in each.

  Make sure the values for such property are monotonically increasing. If not, there could be a situation where one change decreases the value, another increases by the same amount, which would result in the failure to recognise that concurrent modification.

* A system property, introduced solely to act as a monitor.

  This property could be a simple `Integer` counter, semantically equivalent to a version of the collection of records for the "many" side of a one-2-many relationship:

  ```java
  @MapTo(autoConflictResolution = false)
  private Integer manySideVersion;
  ```

  This property will need to be incremented on save of the “many” side entity to ensure monotonically increasing value. Generally speaking, there is no need to increment the monitor upon deletion (if deletion is supported for the "many" side entity). The removal of a record should not lead to data integrity violations, and it seems unreasonable to require incrementing the monitor upon deletion for every one-2-many association. However, it is possible that in some circumstances this might be necessary.

  In the unlikely extreme case where many such monitor properties are required, a separate one-2-one synchronisation entity, such as `WorkActivitySync`, should be introduced to contain all these helper properties and thus avoid polluting the “one” side entity. 

#### 2. Guarding vulnerable operations with the monitor

"Vulnerable" here means "vulnerable to concurrent modification".

To guard an operation with a monitor is to enclose it between two operations: **retrieval of the monitor object** and **saving of the updated monitor object**.

For example, when a persistent property is used as a monitor:

* **Retrieval of the monitor object** -- retrieval of the entity that has the monitor property.

* **Saving of the updated monitor object**  -- saving of the retrieved entity with an updated value of the monitor property.

Note that the value of the monitor property may be updated at any point between these two events.
For simplicity and consistency, it is recommended to update it right after the retrieval.

Having defined the boundaries of _guarded scope_, it should be clear by now that vulnerable operations should be executed within that scope.

For example, consider the one-to-many association between `MeterReading` and `Equipment`.
The saving of the "many" side, `MeterReading`, is a vulnerable operation, as it includes the following:
1. Ensure that this reading is greater than the previous one and less than the next.
2. Recalculate the total readings (update `MeterReading.totalReading` for all later readings).

Therefore, the whole operation should be executed within guarded scope.

In this example, persistent property `Equipment.readingChangeCounter` acts as the monitor.

```java
@IsProperty
@Readonly
@Required
@MapTo(autoConflictResolution = false)
@Title(value = "Reading Change Counter", desc = "Prevents concurrent operations on meter readings.")
private Integer readingChangeCounter;
```

```java
public class MeterReadingDao ...

    public MeterReading save(final MeterReading reading) {
        // Begin guarded scope.
        final var equipment$ = co$(Equipment.class).findByEntityAndFetch(
            EquipmentCo.FETCH_MODEL.with("readingChangeCounter"),
            reading.getEquipment());
        equipment$.incReadingChangeCounter();

        // Validation.
        validateReading(reading).ifFailure(Result::throwRuntime);

        // Update total readings.
        ...

        // Save the reading.
        final var savedReading = super.save(reading);

        // End guarded scope.
        // save() will throw if there was a concurrent modification.
        // (This could be wrapped with try/catch to show a user-friendly message.)
        co$(Equipment.class).save(equipment$);

        return savedReading;
    }
```

For the complete implementation, please refer to `MeterReadingDao.save` in `ports`.
(There, `MeterCapable` is used instead of `Equipment`, and thus the implementation is a bit more complex.)

