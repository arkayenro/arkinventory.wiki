# Rule Variables (30708 or higher required)

## General

the rule environment is restricted, it has no access to anything except what i code in.  ie you cannot access any Lua functions, just basic operators and the rule functions.

the rule variables are a collection of item properties added to the rule environment that you can access directly when writing your own rule formula.  they allow you greater flexibility when writing your formulas.

the following variables are available in the rule environment;

* i (table) = object properties
* class (string) = object class
* info (table) = in game information about the object
* osd (table) = the object string broken down into its individual components

## i
* i.q (number, quality)
* i.name (string)
* i.h (string, hyperlink)
* i.loc_id (number)
* i.bag_id (number)
* i.slot_id (number)
* i.ab (boolean, accountbound)
* i.sb (boolean, soulbound)
* i.count (number)
* i.r (boolean, can be read)
* i.age (number, seconds since 1900 or something)

* i.fav (boolean, flagged as favourite pets/mount)
* i.bp (boolean, is battlepet)
* i.wp (boolean, is wild pet)


## osd
* osd[1 thru X] (each component of the hyperlink starting with class)
* osd.h (string, clean itemstring)
* osd.class (string)
* osd.id (number)
* osd.slottype (number)

(items)
* osd.h2 (string, internal version of h)
* osd.enchantid (number)
* osd.gemid[1 thru 4] (table of number)
* osd.suffixid (number)
* osd.suffixfactor (number)
* osd.uniqueid (number)
* osd.linklevel (number, note osd[10] is reset to 0)
* osd.specid (number, note osd[11] is reset to 0)
* osd.upgradeid
* osd.sourceid (number, note osd[13] is reset to 0)
* osd.bonusids[value1=true,valueX=true] (table of boolean, is nil if no bonus ids, bonus id is the key, use #osd.bonusids to work out how many there are)
* osd.upgradelevel (number)

the remainder (typically the relic weapon gem ids) can only be accessed via their numeric entries.  use osd.custom to know where those start

(keystones)
* osd.instance (number, instance id of the dungeon)
* osd.level (number, mythic+ level)
* osd.status (number, 1 = active, 2 = depleted)
* osd.bonusids[value1=true,valueX=true] (table of boolean, is nil if no affix ids, affix id is the key, use #osd.bonusids to work out how many there are)

## info
* info.class (string)
* info.id (number)
* info.name (string)
* info.q (number)
* info.ilvl (number)
* info.itemtype (string)
* info.itemtypeid (number)
* info.itemsubtype (string)
* info.itemsubtypeid (number)
* info.stacksize (number)
* info.equiploc (string)
* info.texture (string)
* info.vendorprice (number, -1 = unsellable)

example

```
info.class == "item" and info.equiploc ~= "" and info.bonusid[665]
```
any item, that is equipable, and has a bonus id of 665