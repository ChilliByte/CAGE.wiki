# How CAGE works
CAGE is a modular Game Engine, and is composed of two different types of script: Core Engine scripts and Modules

## Core Files 
CAGE is composed of multiple core Javascript files which work together to create your game. These are:

`index.html`
`style.css`
`background.js`
`main.js`
`game.js`


These will set up a Game Stage for you to add objects, players, enemies and other modules onto. For more about these files, see their respective wiki page. For information on how to use these if you are new to CAGE, see the Tutorial

## Modules
These are scripts, such as `box.js` or `movingPlatform.js` which add functionality to your game. Some of these are more useful than others, and some build on the code of others. For example, `breakablePlatform.js` builds on the code for `platform.js` and so on. If you want to add a module to your code, it is important to include all of the modules it relies on. These modules can be found at [`/modules`](ChilliByte/CAGE/modules)