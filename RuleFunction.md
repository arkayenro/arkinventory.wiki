# Rule Functions

## General

rule formulas essentially equate to either true or false depending on the functions and arguments you give.  false means an item didn't match, true means it did and will be assigned to that rule.

the default formula starts out as *`false`*, you don't need to keep that in your own rule formula, it's just a place holder so that a "blank" rule can be saved but wont match any item.

don't forget that there are system categories for the basic stuff, ie trash, skills, class, etc, which you can specifically assign an item to, so you shouldn't create a rule for the basic stuff unless you have a very specific reason.

when creating a rule formula, try to keep it as simple and short as possible, eg;

```
type( "armor" ) and subtype( "cloth" ) or subtype( "leather" ) or subtype( "mail" )
```

this does 3 separate calls to the subtype function.  you should always try and compress any same function or comparisons down to a single function call where possible. eg;

```
type( "armor" ) and subtype( "cloth","leather","mail" )
```

this would be quicker (although that particular function is pretty fast anyway), but some functions, like `outfit( )`, are fairly intensive so calling them as little as possible is good.

## Basics

  * function names are case sensitive, they need to be lowercase

  * the Lua logic operators *`and`*, *`or`*, *`not`* need to be in lowercase

  * the arguments passed to a function are normally case insensitive (converted to lower case for matching purposes), unless that function specifically requires an exact case match (eg periodictable)

  * leading and trailing spaces are trimmed from all arguments

  * code changes can cause a rule to become "damaged", it that happens then any rule using it will be flagged as damaged and will not be used until it is corrected and re-saved

  * where a function takes multiple arguments it acts as an explicit or. eg `name( "scroll", "elixir", "potion" )` is equivalent to `name( "scroll" ) or name( "elixir" ) or name( "potion" )`


## Functions

  * [Account Bound](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Accountbound), [Soul Bound](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Soulbound), [Bound](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Bound)
  * [Name](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Name)
  * [Id](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Id) (_removed_)
  * [Bonus Id](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Bonus)
  * [ItemString](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemString)
  * [Item Type](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemType), [Item SubType](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemSubType)
  * [Item Level (stat)](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemLevelStat), [Item Level (use)](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemLevelUse), [Item Level Below Average](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemLevelBelowAverage)
  * [Item Stat](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemStat), [Item Stat Active](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_ItemStatActive)
  * [Transmog](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Transmog)
  * [Equip Location](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_EquipLocation)
  * [Periodic Table](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_PeriodicTable)
  * [Tooltip](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Tooltip)
  * [Quality](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Quality)
  * [Expansion](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Expansion)
  * [Outfit](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Outfit)
  * [Junk](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Junk)
  * [Count](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Count)
  * [Stacks](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Stacks)
  * [Bag](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Bag)
  * [Location](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Location)
  * [Character Level Range](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_CharacterLevelRange)
  * [Vendor Price Under](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_VendorPriceUnder), [Vendor Price Over](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_VendorPriceOver)
  * [Usable](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Usable), [Wearable](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Wearable), [Unwearable](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Unwearable)
  * [Scrapable](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Scrapable)
  * Item Family
  * [TSM](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_TSM), [TSM Group](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_TSMGroup)
  * [Pet Type](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_PetType), [Pet Can Battle](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_PetCanBattle), [Pet Is Wild](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_PetIsWild)
  * [Mount Type](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_MountType)
  * [Category](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Category)

## Environment Variables

  * [Variables](https://github.com/arkayenro/arkinventory/wiki/RuleVariables)


## Third Party Rule Functions

Other players can write their own rule functions that you can download and use.  They work the same way as the system provided rule functions the only difference being that if you disable their mod then any rules using their function will become "damaged" and cannot be used until you either remove their rule function from the formula, or re-enable their mod.

 * [Good For Me](https://mods.curse.com/addons/wow/arkinventoryrules_goodforme) is an enhanced version of the [Usable](https://github.com/arkayenro/arkinventory/wiki/RuleFunction_Usable) function.

## Example Rules

Some example rules can be found [here](https://github.com/arkayenro/arkinventory/wiki/Rule_Examples)
