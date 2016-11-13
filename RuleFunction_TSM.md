# Rule Functions > TSM

```
tsm( arg1, ..., argN )
```

Checks if the item in a TSM Group whose name matches any of the supplied arguments

## Arguments

  * arg1...N (string) = TSM Group name

## Remarks

added in 30720

requires TradeSkillMaster 3 or higher

Regex string patterns can be used so any "magic" regex character `( ) . % + - * ? [ ^ $` within the arguments must be escaped with the `%` character.  At minimum the TSM group separator `->` must be replaced with `%->` or it will not match properly.

in TSM, items from sub groups are displayed as members of the parent group.  the rule function is coded so that you can search for an item two ways, either exact matching the group name, or by adding a regex pattern to the end of the argument to check all sub groups as well (you would use the wildcard to match what you see displayed in TSM).

after adding/renaming/moving/deleting a group, or adding/removing an item to/from a group you will need to refresh the ArkInventory window to pick up those changes.

## Examples

```
tsm( ) = in any group
```

```
tsm( "test" ) = is in a group named test
```

```
tsm( "test1", "test2" ) = is in a group named either test1 or test2
```

```
tsm( "test%->sub1" ) = is in a group named test->sub1
```

```
tsm( "test1%->%a-%->test2" ) = is in any sub group of test1 where the third level sub group is named test2
```

