# Opcodes
Opcodes are elements of scripts that initiate changes in gameplay (such as waiting for user input, taking manual control of a sprite position, etc.) 

The opcodes are mapped to routines via "scriptOpcodeTable" in bank 2, giving the values below.

## List
* * *
| High Nibble | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|-------------|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|     0       | 00| 01| 02| 03| 04| 05| 06| 07| 08| 09| 0A| 0B| 0C|   |   |   |
|     1       | 10| 11|   |   | 14| 15| 16| 17| 18| 19| 1A| 1B|   |   |   |   |
|     2       | 20| 21|   |   | 24| 25| 26| 27| 28| 29| 2A| 2B|   |   |   |   |
|     3       | 30| 31|   |   | 34| 35| 36| 37| 38| 39| 3A| 3B|   |   |   |   |
|     4       | 40| 41|   |   | 44| 45| 46| 47| 48| 49| 4A| 4B|   |   |   |   |
|     5       | 50| 51|   |   | 54| 55| 56| 57| 58| 59| 5A| 5B|   |   |   |   |
|     6       | 60| 61|   |   | 64| 65| 66| 67| 68| 69| 6A| 6B|   |   |   |   |
|     7       | 70| 71|   |   | 74| 75| 76| 77| 78| 79| 7A| 7B|   |   |   |   |
|     8       | 80| 81|   |   | 84| 85| 86| 87| 88| 89| 8A| 8B|   |   |   | 8F|
|     9       | 90| 91|   |   | 94| 95| 96| 97| 98| 99| 9A| 9B| 9C| 9D|   |   |
|     A       | A0| A1| A2| A3| A4| A5| A6|   |   | A9| AA| AB| AC| AD| AE| AF|
|     B       | B0|   |   |   |   |   | B6| B7| B8| B9| BA|   | BC| BD| BE| BF|
|     C       |   | C1| C2| C3| C4| C5| C6| C7| C8| C9| CA| CB| CC|   |   |   |
|     D       | D0| D1| D2| D3| D4| D5| D6| D7| D8| D9| DA| DB| DC| DD| DE| DF|
|     E       | E0| E1| E2| E3| E4| E5| E6| E7| E8| E9| EA| EB| EC| ED| EE| EF|
|     F       | F0|   |   | F3| F4|   | F6|   | F8| F9| FA| FB| FC| FD| FE| FF|


## Opcode Details
### Opcode: 88
Description: Gives direct access to player position (tentative, unknown mechanism).

Seen: Falling from castle wall, falling down waterfall, falling from cart, etc.

Notes: Often paired with 89.

### Opcode: 89
Description: Relinquishes access to player position.

Seen: After any of the above.
