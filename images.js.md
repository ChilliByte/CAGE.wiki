images.js implements Tiles and Sprites, collectively referred to as ImageObjects for the game to use to render objects. On this page you will find:

* `ImageObject` types
* How to use images
* Invisible Sprites
* `Player` and `Mob` sprites

## `ImageObject` types

There are 7 image types of image objects 

    Background
    BlockColTile
    BlockColSprite
    RepeatingTile
    Sprite
    SpriteSet
    Tile
    
These can be divided into 2 categories: Tiles and Sprites.

Tiles are drawn at custom positons with varying sizes  
Sprites are drawn at a fixed position in the level  

### `Tile`
Tiles take a filepath, and an `cx`, `cy`, `cw`, `ch`, used to crop the image for the tile.
Their `draw()` method takes an `x`, `y`, `w`, `h`  to draw the image.

### `Sprite`
Sprites take a filepath, `cx`, `cy`, `cw`, `ch`, `x`, `y`, `w` `h` and `offsetFactor`
The c values are used to crop from a source image, the `x`, `y`, `w`, and `h` parameters define where in the level the  sprite will be drawn, and how big. `offsetFactor` determines the rate at which the sprite scrolls, in case you wish to implement parallax. An `offsetValue` of 0 means the sprite does not scroll with the level, and a factor of 1 means the sprite and level scroll the same amount. Any real integer value is valid, but values between 0 and 1 are typical. 

### BlockColSprite
Creates a sprite of a solid colour. Accepts any valid CSS colour as a string. `BlockColSprite.draw()` functions the same way as `Sprite.draw()`

### BlockColTile
Creates a block colour tile. Accepts any valid CSS colour as a string, functions the same as a regular tile when drawing.

### `RepeatingTiles`
`RepeatingTiles` extend the base `Tile` class by drawing a repeating pattern. This may be useful for large objects. The constructor method takes a filepath to the image you wish to draw. The image cannot be cropped or resized for speed reasons. Repeating Tiles are slow to draw, so where possible use `Background` or `Tile` images. `RepeatingTiles` are draw in the same way as regular `Tile`s

### `SpriteSet`
Returns an objects with property `layers`, which contains an array of SpriteObjects provided to the constructor function

### `Background`
These are SpriteSets with a draw method. These are passed to `LevelObjects` to draw behind and infront of the level.

## How to use images
Most game elements will take in a `Sprite` or `Tile` as an argument, and every frame, the objects `.draw()` method will call the `ImageObjects` draw() method. Due to this, you should define these objects in `sprites.js` as variables so that you can reuse the same `ImageObject` multiple times. For example:

    //In sprites.js
    var dirt = new RepeatingTile("assets/dirt.png");

This way, if you want to have more than one `Platform` with the `dirt` texture, you can use the `dirt` variable twice:

    //In level1.js
    level1.add(
        new Platform(0,18,30,2,dirt),
        new Platform(30,17,30,3,dirt)
    )

As you can see, we did not need to pass in `new RepeatingTile()` twice. Aside from being nicer to read and write, this is also crucial to the running the game, as you will inevitably have hundreds of platforms once you start writing your game, and calling the `new RepeatingTile()` method that many times will effect performance.

### Backgrounds
Backgrounds are created in a similar way. You may either define your layers as sprites, pass them to an array, or you can simply create them all within an array, then pass the array to the `Background()` constructor as so:

    //In sprites.js
    var level1Bg = new Background([
        new Sprite("assets/sky2.png",0,0,100,20,0,0,10000,2000,0.2),
        new Sprite("assets/sky1.png",0,0,40,20,0,0,4000,2000,0)  
    ]);

*Note*: The topmost sprite is rendered last. If elements of your background are not rendering, this will be why.  
*Note*: Backgrounds only except `Sprite` or `BlockColSprite` objects. Attempting to draw `Tile` elements will go badly.

