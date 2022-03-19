# Devlog 2020

Weekly updates of the process on Jactorio

* [2019](https://github.com/jaihysc/Jactorio/wiki/Devlog-2019)
* [2021](https://github.com/jaihysc/Jactorio/wiki/Devlog-2021)

I recommend viewing the page in an external viewer as Github does not show the animated images - [markdown](https://raw.githubusercontent.com/wiki/jaihysc/Jactorio/Devlog-2020.md)

## January 3

I spent the majority of this week cleaning up the Python API in preparation for entities. The main issue was the need to add every Prototype constructed to data_raw. This resulted in the need for large amounts of code to add some of the more derived Prototypes, consider the 2 functions below for adding a Tile:

![Python Comparision](https://i.imgur.com/F106qVz.png)

*Left: Prior to the new Python API | Right: Current Python API*

This has been changed such that constructing a new prototype `j.add(c.---)` automatically adds it to data_raw, returning a reference to the added prototype to Python.

There is also the ability to chain property initialization `.prop(val).prop2(val2)` done with settlers that return a reference to itself. To read values, add a underscore `_` in front of the property, the above to read becomes `x = ._prop` and `y = ._prop2`

## January 10

This week's work was on the placement and pickup of entities. The placement logic is essentially complete, while the pickup still needs to return the item to the player's inventory.

![Entity placement](https://i.imgur.com/P2eYrYV.gif)

https://i.imgur.com/P2eYrYV.gif

There are still a few little tweaks I will add in the future, such as giving transparency to the preview entity and having one large selection cursor for multi-tile entities instead of many small ones.

## January 17

Added a recipe menu

![Recipe menu](https://i.imgur.com/ycUIl93.png)

There were also various improvements behind the scenes which should improve performance and allow for the implementation of features in the future. They will be mentioned as they are utilized in future weeks.

## January 24

Added the fundamental inventory crafting mechanisms and gui features this week, see below:

![Crafting](https://i.imgur.com/lgJntOg.gif)

https://i.imgur.com/lgJntOg.gif

It supports recursively crafting any ingredients needed for the final product. There is still the need to implement a queue next week so the crafting times are not instant. When an items is hovered, it will show the raw materials needed, craftable ingredients and missing ingredients.

## January 31

The crafting queue unfinished from last week was implemented this week. In addition, the ability to extract resources was also added. This was a far more complex process than I imagined as it required tiles to store unique data, which was previously not possible. It is done however, and it can be seen in the video below.

![Resource extraction and crafting queue](https://i.imgur.com/1p5vKaI.gif)

https://i.imgur.com/1p5vKaI.gif

## February 7

The core functionality of the player and its inventories has now been implemented using last week's addition of tiles holding unique data, which allowed for containers to be implemented. In further weeks, tiles holding unique data will be built upon to allow items to exist as entities in the world and later on belts.

![Container inventory](https://i.imgur.com/EmQY5eL.gif)

https://i.imgur.com/EmQY5eL.gif

## February 14

Introduced early belt logic:

![Belt logic](https://i.imgur.com/50P3HV0.gif)

https://i.imgur.com/50P3HV0.gif

My implementation was inspired by the various FFF posts by the Factorio team, notably: [FFF-82](https://factorio.com/blog/post/fff-82), [FFF-176](https://factorio.com/blog/post/fff-176)

The items on the belts are designed to be as small as possible in terms of memory footprint. Knowing only their position and pointer to its Sprite. When updating belt logic for each chunk, each item's positions is matched against a std::map to determine if the item's direction needs to update (See below).

![Item update points](https://i.imgur.com/3cKZpm8.png)

There are 4 locations outlined in yellow, when the item's world coordinates are matched against any of these 4 locations, their movement direction are updated.

The procedure above should provide an acceptable time complexity of O(logn) as the number of item direction update points grow and O(n) as item counts grow.

## February 21

Completed the movement of items using transport line update locations, they can now move items across chunk boundaries, see below:

![Circular transport line](https://i.imgur.com/YVhXDds.gif)

https://i.imgur.com/YVhXDds.gif

However, this is highly inefficient as each item must be iterated through and checked for updates. Thus, work began on grouping transport lines into "segments". See [FFF-176](https://factorio.com/blog/post/fff-176) for more details.

## February 28

Through this week's work, the transport lines are now grouped by segments moving in one direction. In addition to the far superior performance in terms of logic updates, this has allowed for additional features to be implemented: 

![Item collisions](https://i.imgur.com/A1hZOAB.gif)

https://i.imgur.com/A1hZOAB.gif

Items now have "collision", where they will maintain a set gap from the previous item. By not storing the item's positions as world coordinates, when rendering, the positions of these items can be freely interpolated, allowing for animations or curved corners which are purely aesthetic.

## March 6

Fixed various bugs surrounding transport lines this week, mainly the issue of floating point inaccuracies which breaks the determinism of the transport lines. 

![Floating point inaccuracies](https://i.imgur.com/yOaZHuJ.gif)

https://i.imgur.com/yOaZHuJ.gif

To fix this, they have been replaced with a fixed precision decimal data type. Allowing for the introduction of stopping when the target transport line has stopped.

![Transport line stopping](https://i.imgur.com/Z2VGeQi.gif)

https://i.imgur.com/Z2VGeQi.gif

Transport lines also now support higher speeds and invisible items (for underground belts).

![Transport line with invisible segment](https://i.imgur.com/h99iSs9.gif)

https://i.imgur.com/h99iSs9.gif

## March 13

Added the ability for transport lines to feed onto a single side of a target transport line.

![Transport lines feeding onto one](https://i.imgur.com/nNha2Ad.gif)

https://i.imgur.com/nNha2Ad.gif

Work has also begun this week on refactoring existing files for three goals:
  - Completing various outlying tasks marked TODO
  - Refactoring static namespace functions and variables within `jactorio::game` into class instances
  - Enforcing a single uniform code style

## March 20

Refactoring work from last week was completed, added the ability to render spritemap sections and rotating entities:

![Rotating entities](https://i.imgur.com/HOAyZXy.gif)

https://i.imgur.com/HOAyZXy.gif

## March 27

Added the ability to manually place transport lines of arbitrary shapes in the game world. Prior to this, all transport lines were hard coded for demonstrations and testing.

![Transport line placement](https://i.imgur.com/s4M3lWK.gif)

https://i.imgur.com/s4M3lWK.gif

The placement logic still is not perfect as the items would occasionally get stuck in certain orientations, but the transport lines are almost complete!

## April 3

Fixed a variety of transport line placement related bugs from last week. In addition to adding the ability to remove transport lines.

![Transport line removal](https://i.imgur.com/B41HE7a.gif)

https://i.imgur.com/B41HE7a.gif

## April 10

With transport lines being essentially complete except for optimizations which will be done later, this week's work focused on adding the first link in Factorio's supply chain: **Mining drills**.

![Mining drills](https://i.imgur.com/kZxO2Yc.gif)

https://i.imgur.com/kZxO2Yc.gif

They still have a few weeks of work remaining before they are complete. Being able to be rotated, removing resources after extracting a set amount and outputting onto transport belts.

## April 17

Some more work on mining drills this week, which are now complete. Next up is fixing a few more newly discovered bugs with how transport lines behave.

![Completed mining drills](https://i.imgur.com/2Zs9nTH.gif)

https://i.imgur.com/2Zs9nTH.gif

## April 24

Tidied up project source files and merged resource drills with master branch. See [pr-5](https://github.com/jaihysc/Jactorio/pull/5)

## May 1

With Resource Drills complete, next up on the list are inserters. However, since Factorio does not render inserters from spritesheets, I sought some help to create a 3D model and spritesheet to render from.

While that is underway, I improved the belts which are at the heart of every factory. Adding grouping of belts.

![Belt grouping](https://i.imgur.com/Sz4Aoo0.gif)

https://i.imgur.com/Sz4Aoo0.gif

Since each belt segment is updated at constant time regardless of the number of items, it is preferred to minimize the number of segments.

## May 8

Completed the grouping logic for transport lines this week. Although work still needs to be done such that drills and future entities insert at the right location on the line.

A little side addition I saw the opportunity to add this week was animations. Most of the requisites were in place and I only needed to make a few modifications.

![Animated entities](https://i.imgur.com/JpP1XWt.gif)

https://i.imgur.com/JpP1XWt.gif

It is by no means perfect right now, some animations run too fast and some frames are misaligned, but it will do for now.

## May 15

Completed all grouping logic for transport lines. Some bugs still remain, for example it will not recognize that the player has placed a new line ahead and remain inactive, items are misaligned sometimes and a few others. I could continue  working to perfect this, but I believe I should not spend all my time on this and work on something new for now.

Here is the same setup from May 8 but with all the features now implemented.

![Belt grouping complete](https://i.imgur.com/KexhMxE.gif)

https://i.imgur.com/KexhMxE.gif

Next week will be something new and exciting, inserters!

## May 22

Worked on upgrading internal data structures in preparation for inserters this week. This should make inserters far easier to implement.

Measured performance gains on Windows (Intel 6700k, GTX980)
- World draw 4ms, (-1ms)
- Memory usage 175Mb, (-75Mb)

## May 29

Implemented detection of pickup and dropoff tiles for the inserter. See below, please excuse my inserter sprite for now:

![Pickup/Dropoff tiles](https://i.imgur.com/r1gUomT.png)

**Blue**: Dropoff

**Orange**: Pickup, **Red**: Valid region on transport segment for pickup

## June 5

Added inserter logic and bugfixes.

![Inserter handling items](https://i.imgur.com/4I2Zu3J.gif)

https://i.imgur.com/4I2Zu3J.gif

As you can see, inserters are far prettier now compared to last week, though they still require their arms and tweaks to the calculation of items valid for pickup on transport segments, this is a work in progress.

For a few months now, CI on MacOS fails with a segmentation fault. I have finally decided to properly investigate the matter by implementing stacktrace on crashes. It turned out to be an invalid OpenGL call, which occurred without an valid OpenGL context.

## June 12

Not as much work this week and probably for the following few as I am busy with other affairs.

The pickup logic of the inserters were tweaked to be more accurate when picking up from transport segments.

In addition, work began on long armed inserters, those that pickup from > 1 tiles. This actually proved to be quite a considerable technical challenge since the pickup / dropoff locations are not neighboring the inserter. Thus the inserter does not receive an update event when these locations are placed or removed.

## June 19

Corrected rendering issues surrounding entity animations this week. See the new remake of the setup from May 15 below:

![May 15 setup remake](https://i.imgur.com/iCtxIL6.gif)

https://i.imgur.com/iCtxIL6.gif

The rendering for the inserter arms is deferred to a later date, following weeks will see bugfixes to transport segments.

## June 26

Fixed a variety of bugs surrounding transport segments this week, see [pr-10](https://github.com/jaihysc/Jactorio/pull/10).

Next week will see the beginning for the implementation of assembly machines

## July 3

Spent part of the week cleaning up existing code before proceeding with assembly machines. Primarily removing global variables for parameters instead.

For the other half, the Gui was improved. Inventory slots can now be clicked in the margins between each slot, recipes can be searched and entity menus now display the corresponding entity's localized name.

![Item slot selection](https://i.imgur.com/aQWIGZL.gif)

![Recipe searching](https://i.imgur.com/C3qKade.gif)

https://i.imgur.com/aQWIGZL.gif

https://i.imgur.com/C3qKade.gif

## July 10

Finished nearly all of the gui work and logic for assembly machines, only the progress bar remains.

![Assembly machine gui](https://i.imgur.com/nA7UUq6.gif)

https://i.imgur.com/nA7UUq6.gif

The crafting logic and inserter support should be done within the next 1 - 2 weeks.

## July 17

Completed assembly machines! They will now craft the specified recipe and return the product.

![Assembly machine crafting](https://i.imgur.com/wsLPAwc.gif)

https://i.imgur.com/wsLPAwc.gif

This can be used in conjunction with existing items to achieve increased automation.

![Assembly machine automation](https://i.imgur.com/EgWXx8C.gif)

https://i.imgur.com/EgWXx8C.gif

## July 24 | Renderer refactoring, depth buffering and optimizations

The old renderer served its original purpose, rendering a single layer of tiles. However this was not enough and as requirements grew, it had small hacks applied to it. The result of such hacks was duplicated code and poor performance.

A new greatly improved renderer replaces it this week, which utilizes a configurable number of threads to perform drawing in parallel. The threads utilize a z-axis added this week, allowing for unordered drawing which gave a reduction in draw calls and a millisecond reduction in frame times.

Now even when compiled in Debug configuration, a steady framerate of 60 at max zoom can be achieved compared to 20 in the past.

## July 31 | Inserter improvements

With the renderer improvements from last week, inserters can finally have arms! In addition, the inserters have also grown smarter, only picking up items it knows it can drop off.

![Inserter arms](https://i.imgur.com/67mDYeY.gif)

https://i.imgur.com/67mDYeY.gif

## August 7 | Inserter improvements part 2

Continuing inserter improvements from last week, inserters will only fill an assembly machine ingredient slot to 2 times the required amount. Continuing to make inserters easier to work with when handling items, they can now pick up from both lanes of a transport segment.

## August 14 | Mining drill improvements

The final entity to gain improvements for now, mining drills will now hold an item until it can be outputted, allowing for better compressed transport lines. To encourage the player to expand around the world, drills are no longer infinite in the resources they output and now remove resources from the world.

For future weeks, work has started on one of the most important features in any game, that is saving and loading.

## August 21 | Partial world serialization

As of right now, the entire auto-generated world and be serialized. Support for entity data is ongoing and currently there is support for resource and container entities.

![Reloading world with resource and container entity](https://i.imgur.com/S2m9aOL.gif)

https://i.imgur.com/S2m9aOL.gif

As it turns out, serializing was a far from trivial task, since the serialization library Cereal does not handle raw pointers. In response, post deserialization work must be done to repoint all the pointers.

## August 28 | Complete world serialization

All prototypes and their respective data can be serialized alongside records of chunks requiring logic updates.

Player data still requires serialization support and bugs still persist during the deserialization process.

## September 4 | Game serialization complete

The entirety of the game state can now be stored and reloaded from disk.

![Saving and loading](https://i.imgur.com/P01MpWo.gif)

https://i.imgur.com/P01MpWo.gif

## September 11 | Gui cleanup

Jactorio is now 1 year old!

In preparation for two new GUIs: main menu and hotbar, the current gui code was cleaned up. The progress involved removing magic numbers, splitting long calculations, extracting duplicate code and fixing the alignment of some widgets.

## September 18 | Main menu

Added a main menu to allow world properties can be changed, currently only world seed.

Loading from save file is still in the works.

![Main menu](https://i.imgur.com/tkTpmsr.png)

## September 25 | Functional start menu and main menu

The main menu is now accessible from the start and in-game. In addition, loading and saving from disk is now also complete.

![Save and load](https://i.imgur.com/z3BJMrc.gif)

https://i.imgur.com/z3BJMrc.gif

## October 2 | Complete start and main menu

Some bugfixes regarding the menus this week, they are now complete.

## October 9 | Reorganizing file structure

These was some confusion over what belonged in the namespace `data`. It is now defined as symbols which perform "External data handling". As such, prototypes were moved to a separate new namespace called `proto`.

## October 16 | New namespaces

Continuing from last week with namespace changes, here are the new namespaces:

- core: Generic functions, templates, algorithms
- data: External data handling
- proto: Prototypes
- game: Runtime, in-memory logic
- gui: GUI menus
- net: (future) Networking
- render: Rendering

## October 23

No work was performed this week.

## October 30

Some minor changes regarding file structure and file names

## November 6

Happy Halloween!

No work was performed this week. But wait! I will return soon when I am free.

## November 13 | Done restructuring files

Merged work from previous weeks into the main branch.

Files are now consistent with each other in when accessing namespaces, as the introduction of `using namespace jactorio;` to shorten declarations was only introduced partway.

Next few weeks will be on adding configurable keybinds to finish off work on the main menu.

## November 20 | Keybind configurator

The GUI for changing key bindings is nearly complete, see below:

![Keybind configuration menu](https://i.imgur.com/9zc0Lww.gif)

https://i.imgur.com/9zc0Lww.gif

It still needs additional work to display modifier keys and localization for the key actions; all of which *should* be done next week.

## November 27 | Finished configurable keybinds

Keys can be bound with modifiers, key actions are localized, custom keybinds now get saved to file and are loaded on game start.

## December 4 | Begin work on adding splitters

To avoid duplicate code, splitters will use the same connection logic as transport belts. Thus, work begun on extracting conveyor connection logic to be reusable for splitters.

## December 11 | Extract conveyor logic continued

Finished extracting logic for connecting conveyors, now on logic for disconnecting conveyors.

## December 18 | Extract conveyor logic continued... 2

Since the logic for disconnecting conveyors must ungroup conveyors, I had to extract the logic for grouping conveyors first.
Not all that complicated, I put in a bit of work here and there when I have the time.

## December 25 | Done extracting conveyor placement logic

Finally extracted and cleaned up the mess that was conveyor placement logic, now just a few function calls instead of a thousand line file full of odd templates and functions with no clear purpose.
