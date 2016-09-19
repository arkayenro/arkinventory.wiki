# Rule Variables (30708 or higher required)

## General

the rule environment is restricted, it has no access to anything except what i code in.  ie you cannot access any Lua functions, just basic operators and the rule functions.

the rule variables are a collection of item properties added to the rule environment that you can access directly when writing your own rule formula.  they allow you greater flexibility when writing your formulas.

the following variables are available in the rule environment;

i = the mostly internal object properties
* i.q (number)
* i.name (string)
* i.h (string)
* i.loc_id (number)
* i.bag_id (number)
* i.slot_id (number)
* i.ab (boolean)
* i.sb (boolean)
* i.count (number)
* i.r (boolean) readable
* i.age (number)

* i.fav (boolean) flagged as favourite (pets/mounts)
* i.bp (boolean) battlepet
* i.wp (boolean) wild pet


osd = object string decoded.  each part of the object string broken down into its individual components
* osd.class (string)
* osd.id (number)
* osd.itemstring (string)
* osd.name (string)
* osd.gemid[1..4] (table of number)
* osd.enchantid (number)
* osd.sourceid (number)
* osd.uniqueid (number)
* osd.suffixid (number)
* osd.suffixfactor (number)
* osd.specid
* osd.upgradeid
* osd.linklevel
* osd.bonusids[value1=true,valueX=true] (table of boolean, bonus id is key) use #osd.bonusids to work out how many there are

these also exist, but are unknown at this time, they could be other sets of bonus ids
* osd.unknown02[value1=true,valueX=true] use #osd.unknown02 work out how many there are
* osd.unknown03[value1=true,valueX=true] use #osd.unknown03 to work out how many there are


info = the in game information about the object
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
info.class == "item" and info.equiploc ~= "" and bonusid[665]
```
any item, that is equipable, and has a bonus id of 665

which you can write using the standard rule functions