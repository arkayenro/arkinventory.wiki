# User Guide > Blueprints

Make sure you have read about [Profiles](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Profiles) first.

Each window is created from its Blueprint settings, it's set under Configuration > Profiles, and is made up of three parts, a **`Style`**, a **`Layout`**, and a **`Category Set`**.

* The [**`Style`**](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Styles) contains all the data on how the window should look (the pretty stuff)
* The [**`Layout`**](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Layouts) contains all the data on what category goes where, along with all the custom bar data
* The [**`Category Set`**](https://github.com/arkayenro/arkinventory/wiki/UserGuide_CategorySets) contains all the data on categories and rules.  if they are enabled or disabled, etc, along with which category an item has been assigned.

The Style and Layout share a data structure, called a Design, to make it slightly easier, as it allows you to keep those two parts in a single record.

By default you will get the **`[1000] Default`** Layout, Style and Category Set assigned to all locations.  This "default" is editable so you can make changes to it.  If you wish to revert to the actual defaults you can copy the **`[9999] * Default`** to reset it.

If you are trying to makes changes and the menus just display **` * Locked * `** then you've got **`[9999] * Default`** (the system default) assigned to one of the above options and you'll need to change it to the editable default or select another one that is editable.