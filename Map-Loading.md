# Introduction
_Maps_, which represent the background data, are made of a rectangular array of _rooms_ (i.e. screens). Each room is encoded not in tiles, but by 2x2 squares of tiles, called  a _block_ or _metatile_, each given a single byte id.

During runtime, each room is comprised of 80 blocks (stored at $C350-$C39F) starting from the top-left of the screen and proceeding row by row from top to bottom. 

These rooms are compressed in ROM and are stored in one of two formats:
* Compressed: Used for outdoor environments, where only a basic compression is used for the blocks.
* Compressed+Template: Used for indoor environments, where the rooms are based off of a template (that uses the same encoding as before) with additional blocks specified per room.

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

This is the room East of the Old Mine.

Let's take the first row for an example of compression:

<pre>
   37 37 00 37 37 37 37 37 37 37
</pre>

We can replace runs of n (equal to wMapTileRLECount [C3F9] in memory) consecutive tiles with a single byte equal to the block id plus 0x80 (i.e. the high bit is set), noting that the run must be along the same row. In this case, C3F9 is equal to 3, so we look for runs of three

<pre>
37 37 00 (37 37 37) (37 37 37) 37 - Divide by runs of three
37 37 00        B7   B7        37 - Add 0x80 and replace.
</pre>

Simply repeat this for every row and you're done.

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

This is of course an empty room.

There are (at least) two systems that can alter the template:
1. Exit System: Each "exit" is either open, a door, or closed off. 
2. Block Diff System: Any block that differs from the template is listed along with its location.

### Exits
Each room has four potential exits: East, West, North, South (the ordering is important here.) Each exit is designated as "open" (0x00), "door" (0x01), or "closed" (0x02). This data is held in the room tile section as the first (up to four) bytes. For example
<pre>
    $00, $00, $02, $02 ;; Open (East), Open (West), Closed (North), Closed (South)
</pre>

That is, this room is a corridor from East and West.


(_There are other possible values relating to flags whose current function is unknown. Set breakpoint to $2576 to investigate_).

### Block Diff
Any blocks that are different from this template are encoded in the room tile data. Specifically, these are pairs of bytes:
1. First byte: Block ID.
2. Second byte: Location (BCD: that is, locations are expressed in decimal.)

For example, this list may look like:
<pre>
       $17, $20, $44, $21, $44, $22, ..., $ff, $ff.
</pre>

These are taken in pairs, each being processed the same (except the "stop" pair $ff $ff). Using the first pair as an example:
<pre>
       $17: Use block 0x17
       $20: Set to position 20 (row 2, column 0)
</pre>

# Data Layout
