Index.html is used to load all of the relevant modules and levels into the game, as well as to build the menu elements.

### index.html
To include a script file, be it a module or a level, insert the following line, modified, into your file:  
    <script src="pathTo/yourFile.js"></script>

Scripts are loaded sequentially from top to bottom, so make sure you include your file after any modules it relies on, and before and modules that rely on it.

Menus are also written in this file, to learn more about how to create a menu, see the wiki page on [Menus](Menus)

### style.css
This file is used to style the game and menus, and is not in anyway different to a normal website stylesheet. There are a few styles in the provided stylesheet, but you are free to write your own if you require