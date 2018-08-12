# Rule Functions > Item Stat

```
itemstat( arg1, ..., argN )
```

Checks if any of the supplied arguments are contained within the item's base stats

## Arguments

  * arg1...N (string) = pattern to search for

## Remarks

  * requires ArkInventory 3.08.11

  * only checks equipable items

  * does not check enchantments or gems

  * [string patterns](https://github.com/arkayenro/arkinventory/wiki/StringMatching) can be used

  * no argument will generate an error

## Examples

```
itemstat( "strength", "agility" )
```

```
itemstat( "agility" ) and itemstat( "critical" )
```
