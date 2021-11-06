# Rule Functions > Item Level Below Average

```
belowaverage( levelsbelow, minimum )
```

## Arguments

  * levelsbelow (numeric) = the number of item levels below your current average level

  * minimum (numeric) = the minimum item level to apply to (defaults to 1 if not supplied)

## Return

 * boolean - True if the iLevel of an item is equal to or higher than _minimum_ and equal to or lower than the average item level minus _levelsbelow_, otherwise False

## Remarks

  * the iLevel can be found on the debug info menu for that item

  * when only the _levelsbelow_ argument is specified then the _minimum_ will default to 1

  * no argument will generate an error

  * any number less than zero will generate an error

  * if the calculated item level difference goes below 1 it will be reset to 1

## Examples

```
belowaverage( 10 )
```

```
belowaverage( 10, 98 )
```
