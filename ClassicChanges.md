ArkInventoryClassic is no longer available.  Please use the normal ArkInventory addon

If you previously had ArkInventoryClassic installed you can transfer its config over by doing the following;

go to the `...\World of Warcraft\_classic_\WTF\Account\...account name...\SavedVariables` folder

rename `ArkInventoryClassic.lua` to `ArkInventory.lua` -  note if you've already started ArkInventory then you may have to delete the old `ArkInventory.lua` file first

Edit `ArkInventory.lua` and right at top change;

`ARKINVDBCLASSIC = {`

to

`ARKINVDB = {`

Save the file