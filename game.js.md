Game.js contains the `Game` object, as well as the render loop

## Game Object
The game object contains important properties and methods for the game to run

### Game Properties:
`paused` 
`debug` 
`levels` 
`players`
`hud`
  
`paused` and `debug` store whether the game is paused and whether the game is in debug mode. `levels`, `players` and `hud` are arrays which contain the relevant objects. the `Level`, `Player` and `HUD` modules should push to these arrays when a new object of one of these types is created

### Game Methods

`pause()`
`play()`
`kill()`

These should be self explanatory, but `game.pause()` temporarily pauses the game, `game.play()` plays the game, and `game.kill()` redefines the `render()` function so that it does nothing

## The Render Loop
This is a loop of code that is run every frame, which tells the game to update itself and to draw itself to the canvas. Among other things.

First, it generates a multiplier based on the difference in time between frames. I set this to 1 for my demo game, but to enabled delta time, just delete the 1 and uncomment the code.

    currentTime = new Date().getTime();
    delta = currentTime - oldTime;
    oldTime = currentTime;
    multiplier = /* delta/16.6 */ 1;
 
Then, it updates the game, if it isnt paused:

    if(!game.paused) {
        //First update all of the game elements
        game.levels[currentLevel].update(multiplier);
        Player.updateAll(multiplier);
    }

`LevelObject.update()` and `Player.updateAll()` are documented in the [Level](level.js) and [Player](player.js) documentation. 

After updating all the objects, it draws them all, regardless of whether the game is paused or not. This is for aesthetic reasons, but feel free to move this code inside the earlier conditional if you so wish

    //Clear The Last Frame
    c.clearRect(0, 0, 40*u, 20*u);
    
    //Then Draw everything
    game.levels[currentLevel].draw();
    Player.drawAll();
    HUDElements.drawAll();

The drawing functions are documented in [Level](level.js) [Player](player.js) and [HUD](hud.js) 

Finally, if the game is in debug mode, it calls the debug function, before calling the render function again.

    if(game.debug) {
        debug();
    }
    //Call the next frame
    requestAnimationFrame(render);
