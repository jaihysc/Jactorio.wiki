# Devlog

* [2019](https://github.com/jaihysc/Jactorio/wiki/Devlog-2019)
* [2020](https://github.com/jaihysc/Jactorio/wiki/Devlog-2020)
* [2021](https://github.com/jaihysc/Jactorio/wiki/Devlog-2021)

## Examining prototype, game data structures | March 20, 2022

I was thinking maybe I should redo how the prototypes are structured, so I made some graphs. It turns out the prototypes and its data are actually arranged very nicely - for reference a prototype exists for each type, i.e., each level of assembly machine, each sprite, and a data is allocated for each prototype placed.

![Prototype inheritance graph](https://i.imgur.com/hJgdPVa.png)

![Data inheritance graph](https://i.imgur.com/FV8cxQD.png)

I am not happy with the data structures used to store conveyors and inserters to be updated. Conveyor data is currently stored per chunk, limiting maximum length of conveyor groups to 32 and making the logic for placement and removal more complex accounting for chunks. It would be better off being stored in a global table since it has to iterate through all of them anyways to update them, though it presents challenges on rendering the conveyors.

![Conveyor placement](https://i.imgur.com/YQL9Pi2.png)

![Conveyor removal](https://i.imgur.com/GSNCSGc.png)

For fun, here are some scary graphs of project dependencies for the tile renderer and a commonly used header:

![Include hierarchy of tile renderer](https://i.imgur.com/7TYpwcD.png)

![Include hierarchy of commonly used header](https://i.imgur.com/vWco8PO.png)

## List of remaining items | September 14, 2025

So... it has been a while. I want to offer my thanks to everyone for checking out my project, I never thought I would get to this point. 
This was a project I started back in 2019 with the goal of learning C++. I was inspired when I saw Hopson create Minecraft, and I thought I would create Factorio. Back then I was not very good at programming, as my earlier commits would reveal. I have become much more skilled since, although as a consequence I have much less free time to work on projects.

I kept a list of things I wanted to work on for Jactorio, here it is last modified July 2021:

```
Mark functions static on rolling basis
Fix warnings on rolling basis

>> Splitter
2 lane swapping is meh

- Items get stuck on bending terminations, maybe pretent threshold is from beginning, not from end
    -> Accept it for now, adds depth to game?, maybe new method for swapping in future

Inserters can push items back to compress?



- Recipe search broken
- Selection cursor accounts for multi-tiles
- Blueprints (ctrl c, v)

- Add some more recipies in, things to do
- Recipie category! Smelting, Assembling, Chemical, ...


Out of tex coords?
- Uniform buffer, SSBO
- Do some clever uniform swapping?
- Some trickery to lower size of each tex coord (4 uint16), convert to float, divide by spritemap dimensions
    Limit of 512 tex coords
    Vertex shader has 1024
    - Switch to uint8 for sprite ids

- Warning if prototypes and saves are out of date (when prototypes more stable)
Old GUI inv draw 0.06ms
- Call a virtual method with LIST of data, so virtual call only once
- Why ask for the sprite group if it already knows? (Because sprites can be shared!)

>> Better logic processing
    Inserter deque is allocated on stack and provided to function
    Inserter in radians (less rendering work)
    Logic list sort by prototype
    Remove length limitation on conveyors, (bug, stop working at long distances)
    Assign globally unique multi tile id


- Inline MoveItemStackToIndex to Player

>> Simplify to only rendering solid color at far zoom
    Treat the whole thing as one big texture
    pixel x y can index into the texture and set the appropriate colors
    z just overrides the previous color




>> Can move up down on Z axis
- satifactory
- Layer like
- Elevator to move items up and down

>> Saisfactory style guides for amount per minute

>> No more manufacturing each entity (manufactuirng machine)
- Satisfactory style where everything is build from intermediate materials

>> GameFlag system?
- Remove globals?







Optimization fun
    - Chunk tile layers taking too much space? See 12/28/20, to bring down size to 16 bytes!

    - Multi tiles directly point to Unique data (see notebook), 1 less indirection
    Avoid recomputing hash in unordered map .find() 
        .insert exists to avoid checking if x exists in map then emplacng

    Avoid (linked lists) cache locality: std::list, std::map, std::unordered_map contains linked list

    Logic thread only needs to lock what the renderer can see

    Conveyor does not need a fancy deque for storing items, vector should work


Fix horrific inefficient prototypemanager getall
- Nah write your own unordered map and replace existing one
- Custom forwarding iterators way too much work for what is given
- template iterator with begin and end
- no more copying nordered maps and vectors
PrototypeManager string hash function into number, take c string instead to avoid copying to std::string



>> Underground belt 
- Maybe not if Z axis plan proceeds
- can be placed by normal belts?

>> realistic electrical network
- 2 wires per machine
- Current
- Resistance
- Voltage




>> Switch to a component system? ----> COMPOSITION of simpler parts
- Current inheritance is rather wasteful
- ConveyorData has health, thus a splitter has 2 healths for each side
- Can detect component for logic update
- Mechanism for splitter component to operate on the 2 conveyor components over conveyor components

- Separate ConveyorData from health and other data




>> Aesthetics / Quality of life
- Water detection was removed
Render: mouse select 3x3 creates one big outline instead of many small ones
Render: Specify rotation axis for better inserter animation
Mining drill: Even resource removal



>> Divergence CANCELLED
The player can see the entire world and interacts by laying plans out for buildings

The player orders workers to build entities (similar to Rimworld)
- In addition to production towards a rocket, player must also produce for workers
- Maintenance lines needed for workers to maintain machines





Parts of the factory can be "Abstracted" to increase performance
```