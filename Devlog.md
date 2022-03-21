# Devlog

* [2019](https://github.com/jaihysc/Jactorio/wiki/Devlog-2019)
* [2020](https://github.com/jaihysc/Jactorio/wiki/Devlog-2020)
* [2021](https://github.com/jaihysc/Jactorio/wiki/Devlog-2021)

## Examining prototype, game data structures | March 20

I was thinking maybe I should redo how the prototypes are structured, so I made some graphs. It turns out the prototypes and its data are actually arranged very nicely - for reference a prototype exists for each type, i.e., each level of assembly machine, each sprite, and a data is allocated for each prototype placed.

![Prototype inheritance graph](https://i.imgur.com/hJgdPVa.png)

![Data inheritance graph](https://i.imgur.com/FV8cxQD.png)

I am not happy with the data structures used to store conveyors and inserters to be updated. Conveyor data is currently stored per chunk, limiting maximum length of conveyor groups to 32 and making the logic for placement and removal more complex accounting for chunks. It would be better off being stored in a global table since it has to iterate through all of them anyways to update them, though it presents challenges on rendering the conveyors.

![Conveyor placement](https://i.imgur.com/YQL9Pi2.png)

![Conveyor removal](https://i.imgur.com/GSNCSGc.png)

For fun, here are some scary graphs of project dependencies for the tile renderer and a commonly used header:

![Include hierarchy of tile renderer](https://i.imgur.com/7TYpwcD.png)

![Include hierarchy of commonly used header](https://i.imgur.com/vWco8PO.png)
