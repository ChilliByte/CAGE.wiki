CAGE handles keyboard and mouseclick events via the input.js module. In this article you will find:

* How to check a keyboard key is pressed
* How to fetch mouseclick events

## Fetching Keyboard Events
When a key is pressed, the global `keys` array is updated with a `true` value at `keys[keycode]`  
Keycodes are numbers assigned to keys and you can find these using [keycode.info](keykode.info)
For example, the `D` key is keycode 68. When `D` is pressed, keys[68] returns `true`.
If the key has never been pressed, `undefined` is returned, else `false`, if the key is not currently being pressed.