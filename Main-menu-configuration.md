This is an overview how to create and customize main menu for TG-based application.

`WebUiConfig` is the place where the main menu is configured by specifying modules, providing their layout, customising module menu, registering centres and masters. 

At the initial stage of any project, generated using Archetype, there is only one User / Personnel module with few items included. `WebUiConfig.initConfiguration` is the exact place where all magic happens. Let's have a closer look:

``` java
 @Override
    public void initConfiguration() {
        super.initConfiguration();

        final IWebUiBuilder builder = configApp();
        builder.setDateFormat("DD/MM/YYYY").setTimeFormat("HH:mm").setTimeWithMillisFormat("HH:mm:ss")
        // Minimum tablet width defines the boundary below which mobile layout takes place.
        // For example for Xiaomi Redmi 4x has official screen size of 1280x640,
        // still its viewport sizes is twice lesser: 640 in landscape orientation and 360 in portrait orientation.
        // When calculating reasonable transition tablet->mobile we need to consider "real" viewport sizes instead of physical pixel sizes (http://viewportsizes.com).
        .setMinTabletWidth(600);

        // Personnel
        final PersonWebUiConfig personWebUiConfig = PersonWebUiConfig.register(injector(), builder);
        final UserWebUiConfig userWebUiConfig = new UserWebUiConfig(injector());
        final UserRoleWebUiConfig userRoleWebUiConfig = new UserRoleWebUiConfig(injector());

        // Configure application web resources such as masters and centres
        configApp()
        .addMaster(userWebUiConfig.master)
        .addMaster(userWebUiConfig.rolesUpdater)
        .addMaster(userRoleWebUiConfig.master)
        .addMaster(userRoleWebUiConfig.tokensUpdater)
        // user/personnel module
        .addCentre(userWebUiConfig.centre)
        .addCentre(userRoleWebUiConfig.centre);


        ...
```
 As first step it is required to register specific `WebUiConfig` for every entity type to be able to call its centre/master during menu configuration. 
There are two ways how to achieve this. 
In the example above 

```final PersonWebUiConfig personWebUiConfig = PersonWebUiConfig.register(injector(), builder);``` 

one line of code will register all centres and masters that were created in `PersonWebUiConfig`. 

In case of `UserWebUiConfig` and `UserRoleWebUiConfig` different approach is used: first registration is taking place and after that  all masters and centres are added one by one.

Next step is to configure application menu and specify all menu items:

``` java
        ...
        
        // Configure application menu
        configDesktopMainMenu().
            addModule("Users / Personnel").
                description("Provides functionality for managing application security and personnel data.").
                icon("mainMenu:help").
                detailIcon("mainMenu:help").
                bgColor("#FFE680").
                captionBgColor("#FFD42A").menu()
                .addMenuItem("Personnel").description("Personnel related data")
                    .addMenuItem("Personnel").description("Personnel Centre").centre(personWebUiConfig.centre).done()
                .done()
                .addMenuItem("Users").description("Users related data")
                    .addMenuItem("Users").description("User centre").centre(userWebUiConfig.centre).done()
                    .addMenuItem("User Roles").description("User roles centre").centre(userRoleWebUiConfig.centre).done()
                .done()
            .done().done()
        ...
    }
```
After that we can add all required modules in the similar way. 

When all modules and menu items are included it is required to specify layouts. 
Layouts arrange the tiles of the classic navigation.
In the new navigation, which is available from TG 2.6.0, the strip lists the modules in the order in which they are declared, until a user reorders them.
The following layout will have only one row and one column as there is only one module.
``` java
        ...
       
        .setLayoutFor(Device.DESKTOP, null, "[[[]]]")
        .setLayoutFor(Device.TABLET, null, "[[[]]]")
        .setLayoutFor(Device.MOBILE, null, "[[[]]]")
        .minCellWidth(100).minCellHeight(148).done();
    }
```
Let's create layout configuration for four modules. If we simply want to have two rows and two column we can configure menu as following:
``` java
        ...
       
        .setLayoutFor(Device.DESKTOP, null, "[[[], []], [[], []]]")
        .setLayoutFor(Device.TABLET, null, "[[[], []], [[], []]]")
        .setLayoutFor(Device.MOBILE, null, "[[[]], [[]], [[]], [[]]]")
    }
``` 
This is how it will look:
[[menu_wiki_images/1.png]]

Let's try some more complex layout, for example:
``` java
        ...
       
        .setLayoutFor(Device.DESKTOP, null, "[[[{\"rowspan\": 2,\"colspan\": 2}], [{\"colspan\": 2}]],[[], []]]")
        .setLayoutFor(Device.TABLET, null, "[[[], []], [[], []]]")
        .setLayoutFor(Device.MOBILE, null, "[[[]], [[]], [[]], [[]]]")
    }
``` 

