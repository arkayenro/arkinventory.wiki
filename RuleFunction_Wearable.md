# Rule Functions > Wearable

```
wearable( )
```

Matches items that your class can wear, and limits them to your primary armour type.

Item stats are not checked.

## Arguments

  * None

## Remarks

  * requires v31003.01

  * caters for hunters under 40 needing leather, and above needing mail

  * do not use `not wearable( )` as you will end up with every item that cannot be equipped.  use [`unwearable( )`](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Unwearable) instead

## Examples

```
wearable( )
```
