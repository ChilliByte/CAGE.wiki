Level.js is a core module that creates a class for platformer levels. The module uses some methods of [`Player`](player.js). On this page you will find:  

* How to use `Level`
* Level Object Constructor
* Level Object Properties
* Level Object Methods 

## How to use Level
If you are a beginner to CAGE, please first see the [Tutorial](Tutorial).  
   
First create a new level:  

    var level1 = new Level(60,noBg,noFg);

Then add objects to it:  

    level1.add(new Platform(16,60,1,4));

For more details on `Level`, read ahead.  
  
## Level Object Constructor
    constructor(length,background,foreground)

The level constuctor takes 3 arguments:  
`length`, length of the level in tiles. Should be an integer, but any positive real number is valid.  
`background` and `foreground`, which are both `Background`s, defined in [images.js](Images). `LevelObject.draw()` first draws `background`, then all of the level objects, and then foreground  over the entire game. Use these to draw decorations in your game.

## Level Object Properties

    len = length*u;  //converts the length in tiles to length in Game Pixels and stores it.
    offset = 0;  //counter used to store how far the level has scrolled
    statics = [];  //statics, dynamics and collectibles are 3 arrays 
    dynamics = [];  //used to store the 3 different possible types of objects in the game.
    collectibles = []; //read more on these three arrays below.
    background = background; //These two properties store the background
    foreground = foreground; //and foreground given to the constructor function
    scrollLock = false; //this property is used to stop the level from scrolling when set to true, if you so require.
    index = game.levels.length-1; //used to store the current level number. 
  
`static` objects are objects which do not move relative to the co-ordinate system. They are not updated every frame, and neither are they informed when interacted with, unless another module specifically targets them.  

`dynamic` objects move between frames, be they enemies, platforms, or projectiles. They are updated every frame, and they are informed when interacted with, so that the objects can interact. All dynamic objects call `Level.colcheck()` to check for collisions. 

`collectible` objects are also updated every frame, but they do not collide with anything, and their update function checks for collisions with players and nothing else. This could be changed by modifying `collectibles.js` or writing your own module, if you so wish.

| Type           | Updated every frame? | Checks for collisions?      | Informed of collisions? |
|----------------|----------------------|-----------------------------|-------------------------|
| `statics`      | No                   | No                          | No                      |
| `dynamics`     | Yes                  | Yes                         | Yes                     |
| `collectibles` | Yes                  | Only with Player by Default | No                      |

## Level Object Methods:
    add(...args)
    colCheck(obj)
    draw()
    reset()
    scroll(x)
    update(multiplier)
     
### `LevelObject.add(...args)`
Takes a list of Game Objects as arguments, and if they are of a valid type(`static`, `dynamic`, or `collectible`), adds them to the relevant arrays in the `LevelObject`, if an object is of an invalid type, it outputs an error to the console with the offending object, but continues adding objects to the scene.

### `LevelObject.colCheck(obj)` 
Takes a Game Object, `obj`, and checks for collisions between any of the `LevelObject.statics`, or any of the `LevelObject.dynamics`. It returns an array of directions(either `"u","d","l" or "r"`), and after each direction, the name of the type of object it collided with. Any dynamic objects `obj` collides with will have their `collision` methods called wth `obj` as an argument

### `LevelObject.draw()`
Calls the `draw()` method of, in order: `LevelObject.background`, `LevelObject.statics`, `LevelObject.dynamics`, `LevelObject.collectibles`, and `LevelObject.foreground`

### `LevelObject.reset()`
Loops through `dynamics`and calls each objects `reset()` method.

### `LevelObject.scroll(x)`
Loops through `statics`, `dynamics`, and `collectibles` and scrolls them by decreasing each objects x co-ordinate by x. Increments `LevelObject.offset` by x, before calling `Player.scroll(x)`;

### `LevelObject.update(multiplier)`
This method first calls the `update(multiplier)` methods for all `dynamic` and `collectible` objects in `LevelObject`, before running code to check if the level should be scrolled, and handling level changing if the player is off screen.
  