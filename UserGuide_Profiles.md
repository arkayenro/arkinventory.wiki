# User Guide > Profiles

Profiles in ArkInventory are now just a container for the three [Blueprint](https://github.com/arkayenro/arkinventory/wiki/UserGuide_Blueprints) objects, they don't do anything else.

In most mods you could just change to a different profile and you would end up with a completely different setup but with ArkInventory that may not be the case as the actual config data is stored in those three objects, not the profile itself.

It is possible to two profiles that use the same three objects and when you switch between them nothing will happen and any changes you make in one, will happen to the other because they use the same Blueprint objects (which is what actually holds the setup config).

If you want profiles to be completely different you must use a different Style, Layout and Category Set, and this is the whole point of having those three objects separate from the profile, as this way you can share them across profiles without having to re-enter all the data again at the profile level.