CAGE is a modular Game Engine, and is composed of two different types of script: Core Engine scripts and Modules, upon which your levels and assets will function.

## Core Files 
CAGE is composed of multiple core Javascript files which work together to create your game. These are:

`index.html`
`style.css`
`main.js`
`game.js`
`background.js`
`manifest.json`

These will set up a Game Stage for you to add objects, players, enemies and other modules onto. For more about these files, see their respective wiki page. For information on how to use these if you are new to CAGE, see the [Tutorial](Tutorial)

## Modules
These are scripts, such as `box.js` or `movingPlatform.js` which add functionality to your game. Some of these are more useful than others, and some build on the code of others. For example, `breakablePlatform.js` builds on the code for `platform.js` and so on. If you want to add a module to your code, it is important to include all of the modules it relies on. These modules can be found at [`/modules`](ChilliByte/CAGE/modules)

## Level Files
Once the Core Files have set up the game stage, and the Modules have been imported to add the required functionality to your game, Level files are where the stages are built, and the magic happens. The modules add *constructor functions*, which let you add objects to your game. For example:

`level1.add(new Platform(10,5,6,1,Red));`  
`//Adds a 6x1 Red Platform at (10,5) to Level 1`  
`//*Red* is a an instance of BlockColorTile. See images.js for more details`  

## Images
`images.js` and `sprites.js` deal with the way images are rendered to the screen. `images.js` contains the code to draw the images, and `sprites.js` is where the sprites are defined. For example, you may define a "DirtSprite" to use when making platforms. This would be done in `sprites.js` and you should see the page for that file for more details on how to achieve this

***
Now that you understand how CAGE works, head on over to the [Tutorial](Tutorial) to begin making your first CAGE game!