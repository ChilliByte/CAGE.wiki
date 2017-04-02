These files are for Chrome, and they store data on what the app is and how it should run.

You should not usually need to touch `background.js` unless your game requires multiple windows or other advanced features.

You will, however, need to change `manifest.json` to the name of your game, and its current version. The properties for this are listed below. More experienced users may wish to change the icons or even permissions to suit their game, but this is not usually necessary.

    "name": "Platformer",   
    "short_name": "Platformer",  
    "description": "",  
    "version": "0.0.1",  
  