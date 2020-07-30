# Introduction
_Maps_, which represent the background data, are made of a rectangular array of _rooms_ (i.e. screens). Each _room_ is encoded not in tiles, but by 2x2 squares of tiles, called  a _metatile_ or _block_, each given a single byte id.

During runtime, each _room_ is comprised of 80 _blocks_ (stored at $C350-$C39F) starting from the top-left of the screen and proceeding row by row from top to bottom. 

These rooms are compressed in ROM and are stored in one of two formats:
* Compressed: Used for outdoor environments, where only a basic compression is used for the tiles.
* Compressed+Template: Used for indoor environments, where the rooms are based off of a template (that uses the same encoding as before) with additional tiles specified per room.

## Compression
The rooms use a very basic compression scheme. It makes sense to start with the run-time representation:

<pre>
37 37 00 37 37 37 37 37 37 37
37 37 00 7F 7F 37 00 00 00 37
00 00 00 37 7F 37 00 00 00 37
37 37 37 37 7F 7F 00 00 00 37
37 7F 7F 7F 37 37 37 7F 37 37
37 7F 7F 00 00 37 7F 7F 37 37
40 7F 7F 00 00 7F 7F 37 37 37
41 31 40 00 00 37 37 37 37 37
</pre>

This is the room east of the old mine.

Let's take the first row for an example of compression:

   37 37 00 37 37 37 37 37 37 37

We can replace runs of length n (equal to wMapTileRLECount [C3F9] in memory) with a single byte equal to the tile id plus 0x80 (i.e. the high bit is set), noting that the run must be along the same row. In this case, C3F9 is equal to 3, so we look for runs of three

<pre>
37 37 00 (37 37 37) (37 37 37) 37 - Divide by runs of three
37 37 00        B7   B7        37 - Add 0x80 and replace.
</pre>

Repeat for each row.

## Templates
For indoor environments, the game uses a template system where a generic room is stored and each room is specified by a list of additional tiles to substitute in and exits (along with some unknowns.) This template is stored using the same scheme above.

Let's take the Old Mine as an example:

<pre>
16 01 01 01 14 03 04 04 04 05
10          80          80 15 
10          80          80 15 
20          80          80 25 
30          80          80 35 
40          80          80 45
40          80          80 45 
50 51 51 51 52 53 54 54 54 55 
</pre>

This is of course an empty room
