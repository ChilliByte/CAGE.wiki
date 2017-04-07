# Making your first game with CAGE
![Screenshot of a simple game](images/basicGameScreenshot.png)

Game development seems complicated, but with CAGE, once you're set up, it's surprisingly easy! You can get a simple game like the one shown set up, with about three lines of your own code!

The rough steps you need to follow are:
1. Setting up your IDE with a new project
2. Importing the core CAGE files
3. Adding the necessary modules
4. Writing your first level!
5. Hooking up the menu to play the game!

## 1) Setting up your IDE
I used the Chrome Dev Editor on my Chromebook to write CAGE and both of the games I made, but any IDE, or even any plaintext editor (such as Notepad, if you really can't use something more usable), will be more than sufficient.

Create a folder with a handy name, such as `CAGEFirstGame`, or whatever seems most appropriate to you. It'll be where the core CAGE files will go. Inside the folder, create 3 more folders, called `assets`,`modules` and `levels`. Once you've done that, you can move onto step 2.

## 2) Importing the core CAGE Files.
From the repo, download and save the following files inside the folder you made:
`index.html` `style.css` `main.js` `game.js` `background.js` `manifest.json`
 
For this game, they need no modification, but feel free to experiment! Try changing the text in `index.html` to the name of your first game! Change the colours in `style.css`! If you break something, just redownload the relevant files. To learn about what they do in more detail, see the relevant wiki pages for each file, but here is a short explanation:

[`index.html`](/ChilliByte/CAGE/tree/master/game/DemoApp/index.html): The main webpage that the Chrome App loads - the  Game Canvas and Menus are here  
[`style.css`](/ChilliByte/CAGE/tree/master/game/DemoApp/style.css): Controls the styling of index.html. Mainly used to style menus.  
[`main.js`](/ChilliByte/CAGE/tree/master/game/DemoApp/main.js): Contains important game variables, and code to run the game once the page has loaded.  
[`game.js`](/ChilliByte/CAGE/tree/master/game/DemoApp/game.js): Contains the main render loop, which tells the player, level and hud to update and draw themselves  
[`background.js`](/ChilliByte/CAGE/tree/master/game/DemoApp/background.js): Script to tell Chrome which page to open when it loads the app runtime, run before CAGE starts  
[`manifest.json`](/ChilliByte/CAGE/tree/master/game/DemoApp/manifest.json)  : JSON Data used to tell Chrome what the app is and what permissions it requires.

You will also need the `icon_128.png` and `icon_16.png` files. The can be found at [`/application/assets/`](/ChilliByte/CAGE/tree/master/application/assets). Put them in the assets folder of your project.

As it is, opening index.html in your file browser opens your code in your preferred web browser. In order to run your code as a Chrome App, you need to install it as an Unpackaged Application. Go to [chrome://extensions](chrome://extensions) in Chrome. If you havent already, check "Developer Mode" in the top-right corner. Four buttons should now appear. For now we only need the `Load Unpacked Extension` button. Press it, locate your folder, and open it. Your App should now be installed in Chrome! Press Launch to see it in action!

## 3) Adding the necessary modules

We're close to writing your first level. First, you need to import the modules that will let you do this. You can't create a platform for your player if you dont have `platform.js` or `player.js` installed now, can you? Go ahead and download these from [/modules](/ChilliByte/CAGE/tree/master/modules). These modules however, have dependencies, and you need to install the modules they rely on to function. For example, `Player` and `Platform` are boths special types of `Box` and so we need the Box module too. The modules you will need for this tutorial are:

[`modules/box.js`](/ChilliByte/CAGE/tree/master/modules/box.js)  
[`modules/hud.js`](/ChilliByte/CAGE/tree/master/modules/hud.js)  
[`modules/images.js`](/ChilliByte/CAGE/tree/master/modules/images.js)      
[`modules/input.js`](/ChilliByte/CAGE/tree/master/modules/input.js)  
[`modules/level.js`](/ChilliByte/CAGE/tree/master/modules/level.js)  
[`modules/menus.js`](/ChilliByte/CAGE/blob/master/game/DemoApp/modules/menus.js)  
[`modules/platform.js`](/ChilliByte/CAGE/tree/master/modules/platform.js)  
[`modules/player.js`](/ChilliByte/CAGE/tree/master/modules/player.js)  
[`modules/projectile.js`](/ChilliByte/CAGE/tree/master/modules/projectile.js)  
[`modules/sprites.js`](/ChilliByte/CAGE/tree/master/Game/DemoApp/sprites.js)  

Just add those to your `modules` folder and you should be ready to go!

## 4) Writing your first level!
Finally, you've set up CAGE and imported the modules you want to use, now the fun stuff begins - creating a level. in your /levels folder create a file called "basic.js" and in it write `console.log("Level 1 loaded!")`. This way, we'll be able to see if our game has been included.

Now, go to `index.html` in your IDE. In it, you can see that I have already linked in all of the required modules for this demo and I have included a single level. Every line that looks like this: `<script src="levels/basic.js"></script>` is loading a piece of code, and if you decide to create a new level file, or add a new module, you need to make sure you include it like this so that it is actually seen by Chrome and loaded.

Now, back to level design. Go back to editing `basic.js`. Inside it, type the following:

    var basicLevel;` 
    basicLevel = new Level(60,noBg,noFg);
    basicLevel.add(
        new Platform(0,18,30,2,dirt),
        new Platform(30,17,30,3,dirt)
    );

This defines a `basicLevel`, which is 60 tiles long. It adds 2 platforms to the level. For more details on what this code does, see the [level.js wiki page](level.js) and the [platform.js wiki page](platform.js). In essence, we are creating a `new Level`, and are `add`ing to it a list of `Platform`s. Two, to be exact.   
  
If you wish to add other modules, say enemies or coins or sheets of ice, you would add the relevant objects to the list just like above.

*To reiterate*: To add a new type of object to your level:
* Include its code in `/modules/`
* Reference it in `/index.html`
* Create a new instance of the object and add it to the level as shown above

## 5) Hooking up the menu
We have a stage all ready, but no body to play it! We need to fix this!
In menu.js, you will see the following code:

    window.addEventListener("load",function() {
      document.querySelector("#splash button:first-of-type").onclick = function() {
        document.getElementById('splash').style.display='none';
        game.play();
      };
    });

It looks complicated if you're new to programming, but what it does is unpause the game when you click play! The first few lines handle the "when you click play" part, and `game.play()` plays the game! See the [`Game`](game.js) object wiki page for more!

The problem with this is that it plays the game with no player in the game! to fix this, lets tell the game to add a player to the game when you click play. Immediately before `game.play()` add the following:
  
`    new Player(1,1,{left:65,right:68,up:32,open:83},RedSprite);` 
  
This spawns in a `new Player` at `1,1`. the numbers in the braces `{}` are the controls for the player, and RedSprite is a Sprite that I have defined for you in sprite.js to be, well, red! For more about the player object, see the [player.js wiki page](player.js)

This will now spawn in a new player into your level when you hit play! Give it a go! Pretty cool, huh? Try adding more platforms, or changing the length of the level, maybe even add more levels? The possibilities are endless!