Writing menus may seem daunting, but you can set one up in 3 easy steps!

1. Creating the HTML Elements
2. Styling the menu
3. Hooking up the menu to perform a certain action.

This tutorial will involve the files `index.html`, `style.css`, and `menus.js`, along with the modules relevant to what you want your menu to do. You will need to know how HTML, CSS and Javascript works, as this requires more than just the constructor functions provided by CAGE


### Creating the HTML Elements
In the `<body>` of `index.html`, after all of your scripts are loaded, you should add a `<div>` with `class="menu"`. Inside it you can add whichever elements you want, headings, text, images and links are all valid examples, among many others. Make sure you add `<button>`s to your menu to allow you to interact with it later

### Styling the menu
As you would with a webpage, you should style your menu to make it look how you want it to. The default `style.css` comes with some basic styles and is where you should place your menu styles, but you can be as intricate as you like, animations, transitions, go wild! If you've never used CSS before, you may wish to learn it if you would like to style you menu.

### Hooking up your menu
Your menu might look exactly how you want it to, but it is pointless if your buttons don't do anything, so in `menus.js` you need to add Event Listeners to add functionality to your menus as needed. For example:

    window.addEventListener("load",function() {  
        document.querySelector("#menu button:first-of-type").onclick = function() {  
            new Player(1,1,{left:65,right:68,up:32,open:83},AlexSprite);  
            game.play();  
            document.getElementById('menu').style.display='none';  
        };
    });

If this code makes sense to you, great! You just need to write your own methods to run the relevant code when your buttons are pressed and your menu will be finished! If you're left scratching your head, however, don't worry, I'll explain the code below:  
  
    window.addEventListener("load",function() {  
   
This line says "run this code when the window loads", and your code should almost always be in here, unless you are writing a menu which appear mid game, in which case you need to look into event handling.  
  
    document.querySelector("#menu button:first-of-type").onclick = function() {  
  
This code is run when the page is loaded. It fetches the first button in the element with id "menu", and attaches a function to it that is run when it is clicked. Essentially, that line says "when this button is pressed, run the code in the brackets"  
  
    new Player(1,1,{left:65,right:68,up:32,open:83},AlexSprite);  
    game.play();  
  
This menu is designed to start the game, and these two lines are responsible for that. These lines of code govern what the menu actually does when the button in the previous line is pressed. In this case, pressing the first button in #menu causes the Game to spawn in a `new Player` and `play()` the `game`

    document.getElementById('menu').style.display='none';  

This line hides the menu element as we are now done with it. The button has been pressed, the intended action had been done, so the menu should be hidden. The brackets afterwards close off the two functions.  

And thats it! You've written your first menu! You can add as many as you want, and if you're comfortable with programming, you can make very intricate and complex menus, or you can just make a simple start menu, its completely up to you!