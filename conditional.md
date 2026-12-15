# Conditional execution.

In the opcode there are 4 bits. It looks at the status register (which is set manually) and works like this:

(When I say bit *n*, I mean bit *n* of the status register)

| Bits | Description |
| -    | -           |
| 0000 | Special: execute no matter what |
| 0001 | Execute if bit 1 is on |
| 0010 | Execute if bit 2 is on |
| 0011 | Execute if bit 2 and 1 is on |
| 0100 | Execute if bit 3 is on |
| 0101 | Execute if bit 3 and 1 is on |
| 0110 | Execute if bit 3 and 2 is on |
| 0111 | Execute if bit 3 and 2 and 1 is on |
| 1000 | Execute if bit 4 is on |
| 1001 | Execute if bit 4 and 1 is on |
| 1010 | Execute if bit 4 and 2 is on |
| 1011 | Execute if bit 4 and 2 and 1 is on |
| 1100 | Execute if bit 4 and 3 is on |
| 1101 | Execute if bit 4 and 3 and 1 is on |
| 1110 | Execute if bit 4 and 3 and 2 is on |
| 1111 | Execute if bit 4 and 3 and 2 and 1 is on |
