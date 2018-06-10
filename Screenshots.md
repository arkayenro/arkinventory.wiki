# Screenshots

## Accessing the Config

either through the blizzard addon menu system or you can assign a keybinding to open ArkInventory's config directly.

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/blizzard-config.jpg)

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/config-display.jpg)


## Bag

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-bag-changer.jpg)

  * Title frame: consists of the main icon, clicking on which will bring up the main menu, then the current characters name is displayed (in green for online and red for offline), lastly followed by several smaller icons which allow you to toggle the other display windows (as well as the current one), the close icon is obvious - this frame can be hidden if not required

  * Search frame: enter search text - this frame can be hidden if not required

  * Container frame: where your bars and items are displayed

  * Bag Changer frame: allows you to move, swap, add or remove a bag (it mirrors the same functionality that the Blizzard frame has) - note that while you have this frame displayed everything needs to be recalculated to cater for a lack of API functionality that can tell me when you've moved a bag so it will be slightly slower with this opened.  when you move the mouse over one of the bags it will highlight all the slots in that bag (you can change the colour if you need to). this frame can be hidden if not required

  * Status frame: is for showing how many empty slots you have remaining, if you only have normal bags you'll only have a single xx/yy (where xx is the number of empty slots and yy is the total number of slots), if you have profession, ammo or soulshard bags you will also see xx/yy variants for each type of bag, it also has the standard gold frame - this frame can be hidden if not required.  You can also format the emply slot status text via the config menus under Settings > Empty Slots > Display Format


## Bank (in offline mode)

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-bank-offline.jpg)

  * The character name will be shown in red (instead of green) and the item icons are faded when you are viewing a bag, bank or keyring in offline mode.

  * The item fading is an option that you can turn off if you want to see them at their normally displayed (alpha) level


## Guild Bank

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-vault.jpg)

  * The above shows a user with guild leader access.

  * total guild gold is displayed in the status window.


## Mail

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-mail.jpg)

currently view only


## Wearing

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-wearing.jpg)

currently view only

## Pets

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-pet.jpg)

## Mounts

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-mount.jpg)

## Currency

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-currency.jpg)
![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-currency-list.jpg) ![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-currency-list-search.jpg)

## Reputation

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-reputation-list.jpg) ![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-reputation-list-search.jpg)

## Searching


### Locally

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-bag-search.jpg)

ensure that the search frame is not hidden (config menu, settings page)

searching is done against an items name.  you can use LUA string patterns, see (link)

enter any text in the search field, as you enter a character any items that do not match are faded so that those that do are more obvious.  there is also a clear button on the right hand side that you can click on the clear the search text. (you can also just delete it manually)

### Globally

requires that the tooltip option to show item counts is enabled (otherwise all you get is a big list of items that you and all your alts have with no way of seeing whats where)

chat link and dressup clicks are functional

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-search.jpg)

![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-search-search.jpg)

