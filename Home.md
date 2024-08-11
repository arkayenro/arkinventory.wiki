# Changes for War Within

Please [read this page](https://github.com/arkayenro/arkinventory/wiki/WarWithinChanges) they should provide some help

# Changes for Classic

Please [read this page](https://github.com/arkayenro/arkinventory/wiki/ClassicChanges) they should provide some help

# Changes for Legion

Please [read this page](https://github.com/arkayenro/arkinventory/wiki/LegionChanges) they should provide some help

# Beta Versions

ensure you make a backup copy of your saved variables file *before* installing a beta version - you may be unable to revert back to your previous version without that backup.

your saved variable file is normally located in `...\World of Warcraft\WTF\Account\yourwowaccount\SavedVariables\ArkInventory.lua`

a simple way to back it up is to just do a copy and paste (while the game isn't running) then rename the new file (using the version number of AI is a good idea), eg `ArkInventory-30406.lua`



# About

ArkInventory (AI or ARKINV) is an inventory mod that was based off EngInventory when the BtS 2.0.0 patch came out and I needed a working replacement.

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-bag.jpg)

AI's display windows are built from "virtual bars", you assign categories (either the default ones or ones you create via rules) to bars so that items in that category are displayed on the specific bars you want. There is no limit to the number of bars you can have inside a window but obviously you only have so much screen real estate before it becomes "too many".


AI uses several methods to assign a default category to an item such as what professions you have, tooltip scanning, basic type/subtype and PeriodicTable. You then assign those categories to a virtual bar.


As the default categories are not perfect, or will be viable for the way some people play, you can over-ride them by creating a rule that matches either a single or multiple items.



# Keybindings

AI will toggle via any of the various inbuilt "open bag" KeyBindings but does come with its own assignable KeyBinding should you use to use a different key.

There are also KeyBinding choices to access the various other parts and functions of AI.

To access your KeyBindings;
  * Press `ESCAPE` to bring up the blizzard menu.
  * click on `Key Bindings`.
  * scroll down to ArkInventory.
  * bind the keys you want to use (or unbind if required).



# Reporting Bugs

Before reporting a bug (or asking a question) please check the [FAQ](https://github.com/arkayenro/arkinventory/wiki/FAQ) and the [issues list](https://github.com/arkayenro/arkinventory/issues) to see if the bug you are about to report has already been reported (or dealt with).

After checking that your bug hasn't been reported you can [create a new issue](https://github.com/arkayenro/arkinventory/issues/new).


When entering an issue please make sure that you include the following;

  * the AI version number (not the svn revision number).
  * the language (if not english).
  * a screenshot for visual bugs (if you can't explain it clearly).
  * the error message(s) (if you have an error mod installed then the entire stack trace would be even better).

# Known Issues
  * replacing a larger bag with a smaller bag can leave some items highlighted (if bag highlight is enabled)
  * moving an item from one guild bank tab to another will leave a ghost item behind until you view that tab again (it also increases the tooltip count for that ghost item).
  * honor token icon displays the faction for the logged on character, not the displayed character

# Version History

If you really want to see what got changed in each revision there is a [`VersionHistory.txt`](https://github.com/arkayenro/arkinventory/wiki/VersionHistory) file included that has all those details.  It's also (presuming I've updated it recently) in the Wiki (just click on the link above)



# To Do List

Currently empty, or at least nothing major. `ReadMe.txt` may have some entries.



# [Screenshots](https://github.com/arkayenro/arkinventory/wiki/Screenshots)
# [Profiles](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Profiles) / [Blueprints](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Blueprints)
# [Custom Categories](https://github.com/arkayenro/arkinventory/wiki/CustomCategories)
# [Rules](https://github.com/arkayenro/arkinventory/wiki/Rules)
# [Actions](https://github.com/arkayenro/arkinventory/wiki/Actions)
# [Data Broker Objects](https://github.com/arkayenro/arkinventory/wiki/LDB)
