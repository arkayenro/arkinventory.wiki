# Rule Functions > Unwearable

```
unwearable( ignore_level_requirement )
```

Matches equipable items that your class cannot wear.

Item stats are not checked.

## Arguments

  * ignore_level_requirement - if this contains any value the item level requirement will be ignored

## Remarks

  * requires v31003.01 or higher

  * caters for hunters under 40 using leather, and above using mail

  * do not use `not unwearable( )` as you will end up with every item that cannot be equipped.  use [`wearable( )`](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Wearable) instead

  * requires v31004.14 or higher for the `ignore_level_requirement` option

## Examples

all unwearable items
```
unwearable( )
```

junk: unwearable soulbound items
```
sb( ) and unwearable( )
```

