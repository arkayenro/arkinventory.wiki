# Rule Functions > ItemString

```
itemstring( arg1, ..., argN )
```

Checks if any of the supplied arguments match (or partially match) the Blizzard itemstring

## Arguments

  * arg1...N (numeric or string)

## Remarks

  * added in version 30714

  * the itemstring can be found on the debug info menu

  * partial matches can made, use a string to specify suffix, enchants and gems

  * if argument is numeric it will be converted to an item itemstring

## Examples

```
itemstring( 1, 2, 3, 4, 5 )
```

```
itemstring( 1, "empty:0:27" )
```

```
itemstring( "item:12:1:0:0:0:3", "spell:54" )
```
