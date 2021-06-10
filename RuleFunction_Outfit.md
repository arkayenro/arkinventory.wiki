# Rule Functions > Outfit

```
outfit( set1, ..., setN )
```

Matches items in sets from outfit mods, eg [Outfitter](http://wow.curse.com/downloads/wow-addons/details/outfitter.aspx), [ClosetGnome](http://wow.curse.com/downloads/wow-addons/details/closet-gnome.aspx), [ItemRack](https://www.curseforge.com/wow/addons/itemrack), [GearQuipper](https://www.curseforge.com/wow/addons/gearquipper), or the standard Blizzard Equipment Manager

## Arguments

  * set1...N (string) = outfit name

## Remarks

  * if passed no arguments will return true if the item is in any set

  * dynamically chooses depending on which outfit mod is active

 * GearQuipper requires v30950.4 or higher

## Issues

  * after changing the set an item belongs to in the outfit mod you may need to use the reload menu option in ArkInventory to have it update to the new category

## Examples

```
outfit( "arcane resist" )
```

```
outfit( "fishing" )
```

```
outfit( )
```
