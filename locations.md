Locations are described like this:

The last three bits give the location of a register.

| Bits | Meaning |
| ---- | ------- |
| 0000 | r0      |
| 0001 | r1      |
| 0010 | r2      |
| 0011 | r3      |
| 0100 | r4      |
| 0101 | r5      |
| 0110 | r6      |
| 0111 | r7      |

The first bit decides if it should be kept the way it is or switched with the memory value at the address it points to.

Keep in mind that if that bus's immediate is on, the immediate overwrites the value from the registers and either goes straight out or into the memory, depending on that fourth bit.

See more in ***buses.md***