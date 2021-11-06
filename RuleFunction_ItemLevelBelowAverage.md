# Rule Functions > Item Level Below Average

```
belowaverage( levelsbelow, minimum )
```

## Arguments

  * levelsbelow (numeric) = the number of item levels below your current overall average level

  * minimum (numeric) = the minimum item level to apply to (defaults to 1 if not supplied)

## Return

 * boolean - True if the iLevel of an equipable item is equal to or higher than _minimum_ and equal to or lower than the average item level minus _levelsbelow_, otherwise False

## Remarks

  * requires version 30958.4 or higher

  * the iLevel can be found on the debug info menu for that item

  * this is a pure item level (stat) check, it does not take into account class or other restrictions

  * this only applies to equipable items

  * when only the _levelsbelow_ argument is specified then the _minimum_ will default to 1

  * no arguments will generate an error

  * if _levelsbelow_ is less than zero it will generate an error

  * if _minimum_ is less than zero it will be reset to 1 without generating an error

  * if the calculated item level difference goes below 1 it will be reset to 1

## Examples

any equipable item that is between item level 1 and 10 levels below your overall average item level
```
belowaverage( 10 )
```

any equipable item that is between item level 98 and 10 levels below your overall average item level
```
belowaverage( 10, 98 )
```