the result will look like this:
[[menu_wiki_images/2.png]]

## Access to menu items

_From TG 2.6.0._

Access to menu items is granted per role.
Each menu item gets a security token, which TG generates at startup, and the menu of a user has only the items whose tokens are granted to the user's active roles, on desktop and mobile.
Granting is done in the Security Matrix, which takes the place of configuring the visibility of menu items per base user.

`.securityToken(...)` declares the module token, under which the tokens of menu items are placed in the Security Matrix:

``` java
        configDesktopMainMenu()
            .addModule("Equipment / Fleet")
                .description("Equipment and vehicles.")
                .securityToken(EquipmentModuleToken.class) // for all items of the module...
                .icon("mainMenu:equipment")
                .detailIcon("mainMenu:equipment")
                .glyph("tg-glyphs:cube")
                .bgColor("#FFE680")
                .captionBgColor("#FFD42A")
                .menu()
                .addMenuItem("Equipment").description("Equipment Centre").centre(equipmentWebUiConfig.centre).done()
                .addMenuItem("Fleet").description("Fleet related data").securityToken(FleetModuleToken.class) // ...except those of this group
                    .addMenuItem("Vehicles").description("Vehicle Centre").centre(vehicleWebUiConfig.centre).done()
                .done()
            .done().done()
```

* On a module, it follows `.description(...)`.
* On a group, it follows `.description(...)` or `.icon(...)`, and applies to the items of that group instead of the token of the module.

A new menu item is visible to nobody until its token is granted, so a release that adds one should also grant its token, as described in [Security Tokens](https://github.com/fieldenms/tg/wiki/Security-Tokens#main-menu-item-token).

## Icons of modules

* `.icon(...)` is the illustration on the tile of the module, and in the header of its panel.
* `.detailIcon(...)` is the large illustration on the page of the module while no item is selected.
* `.glyph(...)`, which is available from TG 2.6.0, is a single-colour icon on the strip of modules.
  It is optional and follows `.detailIcon(...)`.
  Without it, the strip shows the illustration.

For glyphs, the platform provides icon set `tg-glyphs`: `cube` (assets), `wrench` (tools), `warehouse` (stores), `checklist-clock` (preventive maintenance), `clipboard-wrench` (work orders), `people` (personnel), `documents`, `cog` (administration), `person-clock` (timesheets) and `chart` (analysis and reporting).
A glyph can also come from an icon set of the application, if it is drawn in the current colour.

## Home

_From TG 2.6.0._

Home, the starting page of the new navigation, shows favourite menu items as cards.
The card of an entity centre shows its first three summaries, or the number of matching entities if it has none.
Where these do not represent the centre, mark the summaries to show with `.showOnHome()`:

``` java
        .addProp(PurchaseOrder_.costReceived()).minWidth(80)
            .withSummary("cost_received_total_", "SUM(costReceived)", "Sum:Cost Received Total.").showOnHome()
```

`IWebUiBuilder.withHomeBackground(image, colour, cssImage)` gives Home an image behind the greeting and a colour of the page.
All three are optional:

``` java
        builder.withHomeBackground(Optional.of("/resources/images/home.svg"), Optional.of("#366A8D"), Optional.empty());
```

Text on the colour is white, so it should be dark enough.
Vulcanise the application after a change of the image.

## Recent records

_From TG 2.6.0._

*Recent* lists the last menu items that a user opened, and the last records of the types that the application includes:

``` java
        builder.includeIntoRecentRecords(Set.of(WorkOrder.class, PurchaseOrder.class, Equipment.class));
```

Include persistent types whose entities people return to in their work, rather than table codes or the details of one-to-many associations.
If no types are included, *Recent* has only menu items.

## Further reading

_From TG 2.6.0._

* [Technical guide to the main menu](https://github.com/fieldenms/tg/tree/Issue-%232915-standalone/platform-doc/doc/main-menu-guide): how it works, what is stored where, adoption in an application, and security.
* [User guide to the main menu](https://github.com/fieldenms/tg/tree/Issue-%232915-standalone/platform-doc/doc/main-menu-user-guide).
* [Web UI reference](https://github.com/fieldenms/tg/blob/Issue-%232915-standalone/platform-doc/claude/web-ui/reference.md): *Main menu and security tokens*, *Module icons and glyphs*, *Navigation*, *Recent records*, *Menu settings of a user* and *Home cards*.
