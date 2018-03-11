# Mounts
----

## KeyBinding

See [KeyBindings](https://github.com/arkayenro/arkinventory/wiki/MacrosAndKeyBindings#keybindings)

## How are they summoned?

* You are swimming/underwater
  * you arent holding down the shift key
    * check for viable underwater mounts, if you have any then use those
    * check for viable water surface mounts, if you have any then use those
  * you are holding down the shift key
    * clear the shift key

* you can fly here
  * you arent holding down the shift key
    * check for viable flying mounts, if you have any then use those
  * you are holding down the shift key
    * clear the shift key

* you arent holding down the shift key
  * check for viable land mounts
  * add all viable flying mounts - if use flying mounts as land mounts is enabled
  * add all viable water surface mounts - if use water surface mounts as land mounts is enabled
  * if there are any viable mounts in the list then use those
* you are holding down the shift key
  * check for viable water surface mounts, if you have any then use those
  * check for viable flying mounts, if you have any then use those

fallbacks

* check for viable water surface mounts, if you have any then use those

* check for viable flying mounts, if you have any then use those

* check for viable underwater mounts, if you have any then use those
