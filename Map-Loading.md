# Introduction
_Maps_, which represent the background data, are made of a rectangular array of _rooms_ (i.e. screens). Each _room_ is encoded not in tiles, but by 2x2 squares of tiles, called  a _metatile_ or _block_, each given a single byte id.

During runtime, each _room_ is comprised of 80 _blocks_ (stored at $C350-$C39F) starting from the top-left of the screen and proceeding row by row from top to bottom. 

These rooms are compressed in ROM and are stored in one of two formats:
* Compressed: Used for outdoor environments, where only a basic compression is used for the tiles.
* Compressed+Template: Used for indoor environments, where the rooms are based off of a template (that uses the same encoding as before) with additional tiles specified per room.

## Compression
The rooms use a very basic compression scheme. It makes sense to start with the run-time representation:

