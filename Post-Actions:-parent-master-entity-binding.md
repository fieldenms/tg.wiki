_Property_ / _Entity_ actions on Entity Master sometimes require automatic saving of parent entity. For example, consider `CertificationRevalidation` entity that can either just be `SAVE`d or `APPROVED`ted (i.e. `SAVE`d and approved with `approveDate` indication). When approval is performed, the user usually changes some properties and without waiting for validation immediately taps `APPROVE` button. This means that `CertificationRevalidation` is still in construction phase and may even become erroneous during `ApproveCertificationRevalidationAction` execution.

So, the entity being approved can have its own changes, initiated by the user, and changes from actual approval (e.g. `approveDate` populated). Both types of changes should be reflected on successful / erroneous action execution.

Since appearance of _Title_ actions on Entity Master we have developed quite sofisticated refreshing mechanism of parent Entity Masters / Centres down to the very root of hierarchy. In case of successful approval the user would see `This property has been recently changed.` warning on `approveDate` property. This warning, however, does not add any value. Also, `Certification Revalidation` may even become not editable after approval and this triggers error `Certification Revalidation is approved - no changes allowed.` (see #1777 for more).

To avoid these potential warnings / errors we can use `BindSavedPropertyPostActionSuccess/Error` post actions with the idea to capture master entity being saved in a producer of the action and then use that master entity for actual alteration and saving. So, how can this be implemented?

At first, add `certificationRevalidationToBind` property to `ApproveCertificationRevalidationAction` to hold the entity being saved.

```
    @IsProperty
    @SkipEntityExistsValidation // only add this annotation iff newly created entity can be saved and immediately approved
    private CertificationRevalidation certificationRevalidationToBind;
```
Even though we added `certificationRevalidationToBind` property, this property is not added to `ApproveCertificationRevalidationAction` master. That's why no changes to `ApproveCertificationRevalidationActionCo.FETCH_PROVIDER` is needed.

Then we need to populate `certificationRevalidationToBind` property

```
    @Override
    @Authorise(ApproveCertificationRevalidationAction_CanExecute_Token.class)
    protected ApproveCertificationRevalidationAction provideDefaultValues(final ApproveCertificationRevalidationAction entity) {
        if (contextNotEmpty() && masterEntityNotEmpty()) {
            final CertificationRevalidation masterEntity = masterEntity(CertificationRevalidation.class);
            // Make sure that masterEntity is valid before continuing
            masterEntity.isValid().ifFailure(Result::throwRuntime);
            entity.setCertificationRevalidation(masterEntity);
```