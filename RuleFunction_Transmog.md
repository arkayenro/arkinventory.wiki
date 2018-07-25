# Rule Functions > Transmog

```
transmog( )
```

Checks if an item has an appearance you have not learnt on any class (including ones you may not have)

## Alias

  * `xmog`

## Arguments

  * None

## Examples

```
transmog( )
```

***
if you only have characters that can wear cloth or leather then only check for transmog items in those subtypes
```
type( "armor" ) and subtype( "cloth","leather" ) and transmog( )
```
