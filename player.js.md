Player.js is a core module that implements a platformer `Player` class. This method depends on the [`Projectile`](projectile.js) and [`Input`](input.js) modules. In this method you will find:

* How to use `Player`
* Player Object Constructor
* Player Object Properties
* Player Object Methods
* Player Class Methods

## How to use `Player`
If you are a beginner to CAGE, please first see the [Tutorial](Tutorial). 

To add a player to the game, simply call the constructor function somewhere in your code. It will be added to the game for you when called. 

    new Player(1,1,{left:65,right:68,up:32},Sprite);

This will spawn in a Player at (1,1), with the controls A, D and Space for Left, Right and Jump respectively. The numbers in the third argument correspond to keyboard keycodes. Sprite is a `PlayerSprite` defined in `sprites.js`. For information on keyboard/mouse inputs, see [`Input`](input.js), and for more details on skinning (adding images) to your Players, see [`Images`](images.js).

## Player Object Constructor

    constructor(x,y,controls,sprite)

The `player` constructor takes in four arguments: `x`, `y`, `controls`, `sprite`.  
`x` and `y` are co-ordinates, in [u](main.js#key-variables-and-definitions), where the player is initially spawned.  
`controls` is an object which is used to assign keys to the player. By default, it should have the properties `left`, `right` and `up`, though other modules may require you to add extra keys to the `controls` object.  
`sprite` is used to draw the player. It can be any valid `Sprite`, but not a `Tile`. See [`Images`](images.js) for more on this. 

## Player Object Properties
The Player object inherits the following properties: `x`, `y`, `w`, `h`, `vX`, `vY`,`solid`. For more information on these, see [projectiles.js](projectiles.js).

Properties unique to the `Player` class are:  

      controls //stores the controls object passed to the Player constructor. 
      vXmax = (1/6)*u //Constant value, limits players x velocity.
      vYmax = (1/4)*u //Constant value, limits players y velocity.
      friction //used to store coefficient of friction on current surface. Frictional values defined in main.js
      isJumping //stores whether the player is currently jumping or not, used to prevent jumping when in the air
      sprite //stores the sprite objects passed to the constructor
      health //contains the current health of the player as a percentage
      playerNumber //Constant value, the number of the player, equal to the player's position in game.players + 1.

## Player Object Methods

    checkDir(dir)
    checkKeys(multiplier)
    draw()
    hit(damage)
    kill()
    update(multiplier)

### `PlayerObject.checkDir(dir)`
Check the direction of every collision, and the type of object the Player has collided with, and changes the player's values depending on the values within `dir`. `dir` is an array of values returned by [`LevelObject.colCheck(obj)`](level.js#levelobjectcolcheckobj)

### `PlayerObject.checkKeys(multiplier)` 
Checks which keys are pressed and moves the player depending on the value of `multiplier`. 
If the left/right key is pressed, and the players x velocity is less than the maximum velocity, it will increase the player's x velocity.

If the up key is pressed, and the player is not jumping, the players y velocity is decreased (increased in the up direction as (0,0) is the top left corner) and `PlayerObject.isJumping` is set to `true`.

The function then applies friction and gravity to `PlayerObject.vX` and `vY` respectively, in order to allow `PlayerObject.move()` to move the player appropriately.

### `PlayerObject.draw()`
Runs `PlayerObject.sprite.draw()` and passes it the current state of `PlayerObject`. See [Images](images.js) for more.

###  `PlayerObject.hit(damage)`
Decreased `PlayerObject.health` by `damage`, and if `health` falls below 0, calls `PlayerObject.kill()`
    
### `PlayerObject.kill()`
Called when the player falls offscreen or health falls below zero.
First calls `reset()` on the current `LevelObject`, before resetting `PlayerObject`'s `x`, `y`, `w`, `h`, `vX`, `vY`, and `health` to the default values. If you wish to change these simply change the values within this function.

### `PlayerObject.update(multiplier)`
This is the master function used to update the player. It follows this algorithm:

1. Check if the player has fallen below the screen and kill the player if it has.
2. Check which keys have been pressed using [`PlayerObject.checkKeys()`](#playerobjectcheckkeys)
3. Move the player using the [`Projectile` classes .move() method](projectiles.js#projectileobjectmove) 
4. Fetch a list of what the player has collided with, using the [`Level` classes `.colCheck(obj)` method](level.js#levelobjectcolcheckobj)  
5. Modify the player depending on what it has collided with, using [`PlayerObject.checkDir()`](#playerobjectcheckdir)
    