# Rules

What are rules? Rules let you to categorise your items exactly the way you want to by allowing you to use various bits of item data to write a formula that will match that item (and others like it).


Once you have your rule created you simply assign it to the bar of your choice so that the items that match the rule will are displayed on that bar.  Allowable rule functions can be found [here](https://github.com/arkayenro/arkinventory/wiki/RuleFunction) and some example rules can be found [here](https://github.com/arkayenro/arkinventory/wiki/Rule_Examples)


Rules are global, that is every Category Set can see every rule you create, but they can be enabled or disabled per Category Set and are set to disabled by default when you create a new Category Set.


![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-rules-view.jpg)


## Basics

**Rule**: the number assigned to this rule. you cannot modify this value. rule numbers are assigned sequentially.


**Enabled**: tick this if you want the rule to be used. disabled rules are ignored. default value is ticked.


**Order**: rules are processed in ascending numerical order based on this value. default value is 0. if you find that another rule keeps picking up an item you want elsewhere then you would create another rule with a lower order to place it in the proper location. rules with the same order number are processed in a potentially random sequence (or at least one that cannot be known beforehand) so only reuse the same order number if the rules would not have any overlapping items.


**Description**: a description of the rule.


**Formula**: a formula that defines which items match a rule, defaults to false.


![](https://github.com/arkayenro/help/blob/master/arkinventory/images/window-rules-edit.jpg)

