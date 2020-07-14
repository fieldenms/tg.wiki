### Master / Selection Criteria
* `setEditorValue4PropertyFromConcreteValue(propName, value)` -- converts `value` to editor representation (full value => binding value => string value) and sets it into corresponding editor with subsequent validation request initiation.

_Examples:_ `TimesheetWebUiCommons.createCentre, StandardActions.mkAddNewAndAssignPropAction (DeliveryLocationWebUiConfig.createMaster, SupplierWebUiConfig.createSupplierMaster)`

* `setEditorValue4Property(propName, funcEntity, funcEntityProperty)` -- converts `funcEntity.get(funcEntityProperty)` to editor representation (full value => binding value => string value) and sets it into corresponding editor with subsequent validation request initiation.

_Examples:_ `AttachmentCommons.mkUploadAttachmentPropertyActionOnMaster, ImportWorkDescActionWebUiConfig.createImportWorkDescAction`

* `stub` -- stub

### Editor
* `assignConcreteValue`
* `assignValue`

### Action
* `modifyFunctionalEntity` -- stub desc