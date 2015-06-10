# Restack / Cleanup (under construction)

You have the option of using Blizzards Cleanup (much faster), or my Restack code (more customised).

Both variants will abide by the Ignore Cleanup option for each bag

The Restack variant ignores the Fill Leftmost Bags option

The Cleanup process is as follows;
 * Bag
   * SortBags

 * Bank
   * SortBankBags
   * if Reagent Bank is unlocked
     * Deposit All Reagents
     * SortReagentBankBags

The Restack process is as follows;
  * Bag
    * Compact
      * compress all items into as few stacks as possible
    * Consolidate
      * fill up empty profession slots with items from normal bags

  * Bank
    * Compact
      * compress all items into as few stacks as possible
      * if Deposit all Reagents is enabled top up any non full stacks with items from your bags

    * Consolidate
      * if Regent Bank is unlocked - fill up empty profession slots with items from the reagent bank
      * fill up empty profession slots with items from normal bank slots
      * if Deposit all Reagents is enabled fill up empty profession slots with items from your bags

      * if Regent Bank is unlocked - fill up empty reagent bank slots with items from normal bank slots
      * if Regent Bank is unlocked and Deposit all Reagents is enabled fill up empty reagent bank slots with items from your bags
      * if Deposit all Reagents is enabled fill up empty bank slots with items from your bags
