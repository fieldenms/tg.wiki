### Master / Selection Criteria:
* `setEditorValue4PropertyFromConcreteValue(propName, value)` -- converts `value` to editor representation (full value => binding value => string value) and sets it into corresponding editor with subsequent validation request initiation.
* `setEditorValue4Property(propName, funcEntity, funcEntityProperty)` -- converts `funcEntity.get(funcEntityProperty)` to editor representation (full value => binding value => string value) and sets it into corresponding editor with subsequent validation request initiation.

### Editor
* `assignConcreteValue`
* `assignValue`