CAGE handles keyboard and mouseclick events via the input.js module. In this article you will find:

* How to check a keyboard key is pressed
* How to fetch mouseclick events

## Fetching Keyboard Events
When a key is pressed, the global `keys` array is updated with a `true` value at `keys[keycode]`    
Keycodes are numbers assigned to keys and you can find these using [keycode.info](keykode.info)  
For example, the `D` key is keycode 68. When `D` is pressed, `keys[68]` returns `true`.  
If the key has never been pressed, `undefined` is returned, else `false`, if the key is not currently being pressed.  

For example, your `keys` array will most likely look something like this:  

       [undefined × 32, false, undefined × 35, true]

## Fetching MouseDown Events
The `input` modules adds a method, `getPosition(e)` which returns an object of `[x,y]` values when the arrays is clicked. To use the function, simply call it within the `CanvasClickHandler()` Function and use it as you require.

`getPosition(e)` returns:

    screenX // Location where pressed on the screen, x
    screenY // and y. Depends on client display
    canvasX // Location on canvas where pressed on the canvas. Pixel size equal to screenX and Y, but offset 
    canvasY // Depending on client display.
    gameX   // Location of click in game pixels
    gameY   // Independent of client screen

Example Use:

    function CanvasClickHandler(e) {
        var coords = getPosition(e); // e contains player click event
        game.players[0].x = coords.gameX;
        game.players[0].y = coords.gameY; // Moves player 1 to the location of the click in game.
    }