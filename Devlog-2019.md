# Devlog 2019

Weekly updates of the process on Jactorio

I recommend viewing the page in an external viewer as Github does not show the animated images - [markdown](https://github.com/jaihysc/Jactorio/wiki/Devlog-2019.md)

* [2020](https://github.com/jaihysc/Jactorio/wiki/Devlog-2020)
* [2021](https://github.com/jaihysc/Jactorio/wiki/Devlog-2021)

## September 2019

### September 6, 2019

* Setup OpenGL

![Setup OpenGL](https://media.discordapp.net/attachments/566806892060606465/621856836773085214/unknown.png?width=812&height=457)

### September 13, 2019

* Made square color changing
* Moved openGL calls into classes

![Color changing square](https://media.discordapp.net/attachments/566806892060606465/622401815383769088/unknown.png?width=812&height=457)

### September 20, 2019

* Added texture rendering

![2 Jactorio logos](https://imgur.com/aS6TxFx.gif)

https://imgur.com/aS6TxFx.gif

### September 27, 2019

* Optimized to single OpenGL draw call
* Laptop died :( *was later resurrected*

## October 2019

### October 4, 2019

* Created rudimentary rendering grid

![Shreks in a grid](https://media.discordapp.net/attachments/566806892060606465/629757844404568074/10-4-19.png?width=812&height=457)

### October 11, 2019

* Added zoom
* Created spritemap generator in preparation for multi image rendering

![Tiles in a grid](https://media.discordapp.net/attachments/566806892060606465/633107984259743744/10-11-19.png?width=812&height=457)

### October 18, 2019

* Created parser to load media from paths under an internal name

### October 25, 2019

* Added resizable window
* Added fullscreen capability

![Window resizing](https://i.imgur.com/3y8VNVZ.gif)

https://i.imgur.com/3y8VNVZ.gif

## November, 2019

### November 1, 2019

* Added multi-texture rendering

![Multi textures](https://i.imgur.com/msHIlWn.png)

### November 8, 2019

* Added embedded Python interpreter for dynamic loading of ["prototypes"](https://wiki.factorio.com/Prototype_definitions)

![Embedded python](https://i.imgur.com/LzUdl7O.png)

### November 15, 2019

* Added input system
* Added ability to move through the world (Currently just the same tiles)

![Moving through the world](https://i.imgur.com/wYSHqcu.jpg)

### November 22, 2019

* Added world generator

![Generated world](https://i.imgur.com/ZHZFOHs.gif)

https://i.imgur.com/ZHZFOHs.gif

### November 29, 2019

* Added Python API for world generator
* Various other small improvements behind the scenes
   * Fixed black lines from spritemap leaking
   * Fixed memory leaks generating worlds

![Python file for current world generation](https://i.imgur.com/ll9JiDg.png)

## December 2019

### December 6, 2019

* Optimized CPU usage (40% -> ~1%)
* Extended debug menu
* Added a logo to the window tab

![Debug menu](https://i.imgur.com/Id2YEPQ.png)

### December 13, 2019

* Worked on mouse selection of tiles

The mouse tile selection is not quite ready yet, it will be complete next week

### December 20(21), 2019

* Added world collisions
* Added mouse selection

Missed Friday for my mouse selection, finally got it to work today on Saturday. It is definitely harder than it first seems.

![Mouse selection](https://i.imgur.com/gSFgq6L.gif)

https://i.imgur.com/gSFgq6L.gif

### December 26(30)

* Added inventory system

This is the final week for the year of 2019, in 2020 I wish to achieve the basic mechanics within the factory such as belts and assembly machines.

![Inventory](https://i.imgur.com/7o0yU0p.gif)

https://i.imgur.com/7o0yU0p.gif