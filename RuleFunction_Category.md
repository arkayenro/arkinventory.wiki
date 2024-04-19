# Rule Functions > Category

```
category( arg1, ..., argN )
```

Checks if any of the supplied arguments match the default category of an item.

## Alias

  * `cat`

## Arguments

  * arg1...N (number matching a default category - check the item debug properties or bar/item category assignment)

## Remarks

  * no argument will generate an error

  * requires version 3.10.27 Alpha 7 onwards

## Examples

items that have a default category of consumables > food and drink
```
category( 437 )
```
