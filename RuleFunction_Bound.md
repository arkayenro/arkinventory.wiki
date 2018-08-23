# Rule Functions > Bound

```
bound( arg1, ..., argN )
```

Checks if any of the supplied arguments match an items bound status

## Arguments

 * arg1..N (numeric) = bound state (see notes)

## Remarks

  * requires version 3.08.11

  * no argument will generate an error

## Notes

  * 0 = never binds

  * 1 = binds on use (becomes soulbound when used)

  * 2 = binds on equip (becomes soulbound when equipped)

  * 3 = binds on pickup (becomes soulbound when received)

  * 4 = binds to acount

## Also See

  * [Account Bound](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Accountbound)
  * [Soul Bound](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Soulbound)

## Examples

all bind on equip items
```
equip( ) and bound( 2 )
```
