Main.js contains the key game variables, code to start the game once the page has loaded, and code to set the size of the Chrome App Window. You should only really need to set you game variables.

### Key Variables and Definitions:
    canvas, //Stores the HTML Canvas Element
    c, //The canvas context, used for drawing
    tilesX = 40, //The number of tiles across the screen
    tilesY = 20, //The number of tiles vertically on screen
    pixelsPerTile = 100, //The number of game pixels per tile, more details below
    u = pixelsPerTile, //u is used as a shorthand to save space.
    currentTime = 0, //used for delta timing, if you wish to use it.
    oldTime = 0, //currentTime and oldTime both store unix timestamps each frame, with oldTime storing the previous frames timestamp.
    delta = 0, //stores the difference between the currentTime and oldTime
    keys = [], //Array which stores which keys are being pressed with a boolean
    modules = [], //Array to store which modules are included, used to check if dependencies are met
    totalModules, //Used to make sure all modules are loaded correctly
    currentLevel = 0, //Used to store the currentLevel
    totalLevels, //Used to check all the levels have loaded properly

Your game will almost certainly require more variables than this, and the default main.js comes with extra variables to work with the default modules. You do not need to remove these if you don't need them, they will be deleted for you.

Game pixels are independent of screen size, to make sure the game runs correctly regardless of the screen size. The game, by default is 4000 by 2000 pixels, and it is then resized by CAGE to the size of your screen.

### Functions
See [`/application/main.js`](/ChilliByte/CAGE/tree/master/application/main.js) for code  
  
`window.onload()`  
Runs `reset()`, fetches the canvas, gets its context and sets its size.
Then calls `render()` (See [`/application/game.js`](/ChilliByte/CAGE/tree/master/application/game.js)) or [game.js wiki](game.js)) if the level files are loaded correctly. This is done via `scriptCount()`
  
`reset()`  
Moves the chrome window to the top left corner, and sets it to max width and height
If you wish to adapt CAGE for a webpage, simply remove this function, though this is not reccommended
  
`scriptCount(type)`  
Loops through `index.html`, and counts the number of included scripts in the folder "type", and returns it.