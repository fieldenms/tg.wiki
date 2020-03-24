Here you will learn how to provide integration of one compound master with another compound master.

At the moment **TG plugin** generates code that calls simple master upon editing of the entity from embedded entity centre within compound master, regardless the fact that this entity should be presented with compound master.

Good example of this scenario are two items from Organisational structure: `Division` and `Sector`.  Both entities are complex entities that have compound masters developed for their representation.

Division contains various Sectors, which are then divided into different Zones and have also list of Workshops linked to each particular Sector.

[[compound_master_within_another_compound_master_images/SectorCompoundMasterIsCalledFromDivisionCompoundMaster.jpg]]

While **TG plugin** is not enhanced yet to provide the correct call as illustrated above, some manual adjustments have to be performed.

### Step 1.

Locate code that creates embedded centre for the entity that should be represented with compound master. In this case it is method `private EntityCentre<Sector> createSectorCentre()`.

**TG plugin**  auto-generated calls for `standartNewAction` and  `standartEditAction` to provide ability to create/edit instances of Sectors within Division master.

```
final EntityActionConfig standardNewAction = StandardActions.NEW_WITH_MASTER_ACTION.mkAction(Sector.class);
final EntityActionConfig standardEditAction = StandardActions.EDIT_ACTION.mkAction(Sector.class);
```

Unfortunately those calls use `StandartActions` and have to be adjusted to use `Compound.openNewWithMaster()` and `Compound.openEdit()` instead.

```
final EntityActionConfig newSectorActionWithMaster = Compound.openNewWithMaster(OpenSectorMasterAction.class, "add-circle-outline", Sector.ENTITY_TITLE, actionAddDesc(Sector.ENTITY_TITLE), SECTOR_DIMS);
final EntityActionConfig editSectorAction = Compound.openEdit(OpenSectorMasterAction.class, Sector.ENTITY_TITLE, actionEditDesc(Sector.ENTITY_TITLE), SECTOR_DIMS);
```

### Step 2.

`IOpenSectorMasterAction` has to be extended to include division into the fetch provider and should look like this:

```
 static final IFetchProvider<OpenSectorMasterAction> FETCH_PROVIDER = EntityUtils.fetch(OpenSectorMasterAction.class)
            // key is needed to be correctly autopopulated by newly saved compound master entity (ID-based restoration of entity-typed key)
            // key.division is needed to create new Sector from Division compound master
            .with("key.division");
```

### Step 3.

`OpenSectorMasterActionProducer`  has to be improved to handle situations when sector is created from Sector embedded centre on Division compound master.

```
    protected OpenSectorMasterAction provideDefaultValues(final OpenSectorMasterAction openAction) {
        if (keyOfMasterEntityInstanceOf(Division.class)) {
            // '+' action on Sector embedded centre on Division compound master
            final Sector newSector = co(Sector.class).new_();
            // Stale Division obtained from the key of the master entity ...
            final Division staleDivision = keyOfMasterEntity(Division.class);
            // ... need to re-fetch it afresh and using the appropriate fetch model
            EntityUtils.fetchEntityForPropOf(staleDivision, "division", co(Sector.class))
                    // most likely it will be present - why wouldn't it?
                    .ifPresent(freshDivision -> {
                        newSector.setDivision(freshDivision);
                        newSector.getProperty("division").validationResult().ifFailure(Result::throwRuntime);
                        newSector.getProperty("division").setEditable(false);
                    });

            openAction.setKey(newSector);
            return openAction;
        } else {
            return super.provideDefaultValues(openAction);
        }
    }
```