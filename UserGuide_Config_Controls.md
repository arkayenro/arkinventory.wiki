# User Guide > Configuration > Controls

## Controls

Each tab across the top allows you to change the control options for each locations window

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/config-controls.jpg)

### Monitor

Monitors for changes to this location.  If you never want ArkInventory to manage a specific location you can disable this option to save some cpu processing.

Some locations cannot have this option deselected.  They will always get scanned when an update event happens.

### Save

Saves this locations data, if this option is de-selected then, for example, if you leave the bank all bank data will be purged.

The Bag, Keyring, Pet and Mount data cant be deselected as it's always there, that data is purged on logout instead.

### Notify

If enabled a notification message is printed every time data is purged for this location

### Override

If enabled allows ArkInventory to override the blizzard windows for this location with it's own

### Anchor Point

Defines which point of the ArkInventory window to anchor (keep in the same spot on screen)

### Lock

If enabled will lock the ArkInventory window in place so it cannot be moved around

### Design

Assigns settings for this location.  Settings are like mini profiles.

#### Stlye:
Styles determine how the window looks.

#### Layout:
Layouts determine which Categories go on which bar, they also hold all the custom settings for a bar, eg background or border colour, its name, sort method, etc.

Layouts and Styles share a common data table, when you delete a Style youre also deleting the Layout

#### Category Set:
Category Sets determine which categories (Custom and Rule) are enabled or disabled and what items are assigned to the Custom Category.  The System Categories are always enabled.
