# Devlog 2021

Weekly updates of the process on Jactorio

* [2019](https://github.com/jaihysc/Jactorio/wiki/Devlog-2019)
* [2020](https://github.com/jaihysc/Jactorio/wiki/Devlog-2020)

I recommend viewing the page in an external viewer as Github does not show the animated images - [markdown](https://raw.githubusercontent.com/wiki/jaihysc/Jactorio/Devlog.md)

## January 1 | Rotating dimensions

While there was support for rotation of world objects previously, it only rotated the sprites, not the dimensions.

Here is a preview of rotating the dimensions of a object:

![Rotating objects](https://i.imgur.com/CtHtX46.gif)

## January 8 | Storing orientations in tiles

While last week allowed orientations to be rotated in the build preview, orientations are not remembered when built on tiles.
Thus, after several failed attempts at trying to implement storage for orientation on tiles... I still have not yet succeeded.

To share my pain (For multi-tile placements):

**Store orientation in the top left tile**: When the tiles are deserialized, the top left tile is unknown. However, to locate the top left tile, it needs its orientation which is on the top left tile!

**Store orientation in the top left tile, when serializing store orientation for every tile**: Plausible, need to do some trickery with unions to store orientation into an unused member. Then a method must exist which must be called first to locate the top left tile and clear the memory in the union.

**Store orientation in the top left tile, other tiles store x, y distance to top left**: The memory usage remains unchanged as 2x 1 byte values is less than a single pointer at 8 bytes.

**Store orientation in every tile**: This appears plausible, some checks must be in place to ensure each tile's orientation match other tiles in the same multi-tile placement.

## January 15 | Placing rotated objects

World objects can now be placed with rotations.

![Placing rotated objects](https://i.imgur.com/M898xTK.gif)

https://i.imgur.com/M898xTK.gif

## January 22 | Splitter build/remove

Added the logic for building and removing splitters, which uses the same logic as building/removing conveyors.

## January 29 | Done with splitters for now

I never got to completing the logic for splitters, they currently can be placed and rotated, but do nothing.

I thought I will merge the branch for splitters since it has gotten quite far ahead, and work on something else for now. The logic for splitters will be added sometime later in the future.

## February 5

No significant work done.

## February 12 | Moving functions into classes

Some parts of the program was designed based on object-oriented programming, while others procedural - with various functions for operating on data structures.

Moving these functions into classes as methods has the benefit of reducing parameters and allowing shorter names while avoiding name conflicts.

## February 19 | Refactor data structures

Continued from last week moving functions. In addition, changed data structures to be easier to work with. For example to access a tile is now `GetTile({x, y}, layer)` instead of `GetTile(x, y)->GetLayer(layer)`.

## February 26 | General code quality improvements

Looking through the thousands of lines changed and making small improvements. For example adding const, removing methods with similar purposes, and reworking algorithms - now that I take a second look at it, is confusing or has simpler methods for producing the same result.

## March 5 | General code quality improvements 2

Continued from last week, primarily on the inventory logic.

## March 12 | Setting up automated releases

Wanted to try out some other features offered by CI services. The goal is to automatically post the compiled Jactorio executable as a release on Github when the master branch is updated.

## March 19 | Attempting optimizations by assessing generated assembly

I was wondering what the program would appear disassembled, thus I got Ghidra and peaked at Jactorio. In the main function the following stood out to me:

![Jactorio log macro disassembled](https://i.imgur.com/1495fdh.png)

There is a bunch of manipulation with strings before logging! It is easy to figure out why by looking at the source code:

![Jactorio log macro source code](https://i.imgur.com/ddgaCpI.png)

Thus the solution is to have CMake define a macro instead for filename instead of figuring it out at runtime. 

With that fixed, looking at the disassembled main function again:

![Jactorio log macro without string manipulation disassembled](https://i.imgur.com/CtFd848.png)

Noticing that the string constants are gone, peak inside the template `MakeLogMessage` to find it:

![Jactorio MakeLogMessage template disassembled](https://i.imgur.com/muun9pl.png)

There are the string constants, but what is all this it does before calling `LogMessage` - appears to be constructing a `std::string` by copying the c string.

Taking a look at `LogMessage` signature, it is clear it is because of the constructor and destructor for `std::string`:

![Jactorio LogMessage signature](https://i.imgur.com/LwS68bh.png)

A simple fix by changing the signature to take `const char*` instead:

![Jactorio MakeLogMessage template without std::string disassembled](https://i.imgur.com/vKUm6BC.png)

The logger is now optimized! ... maybe.

I realized this technique could be applied practically on actually performance critical portions of Jactorio - perhaps in the future.

## March 26 | Fix inserter not detecting built/removed multi-tiles

Was because the event when multi-tiles were built/removed were only raised for the top left tile, not the entirety of the multi-tile.

## April 2 | Improved localization support

- All in-game text can be changed via `.cfg` files.
- Added configurable fonts (To use fonts with support for certain languages)

To show you the power of ~~flex tape~~ the new localization system: I translated the game into a variety of other languages.

![Localized main menu](https://i.imgur.com/1Z1maAt.gif)

https://i.imgur.com/1Z1maAt.gif

Some glyphs cannot be rendered with the current font, which is fine as the font can be changed.

## April 9 | Language selection menu

Last week I added the ability to localize the text, but there was no way to choose another language!

Thus, I added a menu to select the language.

![Language selection menu](https://i.imgur.com/gCdSGXN.png)

## April 16 | Removing pickup time

I have been playing Factorio and Satisfactory recently, and I feel restrained by the pickup time - forcing me to wait for everything to be picked up so I could try new arrangements. 

Thus, I got rid of pickup time! Instantly pickup forever (excluding resources).

## April 23 | Simplified cursor rendering

It is now the renderer's responsibility to render the cursor. Prior, the cursor would be saved as an overlay, then rendered, which is unnecessary since the cursor must be redrawn every frame.

## April 30 | Optimizing renderer Part 1

I want to render at the furthest zoom level, where 1 pixel = 1 tile. However currently this gives me an unplayable 20fps.

![Draw calls original](https://i.imgur.com/bVcasE7.png)

A quick look at the draw calls shows lots of room for improvement. The threads can draw one after another as they finish instead of all at once, wait, all at once.

![Draw calls spread out](https://imgur.com/RicU1fi.png)

I am still over the 16ms limit for 60fps, so it is time to start simpler. I first ensure it can achieve 60fps when only iterating the tiles that must be rendered.

![Draw calls no buffer write, no UV preparation](https://imgur.com/FWNA15T.png)

Doing nothing but iterating over the tiles, I am still over 16ms!

I forcibly inlined functions that is often called when rendering, this gave me a noticeable improvement (Iterating only) from `1.1ms` per row of chunks to `0.3ms`.

Though the frame time appears unaffected, next step is to reduce the draw calls.

## May 7 | Optimizing renderer Part 2

Reducing draw calls was a failure - there is no easy way to get threads to get into one buffer, that is because the offsets to start writing from are unknown since the number of tiles is not fixed per row.

Instead, I reduce the amount of data that must be transferred to the GPU per frame.

Here is the old format for data per tile to render:
```
x1, y1, z1 Top left
x2, y2, z3 Top right
x3, y2, z3 Bottom right
x4, y4, z4 Bottom left

u1, v1 Top left
u2, v2 Bottom right
```

A lot of the data is redundant, since tile width is constant, this work can be given to the GPU to expand a single point into four. Since the texture coordinates (uv) are constant, the GPU can look this up from a table.
```
Position               Tex coord index
x,     y,      z,      w
```

I note that the Factorio team [mentioned problems with this using the geometry shader](https://www.factorio.com/blog/post/fff-251). Therefore I used the tessellation shader to implement expanding one point to four.

Measured times:
```
                  Before      With tessellation
Draw row chunks:  
 - Iterate only   0.3ms       0.5-0.7ms
 - Draw           3.3ms       0.9-1.3ms
World draw:       31ms        13-17ms
```

Hurray! Now we are *sometimes* capable of obtaining 60 FPS.

## May 14 | Optimizing renderer Part 3

I tried playing at the furthest zoom level on my laptop, and I was disappointed by a measly 15fps. It is time to employ more optimizations.

Checking cache locality with Cachegrind:
```
1 is first level cache
LL is last level cache

Instruction
I   refs:      53,088,579,111
I1  misses:        28,444,572
LLi misses:        16,042,348
I1  miss rate:           0.05%
LLi miss rate:           0.03%

Data
D   refs:      21,883,851,440  (13,079,217,548 rd   + 8,804,633,892 wr)
D1  misses:     2,705,049,428  ( 2,304,132,526 rd   +   400,916,902 wr)
LLd misses:     2,668,098,643  ( 2,272,427,810 rd   +   395,670,833 wr)
D1  miss rate:           12.4% (          17.6%     +           4.6%  )
LLd miss rate:           12.2% (          17.4%     +           4.5%  )

LL refs:        2,733,494,000  ( 2,332,577,098 rd   +   400,916,902 wr)
LL misses:      2,684,140,991  ( 2,288,470,158 rd   +   395,670,833 wr)
LL miss rate:             3.6% (           3.5%     +           4.5%  )
```

~96% of missed reads and writes are caused by rendering chunks.

The high miss rate of reading I suspect is caused by how the chunks are arranged in memory. For writing, writing to the GPU buffers concurrently - time to try out alternative data structures for storing chunks.

## May 21 | Optimizing renderer Part 4

When rendering, tex coord ids are stored in a contiguous container per chunk. Which significantly decreased the miss rate when reading - on my laptop decreasing frame time by ~16ms, yielding 5 extra fps for 20fps.

```
1 is first level cache
LL is last level cache

I   refs:      221,694,959,021
I1  misses:         89,142,501
LLi misses:         13,371,107
I1  miss rate:            0.04%
LLi miss rate:            0.01%

D   refs:       58,274,649,993  (35,562,471,912 rd   + 22,712,178,081 wr)
D1  misses:      1,970,330,175  (   896,179,100 rd   +  1,074,151,075 wr)
LLd misses:      1,831,481,579  (   814,456,429 rd   +  1,017,025,150 wr)
D1  miss rate:             3.4% (           2.5%     +            4.7%  )
LLd miss rate:             3.1% (           2.3%     +            4.5%  )

LL refs:         2,059,472,676  (   985,321,601 rd   +  1,074,151,075 wr)
LL misses:       1,844,852,686  (   827,827,536 rd   +  1,017,025,150 wr)
LL miss rate:              0.7% (           0.3%     +            4.5%  )
```

## May 28 | New cache friendly container for chunks

As part of my efforts to increase cache locality, I plan on replacing the `std::unordered_map` that holds the game chunks with a contiguous one. Since chunks in one axis can grow in both directions (as the player moves left and right), I required a `std::vector` that can be push at the front and back. 

Thus, I wrote a custom container which is contiguous with front, back insertion and deletion. I could have easily downloaded this container online, but I wanted to experience writing iterators and generic containers for the first time.

## June 4

No significant work done.

## June 11

No significant work done.

## June 18 | Optimizing renderer Part 5

The new storage for texture coordinates is complete, it no longer has to fetch each chunk when preparing them. However, this gave no noticeable rendering improvements.

Still renders at 7-12ms on my desktop and 37-39ms on my laptop.

I have a suspicion that the issue now is memory transfer - perhaps SIMD will save the day, or using half precision floats.

## June 25 | Optimizing renderer Part 6

Applied several more optimizations, in order:
- Switch to uint16: 2ms reduction (6-9ms)
- Remove check for sufficient capacity when pushing data to buffers: 2ms reduction (4ms)
- Perform checks to avoid rendering non visible tiles: Small reduction
- Unroll inner loop for rendering layers: ~0.5ms reduction (3-4ms)

I realized I am not going to reach my < 16ms goal on my laptop with just small optimizations, currently still at 33-34ms. In the future I could write a separate renderer which only outputs solid colors to bring the frame time further down - but for now I am content.

It is time to reintroduce the rendering features that were lost in the optimization process.

![Rendering the same tile on furthest zoom](https://i.imgur.com/v1IY3Uk.png)

## July 2

The world can be rendered again! Some issues with calculating the tile the mouse is hovered over remains.

![Rendering world](https://i.imgur.com/eXx374G.png)

## July 9 | Rendering multi-tiles and rotations

Rendering multi-tiles and rotations is back, now simpler than ever. The renderer no longer has various virtual calls it must perform or requires data which must be stored per entity.

A single virtual call exists when placing the entity to determine its tex coord id, the id is stored and instructs the renderer to fetch and renderer the appropriate texture.

![Rendering multi-tiles and rotations](https://i.imgur.com/7CRrV6L.png)

## July 16 | Animations and non-tile rendering

![Rendering animations and non-tiles](https://i.imgur.com/REaGZ1A.gif)

https://i.imgur.com/REaGZ1A.gif

Animations are back, though right now there is no method of stopping them, they always play.

In order to render objects other than tiles, a separate renderer is needed - accomplished by taking the renderer for the gui, and having it render objects in world as well. The combination of two renderers is not the cleanest as they were designed to be single standing, but it is acceptable.

## July 23 | Finalizing renderer improvements

New rendering improvements are almost complete, final checks left and I can move on to working on something else.

Switched to Freetype for the fonts, which makes text look slightly sharper.

## July 30 | Splitters

![Splitter balancing lanes](https://i.imgur.com/qOgToQJ.gif)

https://i.imgur.com/qOgToQJ.gif

They are finally here! It has been a long time adding the components required for splitters to exist. (Rotatable entities, rendering)

The dual lane balancing behavior only works for fully compressed belts at the moment.