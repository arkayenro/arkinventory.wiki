# Rule Functions > Category

```
category( arg1, ..., argN )
```

Checks if any of the supplied arguments match the default category an item is assigned.

## Alias

  * `cat`

## Arguments

  * arg1...N (number matching a default category - check the debug properties)

## Notes

  * requires an argument

  * requires version 3.10.27 Alpha 7 onwards

## Examples

items that have a default category of consumables > food and drink
```
cat( 437 )
```
