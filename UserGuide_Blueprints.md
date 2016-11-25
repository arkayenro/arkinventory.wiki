# User Guide > Blueprints

Each window is created from its Blueprint settings, it's set under Configuration > Controls, and is made up of three parts, a **`Style`**, a **`Layout`**, and a **`Category Set`**.

* The [**`Style`**](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Styles) contains all the data on how the window should look (the pretty stuff)
* The [**`Layout`**](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Layouts) contains all the data on what category goes where, along with all the custom bar data
* The [**`Category Set`**](https://github.com/arkayenro/arkinventory/wiki/UserGuide_CategorySets) contains all the data on which categories are enabled/disabled, along with which category an item has been assigned.

The Style and Layout share a data structure, called a Design, to make it slightly easier, as it allows you to keep those two parts in a single record.

By default you will get the **`[1000] Default`** Layout, Style and Category Set assigned to all locations.  This "default" is editable so you can make changes to it.  If you wish to revert to the actual defaults you can copy the **`[9999] * Default`** to reset it.

If you are trying to makes changes and the menus just display **` * Locked * `** then you've got **`[9999] * Default`** (the system default) assigned to one of the above options and you'll need to change it to the editable default or select another one that is editable.

Profiles in ArkInventory are now just a container for these three objects, they dont do anything else.  In most mods you could just change to a different profile and you would end up with a completely different setup.

With ArkInventory that may not be the case as the actual config data is stored in those three objects, not the profile itself, so you can create two profiles that use the same three objects and they will be identical.  When you switch between them nothing will happen and any changes you make in one, will happen to the other.

If you want profiles to be completely different you must use a different Style, Layout and Category Set, but this is the whole point of having those three objects separate from the profile, as this way you can share them across profiles without having to re-enter the data at the profile level.