These backgrounds are passed to the `Level` constructor when creating new levels. They will be drawn both behind and in front of the level. To add `level1Bg` to `level1`, pass it to the `level` constructor, like so:

    //Top of level1.js:
    var level1 = new Level(60,level1Bg,noFg);

As you can see, I passed "noFg" to the constructor as I did not want a foreground on this level. There are three of these "Invisible Sprites" which I document below:

## Invisible Sprites
These sprites do not render anything. they are called `noBg`, `noFg`, and  `noTile`, all of which link back to one object:
    
    {draw: function() {}}

All arguments passed to it are ignored, and no canvas operations occur. It simply terminates as soon as it is run.

## `Player` and `Mob` Sprites
The default `Player` and `Mob` sprites are defined in Sprites.js, along with how they are animated. You can modify how they are animated yourself, or you can simply use the animation functions provided.

## `PlayerSprites`

A `PlayerSprite` `ImageObject` takes a filepath and a data object in its constructor, and these are used to render the Player depending on its current state, The `data` object has many properties, which are:

     sw: Sprite Width
     sh: Sprite Height
     drx: Falling, Facing Right,X Co-ord
     dry: Falling, Facing Right,Y Co-ord
     dlx: Falling, Facing Left,X Co-ord
     dly: Falling, Facing Left,Y Co-ord
     urx: Jumping, Facing Right,X Co-ord
     ury: Jumping, Facing Right,Y Co-ord
     ulx: Jumping, Facing Left,X Co-ord
     uly: Jumping, Facing Left,Y Co-ord
     lbx: Skidding, facing left, X Co-ord     
     lby: Skidding, facing left, Y Co-ord
     rbx: Skidding, facing right, X Co-ord     
     rby: Skidding, facing right, Y Co-ord
     l1x: Walking Left, Frame 1, X Co-ord
     l1y: Walking Left, Frame 1, Y Co-ord
     l2x: Walking Left, Frame 2, X Co-ord
     l2y: Walking Left, Frame 2, Y Co-ord
     r1x: Walking Right, Frame 1, X Co-ord
     r1y: Walking Right, Frame 1, Y Co-ord
     r2x: Walking Right, Frame 2, X Co-ord
     r2y: Walking Right, Frame 2, Y Co-ord
     slx: Standing, Facing Left, X Co-ord
     sly: Standing, Facing Left, Y Co-ord
     srx: Standing, Facing Right, X Co-ord
     sry: Standing, Facing Right, Y Co-ord
     frn: Frame Number
     afn: Animation Frame Number

These can be accessed in the following way: `PlayerSpriteObject.d.PropertyName` if you need to. If you simply need to hookup your spritesheet to the existing animation engine, simply get the x and y co-ordinates of the relevant frames, and assign them to the above properties. The `PlayerSpriteObject.draw()` method will handle the animation.

*Modifying the Animation Function*
If you want to add more frames for the animation, modify the  `PlayerSpriteObject.draw()` function. This will require a thorough understanding of Javascript and CAGE.  
  
You need to:

1. Add the X and Y co-ordinates of the frames you want to add to the `data` object
2. Add a conditional for when you want the frame to display to the `PlayerSpriteObject.draw()` function. For example:  
  

        if(player.x == 300) { //When the player being drawn is at x = 300
            //Draw the player. lx and ly should be replaced with the properties you added to the `PlayerSprite` object.
            c.drawImage(this.img,this.d.lx,this.d.ly,this.d.sw,this.d.sh,player.x,player.y,player.w,player.h);
            return //This line is required, else the engine will draw over the sprite.
        }  
    
    
### Mob Sprites
MobSprites are not passed to mobs, which is different to all other images. Instead they are passed to a static `MobSprite.draw()` method, which cannot be modified yet and handles drawing mobs. To add your own mobs, modify the mob sprite image file. Try and match the format of the sprites. This will be fixed in a future release (Written April 2017)

