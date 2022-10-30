# Rule Functions > Unwearable

```
unwearable( )
```

Matches equipable items that your class cannot wear.

Item stats are not checked.

## Arguments

  * None

## Remarks

  * requires v31003.01

  * caters for hunters under 40 using leather, and above using mail

  * do not use `not unwearable( )` as you will end up with every item that cannot be equipped.  use [`wearable( )`](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Wearable) instead

## Examples

all unwearable items
```
unwearable( )
```

junk: unwearable soulbound items
```
sb( ) and unwearable( )
```

