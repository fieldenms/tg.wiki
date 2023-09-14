_Property_ / _Entity_ actions on Entity Master sometimes require automatic saving of parent entity. For example, consider `CertificationRevalidation` entity that can either just be `SAVE`d or `APPROVED`ted (i.e. `SAVE`d and approved with `approveDate` indication). When approval is performed, the user usually changes some properties and without waiting for validation immediately taps `APPROVE` button. This means that `CertificationRevalidation` is still in construction phase and may even become erroneous during `ApproveCertificationRevalidationAction` execution.

So, the entity being approved can have its own changes, initiated by the user, and changes from actual approval (e.g. `approveDate` populated). Both types of changes should be reflected on successful / erroneous action execution.

Since appearance of _Title_ actions on Entity Master we have developed quite sofisticated refreshing mechanism of parent Entity Masters / Centres down to the very root of hierarchy. In case of successful approval the user would see `This property has been recently changed.` warning on `approveDate` property. This warning, however, does not add any value. Also, `Certification Revalidation` may even become not editable after approval and this triggers error `Certification Revalidation is approved - no changes allowed.` (see #1777 for more).

To avoid these potential warnings / errors we can use `BindSavedPropertyPostActionSuccess/Error` post actions with the idea to capture master entity being saved in a producer of the action and then use that master entity for actual alteration and saving. So, how can this be implemented?

At first, add `certificationRevalidationToBind` property to `ApproveCertificationRevalidationAction` to hold the entity being saved.

```java
    @IsProperty
    @SkipEntityExistsValidation // only add this annotation iff newly created entity can be saved and immediately approved
    private CertificationRevalidation certificationRevalidationToBind;
```
Even though we added `certificationRevalidationToBind` property, this property will not be used in `ApproveCertificationRevalidationAction` master (it is actually no-UI master). That's why no changes to `ApproveCertificationRevalidationActionCo.FETCH_PROVIDER` is needed.

Then we need to populate `certificationRevalidationToBind` property. Definitely, we shouldn't execute action against invalid entity. Please, check its validity as early as possible. Also, please ask yourself whether user initiated changes should be saved as a whole with actual approval process. If not, please check the dirtiness of the entity and throw an error.

```java
    @Override
    @Authorise(ApproveCertificationRevalidationAction_CanExecute_Token.class)
    protected ApproveCertificationRevalidationAction provideDefaultValues(final ApproveCertificationRevalidationAction entity) {
        if (masterEntityInstanceOf(CertificationRevalidation.class)) {
            // masterEntity() must be an instrumented instance from parent Entity Master
            final CertificationRevalidation masterEntity = masterEntity(CertificationRevalidation.class);
            // make sure that masterEntity is valid before continuing
            masterEntity.isValid().ifFailure(Result::throwRuntime);

            // [optional] if master entity is dirty, we may need to encourage the user to save or cancel their changes
            if (masterEntity.isDirty()) {
                 throw Result.failure("Please save or cancel changes before using this action.");
            }

            entity.setCertificationRevalidation(masterEntity);
        }
        return super.provideDefaultValues(entity);
    }
```