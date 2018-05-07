Comment commencer
============
Premièrement, créez un fichier `.py` dans le dossier `assets/scripts`, que vous nommez selon vos envies.

Puis ouvrez-le dans un éditeur de scripts (comme [Notepad++](https://notepad-plus-plus.org/)), nous allons écrire notre premier code pour le jeu :3 !

Pour inclure quelques méthodes "built in" pour modifier le jeu, nous allons inclure le module `Unamed` comme ceci :

```py
import Unamed
```

Puis nous allons déclarer le type de fichier (à quoi servira-t-il) dans le fichier `register.py` : 

```py
Unamed.registerScript(type, nom)
```

`type` et `nom` devraient être des chaînes de caractères.  Pour le nom, il **doit** être le nom complet de votre script (par exemple `"myscript.py"`). Pour le type de script, cela va dépendre de comment celui-ci va fonctionner:

* juste une fois, à l'ouverture du jeu ? utilisez `runOnceWhenStarting`

* juste une fois, à la fermeture du jeu ? utilisez `runOnceWhenClosing`

* chaque fois que le jeu est mis à jour ? utilisez `runWhenUpdatingGame`

* chaque fois que le jeu lance les évènements, vous avez besoin d'aller chercher ces évènements ? utilisez `runWhenProcessingEvents`

* chaque fois que le jeu affiche quelque chose ? utilisez `runWhenRenderingView`

Appeler l'ordre qui concerne le type de script
=============================================

* `runOnceWhenStarting`, seulement une fois

puis :arrow_right: 

Pendant que le jeu tourne :

* `runWhenUpdatingGame`, chaque fois que le jeu est mis à jour

puis :arrow_right: 

* `runWhenProcessingEvents`, chaque fois que le jeu reçoit un évènement

puis :arrow_right: 

* `runWhenRenderingView`, chaque fois qu'une vue est affichée

puis :arrow_right: 

* `runOnceWhenClosing`, seulement une fois

Notez que les scripts de type `runOnceWhenStarting` ne peuvent être lancés que lorsque tous les autres composants du jeu(comme le joueur, son sac, son équipe et tout ce dont il a besoin  ; ainsi que les maps, et les vues ... etc) sont chargés, donc il est possible d'appliquer directement des modifications à l'équipe ou au joueur avant que le jeu ne commence vraiment.

Ce que nous pouvons faire et ce que nous ne pouvons pas faire
==================================
Les scripts ayant cette forme : 

* `runOnceWhenStarting`

* `runOnceWhenClosing`

* `runWhenUpdatingGame`

* `runWhenProcessingEvents`

* `runWhenRenderingView`

ne devraien pas, or as few as possible, and run for a very few amount of time, because they won't be putted in a separated thread.

Script of kind runWhen... but need globals values
=================================================
If your script should be run every time the game is updating, but you need a global value, you could think that your script won't keep it between each frame. So you can use this method to create a global value : 

```py
import Unamed

Unamed.createGlobal(name, value)
```

The C++ code behind it will try to deduce by itself the type of your variable ;) It returns 1 if it succeed, otherwise 0 (for example if the name is already existing in the global vars table). `name` should be a string.

And when you want to retrieve a global value, you just have to use this : 

```py
import Unamed

Unamed.getGlobal(name)
```

with `name` the identifier of your global var (it is also a string)

But there is an other trick which is that the scripting engine is loading the files as plain text, and then sending this "text" to Python. So, what it means is that you can totally do this, without any problem : 

file 1:
```py
import Unamed

# some actions

global_var = 1
```

file 2:
```py
import Unamed

# some actions

print(global_var)
```

Because it is the same as this :+1: 
```py
import Unamed

# some actions

global_var = 1

import Unamed

# some actions

print(global_var)
```

Because all the scripts are ran in the same interpreter one after another, and not threaded (so, umm, you can just import the Unamed module in register.py and then use it without importing it)

But be sure that the file 1 will be called before file 2, by checking the calling order of the kind of scripts

Loading and displaying images
=============================
Nothing more simple : 

loader.py (defined as `runOnceWhenStarting` in register.py)
```py
import Unamed

Unamed.loadImage("path/to/image.png", "id")
```

display.py (defined as `runWhenRenderingView` in register.py)
```py
import Unamed

Unamed.displayImage("id", 150, 140)
```

Playing with the musics
=======================
All the system behind has been simplified, so you have a very small interface as described below : 

* `Unamed.playMusic(name)` with `name` the name of a song, as "01.ogg" for example

* `Unamed.stopMusic()` which stop the current playing music, if one is playing

* `Unamed.getCurrentMusicName()` which returns the name of the current playing music

Playing with the map
====================
Currently, you can get the width and the height of the map like this :

* `Unamed.getMapWidth()`

* `Unamed.getMapHeight()`

You can also check if a block is either a spawn from another map, or a tp to go on another map :

* `Unamed.isSpawn(x, y)` with `x` and `y` representing the position of the block, in blocks (not pixels !). It will return `1` if the block is a spawn, otherwise `0`

* `Unamed.isTp(x, y)` with `x` and `y` representing the position of the block, in blocks (not pixels !). It will return `1` if the block is a teleporter, otherwise 0

Then you can also get the position of a spawn where you land from a map with the id X like this : `Unamed.getSpawnPosFromMapId(X)`. It will return a tuple of two integers if a spawn with the map id X was found, otherwise `-1`.

Finally you can get the id of the map where you land from a teleporter, at a given position : `Unamed.getMapIdFromTpPos(x, y)` with `x` and `y` two integers. If the teleporter at `x, y` can not be found, it will return `-1`.

Global values related to the game
=================================
If you need to know what is the current view id, for example to estimate if you should display an image, you can use this method : `Unamed.getCurrentViewId()` which returns an integer representing the view id (refer to the page `View` on this wiki to learn more about them)

Also if you want to check if the current view has an active HUD processing events / displaying, just use `Unamed.hasActiveHud(vid)` with `vid` a view_id (to know if the current view has an active HUD, you can use `Unamed.hasActiveHud(Unamed.getCurrentView())`)

Creating a PNJ
==============
Nothing more easy than doing this : 

```py
import Unamed

Unamed.createPNJ(0, "test", "I am a test pnj", 0, "Test PNJ", 32, 32)
```

Arguments order : 

* `map id` : integer

* `folder` : string (they all are in `assets/pnj`)

* `text` : string (what the PNJ will say)

* `kind` : integer (refer to the PNJ page on this wiki to learn more)

* `display name` : string (name that will be displayed)

* `x` : integer (pixels, position relative to the upper left corner of the map)

* `y` : integer (pixels, position relative to the upper left corner of the map)

Getting `sf::Event`s
====================
It wouldn't be interesting if we couldn't play with the events the game is processing, right ?

To retrieve the latest event the game processed, mark you script as `runWhenProcessingEvents`, and then this could should do it : 

```py
import Unamed

ev = Unamed.getEvent()
```

`Unamed.getEvent()` is returning a `dict`. In order to check if it has a specific key and to retrieve the associated value, use the method `.get(key, [default value])`.

To get the type of an event, you can do : 

```
type_ev = ev.get('type')
if type_ev:
    # we can process the event, it has a type
```

The types of event supported are here (please note that they are written in lowercase) : 

* closed
* resized
* lostfocus
* gainedfocus
* textentered => `{'unicode': character}`
* keypressed => `{'key': keycode, 'alt': bool, 'control': bool, 'shift': bool, 'system': bool}`
* keyreleased => same as keypressed
* mousewheelscrolled => `{'vertical': bool, 'delta': int, 'x': int, 'y': int}`
* mousebuttonpressed => `{'button': int, 'x': int, 'y': int}`
* mousebuttonreleased => same as mousebuttonpressed
* mousemoved => `{'x': int, 'y': int}`
* mouseentered
* mouseleft
* unrecognized => for all the others events not handled by the game (mainly related with the joystick)

If you are not familiar with the SFML, this will help you to understand more about the events [SFML doc on sf::Event](https://www.sfml-dev.org/tutorials/2.4/window-events.php)