# Rule Functions > Player Class

```
class( arg1, ..., argN )
```

Checks if any of the supplied arguments matches the players class

## Arguments

  * arg1...N (string) = player class names (localised and internal)

## Alias

playerclass
class

## Remarks

  * requires 30944.2 or higher

  * accepts either the localised name of the class or the internal string (english)
       * PRIEST, HUNTER, WARRIOR, DEATHKNIGHT, DRUID, ROGUE, PALADIN, WARLOCK, DEMONHUNTER, SHAMAN, MONK
       * GUILD, ACCOUNT

  * arguments will be lower cased and trimmed



## Examples

```
class( "hunter" )
```

