# Actions
----

## how do i turn them on/off or change their options?
config > general > actions

## What actions are available?

### Mail
sends mail with all applicable items to other characters
* will not send to the current character
* holding the shift key down while opening a mailbox will bypass the action (if you have automatic enabled)

### Vendor
vendors all applicable items
* refundable items are excluded
* the system > junk category is assigned this action
* if the item has no sell price the Delete action applies
* holding the shift key down while opening a vendor will bypass the action (if you have automatic enabled)

### Delete
deletes all applicable items (must have no sell price)
* refundable items are excluded
* the system > junk category is assigned this action as part of the Vendor action
* manual only
* only one item at a time can be deleted via the KeyBinding
* right clicking on an applicable item will also delete it

### Use
uses all applicable items
* does not require a category assignment
* is currently hardcoded to timerunning bronze caches

### Scrap
adds up to 9 items to the scrap window - you have to click on the scrap button each time (its protected) but it will continue to fill the window after each scrap until you have no more scrapable items
* holding the shift key down while opening the scrapping machine will bypass the action (if you have automatic enabled)

## How is an action applied to a category?

where the action needs to be assigned to a category you do the following
* edit mode
* click on a bar number
* mouse over a category
* mouse over a sub category
* select the required type from the list of actions
* select the required timing from the list of options

## KeyBinding

See [KeyBindings](https://github.com/arkayenro/arkinventory/wiki/MacrosAndKeyBindings#keybindings)
