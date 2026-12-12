# The "***EASY***" archetecture

32-bit fixed width instructions<br>
8-bit math

## Codes

### Normal Mode
| Section             | Length |
| -                   | -      |
| opcode              | 6b     |
| immediate flags     | 2b     |
| location OUT        | 4b     |
| location A          | 4b     |
| location B          | 4b     |
| execution condition | 4b     |
| immediate space     | 8b     |

## Opcode
For a full list of opcodes, see opcodes.csv.
In it, opcodes are shown like this- ADD(I). This corresponds to an add in immediate mode. Otherwise there is no mark

## Immediates
Each bit of the immediate flags denotes whether the A or B bus (or both, or neither) is replaced by the immediate in the "immediate space"

## Locations
Each location code is 4 bits - the last three bits stand for one of the registers while the first bit decides whether to use the value in that register, or in the memory location pointed to by that value. See a chart in ***locations.md***

## Execute conditions
A four bit space is included in the opcodes for ease of conditional execution. Read more about this in ***conditional.md***