# Rule Functions > Bound

```
bound( arg1, ..., argN )
```

Checks if any of the supplied arguments match an items bound status

## Arguments

 * arg1..N (numeric) = bound state (see notes)

## Remarks

  * no argument will generate an error

## Notes

  * 0 = never binds

  * 1 = binds on use

  * 2 = bind on equip

  * 3 = bind on pickup / soulbound

  * 4 = binds to acount

## Also See

soulbound
accountbound

## Examples

all bind on equip items
```
equip( ) and bound( 2 )
```
